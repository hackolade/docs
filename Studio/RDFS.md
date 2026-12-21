---
description: What the RDF Schema (RDFS) statements declare in the Turtle file that Hackolade Studio forward-engineers from a Polyglot data model.
seoTitle: RDF Schema (RDFS) classes and properties
---
# RDF Schema (RDFS)

RDF Schema (RDFS) is a W3C standard vocabulary that declares the classes and the properties of RDF data. When you [forward-engineer a Polyglot data model to Turtle](Turtle.md), Hackolade Studio generates RDFS statements for each entity and each attribute. Triple stores, ontology editors, data catalogs, and AI assistants read these statements to list the classes of your knowledge graph, with their names, descriptions, properties, and data types.

Most tools that read RDF understand RDFS, even when they ignore the [OWL](OWL.md) axioms and the [SHACL](SHACL.md) shapes of the same file. For the complete vocabulary, read the W3C [RDF Schema specification](https://www.w3.org/TR/rdf-schema/).

## RDF triples

RDF (Resource Description Framework) is the data model of the [Semantic Web](<https://en.wikipedia.org/wiki/Semantic_Web> "target=\"_blank\""). RDF data is a set of statements called [triples](<https://en.wikipedia.org/wiki/Semantic_triple> "target=\"_blank\""), and each triple has a subject, a predicate, and an object.

The format of RDF statements is simple. A statement always has the following structure:

```text
<subject> <predicate> <object>
```

<div align="center">

<img src="lib/RDF triple.png" alt="RDF triple" width="374">

</div>

An RDF statement generally expresses a relationship between two resources. The **subject** and the **object** represent the two resources being related; the **predicate** represents the nature of their relationship. The relationship is phrased in a directional way (from subject to object) and is called in RDF a **property**. Because RDF statements consist of three elements, they are called **triples**.

**A subject is always a resource, while an object can be a resource, or a literal value.** When an object is a literal value, it is like an attribute (field or column) in other database technologies.

The object of one triple can be the subject of another triple.

### **Analogy with other technologies**

any data from relational database or from JSON can be expressed in triples:

- from relational to triples (from *tuples* to *triples*):
  - Row key = subject
  - Column = predicate
  - Literal or Foreign Key = object

<div align="center">

<img src="lib/Relational analogy to triples.png" alt="Relational analogy to triples" width="257">

</div>

- from JSON to triples:

```json
{
    "subject": {
        "predicate": "object"
    }
}
```

### Examples

In the examples of this page, the base IRI of the data model is `https://ontology.test/skg/`, as set in [Set the base IRI](<https://hackolade.com/help/Turtle.html#Set%20the%20base%20IRI>). These triples state that C-1001 is a customer named Acme Corporation, and that the order O-5001 was placed by this customer:

```turtle
<https://data.test/customer/C-1001> a <https://ontology.test/skg/Customer> ;
    <https://ontology.test/skg/Customer#name> "Acme Corporation" .

<https://data.test/order/O-5001> a <https://ontology.test/skg/Order> ;
    <https://ontology.test/skg/Order#ref-customer_number> <https://data.test/customer/C-1001> .
```

The subject of a triple is an IRI, which is a global identifier such as `https://data.test/customer/C-1001`, or a blank node, which is a resource without a global identifier. The predicate is always an IRI. The object is an IRI or a blank node when it refers to another resource, or a literal, which is a value such as a string, a number, or a date.

In Turtle, `a` is short for `rdf:type`, the predicate that gives the class of a resource. A semicolon starts another triple with the same subject, and a comma adds another object to the same subject and predicate. Square brackets `[ ]` contain the triples of a blank node. A name such as `rdfs:label` is the short form of an IRI, whose prefix is declared with `@prefix` at the start of the file.

These triples are data, as stored in a knowledge graph. The Turtle file that Hackolade Studio generates contains no data. It declares the classes and the properties that data can use, such as `https://ontology.test/skg/Customer`, and the rules that the data must follow.

## Classes

A class is a set of resources, called its instances, for example all the customers. RDFS declares a class with `rdfs:Class`, and an `rdf:type` triple makes a resource an instance of a class. A resource can be an instance of several classes, for example a company that is both a customer and a supplier.

Hackolade Studio generates one class for each entity in the data model. For the Customer entity, Hackolade Studio generates, among other statements:

```turtle
<https://ontology.test/skg/Customer> a rdfs:Class , owl:Class ;
    rdfs:label "Customer" ;
    rdfs:comment "A person or an organization that buys products from the company." .
```

The IRI of the class is the base IRI, followed by the technical name of the entity, or its business name when it has no technical name. The class is declared both as an RDFS class and as an OWL class (`owl:Class`), for the tools that read [OWL](OWL.md).

## Properties

In RDF, a property is the predicate of a triple. RDFS declares a property with `rdf:Property`. A property can record an attribute or a relationship of a data model:

- when the object of the triple is a literal, the property records a value, such as the name of a customer;
- when the object is another resource, the property links two resources, such as an order and the customer who placed it.

> [!IMPORTANT]
> In a data model, each attribute belongs to its entity. An RDF property, on the other hand, does not belong to a class. It has its own IRI, and any triple can use it.

Two RDFS statements, the domain and the range, describe the resources that the property applies to.

## Domain and range

The *domain* of a property is the class of the subjects of its triples. And the *range* is the class or the data type of its objects. For the `Name` attribute of the Customer entity, Hackolade Studio generates:

```turtle
<https://ontology.test/skg/Customer#name> a rdf:Property , owl:DatatypeProperty , owl:FunctionalProperty ;
    rdfs:label "Name" ;
    rdfs:domain <https://ontology.test/skg/Customer> ;
    rdfs:range xsd:string .
```

The domain is the class of the entity, and the range is the data type of the attribute, or `rdfs:Literal` for some data types such as `date`, as listed in [Data types](<https://hackolade.com/help/Turtle.html#Data%20types>). For a relationship, the domain is the class of the child entity, and the range is the class of the parent entity. For example, the Order entity has a required `Customer number` foreign key that refers to the Customer entity, and Hackolade Studio generates for this relationship:

```turtle
<https://ontology.test/skg/Order#ref-customer_number> a rdf:Property , owl:ObjectProperty , owl:FunctionalProperty ;
    rdfs:domain <https://ontology.test/skg/Order> ;
    rdfs:range  <https://ontology.test/skg/Customer> .
```

An RDFS reasoner, which is a program that computes the facts that follow from the statements, does not reject a resource whose class does not match the domain or the range of a property. It infers the class of the resource instead. If your data uses the `https://ontology.test/skg/Customer#name` property for a supplier, the reasoner does not report an error, and it infers that the supplier is also a customer.

For this reason, Hackolade Studio generates a separate property for each attribute of each entity, even when two entities have attributes with the same name. If the Customer entity and the Supplier entity shared one `name` property, with both classes as domain, a reasoner would infer that every resource with a name is both a customer and a supplier. The IRIs of the properties are described in [Names and IRIs](<https://hackolade.com/help/Turtle.html#Names%20and%20IRIs>).

To check the values of your data, such as their data types, validate the data with the [SHACL](SHACL.md) shapes of the same file.

## Labels and comments

`rdfs:label` gives a resource a name for people, and `rdfs:comment` gives it a description. Ontology editors, data catalogs, and AI assistants generally display the label instead of the IRI. Hackolade Studio generates the business name of the data model, of each entity, and of each attribute as the label, and the description as the comment. The technical name appears in the IRI, and not in the labels.

RDF can attach a language tag to a label, such as `"Client"@fr`. Hackolade Studio generates the labels and the comments without a language tag.

## Class and property hierarchies

`rdfs:subClassOf` states that each instance of a class is also an instance of another class. For example, if the Customer entity were a subtype of a Party entity, this statement would let a reasoner infer that each customer is also a party:

```turtle
<https://ontology.test/skg/Customer> rdfs:subClassOf <https://ontology.test/skg/Party> .
```

`rdfs:subPropertyOf` does the same for properties. Two resources that are linked by the first property are also linked by the second one.

Hackolade Studio does not yet write the link between a subtype and its supertype, as described in [Known limitations](<https://hackolade.com/help/Turtle.html#Known%20limitations>). If your knowledge graph needs it, you may add the `rdfs:subClassOf` statements yourself, for example in a separate Turtle file that you load with the forward-engineered file, so that you keep them when you forward-engineer again.

In the forward-engineered file, `rdfs:subClassOf` also appears on each class, followed by OWL restrictions. An OWL restriction is attached to a class with `rdfs:subClassOf`, to give the class a cardinality or a value constraint, as described in [Restrictions](<https://hackolade.com/help/OWL.html#Restrictions>).

## Mapping from Polyglot to RDFS

The following table lists the RDFS statements that Hackolade Studio generates for each object of your Polyglot data model:

| Polyglot data model | RDFS |
| --- | --- |
| Data model | Label (`rdfs:label`) and comment (`rdfs:comment`) of the ontology |
| Entity | Class (`rdfs:Class`), with a label and a comment |
| Attribute | Property (`rdf:Property`), with a label, a comment, the class of the entity as domain (`rdfs:domain`), and the data type as range (`rdfs:range`) |
| Nested object, array of objects | Class of its own, and a property with that class as range |
| Relationship | Property with the class of the child entity as domain, and the class of the parent entity as range |
| Business name | Label (`rdfs:label`) |
| Technical name | Part of the IRI |
| Description | Comment (`rdfs:comment`) |
| Link between a subtype and its supertype | Not written yet (`rdfs:subClassOf`) |

RDFS cannot state that an attribute is required, that it has one value at most, that a set of attributes identifies an instance, or which values are allowed. Hackolade Studio generates these rules of your Polyglot data model as [OWL](OWL.md) axioms, for reasoners, and as [SHACL](SHACL.md) shapes, for validators. A tool that reads RDFS only sees the classes and the properties of the file, without these rules.
