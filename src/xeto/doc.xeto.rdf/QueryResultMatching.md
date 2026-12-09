<!--
title:      Query Result Matching
-->

The SELECT's result filter uses the Query's `of` type to decide which reached
records to return. [Type Membership](#type-membership) checks the record's
RDF types. A target that resolves to sugar also allows
[Sugar Matching](#sugar-matching) through the record's fields.
[Result Validation](QueryResultValidation.md) checks the returned records
against the target's full field requirements.

# Type Membership

For ordinary named types, Choices, unions, and ordinary intersections, the
SELECT checks the record's RDF types against a list of matching class
IRIs.

```sparql
FILTER EXISTS {
  ?result a ?type .
  VALUES ?type { [matching class IRIs] }
}
```

Fill `VALUES` with the class IRIs of all types in the resolved namespace that
fit the `of` type, including computed sugar subtypes. For
`Query<of:Target, via:"next">`, include `ex:Target` and the class IRIs of
`Target`'s subtypes.

Every lookup record has the RDF type `sys:Entity`. For example, a reached
`@home: Address {}` matches both `of:Entity` and `of:EntityOrSite` when
`EntityOrSite: Entity | Site`. Native Xeto skips it in both Queries when
`Address` extends `Dict` directly.
See [Instance Data](Mappings.md#instance-data).

The rules below refer to this check as `type_match(T)`, where `T` is the target
type. In the [worked example](QueryExecution.md#worked-example),
`type_match(Target)` is the complete result predicate.

## Choice Targets

Choice targets use [Type Membership](#type-membership). For example:

```xeto
Flavor: Choice
Vanilla: Flavor { vanilla }
```

For `of:Flavor`, replace the matching-class list in the Type Membership
pattern with:

```sparql
VALUES ?type { ex:Flavor ex:Vanilla }
```

This runtime record declares Vanilla but omits its required marker:

```trio
id: @example.fitting::vanilla
spec: @example.fitting::Vanilla
```

Its declared type matches both Flavor and Vanilla. Result Validation checks the
Query's target type, so the missing marker produces different Result Validation
outcomes:

| Query target | Selected? | Valid against the target? |
| --- | --- | --- |
| `Flavor` | Yes | Yes: Flavor does not require the `vanilla` marker. |
| `Vanilla` | Yes | No: Vanilla requires the `vanilla` marker. |

## Union Targets

A record matches a union target if any of its RDF types fits a member of the
union. The union itself and its subtypes also qualify.
The compound and sugar examples use the library `example.fitting`. The `ex:`
prefix denotes its versioned RDF namespace.

```xeto
Base: Dict { required, *hot: Marker, *extra: Marker, *label: Str }
Other: Dict { other }
BaseOrOther: Base | Other
```

For `of:BaseOrOther`, the `VALUES` list includes `ex:Base`, `ex:Other`, and
`ex:BaseOrOther`.

## Intersection Targets

An ordinary intersection target selects records whose declared type is the
intersection's type or a subtype of that intersection. Intersections are
nominally typed by default: two separately named intersections with the same
members are not interchangeable. For example:

```xeto
Both: Base & Other
IntersectionQueries: Dict {
  both: Query<of:Both, via:"id">
}
```

The `both` Query targets the intersection type `Both`. The following runtime
records have the same marker names but different declared types:

```trio
id: @example.fitting::baseRecord
spec: @example.fitting::Base
required
other
---
id: @example.fitting::bothRecord
spec: @example.fitting::Both
required
other
```

Their relevant RDF is:

```turtle
ex:baseRecord a sys:Entity, ex:Base ;
  xetoRdf:hasMarker tag:required, tag:other .
ex:bothRecord a sys:Entity, ex:Both ;
  xetoRdf:hasMarker tag:required, tag:other .
```

| Starting record | Selected by `both`? |
| --- | --- |
| `baseRecord` | No: having both fields does not make its declared type fit Both. |
| `bothRecord` | Yes: its declared type is Both. |

Starting at `bothRecord`, the complete SELECT tests the eligible classes,
not the fields:

```sparql
SELECT DISTINCT ?result WHERE {
  VALUES ?subject { ex:bothRecord }
  BIND(?subject AS ?result)
  ?result a sys:Entity .
  FILTER(isIRI(?result))
  FILTER EXISTS {
    ?result a ?type .
    VALUES ?type { ex:Both }
  }
}
```

## Records Declared with Compound Types

[Union Targets](#union-targets) and [Intersection Targets](#intersection-targets)
use a compound as the Query's target type. A record's declared type can also
be a compound. In that case, Result Selection depends on what the declared
type guarantees:

- `Both: Base & Other` guarantees membership in both Base and Other. A record
  declared as `Both` therefore matches a Query targeting either type. It also
  matches `BaseOrOther` because fitting either union member is enough.
- `BaseOrOther: Base | Other` guarantees membership in one alternative. A record
  declared as `BaseOrOther` cannot match a Query targeting Base because the
  union can also represent an Other.

An intersection's declared type can therefore fit a target through one member;
a union's declared type fits a target only if every alternative fits it.

For `of:Base`, the class list in [Type Membership](#type-membership) includes
Both but excludes BaseOrOther. An abbreviated replacement for the `VALUES` list is:

```sparql
VALUES ?type { ex:Base ex:Both }
```

Ordinary inheritance still applies. For example:

```xeto
BaseOrOtherChild: BaseOrOther
```

`BaseOrOtherChild` matches `of:BaseOrOther` through inheritance. `Other`
matches `of:BaseOrOther` and fails `of:BaseOrOtherChild`. A Query targeting the
named subtype uses ordinary type membership for that subtype.

Apply these membership rules recursively to nested compounds. Use the type
relationships to determine the matching RDF classes; a record's fields do not
establish type membership.

# Sugar Matching

A record matches a sugar target if one of its RDF types fits the target.
A record that fits the sugar's anchor (its underlying named type) can also
match if its fields satisfy the sugar's requirements.

Use the record's RDF types to check the anchor and identify Choice owners.
A lookup record of type `Address: Dict` carrying `hot` matches
`HotEntity: Entity <sugar> { hot }` in RDF. Native Xeto skips it.

For `Sweet: Base <sugar>`, `Base` is the anchor. In the formula below, `S` is
the sugar target and `anchor(S)` is the anchor.

```text
sugar_match(S)
    = type_match(S)
      OR (
        type_match(anchor(S))
        AND present(required tag)
        AND equal(invariant tag, expected value)
        AND ...
      )
```

Use the `EXISTS` expression from [Type Membership](#type-membership) for
`type_match(T)`.
Wrap the complete predicate in one `FILTER`. Add a `present`
test for each required marker and an `equal` test for each invariant the sugar
declares or inherits from another sugar type. If the sugar has no required
markers or invariants, the structural alternative checks only the anchor's type.

Structural candidates are the types that can match the anchor and still need
the field check. If the anchor check accepts `sys:Entity`, include every
lookup record type the nominal branch does not already accept, including
plain Dict types such as `Address`.

If every candidate requires a Marker whenever the field is present, check
only `xetoRdf:hasMarker`. Resolve inherited slots, globals,
overrides, and active mixins. An optional Marker qualifies. An `Obj` slot,
an undeclared field, or an unresolved declaration needs the general check.
Use the same structural candidates to identify computed Choices in the general
check. SHACL sugar fitting
uses the active namespace, including when the field's shape comes from a dependency.

The general `present(mode)` check accepts a stored value, a Marker, or an
[explicitly empty MultiRef](References.md#empty-multirefs). Suppose `Equip`
is the only candidate type that computes a Choice named `mode`.

```sparql
(
  EXISTS {
    ?result tag:mode ?value .
    FILTER NOT EXISTS { ?result a ?type . VALUES ?type { ex:Equip } }
  }
  || EXISTS {
    # A Marker or empty MultiRef names the field.
    ?result (xetoRdf:hasMarker|xetoRdf:emptyMultiRef) tag:mode .
  }
)
```

A computed Choice selection does not count as a stored field. Suppose
`Equip` declares `mode: Mode?` and `autoMode` selects `AutoMode`.
Both rows below contain `tag:mode ex:AutoMode`.

| Candidate | Stored fields | `present(mode)` |
| --- | --- | --- |
| `Equip` | `autoMode` | False. `mode` is computed. |
| A record whose type declares no Choice named `mode` | `mode: @example::AutoMode` | True. The record stores a Ref. |

A computed Choice link does not count toward `present(mode)`. If `+Entity`
contributes `*mode: Mode` but `Asset` declares `mode: Str?`, the concrete
slot takes precedence. An Asset that stores `mode: "manual"` satisfies
`present(mode)`.

For another field, substitute its [shared tag](QueryTraversal.md#resolving-a-field-name)
and list every candidate type that computes that Choice, including through
inheritance or a global. If a concrete slot shadows a Choice global and stores
the field, let records of that slot's owning types pass the Choice-owner check.
If no candidate type computes the field, omit
the `FILTER NOT EXISTS` line.

`equal(label, value)` checks for a value on `tag:label` that equals the
invariant under Xeto's [value-equality rules](#invariant-values).

**Example:**

Define `Sweet` using `Base` from the [union example](#union-targets).

```xeto
Sweet: Base <sugar> { hot, label: "default" }
Queries: Dict {
  sweet: Query<of:Sweet, via:"id">
}
@candidate: Base { required, hot }
```

The relevant instance RDF is:

```turtle
ex:candidate a sys:Entity, ex:Base ;
  xetoRdf:hasMarker tag:required, tag:hot .
```

`candidate` is declared as `Base`, not `Sweet`. It still matches `of:Sweet`
because its type matches Sweet's underlying named type, or **nominal anchor**,
`Base`, and it has the required `hot` field. The default `label` value is not
a Result Selection requirement.

The `via:"id"` path selects the starting record itself. Its SPARQL translation
uses `BIND(?subject AS ?result)` rather than following a stored property.
The result filter has two alternatives.

- The record's declared type fits `Sweet`.
- The record's declared type fits `Base`, and the record has `hot`.

The `VALUES` lists below show the example types. Resolve the complete class
lists using the [type-membership rules](#type-membership).

```sparql
SELECT DISTINCT ?result WHERE {
  VALUES ?subject { ex:candidate }
  BIND(?subject AS ?result)
  ?result a sys:Entity .
  FILTER(isIRI(?result))
  FILTER(
    # type_match(Sweet)
    EXISTS { ?result a ?type . VALUES ?type { ex:Sweet } }
    || (
      # type_match(Base)
      EXISTS { ?result a ?anchor . VALUES ?anchor { ex:Base ex:Both } }
      && EXISTS { ?result xetoRdf:hasMarker tag:hot }
    )
  )
}
```

Here `Base` declares `*hot: Marker`. A stored `hot: "oops"` passes native
presence matching but cannot be exported under that declaration.

**What `sweet` selects and what passes validation**

The same SELECT applies to every row. Each row represents a separate starting
record with an `id` and the Trio fields shown.

| Runtime fields | Selected by `sweet`? | Valid against Sweet? |
| --- | --- | --- |
| `spec: @example.fitting::Base`; `required`; `hot` | Yes | Yes |
| `spec: @example.fitting::Both`; `required`; `other`; `hot` | Yes: Both fits Base and stores hot | Yes |
| `spec: @example.fitting::Base`; `hot` | Yes | No: `required` is missing |
| `spec: @example.fitting::Base`; `required`; `hot`; `label: "different"` | Yes | Yes: the default does not require this value to equal `"default"` |
| `spec: @example.fitting::Base`; `required` | No | No: `hot` is missing |
| `spec: @example.fitting::Sweet`; `required` | Yes: its declared type matches | No: `hot` is missing |

## Computed Sugar Subtyping

Include class IRIs for types that fit under Xeto's
[computed sugar matching rule](doc.xeto::Sugar#matching).

```xeto
MoreSweet: Base <sugar> { hot, extra }
```

`MoreSweet` fits `Sweet` because both use `Base` as the anchor and `MoreSweet`
includes Sweet's required `hot` marker. For `of:Sweet`, include both classes in
the `VALUES ?type` list in `type_match(Sweet)`.

```sparql
VALUES ?type { ex:Sweet ex:MoreSweet }
```

The first branch accepts `MoreSweet`, so omit it from the structural class list.

## Invariant Values

An invariant adds a value check to sugar's structural branch.

```xeto
Named: Base <sugar> {
  label: Str <invariant> "wanted"
}
```

For `of:Named`, the structural branch uses `equal(label, "wanted")`.

```sparql
EXISTS {
  ?result tag:label ?label .
  FILTER(?label = "wanted")
}
```

The `Base` record [`candidate`](#sugar-matching) matches `of:Named` after adding
`label: "wanted"`.

Use Xeto's value-equality rules. For example, `"2"^^xsd:integer` and
`"02"^^xsd:integer` both satisfy an invariant requiring integer `2`.

For a finite `Number` with a unit, such as `power: Number <invariant> 1kW`,
compare the magnitude and unit on the same RDF node.

```sparql
EXISTS {
  ?result tag:power [ qudt:unit unit:KiloW ; qudt:numericValue ?power ] .
  FILTER(datatype(?power) = xsd:double && ?power = 1e0)
}
```

This selects a meter storing `1kW`. A meter storing `1000W` or unitless `1` is
skipped. For `20K` and `20Δ°C`, both units use `unit:K`, so the Query also
matches `xetoRdf:unitName` against `"kelvin"` or `"celsius_degrees"`,
respectively. See [Units and Quantities](UnitsAndQuantities.md#shacl-validation).

An enum invariant also matches a stored string equal to its key during
structural sugar matching. Here the invariant requires `Color "red"`.

| Stored value | Result Selection | Field validation against the sugar type |
| --- | --- | --- |
| `"red"^^ex:Color` | Matches | Passes |
| `"red"^^xsd:string` | Matches | Fails the Color datatype check |
| `"blue"^^ex:Color` | No match | Fails the invariant |

Report a translation error if the translator cannot preserve the invariant's
equality test.

## Compound Targets That Include Sugar

A union containing sugar uses type membership. An intersection that resolves
to sugar uses the [sugar matching rule](#sugar-matching).

### Union with a Sugar Member

`Either` includes `Sweet` as one of its members.

```xeto
Either: Sweet | Other
CompoundQueries: Dict {
  either: Query<of:Either, via:"id">
}
```

With `candidate` declared as `Base` and containing `required` and `hot`, the
two Query result types produce different Result Selection outcomes:

| Query result type | Selected? |
| --- | --- |
| `Sweet` | Yes: Base membership and the `hot` field satisfy sugar's structural alternative. |
| `Either` | No: Base does not fit either union member by type membership. |

For `of:Either`, use `type_match(Either)` with this abbreviated class list.

```sparql
VALUES ?type { ex:Sweet ex:MoreSweet ex:Other ex:Either ex:Both }
```

`MoreSweet` qualifies through `Sweet`, and `Both` qualifies through `Other`.

### Intersection That Resolves to Sugar

A sugar intersection must resolve to one most specific nominal anchor.

```xeto
Derived: Base {}
NarrowSweet: Sweet & Derived
```

`NarrowSweet` has anchor Derived and requires Sweet's `hot` marker. In contrast,
`Sweet & Other` is a spec compilation error: Base and Other are unrelated
nominal anchors. This restriction is checked before record validation; see
[Nominal Anchor](doc.xeto::Sugar#nominal-anchor).

For `of:NarrowSweet`, use
`type_match(NarrowSweet) OR (type_match(Derived) AND present(hot))`.
The two type checks use these abbreviated class lists.

| Check | Class list |
| --- | --- |
| `type_match(NarrowSweet)` | `VALUES ?type { ex:NarrowSweet }` |
| Structural candidates for `Derived` | `VALUES ?anchor { ex:Derived }` |

A record declared as `Derived` with `hot` matches the structural branch.
`bothRecord` fails the `Derived` check even if `hot` is present.

# Scalar Targets

> **Translation error:** Scalar Query targets are not supported by this mapping.
> The translator must reject a Query with a scalar `of` type; see
> [Deferred Mappings](Deferred.md).

Scalar targets do not match ordinary records. However, a malformed runtime
record can declare a scalar type:

```trio
id: @invalid
spec: @sys::Str
```

If traversal reaches this record, native Xeto selects it for `of:Str` through
[Type Membership](#type-membership). The record still fails validation:
declaring Str does not make a record a string.

Returning an empty result instead of a translation error would disagree with
native Query execution for records such as `invalid`.
