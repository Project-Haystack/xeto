<!--
title:      Query Traversal
-->

Traversal follows a Xeto Query's path from the starting record. The path can
follow outgoing references, follow incoming references, or use the starting
record itself.

To translate the path, use the Xeto Query's `via` or `inverse` to build the
`[traversal]` part of the [SPARQL SELECT template](QueryResultSelection.md).
The SPARQL pattern starts at `?subject` and binds each value reached by the
path to `?result`.

The Query executor must run [Input Validation](QueryInputValidation.md) first.
Run the `SELECT` only if Input Validation passes. In the `SELECT`, the `of`
filter applies only to the records reached by the path. The examples below
show the SPARQL for each path and link to the corresponding input checks.

# Worked Example

Start `Holder.deep` at `a`. The Query follows `next` through `b` to `t`.

```xeto
Target: Dict {}
Holder: Dict {
  next: Ref?
  deep: Query<of:Target, via:"next+">
}
Bridge: Dict { next: Ref? }
@a: Holder { next: @b }
@b: Bridge { next: @t }
@t: Target {}
```

The RDF excerpt shows both `next` links.

```turtle
ex:a ex:Holder.next ex:b ; tag:next ex:b .
ex:b ex:Bridge.next ex:t ; tag:next ex:t .
```

The SELECT below binds the starting record and applies the `of:Target` filter.
Use the [forward traversal table](#forward-and-repeated-traversal) to fill in
`[traversal]`.

```text
SELECT DISTINCT ?result WHERE {
  VALUES ?subject { ex:a }
  [traversal]
  ?result a xetoRdf:Record .
  FILTER(isIRI(?result))
  FILTER EXISTS {
    ?result a ?resultType .
    VALUES ?resultType { ex:Target }
  }
}
```

# Resolving a Field Name

For an ordinary field, use the [shared property](Mappings.md#instance-data)
`tag:[field]` in `[traversal]`, where `[field]` is the URI-encoded field name
from `via`. For example, `via:"next"` uses `tag:next`.

In the [worked example](#worked-example), `ex:Holder.next` and `ex:Bridge.next`
identify separate slot declarations. Both links also use `tag:next`, so the
same SPARQL path works across record types, even on records whose spec does not
declare `next`.

# Forward and Repeated Traversal

Forward traversal uses the shared RDF property for the field named by `via`.

| Xeto path | Hops | `[traversal]` in SPARQL |
| --- | --- | --- |
| `via:"next"` | One | `?subject tag:next ?result .` |
| `via:"next+"` | One or more | `?subject tag:next+ ?result .` |

For `via:"next"`, see the [forward input shape](QueryInputValidation.md#forward-reference-checks).

## Repeated Forward Traversal

In the [worked example](#worked-example), use the `via:"next+"` row to fill in
`[traversal]`. The path follows `a → b → t`. The `of:Target` filter returns only
`t`. The path ends at `t` because `t` has no `next` field.

One-or-more traversal does not include the start merely because the start
fits `of`; a self-link or a cycle can reach it again. Duplicate links and
multiple paths to a record do not duplicate results. Missing referenced records
end their branches without an execution error.

Before running the SELECT, apply
[Input Validation for repeated forward paths](QueryInputValidation.md#repeated-forward-paths).

# Inherited and Overridden Query Paths

Use the Query definition named in the [execution request](QueryExecution.md#execution-request)
to resolve the path and `of` type. A Query override inherits any values it
leaves unchanged.

```xeto
Target: Dict { hit }
Narrow: Target { narrow }
Owner: Dict {
  next: Ref?
  alternate: Ref?
  selected: Query<of:Target, via:"next">
}
Inherited: Owner {}
Override: Owner { selected: Query<of:Narrow, via:"alternate+"> }
@start: Override { next: @ordinary, alternate: @narrowRecord }
@ordinary: Target { hit }
@narrowRecord: Narrow { hit, narrow }
```

Both requests below start at `start`, a record declared as `Override`. The
requested Query determines what goes into the [SELECT template](QueryResultSelection.md).

| Requested Query | Xeto path | `[traversal]` in SPARQL | Result target | Returns |
| --- | --- | --- | --- | --- |
| `Inherited.selected` | `via:"next"` | `?subject tag:next ?result .` | `of:Target` | `ordinary` |
| `Override.selected` | `via:"alternate+"` | `?subject tag:alternate+ ?result .` | `of:Narrow` | `narrowRecord` |

Before running the SELECT, apply the [one-hop checks](QueryInputValidation.md#forward-reference-checks)
for `Inherited.selected` or the [repeated forward checks](QueryInputValidation.md#repeated-forward-paths)
for `Override.selected`.

Resolve Query definitions using the [Complete Spec Definition](Foundations.md#complete-spec-definition)
and [Concrete Library Versions](Foundations.md#concrete-library-versions) rules.

# Inverse Traversal

An [inverse Query](QuerySlots.md#inverse-query-and-direct-inverse-property) uses
the referenced Query's path in reverse and its own `of` type to select results.
The referenced Query's `of` type does not filter the starting record or
intermediate records. No stored triples for computed Query slots are required.

In SPARQL, add `^` to follow the field named by `via` in reverse. Keep `+` if
the referenced path repeats.

| Referenced Query path | Hops | `[traversal]` in SPARQL |
| --- | --- | --- |
| `via:"equipRef"` | One | `?subject ^tag:equipRef ?result .` |
| `via:"equipRef+"` | One or more | `?subject (^tag:equipRef)+ ?result .` |

Executable inverse Queries require a fully qualified reference, such as
`example.inverse::Point.equips`. A missing Query or a Query without `via` causes
an execution error. Local names are accepted only in the
[schema property-path mapping](QuerySlots.md#inverse-query-and-direct-inverse-property).

Both examples use library `example.inverse`. Each arrow points in the
direction of the stored `equipRef`.

```text
p2 (Point) → p1 (Point) → relay1 (Relay) → equip1 (Equipment)
```

In both examples, bind `?subject` to `ex:equip1` and use `of:Point` to match
Point and its subtypes. Use the matching row in the table for `[traversal]` in the
[SELECT template](QueryResultSelection.md).

## One-Hop Inverse Traversal

`Point.equips` supplies the one-hop path `via:"equipRef"`.

```xeto
Equipment: Dict {
  points: Query<of:Point, inverse:"example.inverse::Point.equips">
}
Point: Dict {
  point
  equipRef: Ref?
  equips: Query<of:Equipment, via:"equipRef">
}
Relay: Dict { equipRef: Ref? }
```

Only `relay1` points directly to `equip1`. Since `relay1` is a Relay, the Query
returns no Points. The [unrelated `equipRef` string](QueryInputValidation.md#inverse-paths)
leaves that outcome unchanged.

## Repeated Inverse Traversal

Add `+` to the `via` path on `Point.equips`. The `inverse` declaration stays
the same.

```xeto
Equipment: Dict {
  points: Query<of:Point, inverse:"example.inverse::Point.equips">
}
Point: Dict {
  point
  equipRef: Ref?
  equips: Query<of:Equipment, via:"equipRef+">
}
Relay: Dict { equipRef: Ref? }
@equip1: Equipment {}
@p1: Point { point, equipRef: @relay1 }
@relay1: Relay { equipRef: @equip1 }
@p2: Point { point, equipRef: @p1 }
```

The same `tag:equipRef` path continues through `relay1` and reaches `p1` and
`p2`. Both Points are returned. The
[unrelated `equipRef` string](QueryInputValidation.md#inverse-paths) causes
an execution error for the repeated path.

# Identity Traversal

With `via:"id"`, a Xeto Query reads the starting record's `id` and looks up the
same record. The RDF export translates the `id` to the record's subject IRI,
so SPARQL uses that IRI directly. Each identity step counts as a hop and
reaches the starting record, even when the path repeats or runs in reverse.

The following Queries are defined in `example.identity`.

```xeto
Target: Dict { hit }
Other: Dict {}
Queries: Dict {
  self: Query<of:Target, via:"id">
  repeatedSelf: Query<of:Target, via:"id+">
  inverseSelf: Query<of:Target, inverse:"example.identity::Queries.self">
  inverseRepeatedSelf: Query<of:Target, inverse:"example.identity::Queries.repeatedSelf">
}
@t: Target { hit }
@outsider: Other {}
```

All four Queries use the same `[traversal]` fragment in the
[SELECT template](QueryResultSelection.md). The binding gives `?result` the
same IRI as `?subject`.

```sparql
BIND(?subject AS ?result)
```

Starting at `t` returns `t` because it matches `of:Target`. Starting at
`outsider` returns no results because `Other` does not fit `Target`.

[Input Validation](QueryInputValidation.md#identity-paths) checks that the
starting lookup record exists. When requested,
[Result Validation](QueryResultValidation.md) checks the returned record for
the required `hit` marker.

# Spec-Reference Traversal

A Query that follows [`spec`](Mappings.md#the-spec-field) uses `sys:spec` as
its SPARQL path property. The stored `spec` Ref serves two purposes.

- **Type validation** uses the `spec` Ref to find the schema definition and checks
  the record against that definition.
- **Query traversal** uses the `spec` Ref to look up a runtime record with the
  referenced ID. The record must match the Query's `of` type to be returned.

In the RDF below, `sys:spec` links `ex:reading` to `ex:Child`, the record's
declared Xeto type. Do not use `rdf:type` as the path because it would also
reach `xetoRdf:Record`, the class the exporter adds to identify lookup records.

A missing `spec` ends a forward branch. An inverse branch can continue as
long as a record's `spec` points to the current record.

For example, these definitions belong to library `example.spec`:

```xeto
Base: Dict { hit }
Child: Base {}
Queries: Dict {
  direct: Query<of:Base, via:"spec">
  transitive: Query<of:Base, via:"spec+">
  directInverse: Query<of:Base, inverse:"example.spec::Queries.direct">
  transitiveInverse: Query<of:Base, inverse:"example.spec::Queries.transitive">
}
```

Runtime records may have IDs that equal type names. These runtime records are
shown in Trio; library instance declarations cannot reuse a type's name:

```trio
id: @example.spec::reading
spec: @example.spec::Child
hit
---
id: @example.spec::Child
spec: @example.spec::Base
hit
```

Their instance RDF is:

```turtle
ex:reading a xetoRdf:Record, ex:Child ;
  sys:spec ex:Child ;
  xetoRdf:hasMarker ex:Base.hit .
ex:Child a xetoRdf:Record, ex:Base ;
  sys:spec ex:Base ;
  xetoRdf:hasMarker ex:Base.hit .
```

Use the following `[traversal]` fragments in the
[shared SELECT template](QueryResultSelection.md). All four Queries use
`of:Base`, which matches records of type `Base` or a subtype such as `Child`.

| Xeto path | Hops | Traversal fragment |
| --- | --- | --- |
| `via:"spec"` | One | `?subject sys:spec ?result .` |
| `via:"spec+"` | One or more | `?subject sys:spec+ ?result .` |
| Inverse of `via:"spec"` | One | `?subject ^sys:spec ?result .` |
| Inverse of `via:"spec+"` | One or more | `?subject (^sys:spec)+ ?result .` |

Starting at `reading`, both forward Queries return the runtime record `Child`.
The repeated path also reaches `ex:Base`, where only a schema definition exists,
so `ex:Base` is excluded by the template's record check.

Starting at the runtime record `Child`, both inverse Queries return `reading`.
The stored `spec` link from `reading` points to `Child`. The fact that `Child`
is a subtype of `Base` is what makes `reading` match `of:Base`.

The [input shape for `transitive`](QueryInputValidation.md#spec-reference-paths)
shows the checks for `reading`. See
[Instance Data and Schema Vocabulary](QueryResultValidation.md#instance-data-and-schema-vocabulary)
for the graph rules when validating the returned `ex:Child` against Base.
