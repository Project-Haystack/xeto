<!--
title:      Query Execution
-->

The **Query executor** translates a Xeto Query into SPARQL and SHACL shapes
to run the Query or check its named constraints over exported RDF. Each
implementation chooses how callers invoke the executor.

Both operations start with SHACL Input Validation. An implementation can run
both for the same Query and starting record.

- **[Run a Query](#worked-example).** SPARQL `SELECT` returns matching record
  IRIs. If the caller requests Result Validation, SHACL checks those records
  against the Query's `of` type.
- **[Check Xeto Query constraints](QueryBodyValidation.md).** Check how many
  records match each named requirement in the Xeto Query's braces. A matching
  record can count even if it would fail Result Validation.

  For example, `temperatureSensor: Temperature` requires exactly one match.
  If two records match that requirement, running the Query returns both and
  checking the constraint reports an ambiguous match.

If a record fails validation against its declared spec, Query results are
undefined except where a Query stage defines the outcome. For example, a Query
with `of:Vanilla` still selects a record declared as `Vanilla` when its
[required `vanilla` marker is missing](QueryResultMatching.md#choice-targets).
To check the records first, run their SHACL shapes.

The declaration `siteRef: Ref` requires a Ref value.

- `siteRef: @hq` supplies a Ref to the record named `hq`.
- `siteRef: "hq"` fails validation because `"hq"` is a string.

| Stage when running a Query | What it does |
| --- | --- |
| [Input Validation](#input-validation) (SHACL) | Check the starting record and the path. Stop with an error if either check fails. |
| [Result Selection](#result-selection) (SPARQL) | Follow the path and return each record IRI matching `of` once. A Ref to a missing record ends that branch. Order is unspecified. |
| [Result Validation](#result-validation) (SHACL, optional) | Check each returned record against `of`. Keep the record and report any failures. |

Both SPARQL statements use the same [Result Selection rules](QueryResultSelection.md)
in their `WHERE` clauses. Bind the starting record, follow the path, restrict
matches to lookup records, and check `of`.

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
```

# Execution Request

An **execution request** supplies the following inputs for running a Xeto Query.

| Input | Meaning |
| --- | --- |
| Query definition | The Xeto Query slot to execute, such as `ex::Holder.direct`. See [Query Slot Mapping](QuerySlots.md#vocabulary) for its RDF vocabulary declaration. |
| Starting record | The RDF IRI of the record from which traversal starts. |
| Instance graph | The records to search, exported using the [instance profile](Overview.md). |
| [Resolved namespace](Foundations.md#xeto-namespace) | The library definitions, [concrete versions](Foundations.md#concrete-library-versions), and active mixins used for the instance export. Translate the Xeto Query in this namespace. |
| Validate results | Boolean: run Result Validation when `true`; skip it when `false`. |
| Validation vocabulary | When requesting Result Validation, supply the schema and external vocabulary the result shape uses, including QUDT definitions for unit-bearing values. |

Checking Xeto Query constraints uses the same Query slot, starting record IRI,
instance graph, and resolved namespace.

All stages must use the same Query, starting record, instance snapshot, and
resolved namespace. Report a [translation error](Overview.md#conformance) for
unsupported Query constructs.

## Instance Graph

Use only the exported instance graph for Input Validation and Result
Selection. Keep schema triples and triples derived from schema relationships
out of the selection graph. Result Validation also uses
[supporting vocabulary](QueryResultValidation.md#instance-data-and-schema-vocabulary).

The instance graph must include [shared field properties](QueryTraversal.md#resolving-a-field-name).
Re-export any snapshot made without them. For example, `via:"next"` needs
`tag:next`. [Structural sugar matching](QueryResultMatching.md#sugar-matching)
also needs shared tags, even with an `id` path.

The caller may supply RDF from any producer that follows the instance mapping
in the same resolved namespace. Compilers may rely on that mapping without
validating the whole graph. A field encoded outside its declared mapping has
no guaranteed sugar-fitting result.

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

Export `a` and `t` using the instance profile. The Turtle excerpt below shows
the `next` link from `a` to `t` and the `hit` marker on `t`. Run the SELECT
against this instance graph. The `ex:` prefix denotes the example library's
concrete versioned namespace. See [Namespaces and IRIs](Foundations.md#namespaces-and-iris)
for the standard prefixes.

```turtle
ex:a a sys:Entity, ex:Holder ;
  tag:next ex:t .
ex:t a sys:Entity, ex:Target ;
  xetoRdf:hasMarker tag:hit .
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

The class list for `of:Target` is abbreviated.

```sparql
SELECT DISTINCT ?result WHERE {            # Return each matching IRI once.
  VALUES ?subject { ex:a }                 # Start at @a.
  ?subject tag:next ?result .               # via:"next" follows tag:next.
  ?result a sys:Entity .                # Require a lookup record.
  FILTER(isIRI(?result))                    # Require an IRI for that record.
  FILTER EXISTS {                          # of:Target tests the reached record's type.
    ?result a ?resultType . VALUES ?resultType { ex:Target }
  }
}
```

The SELECT follows `tag:next` from `ex:a` and returns `ex:t` because
`ex:t` has type `ex:Target`. See [Query Result Selection](QueryResultSelection.md)
for the SELECT template and clause rules.

## Result Validation

SHACL targets the returned `ex:t` and checks for the required
`xetoRdf:hasMarker tag:hit` statement. If `hit` is missing, `ex:t` stays
in the results and the report flags the missing marker. See
[Query Result Validation](QueryResultValidation.md) for the shape and graph rules.
