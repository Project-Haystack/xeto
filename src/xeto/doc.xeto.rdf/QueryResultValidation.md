<!--
title:      Query Result Validation
-->

Result Selection has already established that each returned record fits the
Query's `of` type. Optional Result Validation performs field validation:
it checks the `of` type's field requirements on those records. Use `sh:targetNode`
to name each returned record to validate, and `sh:node` to name the shape
containing the constraints to apply. That constraint
shape has no targets of its own, so it does not independently select other
records for validation.

**Keep the full instance graph available during validation.** The Query results
determine where Result Validation starts, not which triples the validator can access.
Reference constraints may need other records. Include supporting schema
vocabulary for the [classes and units used by the shapes](#instance-data-and-schema-vocabulary).

For the result [`ex:t`](QueryExecution.md#worked-example):

```turtle
ex:SelectedResults a sh:NodeShape ;
  sh:targetNode ex:t ;
  sh:node ex:TargetResultConstraints .

ex:TargetResultConstraints a sh:NodeShape ;
  sh:property [
    sh:path xetoRdf:hasMarker ;
    sh:hasValue tag:hit
  ] .
```

Target requires only the `hit` marker, represented here by `sh:hasValue`.

With the RDF above, Result Validation passes. Removing
`ex:t xetoRdf:hasMarker tag:hit` leaves the query result unchanged but makes
Result Validation fail because `ex:t` no longer has Target's required `hit`
marker. Result Selection and Result Validation remain separate, as they are in Xeto.

Result Validation does not change Result Selection or which Query-body member
a record claims.

# Validating Sugar Results

In [Sugar Matching](QueryResultMatching.md#sugar-matching), `of:Sweet` selects
`candidate`, whose declared type is `Base`. Result Validation applies `Sweet`'s
constraints to `candidate`. The shape below checks the two required markers
using `tag:required` and `tag:hot`.

```turtle
ex:SelectedSugarResults a sh:NodeShape ;
  sh:targetNode ex:candidate ;
  sh:node ex:SweetResultConstraints .

ex:SweetResultConstraints a sh:NodeShape ;
  sh:property [
    sh:path xetoRdf:hasMarker ;
    sh:hasValue tag:required
  ] ;
  sh:property [
    sh:path xetoRdf:hasMarker ;
    sh:hasValue tag:hot
  ] .
```

With `required` and `hot` present as Markers, `candidate` passes both checks.
It is still selected if `required` is missing or `hot` contains a string, but
Result Validation fails: `required` must be present, and `hot` must be a Marker.

These shapes show only the marker checks. A complete validation shape must
check all required fields, value types, and invariants, including inherited
requirements, using the SHACL rules in the
[mapping chapters](doc.xeto.rdf::index).

When the result type requires a Choice, check which members the returned
record's stored fields select. For example, suppose the result type requires
`mode: Mode` and the returned record declares `mode: Obj?`.

| Fields on the returned record | Result Validation |
| --- | --- |
| `mode: @example::AutoMode` | Fails. The Ref supplies no selecting field. |
| `autoMode` | Passes. The marker selects `AutoMode`. |

Apply the [Choice rules](MarkersAndChoices.md) for more specific members,
optional slots, and `multiChoice`.

# Instance Data and Schema Vocabulary

Supply the vocabulary needed to check the returned values. For example, a
plain `Number` slot containing `20°C` exports with unit `unit:DEG_C`. To check
`sh:class qudt:Unit`, the validator needs the fact `unit:DEG_C a qudt:Unit`.
When a slot also constrains the quantity kind, supply the relationships
described in [Units and Quantities](UnitsAndQuantities.md#units-and-quantities).

If a shape checks the `spec` Ref in `ex:reading sys:spec ex:Base`, supply
`ex:Base a rdfs:Class` from the schema vocabulary. If `Base` requires `hit`,
the instance graph must contain `ex:reading xetoRdf:hasMarker tag:hit`.
Giving the record itself the ID of `Base` is an
[export error](Foundations.md#project-record-ids).
