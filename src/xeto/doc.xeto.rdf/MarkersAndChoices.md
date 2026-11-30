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
    sh:hasValue ex:Equip.equip ;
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

ex:Asset a sh:NodeShape ;
  sh:targetClass ex:Asset .
```

The marker is part of the exported vocabulary, but an `Asset` instance may
omit it because the shape has no `sh:hasValue ex:Asset.temporary` constraint.

## Instance Data

An instance marker uses `xetoRdf:hasMarker` and the marker resource declared by the
vocabulary mapping above.

```xeto
@equip1: Equip {
  equip
}
```

```turtle
ex:equip1 xetoRdf:hasMarker ex:Equip.equip, tag:equip .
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
ex:equip1 a xetoRdf:Record, ex:Equip ;
  xetoRdf:hasMarker ex:Equip.equip .
```

# Choices

A choice groups the members a slot can select.

## Vocabulary

A choice root is a class, and every choice member is its subclass. Each member
identifies the field names used to select it in Xeto.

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

The `Point.pointFunction` shape contains all three marker-bearing descendants:

```turtle
ex:Point-fields a sh:NodeShape ;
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

The vocabulary mapping above defines the choice root, member classes, and
member-marker metadata. The validation mapping defines how a slot selects one
or more of those members. A choice slot uses its ordinary slot property as an
RDF-native relationship to the selected member. `sh:in` checks exact member
IRIs; it does not treat the selected member as a nested object.

```xeto
Equip : Dict {
  heatingProcess: HeatingProcess
}
```

```turtle
ex:Equip-fields a sh:NodeShape ;
  sh:property [
    sh:path ex:Equip.heatingProcess ;
    sh:in (ex:HotWaterHeating ex:SteamHeating) ;
    sh:minCount 1 ;
    sh:maxCount 1 ;
  ] .
```

Choice cardinality follows the call-site metadata:

| Xeto choice slot | SHACL cardinality |
| --- | --- |
| `heatingProcess: HeatingProcess` | `sh:minCount 1`; `sh:maxCount 1` |
| `heatingProcess: HeatingProcess?` | no minimum; `sh:maxCount 1` |
| `heatingProcess: HeatingProcess <multiChoice>` | `sh:minCount 1`; no maximum |
| `heatingProcess: HeatingProcess? <multiChoice>` | no minimum or maximum |

Every value, including each value of a multi-choice slot, must appear in the
`sh:in` list. The list contains all members visible in the active namespace.

## Instance Data

The selected choice member is the object of the choice slot property.

```xeto
@equip1: Equip {
  hotWaterHeating
}
```

```turtle
ex:equip1 ex:Equip.heatingProcess ex:HotWaterHeating ;
  xetoRdf:hasMarker tag:hotWaterHeating .
```

For multi-choice, the subject has one property value for each selected member.
For example:

```xeto
MultiFuelEquip : Dict {
  heatingProcesses: HeatingProcess <multiChoice>
}

@boiler1: MultiFuelEquip {
  hotWaterHeating
  steamHeating
}
```

```turtle
ex:boiler1 a xetoRdf:Record, ex:MultiFuelEquip ;
  ex:MultiFuelEquip.heatingProcesses ex:HotWaterHeating,
                                      ex:SteamHeating .
```

The instance property points to the choice member IRI. The vocabulary graph
connects that member to the Xeto marker that selects it:

```turtle
ex:equip1 ex:Equip.heatingProcess ex:HotWaterHeating .
ex:HotWaterHeating xetoRdf:hasMarker ex:HotWaterHeating.hotWaterHeating .
```

To find equipment whose selected member declares `hotWaterHeating`, follow
the Choice property and check the member in the vocabulary graph:

```sparql
SELECT ?equip WHERE {
  ?equip ex:Equip.heatingProcess ?choice .
  ?choice xetoRdf:hasMarker ex:HotWaterHeating.hotWaterHeating .
}
```

A Choice member matches when the record has every field declared as a marker
on that member. A matching child takes precedence over its parent. Matches
from separate branches each produce a value. A single Choice allows at most
one selection. A `multiChoice` allows several.

Export each stored field using its value type. If `Equip` declares
`hotWaterHeating: Ref`, storing `hotWaterHeating: @boiler1` selects
`HotWaterHeating` and puts the Ref under both field properties.

```turtle
ex:equip1 ex:Equip.heatingProcess ex:HotWaterHeating ;
  ex:Equip.hotWaterHeating ex:boiler1 ;
  tag:hotWaterHeating ex:boiler1 .
```

For a stored Marker, emit `xetoRdf:hasMarker` with the shared tag. If the
record's spec declares a slot for the marker, also emit its slot-specific
IRI. Here `Equip` declares `hotWaterHeating: Marker`.

```turtle
ex:equip1 xetoRdf:hasMarker ex:Equip.hotWaterHeating, tag:hotWaterHeating ;
  ex:Equip.heatingProcess ex:HotWaterHeating .
```

The [required-marker shape](#shacl-validation) checks the slot-specific IRI.
[Sugar matching](QueryResultMatching.md#sugar-matching) checks the shared tag.

A value stored under the Choice slot's own name goes under the shared tag.
With `heatingProcess: @boiler1`, a Query using `via:"heatingProcess"` follows
`tag:heatingProcess` to `boiler1`.

```turtle
ex:equip1 ex:Equip.heatingProcess ex:HotWaterHeating ;
  tag:heatingProcess ex:boiler1 .
```

