<!--
title:      Type Composition
-->

# Intersections

An intersection is a subtype of every member:

```xeto
Named : Dict { dis: Str }
Located : Dict { geoCity: Str }
NamedLocation : Named & Located
```

## Intersection Vocabulary

```turtle
ex:Named a sys:Class, rdfs:Class ;
  rdfs:subClassOf sys:Dict .

ex:Named.dis a rdf:Property ;
  rdfs:subPropertyOf tag:dis ;
  rdfs:label "dis"@en .

ex:Located a sys:Class, rdfs:Class ;
  rdfs:subClassOf sys:Dict .

ex:Located.geoCity a rdf:Property ;
  rdfs:subPropertyOf tag:geoCity ;
  rdfs:label "geoCity"@en .

ex:NamedLocation a sys:Class, rdfs:Class ;
  rdfs:subClassOf ex:Named, ex:Located ;
  rdfs:label "NamedLocation"@en .
```

The inherited slots keep the property IRIs of the specs that declared them:
`ex:Named.dis` and `ex:Located.geoCity`. They are not copied to new properties
such as `ex:NamedLocation.dis`.

## Intersection Validation

The targeted shapes for `Named` and `Located` each use the
[lookup-record check](Mappings.md#reusable-field-shapes) to apply their
field shape. These are the two field shapes:

```turtle
ex:Named-fields a sh:NodeShape ;
  sh:property [
    sh:path ex:Named.dis ;
    sh:datatype xsd:string ;
    sh:minCount 1 ;
    sh:maxCount 1 ;
  ] .

ex:Located-fields a sh:NodeShape ;
  sh:property [
    sh:path ex:Located.geoCity ;
    sh:datatype xsd:string ;
    sh:minCount 1 ;
    sh:maxCount 1 ;
  ] .
```

A `NamedLocation` lookup record matches the class targets for `Named` and
`Located`. The record must satisfy both field shapes, so the record needs
a string `dis` and a string `geoCity`.

# Unions

A union is a supertype of every member:

```xeto
Heating : Dict
Cooling : Dict
ThermalProcess : Heating | Cooling
```

## Union Vocabulary

```turtle
ex:ThermalProcess a sys:Class, rdfs:Class .

ex:Heating a sys:Class, rdfs:Class ;
  rdfs:subClassOf ex:ThermalProcess .

ex:Cooling a sys:Class, rdfs:Class ;
  rdfs:subClassOf ex:ThermalProcess .
```

## Union Validation

A union combines alternative types: a value matching either
`Heating` or `Cooling` also matches `ThermalProcess`. Direct validation checks
the union's own fields, however, not membership in those alternatives or their
field requirements. `ThermalProcess` declares no fields, so its shape requires
only a dictionary node:

```turtle
ex:ThermalProcess a sh:NodeShape ;
  sh:targetClass ex:ThermalProcess ;
  sh:nodeKind sh:BlankNodeOrIRI .
```

A record can declare a concrete member:

```xeto
@heating1: Heating {}
```

The member-to-union subclass relationship also makes this record a member of
ThermalProcess:

```turtle
ex:heating1 a sys:Entity, ex:Heating .
```

A record can instead declare the union itself and pass direct validation:

```xeto
@process1: ThermalProcess {}
```

```turtle
ex:process1 a sys:Entity, ex:ThermalProcess .
```

Nested union-typed slots are not supported.

A `Dict` slot accepts an [inline value](ObjectSlots.md#nested-object-slots)
whose `spec` names a union when every member of the union is a Dict type.
This value passes the type check for `Holder: Dict { process: Dict }`.

```trio
process: {spec:@example::ThermalProcess}
```

The stored-spec branch checks either class.

```turtle
sh:or (
  [ sh:class sys:Dict ]
  [ sh:class ex:ThermalProcess ]
)
```

Apply the same type check to each item in [`List<of:Dict>`](Lists.md#shacl-validation).

## Fields Declared on a Union

A union can declare required fields of its own:

```xeto
Email: Dict { email: Str }
Phone: Dict { phone: Str }
Contact: Email | Phone { label: Str }
```

Validating a record declared as `Contact` requires `label`, but does not require
`email` or `phone`. For example, the first runtime record passes validation
against Contact; the second fails because `label` is missing:

```trio
id: @labelled
spec: @example::Contact
label: "Reception"
---
id: @unlabelled
spec: @example::Contact
```

Being an alternative in a union does not mean inheriting the union's fields.
Contact's schema shape therefore requires `label` only for records declared as
Contact or a type that inherits its fields:

```turtle
ex:Contact a sh:NodeShape ;
  sh:targetClass ex:Contact ;
  sh:nodeKind sh:BlankNodeOrIRI ;
  sh:or (
    [ sh:not [ sh:nodeKind sh:IRI ; sh:class sys:Entity ] ]
    # Skip Contact's fields when the record has another declared type.
    [ sh:not [ sh:property [
        sh:path sys:spec ; sh:in ( ex:Contact ) ; sh:minCount 1
    ] ] ]
    [ sh:node ex:Contact-fields ]
  ) .

ex:Contact-fields a sh:NodeShape ;
  sh:property [
    sh:path ex:Contact.label ;
    sh:datatype xsd:string ;
    sh:minCount 1 ;
    sh:maxCount 1
  ] .
```

The `sh:in` list includes Contact and types that inherit from it, such as
`SpecialContact: Contact`, including intersections such as
`LocatedContact: Contact & Located`. It excludes the union alternatives Email
and Phone.

# Globals and Covariant Overrides

A global slot defines a contract for uses of the same slot name on descendant
specs. A global is implicitly optional and cannot declare `maybe`. A
descendant that declares the slot must preserve the global contract visible
when it is compiled. For globals contributed by independent libraries, see
[Mixins](#mixins).

```xeto
Person : Dict {
  *height: Number <minVal:0, maxVal:300>
}

TallPerson : Person {
  height: Int <minVal:100>
}
```

`TallPerson.height` is a valid narrowing: `Int` is narrower than `Number`,
`minVal:100` raises the inherited minimum of zero, and the inherited maximum
remains 300.

This override instead widens the value space to an unrelated type, so Xeto
rejects it before RDF is emitted:

```xeto
InvalidPerson : Person {
  height: Str
}
```

## Vocabulary

A concrete slot that overrides a known global is an RDF subproperty of the
global slot property:

```turtle
ex:Person.height a rdf:Property ;
  rdfs:subPropertyOf tag:height ;
  rdfs:label "height"@en .

ex:TallPerson.height a rdf:Property ;
  rdfs:label "height"@en ;
  rdfs:subPropertyOf ex:Person.height .
```

Inference follows the chain toward the shared tag.

| Record type | Asserted property | Additional properties inferred |
| --- | --- | --- |
| `Person` | `ex:Person.height` | `tag:height` |
| `TallPerson` | `ex:TallPerson.height` | `ex:Person.height`, `tag:height` |

## SHACL Validation

The effective `TallPerson.height` shape combines the override with inherited
global metadata:

```turtle
ex:TallPerson-fields a sh:NodeShape ;
  sh:property [
    sh:path ex:TallPerson.height ;
    sh:datatype xsd:integer ;
    sh:minInclusive 100 ;
    sh:maxInclusive 300 ;
    sh:maxCount 1 ;
  ] .
```

The shape uses `xsd:integer` and `sh:minInclusive 100` from the narrower
override, while `sh:maxInclusive 300` and the optional cardinality come from
the global contract. Xeto requires an overriding slot to narrow, rather than
widen, the inherited slot. The exporter checks that rule before producing RDF
and rejects an invalid override. SHACL then validates instance data against the
accepted effective slot. SHACL is not used to decide whether a Xeto slot
override only narrows the slot it overrides.

## Instance Data

Write the value under the overriding slot's property.

```xeto
@tall1: TallPerson {
  height: 175
}
```

```turtle
ex:tall1 a sys:Entity, ex:TallPerson ;
  ex:TallPerson.height "175"^^xsd:integer .
```

The same RDF structure with a value above 300 fails the inherited
`sh:maxInclusive` constraint. Omitting `height` remains valid because the
global is implicitly optional.

# Sealed Specs

`sealed` controls where a Xeto spec may be extended. A sealed spec may have
subtypes in its own library but not in another library. The exporter receives a
namespace only after Xeto has enforced this rule, so `sealed` does not add a
SHACL instance constraint or require an RDF vocabulary statement.

```xeto
Command : Dict <sealed>
```

An exporter reports an error if its input namespace contains an external
subtype of `Command`; it does not emit a weaker graph for that invalid schema.

# Mixins

A mixin adds slots to an existing spec in the active namespace. It does not
become a second RDF class. The target spec receives the mixin constraints, while
each new slot keeps the IRI of the library that introduced it.

A mixin that refines a slot's metadata keeps the slot's property. Suppose
`base` declares `Machine: Entity { serial: Str }`, `ext` adds
`+Machine { serial <minSize:2> }`, and `app` declares
`Pump: Machine { serial: Str <pattern:"[A-Z]+"> }`.

```turtle
app:Pump.serial rdfs:subPropertyOf base:Machine.serial .
ex:machine base:Machine.serial "ABC"^^xsd:string .
ex:pump sys:spec app:Pump ;
  app:Pump.serial "ABC"^^xsd:string .

# Inferred triple
ex:pump base:Machine.serial "ABC"^^xsd:string .
```

The `Machine` shape checks `base:Machine.serial`, and the `Pump` shape checks
`app:Pump.serial`. SHACL reads `sys:spec app:Pump` and uses Pump's `serial`
rules for the mixin check. The inferred base triple is available to queries
and shapes that use `base:Machine.serial`.

A Pump with `serial: "A"` passes its pattern check and fails the `minSize:2`
supplied by the mixin. If `Pump.serial` declares `minSize:1`, `"A"` passes
both checks. The mixin fills in metadata keys that the effective slot leaves
unset.

When validating a record against its own type, a declared or inherited
concrete slot takes precedence over a global from an independent mixin.
Suppose `ext` contributes `+Entity { *serial: Str }` and `app` defines the two
types below without depending on `ext`.

```turtle
ext:Entity.serial rdfs:subPropertyOf tag:serial .
app:Switch.serial rdfs:subPropertyOf tag:serial .

ex:valve ext:Entity.serial "ABC" .
ex:switch app:Switch.serial true .
```

Both properties imply `tag:serial`. Since `Switch.serial` does not override
the global, `app:Switch.serial` does not imply `ext:Entity.serial`.

| Record type | No `serial` | `serial: "ABC"` | `serial: true` |
| --- | --- | --- | --- |
| `Valve: Entity {}` | Passes | Passes the global's string check | Fails |
| `Switch: Entity { serial: Bool? }` | Passes | Fails | Passes the slot's Bool check |

`base.people` defines:

```xeto
Person : Dict {
  dis: Str
}
```

`app.people` defines:

```xeto
Org : Dict

+Person {
  badge: Str?
  staff
  orgRef: Ref<of:Org>
}
```

## Vocabulary

```turtle
app:Org a sys:Class, rdfs:Class ;
  rdfs:subClassOf sys:Dict ;
  rdfs:label "Org"@en .

app:Person.badge a rdf:Property ;
  rdfs:subPropertyOf tag:badge ;
  rdfs:label "badge"@en .

app:Person.staff a sys:Marker ;
  rdfs:label "staff"@en .

base:Person xetoRdf:hasMarker app:Person.staff .

app:Person.orgRef a rdf:Property ;
  rdfs:subPropertyOf tag:orgRef ;
  rdfs:label "orgRef"@en .
```

There is no `app:Person` class. The `app:Person.badge`, `app:Person.staff`, and
`app:Person.orgRef` IRIs identify the scalar, marker, and reference slots
contributed by `app.people`.

## SHACL Validation

In a namespace containing both libraries, the mixin constraints are added to
the effective target shape:

```turtle
base:Person-fields a sh:NodeShape ;
  sh:property [
    sh:path base:Person.dis ;
    sh:datatype xsd:string ;
    sh:minCount 1 ;
    sh:maxCount 1 ;
  ] ;
  sh:property [
    sh:path app:Person.badge ;
    sh:datatype xsd:string ;
    sh:maxCount 1 ;
  ] ;
  sh:property [
    sh:path xetoRdf:hasMarker ;
    sh:hasValue tag:staff ;
  ] ;
  sh:property [
    sh:path app:Person.orgRef ;
    sh:class sys:Entity ;
    sh:class app:Org ;
    sh:nodeKind sh:IRI ;
    sh:minCount 1 ;
    sh:maxCount 1 ;
  ] .
```

The subject being validated remains a `base:Person`. Other supported slot forms
contributed by a mixin use their ordinary validation mappings on the target
shape.

Mixin query-path ownership is defined under
[Queries Contributed by Mixins](QuerySlots.md#queries-contributed-by-mixins).

## Instance Data

The instance uses `base:Person.dis` for its own slot and `app:` properties
for the mixin's values. The `staff` marker remains a tag.

```xeto
@o1: Org {}

@p1: base.people::Person {
  dis: "Ann"
  badge: "A-17"
  staff
  orgRef: @o1
}
```

```turtle
app:o1 a sys:Entity, app:Org .

app:p1 a sys:Entity, base:Person ;
  base:Person.dis "Ann"^^xsd:string ;
  app:Person.badge "A-17"^^xsd:string ;
  xetoRdf:hasMarker tag:staff ;
  app:Person.orgRef app:o1 .
```

# Nested Sugar Types

A nested slot typed as a sugar spec applies the sugar's
[type matching and field validation](Mappings.md#type-matching-and-field-validation)
rules. If the inline Dict stores a `spec`, the value must fit the sugar type.
The field shape applies even when `spec` is absent.

```xeto
Target: Dict { *hot: Marker, *label: Str }
Hot: Target <sugar> { hot, label: Str "default" }
Envelope: Dict { value: Hot }
```

This value declares Target, fits Hot through its `hot` field, and supplies the
required `label`:

```trio
id: @envelope
spec: @example::Envelope
value: {spec:@example::Target hot label:"ok"}
```

The excerpt shows how the slot applies Hot's field checks. The full slot shape
also checks that the value is an inline Dict that fits Hot.

```turtle
ex:Envelope-fields sh:property [
  sh:path ex:Envelope.value ;
  sh:node ex:Hot-fields ;
  sh:minCount 1 ;
  sh:maxCount 1
] .

ex:Hot-fields
  sh:property [
    sh:path xetoRdf:hasMarker ;
    sh:hasValue tag:hot
  ] ;
  sh:property [
    sh:path tag:label ;
    sh:datatype xsd:string ;
    sh:minCount 1 ;
    sh:maxCount 1
  ] .
```

The inline value declares `Target`, so it stores `label` under
`ex:Target.label`. Inference supplies `tag:label` for the check by name.
Without `label`, the value still fits `Hot` through `hot` but fails field
validation.
