<!--
title:      RDF
-->

# Overview

Xeto maps specs and instances to RDF for interoperability with RDF-based systems.
The mapping uses RDFS for type relationships, SHACL for validation, and shared
field names for querying the exported graph.

This chapter introduces the main transformations. The detailed specification
lives in [doc.xeto.rdf::Overview].

# Specs Become Classes and Properties

Consider a Person with a required name, and one instance:

```xeto
Person: Dict {
  name: Str
}
@ada: Person { name: "Ada" }
```

The spec becomes an RDF class, and the slot becomes an RDF property:

```turtle
ex:Person a sys:Class, rdfs:Class ;
  rdfs:subClassOf sys:Dict ;
  rdfs:label "Person"@en .

ex:Person.name a rdf:Property ;
  rdfs:subPropertyOf tag:name ;
  rdfs:label "name"@en .
```

`ex:Person.name` identifies the slot on Person. Another spec's `name` slot can
have a different property, so the two field definitions remain distinct.
Xeto inheritance becomes `rdfs:subClassOf` relationships.

These examples use Turtle, a text format for RDF. `ex:` abbreviates the example
library's versioned namespace; `sys:` abbreviates the resolved sys library's
namespace. The `rdf:`, `rdfs:`, `sh:`, and `xsd:` prefixes name standard
vocabularies. The examples show the statements relevant to each transformation;
a full export includes additional metadata.

See [Specs, Slots, and Instances](doc.xeto.rdf::Mappings#specs-slots-and-instances)
and [Namespaces and IRIs](doc.xeto.rdf::Foundations#namespaces-and-iris).

# Instances Become Triples

The same `@ada` instance becomes:

```turtle
ex:ada a sys:Entity, ex:Person ;
  ex:Person.name "Ada" ;
  sys:spec ex:Person .
```

Each RDF statement has a subject, a property, and a value. For example,
`ex:ada ex:Person.name "Ada"` says that Ada's name is the string "Ada".
With [property inference](doc.xeto.rdf::Overview#property-inference),
`tag:name` lets a SPARQL query read the field by name on any record.
Here `tag:` abbreviates `http://xeto.dev/rdf/tag#`.
The Turtle shorthand `a` means `rdf:type`: Ada is a Person and an identified
record. The instance ID becomes the subject IRI, `ex:ada`.

The declaration `@ada: Person` implicitly supplies a `spec` field. If Person
belongs to `example`, the record looks like this in Trio:

```trio
id: @example::ada
spec: @example::Person
name: "Ada"
```

The Ref `@example::Person` becomes the link `ex:ada sys:spec ex:Person`.
See [The spec Field](doc.xeto.rdf::Mappings#the-spec-field).

# Constraints Become SHACL Shapes

`name: Str` requires one string value. The `ex:Person` shape targets Person
nodes. Ada has type `sys:Entity`, so `sh:node ex:Person-fields` applies
the name check.

```turtle
ex:Person a sh:NodeShape ;
  sh:targetClass ex:Person ;
  sh:or (
    [ sh:not [ sh:nodeKind sh:IRI ; sh:class sys:Entity ] ]
    [ sh:node ex:Person-fields ]
  ) .

ex:Person-fields a sh:NodeShape ;
  sh:property [
    sh:path ex:Person.name ;
    sh:datatype xsd:string ;
    sh:minCount 1 ;
    sh:maxCount 1
  ] .
```

Ada passes because she has one string name. Removing the name or replacing it
with an integer fails validation. An inline Person gets its field checks from
the enclosing slot; see [Reusable Field Shapes](doc.xeto.rdf::Mappings#reusable-field-shapes).

The vocabulary, instance data, and shapes have different roles, even when an
export puts all three in one Turtle file. See
[RDF Graphs](doc.xeto.rdf::Foundations#rdf-graphs) for how consumers use them,
and [Mapping Rules](doc.xeto.rdf::index) for each Xeto construct's constraints.

# Query Slots

Using Person and Ada above, a directory can refer to Ada and declare a Query
that follows the reference:

```xeto
Directory: Dict {
  personRef: Ref<of:Person>
  people: Query<of:Person, via:"personRef">
}
@directory1: Directory { personRef: @ada }
```

The vocabulary declares `ex:Directory.people` as an RDF property. The
instance graph contains the stored link `ex:directory1 ex:Directory.personRef ex:ada`.
The exporter adds no computed `people` link or SHACL constraint for it.
To follow stored links by hand, see the
[SPARQL Querying Guide](doc.xeto.rdf::Sparql#follow-equipment-links).

# Detailed Specification

- [Overview](doc.xeto.rdf::Overview): supported profiles, conformance, and scope.
- [Foundations](doc.xeto.rdf::Foundations): resolved libraries, graphs, and identifiers.
- [Metadata](doc.xeto.rdf::Metadata): metadata and links to external vocabularies.
- [Mappings](doc.xeto.rdf::index): rules and examples for individual Xeto constructs,
  including units and quantities mapped to QUDT.
- [Query Slot Mapping](doc.xeto.rdf::QuerySlots): computed slots and their members.
- [SPARQL Querying Guide](doc.xeto.rdf::Sparql): query the exported graph by hand.
- [Deferred Mappings](doc.xeto.rdf::Deferred): forms without a supported mapping.
