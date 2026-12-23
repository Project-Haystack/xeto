<!--
title:      Mapping Rules
-->

This chapter describes the shared mappings for specs, slots, and instances.
The [mapping chapters](doc.xeto.rdf::index) group each construct's RDF vocabulary, SHACL
validation, and instance-data mappings. A subsection is omitted when the
construct has no separate mapping for that profile.

# Specs, Slots, and Instances

A single Xeto spec can supply RDF classes, SHACL shapes, and the properties used on instances.

## Vocabulary

Every Xeto spec is both a Xeto class and an RDFS class. Its name becomes an
English label, and its `doc` text becomes an English comment when present.

```xeto
Person : Dict <doc:"A person"> {
  dis: Str
}

Employee : Person
```

```turtle
ex:Person a sys:Class, rdfs:Class ;
  rdfs:subClassOf sys:Dict ;
  rdfs:label "Person"@en ;
  rdfs:comment "A person"@en .

ex:Employee a sys:Class, rdfs:Class ;
  rdfs:subClassOf ex:Person ;
  rdfs:label "Employee"@en .
```

The `rdfs:subClassOf` direction follows Xeto inheritance: every `Employee` is a
`Person`. References to specs in another library use that library's versioned
RDF namespace.

The Haxall exporter also writes two statements about the top of the hierarchy:

- `sys:Class rdfs:subClassOf rdfs:Class` identifies the class of exported Xeto
  specs. For example, `ex:Person a sys:Class` identifies `Person` as a Xeto spec.
- `sys:Obj rdfs:subClassOf rdfs:Resource` gives the root Xeto type an RDF
  superclass. `Obj` has no Xeto base type.

A **value-bearing slot** is a slot whose instance value is represented as the
object of an RDF statement, such as a string, number, reference, nested value,
choice, or list. A marker uses `xetoRdf:hasMarker`. The vocabulary declares
computed Query slots as RDF properties. Ordinary field validation adds no
shape for them. See [Query Slot Mapping](QuerySlots.md#vocabulary).

Give each value-bearing slot a qualified property IRI. Link it with
`rdfs:subPropertyOf` to the [slot it overrides](TypeComposition.md#globals-and-covariant-overrides).
If a slot overrides no other slot and stores its values under the qualified
property, link that property directly to the shared tag for its name.
The `id` and `spec` fields follow their own [instance mappings](#instance-data).

```xeto
Site : Dict {
  site
}

Equip : Dict {
  dis: Str <doc:"Display name">
  siteRef: Ref<of:Site>
}
```

```turtle
ex:Site a sys:Class, rdfs:Class ;
  rdfs:subClassOf sys:Dict ;
  rdfs:label "Site"@en ;
  xetoRdf:hasMarker ex:Site.site .

ex:Site.site a sys:Marker ;
  rdfs:label "site"@en .

ex:Equip a sys:Class, rdfs:Class ;
  rdfs:subClassOf sys:Dict ;
  rdfs:label "Equip"@en .

ex:Equip.dis a rdf:Property ;
  rdfs:subPropertyOf tag:dis ;
  rdfs:label "dis"@en ;
  rdfs:comment "Display name"@en .

ex:Equip.siteRef a rdf:Property ;
  rdfs:subPropertyOf tag:siteRef ;
  rdfs:label "siteRef"@en .
```

The output preserves both classes and both slot properties. Property
declarations omit `rdfs:domain` and `rdfs:range`. The
[SHACL Ref mapping](References.md) states that an Equip's `ex:Equip.siteRef`
must point to an `ex:Site`, while the class declarations identify `Equip` and
`Site` themselves.

## SHACL Validation

A spec with instance constraints has a SHACL shape that targets its RDF class.
The shape checks declared fields through their qualified properties.
Checks that look up a field by name use shared tags, as in
[Nested Sugar Types](TypeComposition.md#nested-sugar-types).
The `id` and `spec` fields keep their own checks.

`Employee` inherits `dis` unchanged from `Person`, so `Manager.dis` is a
subproperty of `Person.dis`.

```xeto
Manager : Employee { dis: Str }
@ada: Manager { dis: "Ada" }
```

```turtle
ex:Manager.dis rdfs:subPropertyOf ex:Person.dis .
ex:Person.dis rdfs:subPropertyOf tag:dis .
ex:ada ex:Manager.dis "Ada"^^xsd:string .
```

[Property inference](Overview.md#property-inference) lets the `Person` and
`Employee` shapes read Ada's name through `ex:Person.dis`.

Vocabulary relationships determine which shapes apply. For example, a subtype
inherits its supertypes' constraints, an intersection is a subtype of every
member, and mixin properties are attached directly to the target shape. The corresponding RDF statements are shown under
[Intersections](TypeComposition.md#intersections), [Unions](TypeComposition.md#unions), and [Mixins](TypeComposition.md#mixins).

Entity field constraints apply to every lookup record. For example,
`+Entity { serial: Str }` requires `serial` on both a named `Asset: Entity`
and a named `Address: Dict` in RDF. Native Xeto allows the Address to omit it.

If `Address: Dict { serial: Str }` declares its own slot, the exporter writes
`ex:home ex:Address.serial "ABC"` once. The Address shape checks
`ex:Address.serial`. The Entity shape checks the stored field by name
through the inferred `tag:serial`.

Ordinary Xeto slots use these cardinalities:

| Xeto slot | SHACL cardinality |
| --- | --- |
| required, single-valued | `sh:minCount 1`; `sh:maxCount 1` |
| `maybe`, single-valued | no minimum; `sh:maxCount 1` |
| required `MultiRef` | [At least one link](References.md#multiref-cardinality). No maximum. |
| `maybe MultiRef` | no minimum or maximum |

The type and value constraints still apply when a `maybe` slot is present.
Additional cardinality rules apply to [markers](MarkersAndChoices.md#markers),
[choices](MarkersAndChoices.md#choices), and [lists](Lists.md).

### Reusable Field Shapes

An inline Dict gets its field checks from the slot that contains it. A
lookup record gets field checks from its own type and from `sys:Entity`.

```xeto
Address: Dict { city: Str }
SpecialAddress: Address { note: Str }
Person: Dict { address: Address }
```

The `person` record contains an inline address. The `home` record is a
separate address available for lookup.

```trio
id: @person
spec: @example::Person
address: {spec:@example::SpecialAddress city:"Here"}
---
id: @home
spec: @example::SpecialAddress
city: "Here"
```

Both addresses declare `SpecialAddress` and omit `note`. Xeto uses the
containing slot's type to check `person.address`. The slot asks for an
`Address`, and `SpecialAddress` fits because it's a subtype. The inline value
has the required `city`, so it passes. For `home`, Xeto checks the record
against its declared type, `SpecialAddress`. That type requires `note`, so
`home` fails.

In RDF, both addresses have type `ex:SpecialAddress`.
A bare `sh:targetClass ex:SpecialAddress` shape with a required `note` check
would reject both. The `sh:or` lets the inline address pass the class-targeted
shape so its containing slot can apply `ex:Address-fields`. The class-targeted
shape applies `ex:SpecialAddress-fields` to `home`.

The excerpt combines vocabulary and SHACL statements for all three specs.
The vocabulary declares `sys:Class` and `rdfs:Class`. SHACL declares
`sh:NodeShape` for the shape that validates the class's instances. Both
profiles use the same IRI because the class and shape come from the same Xeto
spec.

```turtle
ex:Address a sys:Class, rdfs:Class, sh:NodeShape ;
  rdfs:subClassOf sys:Dict ;
  sh:targetClass ex:Address ;
  sh:or (
    # Inline values pass this branch. The containing slot checks their fields.
    [ sh:not [ sh:nodeKind sh:IRI ; sh:class sys:Entity ] ]
    [ sh:node ex:Address-fields ]
  ) .

ex:Address-fields a sh:NodeShape ;
  sh:property [
    sh:path ex:Address.city ;
    sh:datatype xsd:string ;
    sh:minCount 1 ; sh:maxCount 1
  ] .

ex:Person a sys:Class, rdfs:Class, sh:NodeShape ;
  rdfs:subClassOf sys:Dict ;
  sh:targetClass ex:Person ;
  sh:or (
    [ sh:not [ sh:nodeKind sh:IRI ; sh:class sys:Entity ] ]
    # Check the fields of the lookup Person record.
    [ sh:node ex:Person-fields ]
  ) .

ex:Person-fields a sh:NodeShape ;
  sh:property [
    # Read the address stored on the Person record.
    sh:path ex:Person.address ;
    sh:nodeKind sh:BlankNode ;
    sh:or (
      [ sh:property [ sh:path sys:spec ; sh:maxCount 0 ] ]
      [ sh:class ex:Address ]
    ) ;
    # Check for the required city on the address value.
    sh:node ex:Address-fields ;
    sh:minCount 1 ; sh:maxCount 1
  ] .

ex:SpecialAddress a sys:Class, rdfs:Class, sh:NodeShape ;
  rdfs:subClassOf ex:Address ;
  sh:targetClass ex:SpecialAddress ;
  sh:or (
    # The inline address passes this branch.
    [ sh:not [ sh:nodeKind sh:IRI ; sh:class sys:Entity ] ]
    # The lookup record must satisfy SpecialAddress's field requirements.
    [ sh:node ex:SpecialAddress-fields ]
  ) .

ex:SpecialAddress-fields a sh:NodeShape ;
  sh:property [
    sh:path ex:Address.city ;
    sh:datatype xsd:string ;
    sh:minCount 1 ; sh:maxCount 1
  ] ;
  sh:property [
    sh:path ex:SpecialAddress.note ;
    sh:datatype xsd:string ;
    sh:minCount 1 ; sh:maxCount 1
  ] .
```

For field shapes included in a library export, append `-fields` to the
spec's IRI. The class shape or containing slot chooses the
value to check. The field shape supplies only the checks, applied with
`sh:node`. See
[Nested Object Slots](ObjectSlots.md#nested-object-slots) for the RDF
instance mapping and the slot shape.

### Type Matching and Field Validation

**Type matching (Xeto fitting)** checks whether a value matches a requested
type. For ordinary named types, matching is **nominal**: it uses the record's
declared type and its type relationships. Sugar also supports **structural
matching**, using the anchor type and the sugar's required tags and invariants.

**Field validation** checks a spec's slot requirements against a record's
fields, including required fields and value types. Neither nominal matching nor
structural sugar matching establishes that a record passes field validation:

- *Nominal matching* can accept a record's declared type even when the record
  lacks a required field. *Field validation* reports the missing field.
- For required markers, *structural sugar matching* checks stored-field
  presence. A record whose type fits the anchor can satisfy the presence test
  with `hot: "manual"` if its own spec declares `hot: Obj`. *Field validation*
  against the sugar's `hot: Marker` fails.

See also [reference constraints](References.md#sugar-reference-targets) for how
type matching applies to a Ref target.

### Abstract Specs

Translate abstract specs using the same class and field-constraint mappings as
other specs. The `abstract` marker does not add a SHACL constraint prohibiting
records from declaring that type directly. For example:

```xeto
Abstract: Dict <abstract> { label: Str }
```
translates to:
```turtle
ex:Abstract-fields a sh:NodeShape ;
  sh:property [
    sh:path ex:Abstract.label ;
    sh:datatype xsd:string ;
    sh:minCount 1 ;
    sh:maxCount 1
  ] .
```

### Constraints on the `spec` Field

In Trio, the `spec` field identifies the record's declared Xeto type.
Constraints on this field use the shared RDF property `sys:spec`, including
inherited constraints and returned-record validation. For example:

```xeto
Record: Dict {
  spec: Ref
}
```

The slot constraint translates to:

```turtle
ex:Record-fields a sh:NodeShape ;
  sh:property [
    sh:path sys:spec ;
    sh:nodeKind sh:IRI ;
    sh:class rdfs:Class ;
    sh:minCount 1 ;
    sh:maxCount 1
  ] .
```

This shape requires exactly one `sys:spec` value identifying an exported schema
class. It does not require that value to identify Record itself: a subtype
instance can refer to its own declared type. See [The `spec` Field](#the-spec-field)
for the instance mapping.

## Instance Data

Write each declared field value once, using the qualified property. For
example, an `Equip` record stores `siteRef` under `ex:Equip.siteRef`.

```xeto
@site1: Site { site }
@equip1: Equip { dis: "AHU-1", siteRef: @site1 }
```

```turtle
ex:equip1 ex:Equip.siteRef ex:site1 .
```

The subject is the record's IRI. An inline Dict uses a blank node as its
subject.

The example uses a slot declared on `Equip`. Use the record's
[effective spec](Foundations.md#complete-spec-definition) to choose the
property in the other cases below.

| Field on the effective spec | Property to write |
| --- | --- |
| Declared on `Equip` | `ex:Equip.siteRef` |
| Inherited unchanged from `Equip` | `ex:Equip.siteRef` |
| Overridden by `Pump` | `ex:Pump.siteRef` |
| No concrete slot, one applicable global | The global's IRI, e.g. `ph:PhEntity.siteRef` |
| Introduced by a [mixin](TypeComposition.md#mixins) | The slot IRI in the contributing library, e.g. `app:Person.badge` |
| [Undeclared](#undeclared-fields) | `tag:` plus the URI-encoded field name, e.g. `tag:nickname` |
| Ambiguous declaration or missing library needed to resolve the field | Report an export error |

Give each lookup record both `sys:Entity` and its effective RDF type.
For `@home: Address {}` where `Address: Dict {}`:

```turtle
ex:home    a ex:Address, sys:Entity .
ex:Address rdfs:subClassOf sys:Dict .
```

The instance graph gives `home` both types. The vocabulary gives the
`Address` class its declared superclass, `Dict`.

In the full example below, the [record ID](Foundations.md#namespaces-and-iris)
supplies the subject IRI, and the [`spec` Ref](#the-spec-field) supplies the
`sys:spec` link.

```xeto
@site1: Site {
  site
}

@equip1: Equip {
  dis: "AHU-1"
  siteRef: @site1
}
```

```turtle
ex:site1 a sys:Entity, ex:Site ;
  sys:spec ex:Site ;
  xetoRdf:hasMarker tag:site .

ex:equip1 a sys:Entity, ex:Equip ;
  sys:spec ex:Equip ;
  ex:Equip.dis "AHU-1"^^xsd:string ;
  ex:Equip.siteRef ex:site1 .
```

A required `id: Ref`, including `id: Ref<of:Person>`, accepts an IRI subject
or a nested blank node with exactly one IRI-valued `tag:id`. An
optional id permits the blank node to omit that property. See
[nested object slots](ObjectSlots.md#instance-data).

### The `spec` Field

Xeto instance syntax puts the declared type after the colon. The declaration
`@equip1: Equip` in the instance example identifies `Equip` as the instance's
type and implies a `spec` field referring to that definition. If `Equip` belongs
to library `example`, the corresponding `id` and `spec` fields in Trio are:

```trio
id: @example::equip1
spec: @example::Equip
```

Export the Ref in `spec` as a `sys:spec` link to the declared type.

```turtle
ex:equip1 a sys:Entity, ex:Equip ;
  sys:spec ex:Equip .
```

An instance declared as a subtype identifies that subtype in its `spec` field,
not its parent type. It can therefore satisfy an inherited `spec: Ref`
requirement without referring to the parent: the requirement asks for a type
reference, not a reference to one particular type. Additional type memberships
must not create additional `sys:spec` values.

A schema definition alone does not supply a lookup record.

Trio can also represent records without a `spec` field. If a record has no
stored `spec` field, the exporter must not add `sys:spec`, even when it assigns
the record an effective RDF type. Whether the field is required depends on
the applicable validation constraints. The same field mapping applies to
nested Dicts.

### Effective Instance Values

Before exporting an instance, the exporter looks up the complete definition of
its spec in the active namespace. Using that definition ensures that RDF export
interprets each entry the same way as Xeto validation.

During RDF export, each compiled Xeto instance is resolved against its effective
spec. Required default values and implied markers from that spec are included
in the instance's exported RDF representation.

The resolved instance values are the source of truth:

- If resolving the instance supplies a value, that value appears in RDF.
- If a value is still absent after resolution, the exporter does not write an
  RDF statement for it.

```xeto
Target : Dict { target }

Defaults : Dict {
  implied
  label: Str "ready"
  targetRef: Ref?<of:Target>
}

@defaults1: Defaults {}
```

Although `defaults1` is empty in the source, its resolved values include the
required `label` default and the `implied` marker. Both therefore appear in RDF.
`targetRef` is optional and has no value, so the RDF contains no `targetRef`
statement:

```turtle
ex:defaults1 a sys:Entity, ex:Defaults ;
  ex:Defaults.label "ready"^^xsd:string ;
  xetoRdf:hasMarker tag:implied .
```

The same rule applies to defaults inherited from a base spec, declared by a
global slot, or contributed by a mixin. The exporter writes such a default only
when it is present in the resolved instance values.

### Undeclared Fields

The following `Person` spec declares only `dis`:

```xeto
Person : Dict {
  dis: Str
}
```

In this instance, `dis` is a declared slot. `nickname` is an undeclared
string-valued entry, and `imported` is an undeclared marker entry:

```xeto
@person1: Person {
  dis: "Ann"
  nickname: "Annie"
  imported
}
```

```turtle
ex:person1 a sys:Entity, ex:Person ;
  ex:Person.dis "Ann"^^xsd:string ;
  tag:nickname "Annie"^^xsd:string ;
  xetoRdf:hasMarker tag:imported .
```

The open shape allows the extra `nickname` field and `imported` marker. If
`Person` declares `nickname`, the exporter writes `ex:Person.nickname`
and inference supplies `tag:nickname`.

If a top-level or nested data record stores `of`, the RDF exporter must report
an error unless the record's effective type declares `of`, including through
inheritance or a mixin.
