<!--
title:      Object Slots
-->

# Other Core Types

Most dictionary types need no special mapping. A type derived from `Dict` uses
the [class and slot rules](Mappings.md#specs-slots-and-instances) and the
[nested-object rules](#nested-object-slots). For example,
`Err` is a dictionary with `dis` and optional `errTrace` slots:

```xeto
Failure : Err

Envelope : Dict {
  failure: Failure?
}
```

```turtle
ex:Failure a sys:Class, rdfs:Class ;
  rdfs:subClassOf sys:Err ;
  rdfs:label "Failure"@en .

ex:Envelope a sys:Class, rdfs:Class ;
  rdfs:subClassOf sys:Dict ;
  rdfs:label "Envelope"@en .

ex:Envelope-fields a sh:NodeShape ;
  sh:property [
    sh:path ex:Envelope.failure ;
    # RDF represents the inline Failure dictionary as a blank node.
    sh:nodeKind sh:BlankNode ;
    # Allow an omitted spec or a declared type that fits Failure.
    sh:or ( [ sh:property [ sh:path sys:spec ; sh:maxCount 0 ] ]
            [ sh:class ex:Failure ] ) ;
    # Apply Failure's field checks to the inline dictionary.
    sh:node ex:Failure-fields ;
    sh:maxCount 1 ;
  ] .
```

The following core types do not have mappings in this version:

| Xeto type | Reason |
| --- | --- |
| `Grid` | A grid mapping must define rows, columns, cells, metadata, and ordering. |
| `Collection` | The abstract collection type does not identify a concrete RDF value representation. |
| `Func` | Function parameters, return values, and execution are outside the current data profiles. |
| `Interface`, `Funcs`, and `File` | API contracts, callable operations, and file handles are outside the current data profiles. |

An exporter reports that the affected spec is unsupported when one of these
types is used as an RDF value type. It does not treat the value as a string,
dictionary, or unconstrained object. `Entity`, `Err`, and other ordinary
dictionary types continue to use the `Dict` mapping.

This check follows the complete inheritance chain. For example, a
`SpecialGrid` derived from `Grid` is still a grid value, so a slot whose type is
`SpecialGrid` fails with the unsupported Grid diagnostic. Giving an unsupported
core type an application-specific name does not turn it into a dictionary or
an unconstrained object.

# Unconstrained Object Slots

A slot declared as `Obj` can hold values of different types.

## SHACL Validation

An `Obj` slot constrains presence and single-value cardinality but deliberately
does not constrain the RDF term's datatype, class, or node kind.

```xeto
Envelope : Dict {
  value: Obj
}
```

```turtle
ex:Envelope-fields a sh:NodeShape ;
  sh:property [
    sh:path ex:Envelope.value ;
    sh:minCount 1 ;
    sh:maxCount 1 ;
  ] .
```

# Nested Object Slots

A slot can also specify the type of a nested dictionary.

## SHACL Validation

A slot typed as a dictionary requires an inline blank node. A Ref to a
dictionary record fails that check. If the inline Dict stores a `spec`, its
declared type must fit the slot's type. An inline Dict may omit `spec`.
In either case, `sh:node` applies the field requirements of the slot's type.

```xeto
Address : Dict {
  city: Str
}

PostalAddress : Address

Person : Dict {
  address: Address
  postalAddress: PostalAddress?
}
```

```turtle
ex:Person-fields a sh:NodeShape ;
  sh:property [
    sh:path ex:Person.address ;
    sh:nodeKind sh:BlankNode ;
    sh:or ( [ sh:property [ sh:path sys:spec ; sh:maxCount 0 ] ]
            [ sh:class ex:Address ] ) ;
    sh:node ex:Address-fields ;
    sh:minCount 1 ;
    sh:maxCount 1 ;
  ] ;
  sh:property [
    sh:path ex:Person.postalAddress ;
    sh:nodeKind sh:BlankNode ;
    sh:or ( [ sh:property [ sh:path sys:spec ; sh:maxCount 0 ] ]
            [ sh:class ex:PostalAddress ] ) ;
    sh:node ex:PostalAddress-fields ;
    sh:maxCount 1 ;
  ] .
```

Dictionary inheritance may pass through more than one spec. The exporter
follows the complete inheritance chain, but `sh:node` names the slot's declared
type; in this example, `PostalAddress`. If that type is declared by a dependency,
the same rule applies using the dependency library's RDF namespace. A loaded
`addresses::PostalAddress`, for example, becomes
`sh:node addresses:PostalAddress-fields`.

For example, let `SpecialAddress: Address { note: Str }`. These two addresses
have the same fields and declare the same type:

```trio
id: @person
spec: @example::Person
address: {id:@home spec:@example::SpecialAddress city:"Here"}
---
id: @home
spec: @example::SpecialAddress
city: "Here"
```

The relevant RDF is:

```turtle
ex:person a sys:Entity, ex:Person ;
  sys:spec ex:Person ;
  ex:Person.address [
    a ex:SpecialAddress ;
    tag:id ex:home ;
    sys:spec ex:SpecialAddress ;
    ex:Address.city "Here"^^xsd:string
  ] .

ex:home a sys:Entity, ex:SpecialAddress ;
  sys:spec ex:SpecialAddress ;
  ex:Address.city "Here"^^xsd:string .
```

The inline blank node keeps its stored ID as `tag:id`. That ID
alone does not create a lookup record at `ex:home`.
Person's slot asks for Address, so the inline value passes with its `city`.
The separate lookup record at `ex:home` receives SpecialAddress's field checks
and fails for missing `note`.

## Instance Data

Each nested dictionary becomes a blank node. Use the type named by a stored
`spec` to resolve the dictionary's fields. Here the typed Xeto declarations
supply a `spec` Ref for each address.

```xeto
@person1: Person {
  address: Address {
    city: "Richmond"
  }
  postalAddress: PostalAddress {
    city: "Richmond"
  }
}
```

```turtle
ex:person1 a sys:Entity, ex:Person ;
  sys:spec ex:Person ;
  ex:Person.address [
    a ex:Address ;
    sys:spec ex:Address ;
    ex:Address.city "Richmond"^^xsd:string
  ] ;
  ex:Person.postalAddress [
    a ex:PostalAddress ;
    sys:spec ex:PostalAddress ;
    ex:Address.city "Richmond"^^xsd:string
  ] .
```

When an inline Dict omits `spec`, use the type of the containing slot to resolve
its fields. Here `address: Address` supplies the RDF class `ex:Address` and the
property `ex:Address.city`.

```trio
address: {city:"Richmond"}
```

```turtle
ex:person1 ex:Person.address [
  a ex:Address ;
  ex:Address.city "Richmond"^^xsd:string
] .
```

Only a stored `spec` produces a `sys:spec` triple.

When the dictionary contains a Ref-valued `id`, the blank node carries that
IRI as `tag:id`. An absent `id` produces no triple. A malformed
literal ID retains its value. For example:

```trio
address: {id:42 city:"Here"}
```

```turtle
ex:person1 ex:Person.address [
  a ex:Address ; tag:id "4.2E1"^^xsd:double ;
  ex:Address.city "Here"^^xsd:string
] .
```

If Address declares `id: Ref?`, its ID constraint is:

```turtle
ex:Address-fields sh:or (
  [ sh:nodeKind sh:IRI ]
  [ sh:nodeKind sh:BlankNode ;
    sh:property [ sh:path tag:id ; sh:nodeKind sh:IRI ; sh:maxCount 1 ] ]
) .
```

The inline address may omit its ID. The supplied numeric literal fails
`sh:nodeKind sh:IRI`. For a required `id: Ref`, the property also has
`sh:minCount 1`. A non-Ref ID without a literal mapping uses a blank node
so it also fails the IRI check.

For a compiled library, `Lib.instances` supplies the
lookup records. A named declaration inside another record appears in that
collection, so the exporter also describes the lookup record once at its IRI.

```xeto
@person1: Person {
  address @address1: Address {
    city: "Richmond"
  }
}
```

```turtle
ex:person1 ex:Person.address [
  a ex:Address ;
  sys:spec ex:Address ;
  tag:id ex:address1 ;
  ex:Address.city "Richmond"^^xsd:string
] .

ex:address1 a sys:Entity, ex:Address ;
  sys:spec ex:Address ;
  ex:Address.city "Richmond"^^xsd:string .
```

Runtime input can supply different values under the same id. For example,
given `Person: Dict { address: Address, targetRef: Ref<of:Address> }`:

```trio
id: @start
spec: @example::Person
address: {id:@home spec:@example::Address city:"Here"}
targetRef: @home
---
id: @home
spec: @example::Address
city: "There"
```

Reading the inline address yields `"Here"`. Following `targetRef` yields the
lookup record with city `"There"`. Removing the second record leaves the inline
address intact. Field validation then reports a dangling Ref.
