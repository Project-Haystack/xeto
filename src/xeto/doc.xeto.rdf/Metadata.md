<!--
title:      Metadata and External Vocabularies
-->

Xeto names and documentation become RDF labels and comments. Exports can also
refer to terms defined by external vocabularies such as QUDT.

# Labels and Documentation

Use `rdfs:label` for the spec name and `rdfs:comment` for its `doc` text.

```xeto
Person : Dict <doc:"A person">
```

```turtle
lib:Person rdfs:label "Person"@en ;
  rdfs:comment "A person"@en .
```

In an RDF statement, the predicate names the relationship between the subject
and object. In this example, `rdfs:label` and `rdfs:comment` are the predicates.
They relate `lib:Person` to its display label and documentation text.

Give each exported slot property its own IRI, declare it as `rdf:Property`,
and use the slot name as its English `rdfs:label`.

```turtle
lib:Equip.siteRef a rdf:Property ;
  rdfs:subPropertyOf tag:siteRef ;
  rdfs:label "siteRef"@en .
```

The `@en` suffix marks the labels and comments as English. SHACL defines the
slot's constraints separately.

# Metadata Without an RDF Mapping

Xeto libraries can add their own metadata to specs and slots. For example, an
application can define an `icon` tag and use it to select an icon in its user
interface:

```xeto
+Spec {
  icon: Str?
}

Person : Dict <icon:"user"> {
  dis: Str <icon:"label">
}
```

This specification does not assign an RDF meaning to `icon`, so the RDF is the
same as if the `icon` metadata were not present:

```turtle
lib:Person a sys:Class, rdfs:Class ;
  rdfs:subClassOf sys:Dict ;
  rdfs:label "Person"@en .

lib:Person.dis a rdf:Property ;
  rdfs:subPropertyOf tag:dis ;
  rdfs:label "dis"@en .
```

The `+Spec` declaration does not create an RDF property or a SHACL shape for
`icon`, and the two uses of `icon` do not create RDF statements.

An exporter omits metadata for which this specification defines no mapping. It
still exports the containing spec or slot. This rule applies to
application-defined metadata and to standard Xeto metadata such as `summary` or
`readonly` when no mapping is defined here.

Metadata used by a mapping in this specification is handled strictly. For
example, `minVal`, `of`, `via`, `quantity`, and `unit` affect the generated
SHACL graph. An exporter reports an error when mapped metadata has an invalid
type or value; it does not ignore that error and emit a weaker constraint.

# External Vocabularies

References to external vocabularies retain their published IRIs during export.
The external vocabulary's declarations and facts stay in its own graph. The
validator loads the external graphs it needs separately.

For example, a temperature unit shape may require a QUDT unit with the
temperature quantity kind:

```turtle
lib:Sensor a sh:NodeShape ;
  sh:property [
    sh:path lib:Sensor.unit ;
    sh:class qudt:Unit ;
    sh:node [
      sh:property [
        sh:path (
          qudt:hasQuantityKind
          [ sh:zeroOrMorePath skos:broader ]
        ) ;
        sh:hasValue quantitykind:Temperature ;
      ] ;
    ] ;
  ] .
```

To validate Fahrenheit, SHACL needs the QUDT facts that identify `unit:DEG_F`
as a unit and give it the temperature quantity kind.

```turtle
unit:DEG_F a qudt:Unit ;
  qudt:hasQuantityKind quantitykind:Temperature .
```

The path also accepts more specific QUDT quantity kinds. This rule and its
required QUDT data are explained under
[Units and Quantities](UnitsAndQuantities.md#quantity-kind-hierarchy).

Load the QUDT unit graph, and load the currency graph when the data contains
currency values. Xeto's `sys.rdf` library provides the
[unit mapping](https://github.com/Project-Haystack/xeto/blob/master/src/xeto/sys.rdf/qudt-units.props)
and
[quantity-kind mapping](https://github.com/Project-Haystack/xeto/blob/master/src/xeto/sys.rdf/qudt-quantities.props).

## Optional OWL Packaging

The RDF mapping does not require OWL reasoning. An exporter may describe a
library resource as an `owl:Ontology` and may use `owl:imports` as packaging
metadata, but these statements are not required for vocabulary, SHACL, or
instance-profile conformance.
