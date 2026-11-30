<!--
title:      Query Execution
-->

The **Query executor** runs Xeto Queries over exported RDF and checks
their named constraints. This specification defines what the executor
receives, runs, and reports. Each implementation chooses how callers invoke
the executor.

Both operations start with SHACL Input Validation. An implementation can run
both for the same Query and starting record.

- **[Run a Query](#worked-example).** SPARQL `SELECT` returns matching record
  IRIs. If the caller requests Result Validation, SHACL checks those records
  against the Query's `of` type.
- **[Check Xeto Query constraints](QueryBodyValidation.md).** Check how many
  records match each named requirement in the Query's braces. A matching
  record can count even if it would fail Result Validation.

For example, `temperatureSensor: Temperature` requires exactly one match.
If two records match that requirement, running the Query returns both.
Checking the Query constraints reports an ambiguous match.

If a record fails validation against its declared spec, Query results are
undefined except where a Query stage defines the outcome. For example, a Query
with `of:Vanilla` still selects a record declared as `Vanilla` when its
[required `vanilla` marker is missing](QueryResultMatching.md#choice-targets).
To check the records first, run their SHACL shapes.

For a slot declared `siteRef: Ref`:

- `siteRef: @hq` supplies a Ref to the record named `hq`.
- `siteRef: "hq"` fails validation because `"hq"` is a string.

| Stage when running a Query | What it does |
| --- | --- |
| [Input Validation](#input-validation) (SHACL) | Check the starting record and the path. Stop with an error if either check fails. |
| [Result Selection](#result-selection) (SPARQL) | Follow the path and return each record IRI matching `of` once. A Ref to a missing record ends that branch. Order is unspecified. |
| [Result Validation](#result-validation) (SHACL, optional) | Check each returned record against `of`. Keep the record and report any failures. |

```text
Input Validation (SHACL)
    starting-record existence + reference checks required by traversal
    |
    └─ If the checks pass, run the requested operations.
        ├─ Run a Query
        │    SELECT DISTINCT + shared WHERE clauses → returned record IRIs
        │    Optional Result Validation (SHACL)
        │        returned record IRIs + the Query's of constraints → report
        └─ Check Xeto Query constraints
             CONSTRUCT + shared WHERE clauses + body-member matching
                 → temporary links to matches, one property per requirement
             SHACL checks match counts → report

Shared SPARQL WHERE clauses
    starting-record binding + traversal
    + record restriction + result-matching predicate
```

[Query Slot Mapping](QuerySlots.md#shacl-validation) describes schema paths.

Use the RDF export's [resolved library versions](Foundations.md#concrete-library-versions).
Supply an instance graph with the [shared field properties](QueryTraversal.md#resolving-a-field-name).
If a snapshot was exported without those properties, re-export the records
before running the Query.

- `via:"next"` reads `tag:next`. A graph with only `ex:Holder.next` gives it no link to follow.
- `via:"id"` starts at the record itself. If its `of` type uses
  [structural sugar matching](QueryResultMatching.md#sugar-matching), a missing
  shared tag can still exclude that record from the results.

Report a [translation error](Overview.md#conformance) for unsupported Query constructs.
For traversal to behave the same in Xeto and RDF, each field the Query follows
must be absent or contain Refs or MultiRefs. The
[pascal example](QueryInputValidation.md) shows what happens when a followed
field contains a Unit.

# Execution Request

A Query begins with a request to a query executor. This **execution request**
supplies:

| Input | Meaning |
| --- | --- |
| Query definition | The specific Query slot to execute, such as `ex::Holder.direct`. |
| Starting record | The RDF IRI of the record from which traversal starts. |
| Instance graph | The records to search, exported using the [instance profile](Overview.md). |
| [Resolved namespace](Foundations.md#namespace) | The library definitions and concrete versions used for the instance export, including active mixins. |
| Validate results | Boolean: run Result Validation when `true`; skip it when `false`. |
| Validation vocabulary | When requesting Result Validation, supply the schema and external vocabulary the result shape uses, including QUDT definitions for unit-bearing values. |

Checking Xeto Query constraints uses the same Query slot, starting record IRI,
instance graph, and resolved namespace.

All stages must use the same Query, starting record, instance snapshot, and
resolved namespace. Input Validation and Result Selection use only the
instance graph. Result Validation also uses
[supporting vocabulary](QueryResultValidation.md#instance-data-and-schema-vocabulary).

# Worked Example

This example shows how the RDF export feeds each stage of Query execution.
Run `Holder.direct` from `a` with Result Validation requested.

```xeto
Target: Dict { hit }
Holder: Dict {
  next: MultiRef?
  direct: Query<of:Target, via:"next">
  deep: Query<of:Target, via:"next+">
}
@a: Holder { next: MultiRef { @t } }
@t: Target { hit }
```

Export the records to RDF using the instance profile. Run the SELECT against
the resulting RDF. Result Selection must use only exported instance triples.
Do not add schema triples or triples derived from schema relationships.

In the Turtle excerpt from the instance export, `ex:` is the example library's
concrete versioned namespace and `sys:` is the resolved sys library namespace.
Standard prefixes follow [Namespaces and IRIs](Foundations.md#namespaces-and-iris).

```turtle
ex:a a xetoRdf:Record, ex:Holder ;
  ex:Holder.next ex:t ; tag:next ex:t .
ex:t a xetoRdf:Record, ex:Target ;
  xetoRdf:hasMarker ex:Target.hit, tag:hit .
```

```text
Prepare
    Translate Holder.direct in the resolved namespace to build the SELECT
    and SHACL constraints.
    Export a and t to build the RDF instance graph.

Run
    Input Validation (SHACL) checks the instance graph.
        │ If input checks pass, run the SELECT.
        ▼
    Result Selection (SPARQL) reads the instance graph and returns ex:t.
        │ If Result Validation was requested, use ex:t as the SHACL target.
        ▼
    Result Validation (SHACL) checks ex:t using the full instance graph
    and supporting vocabulary, then reports failures.
```

## Input Validation

SHACL checks that `ex:a` exists and that each stored `next` value is an IRI.
See [Query Input Validation](QueryInputValidation.md) for the shape and path-specific checks.

## Result Selection

The SELECT abbreviates the class list.

```sparql
SELECT DISTINCT ?result WHERE {             # Unique-result projection
  VALUES ?subject { ex:a }                  # Starting-record binding
  ?subject tag:next ?result .               # Traversal
  ?result a xetoRdf:Record .                    # Record restriction
  FILTER(isIRI(?result))
  FILTER EXISTS {                          # Result matching
    ?result a ?resultType . VALUES ?resultType { ex:Target }
  }
}
```

The SELECT follows `tag:next` from `ex:a` and returns `ex:t` because
`ex:t` has type `ex:Target`. See [Query Result Selection](QueryResultSelection.md)
for the SELECT template and clause rules.

## Result Validation

SHACL targets the returned `ex:t` and checks for the required
`xetoRdf:hasMarker ex:Target.hit` statement. If `hit` is missing, `ex:t` stays
in the results and the report flags the missing marker. See
[Query Result Validation](QueryResultValidation.md) for the shape and graph rules.
