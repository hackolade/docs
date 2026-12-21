---
description: Forward-engineer a Polyglot data model to a Turtle file with RDFS, OWL and SHACL, to publish it as an ontology for a knowledge graph.
seoTitle: Turtle ontology and shapes from a Polyglot data model
image: lib/Turtle forward-engineering menu.png
---
# Turtle ontology and shapes

In Hackolade Studio, forward-engineering turns a data model into files that other tools can use, such as a JSON Schema, an Excel file, a dbt artifact, or an xDBML file.

Turtle forward-engineering produces an ontology and its validation shapes, the files of the semantic web.  In effect, we allow data modelers to create RDFS, OWL, and SHACL syntax, without having to understand the intricacies of those complex specifications.

A Polyglot data model already contains the business meaning of your data: entities, attributes, descriptions, keys, relationships, constraints, etc. With this new feature, introduced with v9.1.0 (available in **Tools > Forward-Engineer > Turtle Ontology and Shapes...)**, Hackolade Studio can export that meaning in a `.ttl` file that can be read by triple stores (a.k.a. Semantic Knowledge Graph databases or RDF triples stores), ontology editors, data catalogs, and AI assistants, for example to publish your data model as the schema of a knowledge graph.

> [!TIP]
> Make sure to read the [Ontology](Ontology.md) page to understand the subtle difference between a data model, an ontology, and a knowledge graph.

> [!IMPORTANT]
> Turtle forward-engineering currently works in Polyglot data models only.

The file has two parts:

- **The ontology**, according to [RDFS](<https://www.w3.org/TR/rdf-schema/> "target=\"_blank\"") and [OWL](<https://www.w3.org/TR/owl2-syntax/> "target=\"_blank\"") syntax. RDFS names the classes and the properties. Each entity becomes a class, each attribute a property, with a label, a description, the class it belongs to, and its data type. OWL adds axioms with a formal meaning that a reasoner can use, for example that a property has one value at most, that a set of properties identifies an individual, or that an employee works for exactly one organization.
- **The shapes**, in [SHACL](<https://www.w3.org/TR/shacl/> "target=\"_blank\"") syntax. Each entity has a shape that describes what valid data looks like: required values, data types, patterns, lists of values, lengths and ranges. A SHACL validator checks your data against these shapes and reports what does not match, for example an employee without a hire date.

Both parts are in one [Turtle](<https://www.w3.org/TR/turtle/> "target=\"_blank\"") file. Turtle is a text format for RDF, where every statement is a triple made of a subject, a predicate, and an object. Ontology editors and SHACL validators read the same file.

The file describes the structure only. It contains no data, and it does not specify where the data is stored.

> [!NOTE]
> The ontology uses [OWL 2 DL](<https://www.w3.org/TR/owl2-overview/> "target=\"_blank\"") to express your Polyglot data model. The [OWL 2 profiles](<https://www.w3.org/TR/owl2-profiles/> "target=\"_blank\"") EL, QL, and RL are subsets of OWL 2 DL, each designed to make reasoning faster for one kind of use. The ontology does not target a specific profile, so it holds more than a profile uses. A reasoner built for one profile handles the rest in its own way, which differs from one reasoner to another.

## Set the base IRI

In RDF, every class and every property has a global identifier, an IRI ([Internationalized Resource Identifier](<https://www.w3.org/TR/2014/REC-rdf11-concepts-20140225/#dfn-iri> "target=\"_blank\""), often called a URI in RDF tools). Hackolade Studio builds each IRI from the **Base IRI** of the data model (the namespace of your ontology), followed by the name of the object.

Select the data model, and in the Properties Pane, enter its **Base IRI**, for example `https://ontology.test/skg/`. We recommend an address that your organization controls and that will not change, because other ontologies and knowledge graphs refer to the IRIs.

The *base* IRI must end with `/` and must **not** contain `#`.

> [!NOTE]
> A *full* IRI can contain only one `#`. In the IRI of each property, Hackolade Studio uses that `#` to separate the entity from the attribute, as the W3C [Direct Mapping](<https://www.w3.org/TR/rdb-direct-mapping/> "target=\"_blank\"") does between a table and its column, for example `https://ontology.test/skg/Employee#hire_date`. That is why the base IRI must not contain a `#`.

Until you set a base IRI, Hackolade Studio uses by default `urn:uuid:<data model GUID>/`.

> [!NOTE]
> The base IRI is a property of the data model, stored in the data model file. It applies to every Turtle file that you forward-engineer from this data model. Each data model should have its own base IRI. To reuse the same address in another data model, enter it in the Properties Pane of that data model.

## Forward-engineer to Turtle

Open a Polyglot data model, then go to **Tools > Forward-Engineer > Turtle Ontology and Shapes...**. The menu item currently appears only when the target of the data model is Polyglot.

![Tools > Forward-Engineer menu with the Turtle Ontology and Shapes... item highlighted](<lib/Turtle forward-engineering menu.png>)

1. In the **Objects selection** dialog, choose the entities to forward-engineer.
2. In the **Level** drop-down list, at the bottom left of the dialog, choose **Model** to write one file for the whole selection. Choose **Container** to write one file per container instead.
3. Click **Submit**.
4. Choose the folder and the name of the file.

![Objects selection dialog with the Party entities selected, Level set to Model and the base IRI of the data model](<lib/Turtle forward-engineering objects selection.png>)

> [!NOTE]
> Next to **Level**, the dialog shows the base IRI of the data model, as a reminder. To change it, cancel and set the **Base IRI** in the Properties Pane of the data model.

## Mapping from Polyglot to Turtle

Each entity of the selection becomes a class, and each of its attributes a property of that class. In this example, the Employee entity has a required `Hire date` attribute of type `date`, with the technical name `hire_date`, and the base IRI of the data model is `https://ontology.test/skg/`:

![Employee entity with its Hire date attribute selected, and the attribute properties: technical name hire_date, type date, required](<lib/Turtle Employee hire date attribute.png>)

A technical name is optional in a Polyglot data model. When an attribute has no technical name, then the IRI uses its business name, as described in [Names and IRIs](<https://hackolade.com/help/Turtle.html#Names%20and%20IRIs>).

As part of the full Hackolade Studio generates this snippet:

```turtle
<https://ontology.test/skg/Employee> a rdfs:Class , owl:Class ;
    rdfs:label "Employee" ;
    rdfs:comment "A person who works for an organization under an employment contract." .

<https://ontology.test/skg/Employee#hire_date> a rdf:Property , owl:DatatypeProperty , owl:FunctionalProperty ;
    rdfs:label "Hire date" ;
    rdfs:domain <https://ontology.test/skg/Employee> ;
    rdfs:range rdfs:Literal .

<https://ontology.test/skg/shapes/Employee> a sh:NodeShape ;
    sh:targetClass <https://ontology.test/skg/Employee> ;
    sh:nodeKind sh:IRI ;
    sh:property [
        sh:path <https://ontology.test/skg/Employee#hire_date> ;
        sh:datatype xsd:date ;
        sh:maxCount 1 ;
        sh:minCount 1
    ] .
```

The OWL range of `Hire date` is `rdfs:Literal`, and the shape keeps `xsd:date`, as explained in [Data types](<https://hackolade.com/help/Turtle.html#Data%20types>). The full file would also contain the required attribute as an OWL cardinality restriction on the Employee class.

The following table lists what Hackolade Studio generates for each object of your Polyglot data model:

| Polyglot data model | RDFS and OWL | SHACL |
| --- | --- | --- |
| Data model | Ontology (`owl:Ontology`): name as label, description as comment, version (`owl:versionInfo`) | Prefixes for the key checks (`sh:declare`) |
| Entity | Class (`owl:Class`): business name as label, description as comment | Node shape on the class (`sh:targetClass`); each instance is an IRI (`sh:nodeKind sh:IRI`) |
| Attribute | Datatype property (`owl:DatatypeProperty`): the class as domain, the data type as range | Property shape with the data type (`sh:datatype`) |
| Business and technical names | Business name as label (`rdfs:label`); technical name, or business name, in the IRI | Not applicable |
| Required | Exactly one value (`owl:cardinality 1`), or at least one for an array (`owl:minCardinality 1`) | At least one value (`sh:minCount 1`) |
| Scalar attribute | At most one value (`owl:FunctionalProperty`, `owl:maxCardinality 1`) | At most one value (`sh:maxCount 1`) |
| Array of scalar values | One value per item, with the data type of the items | No maximum |
| Several data types | Union of the data types (`owl:unionOf`) | One of the data types (`sh:or`) |
| Enum | Allowed values (`owl:oneOf`) | Allowed values (`sh:in`) |
| Pattern | Pattern facet (`xsd:pattern`), only when XSD can express the regular expression exactly | Pattern (`sh:pattern`), with the flags `s`, `m` and `i` (`sh:flags`) |
| Length | Length facets (`xsd:minLength`, `xsd:maxLength`) | Length (`sh:minLength`, `sh:maxLength`) |
| Numeric range | Value facets (`xsd:minInclusive`, `xsd:maxInclusive`, or their exclusive forms) | Value range (`sh:minInclusive`, `sh:maxInclusive`, or their exclusive forms) |
| Primary key, unique key | Key (`owl:hasKey`); a primary key is also required | Duplicate check in SHACL-SPARQL (`sh:sparql`); a primary key is also required |
| Nested object, array of objects | Class of its own, linked by an object property (`owl:ObjectProperty`) | Node shape; each value is a blank node with one parent (`sh:nodeKind sh:BlankNode`) |
| Relationship | Object property from the child entity to the parent entity, its inverse, verbs, roles and cardinalities on both sides | Class of the parent (`sh:class`) and counts on both sides |

Enum, pattern, length and numeric range are written in an `owl:allValuesFrom` restriction on the class, and the cardinalities in `rdfs:subClassOf` restrictions.

> [!NOTE]
> Containers have no equivalent in an ontology. If you choose to set the level to **Container** in the Object Selection dialog, then you will get one file per container, each with its classes.

### Data types

Each attribute gets the XSD data type of its Polyglot data type, as the range of its property in the ontology and as `sh:datatype` in its shape:

| Polyglot data type | Data type in the file |
| --- | --- |
| `varchar`, `nvarchar`, `enum`, `uuid`, `timeuuid` | `xsd:string` |
| `number` | `xsd:decimal` |
| `integer` | `xsd:integer`, or by mode: `xsd:byte`, `xsd:short`, `xsd:int`, `xsd:long`, and `xsd:boolean` for `bit` |
| `float` | `xsd:float`, or `xsd:double` for the `float8` mode |
| `double` | `xsd:double`, or `xsd:float` for the `real` mode |
| `boolean` | `xsd:boolean` |
| `date`, `time` | `xsd:date`, `xsd:time` in the shapes; `rdfs:Literal` in the ontology |
| Timestamps | `xsd:dateTime` without time zone, `xsd:dateTimeStamp` with time zone |
| `binary` | `xsd:base64Binary` |
| `blob` | `xsd:base64Binary`, or `xsd:string` for the text modes and `rdf:XMLLiteral` for the `xml` mode |
| `json`, `variant` | `rdf:JSON` in the shapes; `rdfs:Literal` in the ontology |
| Array, list, set, vector, tuple | The data type of its first item |
| Several data types | `owl:unionOf` in the ontology; `sh:or` in the shapes |
| Choice (`allOf`, `anyOf`, `oneOf`, `not`) | The data types of the first subschema only, as described in [Known limitations](<https://hackolade.com/help/Turtle.html#Known%20limitations>) |
| Any other type, such as `null` | No data type: any value is valid |

`xsd:date`, `xsd:time` and `rdf:JSON` are not OWL 2 DL data types. The ontology uses `rdfs:Literal` for them, and the shapes keep the precise data type, so a SHACL validator can still check the values.

### Names and IRIs

The IRIs follow the W3C [Direct Mapping](<https://www.w3.org/TR/rdb-direct-mapping/#definition> "target=\"_blank\""), with an entity in place of a table and an attribute in place of a column. The IRI of a class is the base IRI followed by the technical name of the entity, or its business name when it has no technical name, for example `https://ontology.test/skg/Employee`. The IRI of a property adds the name of the attribute after a `#`, with the same rule, for example `https://ontology.test/skg/Employee#hire_date`. Direct Mapping has no nested columns, so for a nested attribute, Hackolade Studio adds its path, with `/` between the levels, for example `https://ontology.test/skg/Employee/home_address#city`. Spaces, accented letters and other special characters in a name are [percent-encoded](<https://en.wikipedia.org/wiki/Percent-encoding> "target=\"_blank\"") in the IRI, so a space becomes `%20` and `é` becomes `%C3%A9`.

Each entity has its own properties, even when two entities have an attribute with the same name. The `Party identifier` attribute of the Party entity and the `Party identifier` attribute of the Address entity become two properties, so that a reasoner does not infer that an address is a party.

### Primary keys and unique keys

In OWL, `owl:hasKey` lets a reasoner conclude that two named individuals with the same key values are the same individual; it never reports duplicates. To check that a key is unique in the data, Hackolade Studio adds a SHACL-SPARQL constraint for each primary key and unique key, single or composite, that reports two individuals with the same key values.

> [!NOTE]
> [SHACL-SPARQL](<https://www.w3.org/2014/data-shapes/wiki/Shacl-sparql.html> "target=\"_blank\"") is an optional part of the SHACL specification, and not every SHACL validator supports it. With a validator that runs SHACL Core only, the uniqueness of keys is **not** checked.

### Relationships

A relationship becomes an object property from the child entity to its parent entity. In this example, an organization employs employees, and the `Organization identifier` attribute of the Employee entity is the foreign key. The relationship has its roles, verbs, and cardinalities in the Properties Pane:

![Organization to Employee relationship with its roles, verbs and cardinalities in the Properties Pane](<lib/Turtle forward-engineering relationship properties.png>)

For this relationship, Hackolade Studio generates:

- an object property `https://ontology.test/skg/Employee#ref-organization_identifier`, with the Employee class as domain and the Organization class as range;
- the cardinality on the child side: exactly one organization per employee when the foreign key attribute is required, at most one otherwise;
- the inverse property, from the Organization class to the Employee class, with the cardinality on the parent side, which is `0..n` here, that is any number of employees per organization;
- the verbs of the relationship (*employs*, *is employed by*), its roles (*employer*, *employee*) and its description, as labels and annotations of the two properties;
- the SHACL statements that check the class of the parent entity and the counts on both sides.

In the Turtle file, Hackolade Studio generates these statements for this relationship:

```turtle
<https://ontology.test/skg/Employee#ref-organization_identifier> a rdf:Property , owl:ObjectProperty , owl:FunctionalProperty ;
    rdfs:label "is employed by" ;
    skos:altLabel "employer" ;
    rdfs:comment "REL-04 Identifies the organization employing an employee. An organization may employ multiple employees, while each employee belongs to one employing organization." ;
    rdfs:domain <https://ontology.test/skg/Employee> ;
    rdfs:range  <https://ontology.test/skg/Organization> .

<https://ontology.test/skg/Employee> rdfs:subClassOf [ a owl:Restriction ;
    owl:onProperty <https://ontology.test/skg/Employee#ref-organization_identifier> ;
    owl:cardinality "1"^^xsd:nonNegativeInteger ] .

# The cardinality 0..n on the parent side sets no limit, so the file has no restriction
# on the inverse property and no count in the Organization shape.
<https://ontology.test/skg/Organization#inverse-Employee-ref-organization_identifier> a rdf:Property , owl:ObjectProperty ;
    owl:inverseOf <https://ontology.test/skg/Employee#ref-organization_identifier> ;
    rdfs:label "employs" ;
    skos:altLabel "employee" ;
    rdfs:comment "REL-04 Identifies the organization employing an employee. An organization may employ multiple employees, while each employee belongs to one employing organization." ;
    rdfs:domain <https://ontology.test/skg/Organization> ;
    rdfs:range  <https://ontology.test/skg/Employee> .

<https://ontology.test/skg/shapes/Employee> a sh:NodeShape ;
    sh:targetClass <https://ontology.test/skg/Employee> ;
    sh:property [
        sh:path <https://ontology.test/skg/Employee#ref-organization_identifier> ;
        sh:class <https://ontology.test/skg/Organization> ;
        sh:maxCount 1 ;
        sh:minCount 1
    ] .
```

The `Organization identifier` attribute itself is also written as a datatype property of the Employee class, with its data type.

## Known limitations

Hackolade Studio does not yet forward-engineer the following parts of a Polyglot data model:

- **Subtypes.** Hackolade Studio generates each entity of a supertype and subtype group as a class, the supertype included, but it does not write the link between a subtype and its supertype yet. A reasoner would not be able to infer that an Employee is also a Person and a Party, and the Employee class would not have the attributes of the Party entity, such as `Name` or `Email`.
- **Choices.** The JSON Schema choices (`allOf`, `anyOf`, `oneOf`, `not`) are not supported yet. For each choice, Hackolade Studio forward-engineers only the first subschema, and generates its attributes as ordinary attributes of the entity, in the ontology and in the shapes. The other subschemas are ignored, and a warning in the progress dialog alerts about the choices concerned.
- **Constraints on array items.** The constraints on the items of an array of scalar values, such as an enum or a pattern, are not generated yet.
