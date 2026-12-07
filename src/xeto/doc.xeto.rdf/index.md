# Introduction

- [Overview](Overview.md): scope, conformance, and non-goals
- [Foundations](Foundations.md): mapping context, RDF graphs, namespaces, and IRIs

# Mapping Specification

- [Metadata](Metadata.md): metadata and external vocabularies
- [Mappings](Mappings.md): Xeto constructs and their RDF mappings
- [Scalars](Scalars.md): standard and custom scalar datatypes and enums
- [Object Slots](ObjectSlots.md): core types, unconstrained objects, and nested Dicts
- [Markers and Choices](MarkersAndChoices.md): marker presence and Choice selection
- [References](References.md): Ref and MultiRef constraints
- [Query Slot Mapping](QuerySlots.md): schema vocabulary and contributed Query definitions
- [Lists](Lists.md): ordered collections and item constraints
- [Units and Quantities](UnitsAndQuantities.md): QUDT correspondence and value mappings
- [Type Composition](TypeComposition.md): intersections, unions, globals, sealed specs, and mixins

# Queries

- [Query Execution](QueryExecution.md): execution stages and an end-to-end example
- [Query Input Validation](QueryInputValidation.md): starting-record and reference checks
- [Query Result Selection](QueryResultSelection.md): assembling the SPARQL SELECT
- [Query Traversal](QueryTraversal.md): translating Query paths
- [Query Result Matching](QueryResultMatching.md): matching reached records against `of`
- [Query Result Validation](QueryResultValidation.md): selected-record constraints and validation graphs
- [Checking Xeto Query Constraints](QueryBodyValidation.md) · Count matching records for each named constraint.

# Scope Limits

- [Deferred](Deferred.md): unsupported and deferred mappings
