<!--
title:      Ref and MultiRef Slots
-->

# SHACL Validation

Reference constraints apply to a single Ref target or to each target in a MultiRef.

## Ordinary Reference Targets

SHACL requires an ordinary Ref's RDF value to be an IRI identifying a lookup
record of class `sys:Entity`. With `of`, the target must also fit the
specified type. Ordinary types use nominal matching, expressed as RDF class
membership. A sugar target accepts either a matching type or a compatible base
type with fields satisfying its sugar requirements. The
[`spec` field](Mappings.md#constraints-on-the-spec-field) identifies a schema class.

For `target: Ref<of:Entity>`, SHACL accepts a Ref to any exported lookup
record. For example, `@home: Address {}` carries `sys:Entity` in RDF.
Native Xeto rejects that target when `Address` extends `Dict` directly.
A dangling Ref still fails in both systems.

For `EntityOrSite: Entity | Site`, a Ref to the same Address also passes
`Ref<of:EntityOrSite>` in RDF because it fits the Entity member of the union.

```xeto
Site : Dict

Equip : Dict {
  siteRef: Ref<of:Site>
  related: MultiRef?<of:Equip>
  auxRef: Ref?
}
```

```turtle
ex:Equip-fields a sh:NodeShape ;
  sh:property [
    sh:path ex:Equip.siteRef ;
    sh:nodeKind sh:IRI ;
    sh:class sys:Entity ;
    sh:class ex:Site ;
    sh:minCount 1 ;
    sh:maxCount 1 ;
  ] ;
  sh:property [
    sh:path ex:Equip.related ;
    sh:nodeKind sh:IRI ;
    sh:class sys:Entity ;
    sh:class ex:Equip ;
  ] ;
  sh:property [
    sh:path ex:Equip.auxRef ;
    sh:nodeKind sh:IRI ;
    sh:class sys:Entity ;
    sh:maxCount 1 ;
  ] .
```

Every value of a `MultiRef` must pass the same reference checks as a single `Ref`.

## References to Schema Definitions

The instance profile preserves ordinary Refs to schema definitions as RDF
links. SHACL validation of ordinary Refs and MultiRefs to schema-only targets
is deferred.

Suppose `Holder` declares `typeRef: Ref`, and the `holder` record stores
`typeRef: @example::Person`. The export contains the `Person` definition.

- **Xeto.** The Ref passes because the `Person` definition exists.
- **SHACL.** The RDF link is `ex:holder ex:Holder.typeRef ex:Person`. The
  ordinary Ref shape rejects the link because `ex:Person` has no lookup record.

The [`spec` field](Mappings.md#constraints-on-the-spec-field) uses a separate
shape that accepts a schema class. See
[Qualified Ref Validation](Deferred.md#qualified-ref-validation) for targets
supplied only in the input records.

## Query Body Member Types

A record declared as a [Query body member](QuerySlots.md#vocabulary) can satisfy
a typed reference through inheritance. For example:

```xeto
Target: Dict {}
Twins: Dict {
  next: MultiRef?
  results: Query<of:Target, via:"next"> {
    first: Target
  }
}
Holder: Dict { targetRef: Ref<of:Target> }
```

The `first` declaration creates the type `Twins.results.first`, which derives
from Target. The ordinary reference check accepts a record declared as that
type as the value of Holder's `targetRef`.

The exporter declares the member's class and nominal inheritance in the
validation vocabulary:

```turtle
ex:Twins.results.first a rdfs:Class ;
  rdfs:subClassOf ex:Target .
```

The reference therefore uses the ordinary class constraint:

```turtle
sh:class ex:Target
```

An unchanged inherited member retains the declaring member's identity. An
override has its own member identity and exports its effective nominal base.

## Sugar Reference Targets

To validate `Ref<of:Hot>`, the SHACL constraint checks whether the referenced
record fits Hot. [Type matching](Mappings.md#type-matching-and-field-validation)
can accept either a matching declared type or a structural sugar match; it does
not validate all of Hot's fields. For example:

```xeto
Target: Dict { *hot: Marker, *label: Str }
Hot: Target <sugar> { hot, label: Str "default" }
Owner: Dict {
  results: Query<of:Target, via:"next"> {
    wanted: Target { hot }
  }
}
Holder: Dict { targetRef: Ref<of:Hot> }
```

`Owner.results.wanted` fits `Hot` because both require `hot`. It does not
inherit from `Hot`, so it does not inherit the `label` field. A `Ref<of:Hot>`
must therefore accept records of this type without requiring `label`:

```turtle
sh:or (
  [ sh:class ex:Hot ]
  [ sh:class ex:Owner.results.wanted ]
)
```

Keep this alternative in the reference's validation shape. Under the current
validation mapping, do not export this computed relationship as
`rdfs:subClassOf ex:Hot`: that statement would also cause Hot's validation shape
to check the member records and require `label`.

The target record can also fit Hot through its fields. For example, this runtime
record declares Target, rather than Hot, but contains the required `hot` tag:

```trio
id: @sensor
spec: @example::Target
hot
```

A `Ref<of:Hot>` accepts this record even though `label` is absent. Reference
fitting checks Hot's sugar requirements; it does not run Hot's full validation
shape. The reference constraint therefore combines two alternatives:

```text
fits Hot = membership in a type that fits Hot
           OR (membership in Hot's anchor, Target
               AND presence of hot)
```

The first alternative includes computed sugar matches such as
`Owner.results.wanted`. The second checks the referenced record's anchor type
and the presence of `hot`. Both alternatives belong to Holder's SHACL shape
for `targetRef`.

```turtle
ex:Holder-fields a sh:NodeShape ;
  # Other shape declarations omitted.
  sh:property [
    sh:path ex:Holder.targetRef ; # The targetRef slot declared above.
    sh:nodeKind sh:IRI ;         # A Ref is represented by an IRI.
    sh:class sys:Entity ;    # The target is available for lookup.
    sh:minCount 1 ;              # targetRef is required.
    sh:maxCount 1 ;              # Ref holds one value, unlike MultiRef.
    sh:or (
      [ sh:class ex:Hot ] # A declared Hot type establishes fitting.
      [ sh:class ex:Owner.results.wanted ] # This member type also fits Hot.
      [ sh:class ex:Target ; # Structural matching first requires Hot's anchor.
        # Every target type in this branch uses Target's Marker declaration for hot.
        sh:property [ sh:path xetoRdf:hasMarker ; sh:hasValue tag:hot ]
      ]
    )
  ] .
```

Use the Marker check alone only when every possible structural match has a
known Marker declaration for the field. This assumes the target records follow
the instance mapping in the same resolved namespace as the shape. Include
inherited slots, globals, overrides and active mixins. Skip types already
accepted by the first alternative. If the anchor accepts `sys:Entity`, even
a named plain Dict can reach the field check.

For an undeclared, `Obj` or unresolved field, check both `xetoRdf:hasMarker`
and stored values under the shared tag. A computed Choice link does not
count. If a concrete slot shadows a Choice global, its stored value counts.

Check all required markers and invariants along the sugar's base chain.
For example, a `1kW` invariant requires the same magnitude and unit on one
value node. Neither `1000W` nor unitless `1` fits. Use the
[Xeto unit name](UnitsAndQuantities.md#shacl-validation) when units share a
QUDT IRI. An enum invariant for `Color "red"` also matches the string
`"red"` during fitting. Only the typed enum passes Color field validation.

Apply the same fitting rules to each `MultiRef` target and to reusable field
shapes. Keep the checks local to the reference shape.

# Instance Data

A `Ref` becomes one triple with the target IRI as its object. A `MultiRef`
becomes one triple per distinct target IRI. Both use the
[resolved field property](Mappings.md#instance-data).

```xeto
Site : Dict

Equip : Dict {
  siteRef: Ref<of:Site>
  related: MultiRef?<of:Equip>
}

@site1: Site {}
@equip2: Equip { siteRef: @site1 }
@equip3: Equip { siteRef: @site1 }

@equip1: Equip {
  siteRef: @site1
  related: MultiRef {
    @equip2
    @equip3
  }
}
```

```turtle
ex:site1 a sys:Entity, ex:Site .

ex:equip2 a sys:Entity, ex:Equip ;
  ex:Equip.siteRef ex:site1 .

ex:equip3 a sys:Entity, ex:Equip ;
  ex:Equip.siteRef ex:site1 .

ex:equip1 a sys:Entity, ex:Equip ;
  ex:Equip.siteRef ex:site1 ;
  ex:Equip.related ex:equip2, ex:equip3 .
```

On `ex:equip1`, `siteRef` produces one link and `related` produces two links. Referenced Xeto
entities are exported with their own `sys:Entity` and concrete spec types so
typed and untyped reference shapes can validate them.

## Reference Values

A Ref supplies a target IRI even when the target record is missing. For example:

```xeto
Person: Dict { address: Ref }
@person1: Person { address: Ref "example.people::missingAddress" }
```

```turtle
ex:person1 a sys:Entity, ex:Person ;
  ex:Person.address ex:missingAddress .
# No record for ex:missingAddress is present in this graph.
```

Record validation can report the dangling address because `ex:missingAddress`
has no `sys:Entity` declaration.

An override uses its own property. Employee's shape checks that the
`ex:Employee.address` target fits Address.

```xeto
Address: Dict {}
Person: Dict { address: Ref }
Employee: Person { address: Ref<of:Address> }
@address1: Address {}
@employee1: Employee { address: @address1 }
```

```turtle
ex:address1 a sys:Entity, ex:Address .
ex:employee1 a sys:Entity, ex:Employee ;
  ex:Employee.address ex:address1 .
```

The [property hierarchy](Overview.md#property-inference) also makes the link
available through `ex:Person.address` and `tag:address`.

## MultiRef Cardinality

A required MultiRef needs at least one link. An optional MultiRef may be omitted.

```xeto
Person: Dict {}
Group: Dict { members: MultiRef }
@ada: Person {}
@group1: Group { members: MultiRef { @ada } }
```

```turtle
ex:group1 a sys:Entity, ex:Group ;
  sys:spec ex:Group ;
  ex:Group.members ex:ada .

ex:Group-fields sh:property [
  sh:path ex:Group.members ;
  sh:minCount 1 ;
  sh:nodeKind sh:IRI ;
  sh:class sys:Entity
] .
```

Xeto rejects `members: []` even for `MultiRef?`. If an exporter receives an
empty MultiRef, it emits no link. SHACL sees an omitted field, so the required
check fails and the optional check passes.

