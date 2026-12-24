The namespace, effective spec definitions, and resolved library versions
determine what an exporter maps.

# Xeto Namespace

Xeto resolves names within a namespace: the set of libraries and exact library
versions currently in use. RDF export uses the library and version that Xeto
resolved to form the IRI. See [Concrete Library Versions](#concrete-library-versions).

A qualified name identifies its library directly. For example,
`base.people::Person` refers to `Person` from `base.people`, even when other
libraries are present. A simple name such as `Person` has no library part. Xeto
searches the namespace and uses the name only when exactly one library defines
it. No match is an unresolved-name error; more than one match is an
ambiguous-name error that must be fixed by using a qualified name.

For example, suppose the namespace contains `base.people` and `app.people`.
`base.people` defines `Person`; `app.people` defines `Org` and contributes a
mixin to `base.people::Person`, but does not define another `Person`. The simple
name `Person` therefore has one match and resolves to `base.people::Person`. If
`app.people` also declared its own `Person`, the simple name would be ambiguous;
neither library would automatically take priority.

# Complete Spec Definition

An exporter does not translate each Xeto source file in isolation. It exports
the complete definition of each spec as it exists in the current namespace.
This complete definition includes inherited slots, global-slot rules, choice
members, and mixins. This chapter calls that complete runtime definition the
**effective spec**.

For example, `base.people` might define:

```xeto
Person : Dict {
  dis: Str
}
```

Another library, `app.people`, might extend it:

```xeto
Org : Dict

+Person {
  orgRef: Ref<of:Org>
}
```

In a namespace containing only `base.people`, the RDF shape for `Person`
contains constraints for `dis`. In a namespace that also contains `app.people`,
the same `Person` shape contains constraints for `dis` and `orgRef`. The mixin
does not become a separate RDF class; it changes the exported shape of
`base.people::Person` in that namespace.

The [Mixins](TypeComposition.md#mixins) section describes how the contributed `orgRef` slot keeps
its `app.people` identity in RDF without creating a separate `app.people::Person`
class.

# Concrete Library Versions

A library declares its dependencies as library names plus acceptable version
ranges. When that library is compiled, its namespace contains concrete library
versions that satisfy those ranges. A project namespace is assembled by the
application from the libraries enabled for that project; Xeto does not prescribe
the application's installation or version-selection policy. By the time RDF is
exported, the namespace already contains exactly one selected version of each
library.

Every RDF IRI that comes from a Xeto library uses the version of the library
that defines the name. For example, `app.people` may accept any `1.0.x` version
of `base.people`, while the namespace selects version `1.0.3`. Names defined by
`base.people` are then written as follows:

```text
base.people::Person       -> http://xeto.dev/rdf/base.people-1.0.3#Person
base.people::Person.email -> http://xeto.dev/rdf/base.people-1.0.3#Person.email
base.people::person1      -> http://xeto.dev/rdf/base.people-1.0.3#person1
```

The dependency range `1.0.x` lists acceptable versions; it is not written into
an RDF IRI. The selected version `1.0.3` is used for classes, slots, Query
paths, Choice members, instance ids, instance classes, and references between
instances.

If the namespace instead selects `base.people` version `1.0.7`, the `Person`
IRI is `http://xeto.dev/rdf/base.people-1.0.7#Person`. The dependency may still
allow `1.0.x`; only the version selected by the namespace changes the RDF IRI.

Export requires exactly one version for every referenced library. For example:

- If `app.people` refers to `base.people::Person`, but `base.people` is missing
  from the namespace, export fails with `Concrete Xeto library version
  unavailable for base.people`.
- If the export input contains both `base.people` version `1.0.3` and version
  `1.0.7`, export fails with `Ambiguous Xeto library version for base.people:
  1.0.3 and 1.0.7`.

# RDF Graphs

Each Turtle output document represents one RDF graph. An exporter may write
selected items to separate files or place their RDF statements together in one
file. Combining them does not change their IRIs or mapping rules. For validation,
load the [property hierarchy](Overview.md#property-inference) from the same
resolved namespace as the instances.

A spec's RDF class and its class-targeted SHACL shape share the same IRI.

```turtle
# base:Person names both the RDF class and the SHACL shape.
base:Person a rdfs:Class, sh:NodeShape ;
  # Apply this shape to instances of the Person class.
  sh:targetClass base:Person ;
  sh:or (
    [ sh:not [ sh:nodeKind sh:IRI ; sh:class sys:Entity ] ]
    [ sh:node base:Person-fields ]
  ) .
```

The targeted shape applies `base:Person-fields` to Person lookup records.
An enclosing slot can apply the same field shape to an inline Person.
See [Reusable Field Shapes](Mappings.md#reusable-field-shapes).

SHACL calls this an **open shape**. It validates the predicates named by the
shape and ignores extra properties on the same instance. This matches Xeto
validation, which accepts entries in an instance dictionary that are not
declared as slots while continuing to validate every recognized slot. This is
general dictionary behavior, not a special case for mixins or marker tags.

For example, a `Person` shape can require `base:Person.dis` and still accept an
undeclared `nickname` entry. It continues to reject the instance if the required
`dis` entry is missing or has the wrong type. The exporter therefore does not
add `sh:closed true` unless a construct's mapping rule explicitly requires it.

# Namespaces and IRIs

The RDF namespace IRI for a [concrete Xeto library version](#concrete-library-versions)
has this form.

```text
http://xeto.dev/rdf/{lib-name}-{version}#
```

This specification assigns `http://xeto.dev/rdf/` as the base for Xeto RDF
namespaces. It is a Xeto convention, not a requirement imposed by RDF itself.

For example, version `5.0.0` of `ph.points` uses:

```text
http://xeto.dev/rdf/ph.points-5.0.0#
```

The full library name is copied as written, including dots. For example,
`lib.name` appears as `lib.name-1.2.3` in its versioned namespace.

| Xeto name or namespace | Full RDF IRI |
| --- | --- |
| namespace for library `lib.name`, version `1.2.3` | `http://xeto.dev/rdf/lib.name-1.2.3#` |
| spec `lib.name::Equip` | `http://xeto.dev/rdf/lib.name-1.2.3#Equip` |
| slot `lib.name::Equip.siteRef` | `http://xeto.dev/rdf/lib.name-1.2.3#Equip.siteRef` |
| marker slot `lib.name::Equip.equip` | `http://xeto.dev/rdf/lib.name-1.2.3#Equip.equip` |
| instance `@lib.name::equip1` | `http://xeto.dev/rdf/lib.name-1.2.3#equip1` |

Turtle prefixes provide a shorter way to write full IRIs. For example:

```turtle
@prefix lib: <http://xeto.dev/rdf/lib.name-1.2.3#> .

lib:equip1 a lib:Equip .
```

That statement means exactly the same as:

```turtle
<http://xeto.dev/rdf/lib.name-1.2.3#equip1>
  a <http://xeto.dev/rdf/lib.name-1.2.3#Equip> .
```

The prefix name `lib:` is only an abbreviation. Calling it `example:` instead
would not change the full IRIs or the meaning of the statement.

An exporter must report an error if a library would bind an existing Turtle
prefix to a different namespace. This applies to the library being exported
and its active dependencies.

- A library named `sh` conflicts with the SHACL prefix `sh:`.
- A library named `example.sh` has its own prefix and can be exported.
- The `sys` library can use `sys:` because it supplies that namespace.

When Xeto code uses a fully qualified name such as `lib.name::Equip`, the
library is already explicit. When it uses the simple name `Equip`, Xeto first
finds the matching spec in the current namespace. In both cases, the exporter
ends with the same fully qualified Xeto name and builds the same RDF IRI.

The following prefixes are used by the Turtle examples and qualified names in
this specification:

```turtle
@prefix rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix owl:  <http://www.w3.org/2002/07/owl#> .
@prefix sh:   <http://www.w3.org/ns/shacl#> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .
@prefix qudt: <http://qudt.org/schema/qudt/> .
@prefix unit: <http://qudt.org/vocab/unit/> .
@prefix currency: <http://qudt.org/vocab/currency/> .
@prefix quantitykind: <http://qudt.org/vocab/quantitykind/> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix tag: <http://xeto.dev/rdf/tag#> .
@prefix xetoRdf: <http://xeto.dev/rdf#> .
@prefix sys:  <http://xeto.dev/rdf/sys-5.0.0#> .
@prefix ex:   <http://xeto.dev/rdf/example-1.0.0#> .
```

- `tag:next` is the shared RDF property for the Xeto field `next` on any record type.
  - Inference supplies `tag:next` for declared slots. The exporter writes
    `tag:next` directly for an undeclared `next` field.
    See [Instance Data](Mappings.md#instance-data) for the export rules.
- `ex:Holder.next` identifies the `next` slot declared by `Holder`.

The `sys.rdf` library includes an optional
[Turtle vocabulary](https://github.com/Project-Haystack/xeto/blob/master/src/xeto/sys.rdf/vocabulary.ttl)
with definitions for `xetoRdf:hasMarker` and `xetoRdf:markerValue`.

The class for lookup records, `sys:Entity`, comes from the selected version
of the Xeto `sys` library. See [Instance Data](Mappings.md#instance-data).

The `sys:` and `ex:` versions above are examples. An actual export uses the
concrete versions selected by its Xeto namespace. The `owl:` prefix is used only
for the optional ontology-packaging terms described in
[Metadata and External Vocabularies](Metadata.md).
The mapping itself does not require OWL inference.

## Project Record IDs

A project record with no library namespace gets its IRI from the project's
base URI. Haxall takes this URI in the `baseUri` export option and reports an
error if an unqualified ID needs it and none was supplied.

With `baseUri` set to `https://example.org/rec/`:

- `id: @sensor` gives the record the subject IRI `<https://example.org/rec/sensor>`.
- `sensorRef: @sensor` points to that same IRI.

The exporter appends the URI-encoded ID to the base as supplied, including
any separator already at the end of the base.

Two independent sites can both use `@sensor`. Give each site its own base URI
so their records stay distinct when the graphs are combined:

- Site A's `@sensor` becomes `<https://site-a.example/rec/sensor>`.
- Site B's `@sensor` becomes `<https://site-b.example/rec/sensor>`.

Reject any project base URI that starts with `http://xeto.dev/rdf/tag#`.
This namespace is reserved for field names. With that exact base, the project
record `@next` would have the same IRI as the field `tag:next`.

Reject a project base URI equal to an active library namespace. A longer
project base URI may start with a library namespace as long as distinct Xeto
IDs map to distinct IRIs. The examples use
`http://xeto.dev/rdf/example-1.0.0#` as the namespace for `example`.

| Project base URI | Source IDs | Export |
| --- | --- | --- |
| `http://xeto.dev/rdf/example-1.0.0#` | Any | Error. The base equals the library namespace. |
| `http://xeto.dev/rdf/example-1.0.0#pre` | Project `@pump`, library `@example::valve` | Allowed. Their IRIs end in `#prepump` and `#valve`. |
| `http://xeto.dev/rdf/example-1.0.0#pre` | Project `@pump`, library `@example::prepump` | Error. Both IRIs end in `#prepump`. |

When an unqualified ID or Ref uses a longer base URI inside a library namespace,
check for collisions with library definitions, named library instances, and IDs
in the exported records, including IDs used only as Ref targets. Report an
error if the exporter cannot complete the check. If two distinct IDs map to one
IRI, report both IDs, the shared IRI, and the project base URI.
Allow repeated references to the same ID.

Reject a lookup record whose own ID is also the full ID of a spec in the
resolved namespace. This check applies with any project base URI. For a
library that defines `example::Pump`:

| Record field | Export |
| --- | --- |
| `id: @example::Pump` | Error. The record would use the spec's ID. |
| `id: @Pump` | Allowed with a distinct project IRI. |
| `spec: @example::Pump` | Allowed. The record points to its type. |

An ordinary Ref can also point to a spec. Only the lookup record's own
`id` is subject to this rule.

## Turtle-safe names and values

Turtle uses characters such as quotes and backslashes as syntax. When those
characters occur in Xeto text, enum keys, patterns, or documentation, the
exporter escapes them without changing the value represented by the RDF graph.

```xeto
State : Enum {
  unusual <key:"line\n\"quoted\"\\slash Ω">
}

Record : Dict <doc:"""A "quoted" state
on the next line"""> {
  state: State
}
```

```turtle
ex:Record a sh:NodeShape ;
  rdfs:comment "A \"quoted\" state\non the next line"@en ;
  sh:property [
    sh:path ex:Record.state ;
    sh:in ("line\n\"quoted\"\\slash Ω"^^xsd:string) ;
  ] .
```

The Xeto documentation contains literal quote characters and spans two source
lines. Turtle writes those characters as `\"` and `\n` inside one short string
literal. Likewise, the enum key's `\n`, `\"`, and `\\` sequences represent its
newline, quote, and backslash characters. An RDF reader recovers the original
values. Unicode characters such as `Ω` retain their value. The same escaping
rule applies to language-tagged labels and documentation.

### Writing Numbers

Haystack stores a `Number` as a binary floating-point value with an optional
unit. Xeto `Float` is the unitless subtype of `Number`; it does not introduce a
different numeric representation. Both types therefore map to `xsd:double`.
`Int` remains `xsd:integer` because its Xeto type permits only whole numbers.

The exporter first parses a finite Number or Float using this binary value
model, then writes a stable double lexical form. This matters when the source
contains more digits than the binary value can retain:

```xeto
Reading : Dict {
  value: Number
  ratio: Float
  count: Int
}

@reading1: Reading {
  value: 0.10000000000000001
  ratio: 1e-7
  count: 5
}
```

```turtle
ex:reading1 a sys:Entity, ex:Reading ;
  sys:spec ex:Reading ;
  ex:Reading.value "0.1"^^xsd:double ;
  ex:Reading.ratio "1.0E-7"^^xsd:double ;
  ex:Reading.count "5"^^xsd:integer .
```

The source spelling `0.10000000000000001` resolves to the same binary value as
`0.1`, so the shorter round-trippable spelling is exported. Exponent notation
may be used for very small or large values.

`NaN`, `INF`, and `-INF` map to the corresponding `xsd:double` values. `NaN`
cannot be a `minVal` or `maxVal` because it has no numeric order. A malformed
number is an export error; the exporter does not copy a valid-looking numeric
prefix from an invalid value.

### Writing Instance IDs in Turtle

Most Xeto names can be written using a Turtle prefix. If a legal Xeto instance
id is not safe in that short form, the exporter writes the same name as a full
versioned IRI instead. For example:

```xeto
@name~one: Reading {}
```

```turtle
<http://xeto.dev/rdf/example-1.0.0#name~one> a ex:Reading .
```

Using a full IRI changes only the Turtle spelling; the instance keeps the same
RDF identity.

