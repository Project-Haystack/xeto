<!--
title:      SPARQL Querying Guide
-->

This guide shows how to write SPARQL queries over a Xeto RDF export to find
records, follow references, and filter by type or value.

The examples use one building. Which points command the damper on a variable
air volume (VAV) unit? The instance export writes a point's `equipRef` as a
link to its equipment using a qualified property such as `ph:Point.equipRef`.
Use that link to find the VAV's points, then narrow the results by marker or
declared spec.

Start with the instance graph. Add the exported vocabulary when you need to
follow the class hierarchy, explore the schema, or infer triples under a shared
property such as `tag:equipRef`.

# Example building

The air handler `@ahu` serves two VAVs. The first has three damper commands.
Two control discharge air, but only one declares the discharge spec by name.

```xeto
pragma: Lib <version:"1.0.0", depends:{
  {lib:"sys"}, {lib:"ph"}, {lib:"ph.equips.x"},
  {lib:"ph.points"}, {lib:"ph.points.x"}
}>
@site: Site {}
@ahu: Ahu { siteRef: @site }
@vav: ReheatVav { siteRef: @site, equipRef: @ahu }
@other: ReheatVav { siteRef: @site, equipRef: @ahu }

@named: DischargeAirDamperModulatingCmd { equipRef: @vav, siteRef: @site }
@duct: DuctAirDamperModulatingCmd { discharge, equipRef: @vav, siteRef: @site }
@inlet: DuctAirDamperModulatingCmd { inlet, equipRef: @vav, siteRef: @site }
@elsewhere: DuctAirDamperModulatingCmd { discharge, equipRef: @other, siteRef: @site }

Fan: Dict { siteRef: Ref, ratedPower: Number, pressureUnit: Unit? }
@supply: Fan { siteRef: @site, ratedPower: 12kW, pressureUnit: "Pa" }
@returnFan: Fan { siteRef: @site, ratedPower: 8kW }
```

The damper commands inherit the markers used in the first query. These
excerpts show where each marker enters the inheritance chain.

```xeto
// ph.points.x
DischargeAirDamperModulatingCmd : DuctAirDamperModulatingCmd <sugar> { discharge }

// ph.points
DuctAirDamperModulatingCmd : DamperModulatingCmd
DamperModulatingCmd : ActuatorModulatingCmd { damper }
ActuatorModulatingCmd : ModulatingCmd { actuator }
ModulatingCmd : ModulatingPoint & CmdPoint <abstract>

// ph
CmdPoint: Point <abstract> { cmd }
Point: PhEntity <abstract> { point }
```

The instance export writes each inherited marker with `xetoRdf:hasMarker`.

Save the building example as library `demo.building`. Load its instance
export into the default graph. Each recipe names its inputs.

| Inputs | What to load |
| --- | --- |
| Instances only | The exported records as written |
| Instances and vocabulary | Add the relevant class or property declarations |
| Property inference | Also make the [inferred triples](Overview.md#property-inference) available in the default graph |
| Vocabulary only | The specified library's vocabulary by itself |

For the property hierarchy, export the vocabulary for `ph::Point`, `ph::Equip`,
and `ph::PhEntity` individually. Load those exports with the `demo.building`
vocabulary.

Use the vocabulary from the same resolved namespace as the instances. Load it
into the default graph unless the recipe names another graph.
Prepend these prefixes to each query. Use the namespaces from your export
if the library versions or record IDs differ.

```text
PREFIX ex: <http://xeto.dev/rdf/demo.building-1.0.0#>
PREFIX sys: <http://xeto.dev/rdf/sys-5.0.0#>
PREFIX ph: <http://xeto.dev/rdf/ph-5.0.0#>
PREFIX ph.points: <http://xeto.dev/rdf/ph.points-5.0.0#>
PREFIX ph.points.x: <http://xeto.dev/rdf/ph.points.x-5.0.0#>
PREFIX tag: <http://xeto.dev/rdf/tag#>
PREFIX xetoRdf: <http://xeto.dev/rdf#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX qudt: <http://qudt.org/schema/qudt/>
PREFIX unit: <http://qudt.org/vocab/unit/>
```

# Find points by tag

**Property inference.** Start with the Haystack filter
`damper and cmd and point and equipRef==@vav`.

```sparql
SELECT ?result WHERE {
  ?result tag:equipRef ex:vav ;
          xetoRdf:hasMarker tag:damper, tag:cmd, tag:point .
}
```

Returns `@named`, `@duct` and `@inlet`. The comma requires all three markers.
`@elsewhere` has the markers but points to the other VAV.

# Find points by spec

**Instances only.** Which points declare the discharge command spec directly?
This recipe uses the qualified property written by the exporter.

```sparql
SELECT ?result WHERE {
  ?result ph:Point.equipRef ex:vav ;
          sys:spec ph.points.x:DischargeAirDamperModulatingCmd .
}
```

Returns just `@named`. The stored `spec` on `@duct` names a different type.

**Instances and vocabulary.** Include the `ph.points` and `ph.points.x` vocabularies
for the subclass links. Find modulating damper commands, including subtypes,
like `DamperModulatingCmd and equipRef==@vav`.

```sparql
SELECT ?result WHERE {
  ?result ph:Point.equipRef ex:vav ;
          sys:spec/rdfs:subClassOf* ph.points:DamperModulatingCmd .
}
```

Returns `@named`, `@duct` and `@inlet`. The path reads the stored spec, then
follows zero or more explicit subclass links. Zero includes the type itself.
This path needs no inference.

# Combine a spec and a marker

**Property inference.** Keep both point vocabularies. Find discharge commands
even when the point declares the more general duct command type.

```sparql
SELECT ?result WHERE {
  ?result tag:equipRef ex:vav ;
          sys:spec/rdfs:subClassOf* ph.points:DuctAirDamperModulatingCmd ;
          xetoRdf:hasMarker tag:discharge .
}
```

Returns `@named` and `@duct`. The marker rules out `@inlet`. This recipe
uses the defining marker for this particular sugar type.

# Follow equipment links

**Property inference.** Which equipment contains `@duct`? Use the shared
`tag:equipRef` property to follow the field across types.

```sparql
SELECT ?result WHERE {
  ex:duct tag:equipRef+ ?result .
}
```

Returns `@vav` and `@ahu`. The `+` follows one or more links.

**Instances only.** For comparison, `(ph:Point.equipRef|ph:Equip.equipRef)+`
follows the same two links in this example without property inference. The
first hop uses the Point property and the second uses the Equip property.

```turtle
ex:duct ph:Point.equipRef ex:vav .
ex:vav  ph:Equip.equipRef ex:ahu .
```

```sparql
SELECT ?result WHERE {
  ex:duct (ph:Point.equipRef|ph:Equip.equipRef)+ ?result .
}
```

The `|` allows either property at each hop. Using `ph:Point.equipRef+`
alone stops at `@vav`.

**Property inference.** Both slots override the same global in `ph`.
Follow that global to get the same two results.

```sparql
SELECT ?result WHERE {
  ex:duct ph:PhEntity.equipRef+ ?result .
}
```

**Property inference.** Start at the air handler and follow the same links
backwards to find all its points.

```sparql
SELECT ?result WHERE {
  ex:ahu ^tag:equipRef+ ?result .
  ?result xetoRdf:hasMarker tag:point .
}
```

Returns `@named`, `@duct`, `@inlet` and `@elsewhere`. The marker excludes
the two intermediate VAVs. A MultiRef also uses one link per distinct target,
so the same path syntax works for it.

## When the shared tag finds more records

**Property inference.** Which records link to `@site` through a `siteRef`
outside the Haystack global's hierarchy?

```sparql
SELECT ?result WHERE {
  ?result tag:siteRef ex:site .
  FILTER NOT EXISTS { ?result ph:PhEntity.siteRef ex:site }
}
```

The filter excludes records such as `@vav` because inference supplies
`ex:vav ph:PhEntity.siteRef ex:site`. The query returns `@supply` and
`@returnFan`. The `Fan` spec declares its own
`ex:Fan.siteRef`. It shares the field name with Haystack equipment.

## Adding inferred triples ahead of time

Queries that use a shared tag or global property need the inferred triples.
If your engine infers them when you query, skip this step. Use the recipe
below to add them ahead of time.

**Instances and vocabulary.** Keep the instances in the default graph and
load the property vocabulary into a named graph called `urn:xeto:vocabulary`.

```sparql
CONSTRUCT { ?record ?parent ?value }
WHERE {
  ?record ?slot ?value .
  GRAPH <urn:xeto:vocabulary> {
    ?slot rdfs:subPropertyOf+ ?parent .
  }
}
```

The result includes both `ex:duct ph:PhEntity.equipRef ex:vav` and
`ex:duct tag:equipRef ex:vav`. `CONSTRUCT` returns these triples as a
separate result. Merge the result into the instance graph before saving.
Blank-node labels are local to each Turtle file, so saving the result
separately can disconnect inferred links from the fields they point to.
Rebuild the inferred triples when the instances or property hierarchy change.

# Filter by power

**Instances only.** Which fans have a rating above 10 kW?

```sparql
SELECT ?result WHERE {
  ?result sys:spec ex:Fan ;
          ex:Fan.ratedPower [ qudt:unit unit:KiloW ; qudt:numericValue ?kw ] .
  FILTER(?kw > 10)
}
```

Returns `@supply`. Both conditions apply to the same quantity node.
A rating in watts would need a separate conversion. No QUDT download is
needed to match the unit IRI.

# Find linked records

**Instances only.** Which values on `@supply` identify lookup records?
Both the site and the pressure unit have IRIs.

```turtle
ex:supply ex:Fan.siteRef ex:site ;
          ex:Fan.pressureUnit unit:PA .
```

```sparql
SELECT DISTINCT ?result WHERE {
  ex:supply ?field ?result .
  ?result a sys:Entity .
  FILTER(isIRI(?result))
}
```

Returns only `@site`. The `sys:Entity` check excludes the unit and any
dangling Ref. The IRI check excludes inline Dicts, which use blank nodes.

# Explore the vocabulary

**Vocabulary only.** Use the `demo.building` vocabulary export as the default
graph for this query. Which specs does the library define?

```sparql
SELECT ?result WHERE {
  ?result a sys:Class .
}
```

Returns `ex:Fan`. The library uses the VAV and point types from other libraries.

# Check the records

**Instances only.** Which records declare `Fan`?

```sparql
SELECT ?result WHERE {
  ?result sys:spec ex:Fan .
}
```

Returns `@supply` and `@returnFan`. Now remove the `ex:Fan.siteRef` link from
`@supply` in the instance export. The SELECT still returns both fans because
it only checks their declared type. Load the vocabulary and prepare the edited
graph for SHACL as described under [Property Inference](Overview.md#property-inference).
The `demo.building` shape reports the missing `ex:Fan.siteRef` on `@supply`.
