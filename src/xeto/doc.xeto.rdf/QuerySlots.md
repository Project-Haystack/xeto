<!--
title:      Query Slot Mapping
-->

A Xeto `Query` declares how to find related records. The RDF mapping
describes the slot without translating or running the Query.

# Vocabulary

Declare the Query slot as an RDF property and each named body member as a class.

```xeto
Equip : Dict {
  plainPoints: Query<of:Point>
  points: Query<of:Point, inverse:"Point.equips">
}

Point : Dict {
  equipRef: Ref<of:Equip>
  equips: Query<of:Equip, via:"equipRef+"> { primary: Equip }
}

Node : Dict {
  next: Ref<of:Node, maybe>
  reachable: Query<of:Node, via:"next*">
}
```

The vocabulary names the Query, its body member, and the stored field it follows.

```turtle
ex:Point.equips a rdf:Property ; rdfs:label "equips"@en .
ex:Point.equips.primary a rdfs:Class ; rdfs:subClassOf ex:Equip .
ex:Point.equipRef a rdf:Property ;
  rdfs:subPropertyOf tag:equipRef ; rdfs:label "equipRef"@en .
```

# SHACL Validation

The Point shape checks the required `equipRef`. It adds no property shape
for `equips` and does not count matches for `primary`. A record typed as
`Point.equips.primary` retains its [member type](References.md#query-body-member-types)
and the field requirements it inherits from Equip.

# Instance Data

Write the stored Ref. Do not add links for the computed Query results.

```turtle
ex:point1 ex:Point.equipRef ex:equip1 .
```

See [Follow equipment links](Sparql.md#follow-equipment-links) for forward
and inverse paths over those triples.

# Path Metadata

Schema export accepts an unqualified slot name, `Spec.slot`, or
`lib::Spec.slot` for `via`, optionally followed by `+` or `*`. An `inverse`
reference uses the same name forms without a suffix. Empty paths, malformed
names, repeated suffixes, and a Query declaring both `via` and `inverse` are
export errors.

## Rejected Query Metadata

The following complete definitions are rejected during RDF export. Declaring
both traversal forms is ambiguous:

```xeto
Point : Dict
Equip : Dict {
  points: Query<of:Point, via:"pointRef", inverse:"Point.equips">
}
```

The exporter reports that `fixture.example::Equip.points` cannot declare both
`via` and `inverse`.

An empty traversal does not identify a property:

```xeto
Point : Dict
Equip : Dict {
  points: Query<of:Point, via:"">
}
```

The exporter reports `Empty query path for fixture.example::Equip.points`.
The same rule applies to an empty `inverse` value.

A path may have at most one trailing quantifier:

```xeto
Point : Dict
Equip : Dict {
  points: Query<of:Point, via:"pointRef++">
}
```

The exporter reports an invalid Query path for
`fixture.example::Equip.points`, including the rejected value `pointRef++`.

## Inverse Query and Direct Inverse Property

During schema export, resolve an inverse name relative to the library that
declares the Query. The name can identify a Query with a `via` path or name
a field directly.

```xeto
Equip : Dict {
  // Reverses the traversal declared by Point.equips.
  points: Query<of:Point, inverse:"Point.equips">

  // Reverses Point.equipRef directly.
  directPoints: Query<of:Point, inverse:"Point.equipRef">
}

Point : Dict {
  equipRef: Ref<of:Equip>
  equips: Query<of:Equip, via:"equipRef+">
}
```

A referenced Query without `via` does not contain enough traversal metadata
to invert and is therefore an export error. It is not silently treated as an
ordinary stored property.

# Queries Contributed by Mixins

A query contributed by a mixin may traverse a slot from the contributing
library or a slot from the target spec's library. The schema declares each contributed Query as a property.

For example, `base.equips` defines `Equip` and `Point`.

```xeto
Equip : Dict {
  basePointRef: Ref<of:Point, maybe>
}

Point : Dict
```

The `app.equips` library contributes the following slots.

```xeto
+base.equips::Equip {
  pointRef: Ref<of:base.equips::Point, maybe>
  pointsVia: Query<of:base.equips::Point, via:"pointRef">
  pointsViaBase: Query<of:base.equips::Point,
    via:"base.equips::Equip.basePointRef">
  pointsInverse: Query<of:base.equips::Point, inverse:"Point.equips">
}

+base.equips::Point {
  equipRef: Ref<of:base.equips::Equip, maybe>
  equips: Query<of:base.equips::Equip, via:"equipRef">
}
```

The vocabulary includes `app:Equip.pointsVia`, `app:Equip.pointsViaBase`,
and `app:Equip.pointsInverse`. The stored `pointRef` and `equipRef`
contributions add ordinary field constraints. Schema export accepts both
`via` declarations.
