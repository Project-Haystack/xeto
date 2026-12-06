<!--
title:      Deferred Mappings
-->

The following forms do not have a conformance mapping in this version. An
exporter encountering one of them fails instead of silently emitting weaker
RDF or SHACL. The error identifies the unsupported construct and, when it is
available, the affected qualified spec or slot. This specification does not
define error codes or prescribe programming-language error types.

- Query constraint checks in schema-only exports.
  [Checking Xeto Query Constraints](QueryBodyValidation.md) describes the
  separate SPARQL and SHACL used to check match counts.
- Named-result assignment through `queryNamed`, including its selection-order
  policy when several records match the same name or one record matches several
  names. Query constraint checks report match-count violations.
- Scalar Query targets, pending a complete mapping for scalar result selection
  and validation. See [Scalar Targets](QueryResultMatching.md#scalar-targets).
- Single-result selection through `query`, and display-name sorting and result
  limits through `queryAll`. The current mapping defines the complete set of
  selected identities. Choosing one result, sorting results, and limiting results
  require a separate host-executor policy; SPARQL `ORDER BY` and `LIMIT` alone
  do not establish compatibility with those Xeto operations.
- `List` item types for enums and choices, pending Xeto/Haystack instance
  fidelity fixes.
- `List` item types for units and refs, and nested `List` values, pending a
  complete instance and validation mapping.
- Lists containing Refs outside a declared `MultiRef` slot. This includes
  `Obj` slots and undeclared fields.
  A `MultiRef` declaration tells the exporter to write one link per Ref.
- Direct `Scalar` slots, pending a SHACL mapping for the abstract family of
  special and custom representations. Concrete custom scalars use the mapping
  in [Custom Scalar Datatypes](Scalars.md#custom-scalar-datatypes).
- `Grid` and the abstract `Collection` type, pending a complete collection and
  table mapping.
- `Func`, `Interface`, and `Funcs`, whose API and execution semantics are
  outside the current data profiles.
- `sys::This`, `Ref<of:This>`, and `MultiRef<of:This>` slots, pending a
  parent-relative RDF and SHACL mapping.
- Runtime component and function-block constructs from `sys.comp`.

Translating a Xeto `Query` into executable SPARQL and companion SHACL is
specified separately from the three RDF export profiles. See
[Query Execution](QueryExecution.md).

# Air with Another Gas in a Single Choice

For a single Choice, RDF validation rejects two selected members. Native
Xeto makes one exception: it accepts exactly `ph::Air` and one other gas.
Support for that exception is deferred pending clarification from Haxall.

| Stored markers for `mode: ph::Gas` | Native Xeto validation | RDF validation |
| --- | --- | --- |
| `co2` | Passes | Passes |
| `air co2` | Passes | Fails |
| `co2 o2` | Fails | Fails |

Export can still write the record. The failure occurs when SHACL checks
the single Choice. A slot declared `multiChoice` already allows several
members.

# Qualified Ref Validation

An ordinary Ref or MultiRef can point into a library. Export the usual RDF
link. Reproducing Xeto's library lookup during SHACL validation is deferred.

For `target: @example::ada`, suppose the library defines no spec named `ada`:

| Where the record `@example::ada` is supplied | Xeto validation of `target: Ref` |
| --- | --- |
| The `example` library declares it. | Passes. |
| Only the input Trio file supplies it. | Fails. |

The library declaration and the Trio record can produce the same subject IRI
and `xetoRdf:Record` triple. Once the graphs are merged, ordinary SHACL Ref
validation accepts the Trio record too. See
[References to Schema Definitions](References.md#references-to-schema-definitions)
for a case where Xeto accepts a Ref that SHACL rejects.
