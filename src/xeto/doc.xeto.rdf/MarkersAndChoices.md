<!--
title:      Markers and Choices
-->

# Markers

A marker field records the presence of its tag on a Xeto instance.
For a Marker stored in a list, see [Marker List Items](Lists.md#marker-list-items).

## Vocabulary

A marker slot is represented as a named marker resource rather than as a
boolean-valued property.

```xeto
Equip : Dict {
  equip
}
```

```turtle
ex:Equip xetoRdf:hasMarker ex:Equip.equip .

ex:Equip.equip a sys:Marker ;
  rdfs:label "equip"@en .
```

`xetoRdf:hasMarker` links a spec or instance to a marker it carries.
`sys:Marker` is the Xeto type of a declared marker such as `ex:Equip.equip`.

## SHACL Validation

A required marker uses `sh:hasValue` on `xetoRdf:hasMarker`. It does not use
`sh:maxCount`, because one instance may carry many different markers.

```turtle
ex:Equip-fields a sh:NodeShape ;
  sh:property [
    sh:path xetoRdf:hasMarker ;
    sh:hasValue tag:equip ;
  ] .
```

An Equip record may carry extra markers, including tags absent from the vocabulary.

| Markers on the record | Validation |
| --- | --- |
| `equip` | Passes. |
| `equip`, `imported` | Passes. The record has its required marker. |
| `imported` | Fails. The required `equip` marker is missing. |

A `maybe` marker still has vocabulary metadata, but it does not add a required
`sh:hasValue` constraint. For example:

```xeto
Asset : Dict {
  temporary: Marker?
}
```

```turtle
ex:Asset xetoRdf:hasMarker ex:Asset.temporary .

ex:Asset.temporary a sys:Marker ;
  rdfs:label "temporary"@en .
```

The optional `temporary` marker adds no field check. `Asset` has no other
field checks, so the exporter emits no SHACL shape for this spec.

## Instance Data

An instance links to the stored marker’s shared tag through `xetoRdf:hasMarker`.

```xeto
@equip1: Equip {
  equip
}
```

```turtle
ex:equip1 xetoRdf:hasMarker tag:equip .
```

Xeto may supply a required marker from the spec even when it is not repeated in
the authored instance. For example:

```xeto
Equip : Dict {
  equip
}

@equip1: Equip {}
```

The `equip` marker is required by `Equip`, so the exported instance includes
it once:

```turtle
ex:equip1 a sys:Entity, ex:Equip ;
  xetoRdf:hasMarker tag:equip .
```

# Choices

A choice groups the members a slot can select.

## Vocabulary

A choice root is a class, and every choice member is its subclass. The
vocabulary uses `xetoRdf:hasMarker` to describe a member's marker declarations,
including markers added by mixins.

```xeto
HeatingProcess : Choice
HotWaterHeating : HeatingProcess { hotWaterHeating }
SteamHeating : HeatingProcess { steamHeating }
```

```turtle
ex:HeatingProcess a sys:Class, rdfs:Class ;
  rdfs:subClassOf sys:Choice ;
  rdfs:label "HeatingProcess"@en .

ex:HotWaterHeating a sys:Class, rdfs:Class ;
  rdfs:subClassOf ex:HeatingProcess ;
  rdfs:label "HotWaterHeating"@en ;
  xetoRdf:hasMarker ex:HotWaterHeating.hotWaterHeating .

ex:HotWaterHeating.hotWaterHeating a sys:Marker ;
  rdfs:label "hotWaterHeating"@en .

ex:SteamHeating a sys:Class, rdfs:Class ;
  rdfs:subClassOf ex:HeatingProcess ;
  rdfs:label "SteamHeating"@en ;
  xetoRdf:hasMarker ex:SteamHeating.steamHeating .

ex:SteamHeating.steamHeating a sys:Marker ;
  rdfs:label "steamHeating"@en .
```

Choice members are collected from the active namespace. A library may add a
member to a non-sealed choice defined by another library, so two namespaces can
produce different allowed-member lists for the same choice root.

Members may form more than one level of taxonomy. Every marker-bearing
descendant is a member of each Choice above it, not only of its immediate
parent.

```xeto
PointFunction : Choice
SensorPointFunction : PointFunction { sensor }
SyntheticPointFunction : PointFunction { synthetic }
ComputedSyntheticPointFunction : SyntheticPointFunction { computed }

Point : Dict {
  pointFunction: PointFunction?
}
```

The lookup-record branch for `Point.pointFunction` permits all three marker-bearing descendants:

```turtle
[] sh:nodeKind sh:IRI ;
  sh:property [
    sh:path ex:Point.pointFunction ;
    sh:in (
      ex:ComputedSyntheticPointFunction
      ex:SensorPointFunction
      ex:SyntheticPointFunction
    ) ;
    sh:maxCount 1 ;
  ] .
```

The exporter removes duplicate qualified names and orders the remaining names
consistently. The same rule applies when the Choice root or any descendants
come from loaded dependency libraries.

A slot may also use a marker-bearing intermediate Choice as its type. That
slot accepts the intermediate member itself and the marker-bearing descendants
under that branch. Members of sibling branches are not included in its
`sh:in` list.

## SHACL Validation

By default, SHACL checks the Choice selections the exporter wrote for a
lookup record. For example, `Equip` declares a required `heatingProcess` Choice.

```xeto
Equip : Dict {
  heatingProcess: HeatingProcess
}
```

For an `Equip` lookup record, SHACL reads `ex:Equip.heatingProcess` and
requires exactly one selection from the `sh:in` list.

```turtle
[] sh:nodeKind sh:IRI ;
  sh:property [
    sh:path ex:Equip.heatingProcess ;
    sh:in (ex:HotWaterHeating ex:SteamHeating) ;
    sh:minCount 1 ;
    sh:maxCount 1 ;
  ] .
```

For an [inline Dict](ObjectSlots.md#nested-object-slots), the containing
slot's type determines which selecting fields SHACL checks. Given a slot
declared as `equipment: Equip`, this inline value selects `HotWaterHeating`.

```trio
equipment: {hotWaterHeating}
```

A sugar shape checks the selecting fields for the sugar type.

Choice cardinality follows the call-site metadata:

| Xeto choice slot | SHACL cardinality |
| --- | --- |
| `heatingProcess: HeatingProcess` | `sh:minCount 1`; `sh:maxCount 1` |
| `heatingProcess: HeatingProcess?` | no minimum; `sh:maxCount 1` |
| `heatingProcess: HeatingProcess <multiChoice>` | `sh:minCount 1`; no maximum |
| `heatingProcess: HeatingProcess? <multiChoice>` | no minimum or maximum |

Every value, including each value of a multi-choice slot, must appear in the
`sh:in` list. The list contains all members visible in the active namespace.

Native Xeto accepts `air co2` in a single gas Choice. RDF validation rejects
that pair. See [Air with Another Gas in a Single Choice](Deferred.md#air-with-another-gas-in-a-single-choice).

## Instance Data

Assert one triple for each selected member using the
[resolved Choice slot's property](Mappings.md#instance-data). Inference
supplies the triple under the shared tag. An optional Choice with no
selection adds no triple.

A Choice member matches when the record has all marker fields declared on the
member or inherited from its base types. If a mixin adds `enabled` to
`HotWaterHeating`, `hotWaterHeating` alone still selects that member.

A matching child takes precedence over its parent. Matches from separate
branches each produce a value. A single Choice allows at most one selection.
A `multiChoice` allows several.

### Selecting One Member

On the `Equip` defined above, `hotWaterHeating` selects `HotWaterHeating`.

```xeto
@equip1: Equip {
  hotWaterHeating
}
```

```turtle
ex:equip1
  # Computed Choice selection.
  ex:Equip.heatingProcess ex:HotWaterHeating ;
  # Stored marker that selects the member.
  xetoRdf:hasMarker tag:hotWaterHeating .
```

The [vocabulary](#vocabulary-1) describes the marker declaration on
`HotWaterHeating`. If `Equip` declares `hotWaterHeating: Marker`, its shape
requires `xetoRdf:hasMarker tag:hotWaterHeating`.

### Selecting Multiple Members

The `multiChoice` slot on `MultiFuelEquip` exports both selected members under
`ex:MultiFuelEquip.heatingProcesses`.

```xeto
MultiFuelEquip : Dict {
  heatingProcesses: HeatingProcess <multiChoice>
}

@multiFuel1: MultiFuelEquip {
  hotWaterHeating
  steamHeating
}
```

```turtle
ex:multiFuel1
  ex:MultiFuelEquip.heatingProcesses ex:HotWaterHeating, ex:SteamHeating ;
  xetoRdf:hasMarker tag:hotWaterHeating, tag:steamHeating .
```

### Selecting With a Ref Field

Choice matching checks for the presence of the selecting field. Export each
stored field using its value type. In this example, `hotWaterHeating` is a Ref
and still selects `HotWaterHeating`.

```xeto
EquipWithRef : Dict {
  heatingProcess: HeatingProcess
  hotWaterHeating: Ref
}

Boiler: Dict {}
@boiler1: Boiler {}

@equipWithRef1: EquipWithRef {
  hotWaterHeating: @boiler1
}
```

```turtle
ex:equipWithRef1
  ex:EquipWithRef.heatingProcess ex:HotWaterHeating ;
  ex:EquipWithRef.hotWaterHeating ex:boiler1 .
```

### Stored Fields With the Choice Slot's Name

If a record stores a field with the same name as a computed Choice slot, report
an export error with the record ID and the Choice slot name. This applies even
if no member is selected.

This variant of the single-member example fails because `equip1` now stores a
value under `heatingProcess`.

```xeto
@equip1: Equip {
  hotWaterHeating
  heatingProcess: @boiler1
}
```

### How the Exporter Identifies Choice Slots

Use Xeto reflection to determine whether a slot computes a selection.
This includes globals. For `Holder: Dict { *mode: Mode }`, an `autoMode`
marker that selects `AutoMode` produces `ex:Holder.mode ex:AutoMode`. Storing
a field named `mode` on that Holder raises the same export error.
The same rules apply when an active mixin contributes the global.

Compute Choices contributed to `sys:Entity` for every lookup record, including
records whose types extend `Dict` directly. When two independent concrete
Choice slots share a name and agree on the selection, write it under both
qualified properties.

Suppose `ext` adds `mode: Mode` to `Entity` and `app` independently declares
`Holder: Dict { mode: Mode }`. Both slots use the same `Mode` type. For
`@holder1: Holder { autoMode }`, both select `AutoMode`.

```turtle
# Vocabulary
ext:Entity.mode rdfs:subPropertyOf tag:mode .
app:Holder.mode rdfs:subPropertyOf tag:mode .

# Exported Choice triples
app:holder1 ext:Entity.mode ex:AutoMode ;
            app:Holder.mode ex:AutoMode .

# One inferred triple
app:holder1 tag:mode ex:AutoMode .
```

If one slot overrides the other, write the selection under the overriding
property. A concrete slot takes precedence over a same-name Entity global.
Report an export error if the selections disagree or a library model needed to
compute them is missing.

If a subtype narrows an ordinary `Obj` slot to a Choice, reflection still
treats it as an ordinary field. Its selection markers alone produce no
Choice link, and a required field remains missing. A stored value under the
narrowed slot's name is an export error.

### Selecting With an ID

If a Choice member declares `id: Marker`, the record's ID counts as a
selecting field. In this example, `@holder1` supplies the ID and selects
`Identified`.

```xeto
Mode: Choice
Identified: Mode { id: Marker }
Holder: Dict { mode: Mode }

@holder1: Holder {}
```

```turtle
ex:holder1 ex:Holder.mode ex:Identified .
```

For a lookup record, the subject IRI supplies the ID. On an inline `Holder`,
the presence of `tag:id` selects `Identified`. If the slot declares `id: Ref`,
its shape separately checks that the value is an IRI.
