<!--
title:      SPARQL Querying Guide
-->

This guide shows how to write SPARQL queries over a Xeto RDF export to find
records, follow references, and filter by type or value.

The examples use one building. Which points command the damper on a variable
air volume (VAV) unit? The instance export writes a point's `equipRef` as a
`tag:equipRef` link to its equipment. Use that link to find the VAV's points,
then narrow the results by marker or declared spec.

Start with the instance graph. Add the exported vocabulary when you need to
follow the class hierarchy or explore the schema.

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

Save this example as library `demo.building`. Load its instance export into
the default graph. For recipes marked **Vocabulary**, also load the indicated
vocabulary exports into that graph. **All examples work with inference off.**

Prepend these prefixes to each SELECT. Use the namespaces from your export
if the library versions or record IDs differ.

```text
PREFIX ex: <http://xeto.dev/rdf/demo.building-1.0.0#>
PREFIX sys: <http://xeto.dev/rdf/sys-5.0.0#>
PREFIX ph.points: <http://xeto.dev/rdf/ph.points-5.0.0#>
PREFIX ph.points.x: <http://xeto.dev/rdf/ph.points.x-5.0.0#>
PREFIX tag: <http://xeto.dev/rdf/tag#>
PREFIX xetoRdf: <http://xeto.dev/rdf#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX qudt: <http://qudt.org/schema/qudt/>
PREFIX unit: <http://qudt.org/vocab/unit/>
```

# Find points by tag

**Instances only.** Start with the Haystack filter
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

```sparql
SELECT ?result WHERE {
  ?result tag:equipRef ex:vav ;
          sys:spec ph.points.x:DischargeAirDamperModulatingCmd .
}
```

Returns just `@named`. The stored `spec` on `@duct` names a different type.

**Vocabulary** · Add `ph.points` and `ph.points.x`. Find modulating damper
commands, including subtypes, like `DamperModulatingCmd and equipRef==@vav`.

```sparql
SELECT ?result WHERE {
  ?result tag:equipRef ex:vav ;
          sys:spec/rdfs:subClassOf* ph.points:DamperModulatingCmd .
}
```

Returns `@named`, `@duct` and `@inlet`. The path reads the stored spec, then
follows zero or more explicit subclass links. Zero includes the type itself.

# Combine a spec and a marker

**Vocabulary** · Keep both point vocabularies. Find discharge commands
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

**Instances only.** Which equipment contains `@duct`?

```sparql
SELECT ?result WHERE {
  ex:duct tag:equipRef+ ?result .
}
```

Returns `@vav` and `@ahu`. The `+` follows one or more links.

**Instances only.** Start at the air handler and follow the same links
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

# Filter by power

**Instances only.** Which fans have a rating above 10 kW?

```sparql
SELECT ?result WHERE {
  ?result sys:spec ex:Fan ;
          tag:ratedPower [ qudt:unit unit:KiloW ; qudt:numericValue ?kw ] .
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
ex:supply tag:siteRef ex:site ;
          tag:pressureUnit unit:PA .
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

Returns `@supply` and `@returnFan`. Now remove the `tag:siteRef` link from
`@supply` in the RDF. The SELECT still returns both fans. Running the
`demo.building` SHACL shapes on the edited graph reports a missing
`tag:siteRef` on `@supply`. The SELECT only asked about the declared type.
