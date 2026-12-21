---
description: What the SHACL shapes check in the Turtle file that Hackolade Studio forward-engineers from a Polyglot data model, and how to validate data with them.
seoTitle: SHACL shapes to validate RDF data
---
# Shapes Constraint Language (SHACL)

The [Shapes Constraint Language](<https://www.w3.org/TR/shacl/> "target=\"_blank\"") (SHACL) is a W3C language that describes the structure that RDF data must have, so that a program can validate the data. A SHACL validator reads shapes and data, and returns a validation report that lists each problem, with the resource, the property, the value when there is one, and the rule concerned.

When you [forward-engineer a Polyglot data model to Turtle](Turtle.md), Hackolade Studio generates a shape for each entity, with the required attributes, data types, lengths, patterns, allowed values, numeric ranges, and keys of your data model. You can then check the data of a knowledge graph against your data model, before or after you load it into a triple store. The W3C [SHACL specification](<https://www.w3.org/TR/shacl/> "target=\"_blank\"") describes the whole language.

In the examples of this page, the base IRI of the data model is `https://ontology.test/skg/`, and the Customer entity has four attributes:

- the `Customer number` attribute, with the technical name `customer_number`, which is the primary key;
- the `Name` attribute (`name`), which is required, with a maximum length of 200;
- the `Loyalty tier` attribute (`loyalty_tier`), with the allowed values Bronze, Silver, and Gold;
- the `Credit limit` attribute (`credit_limit`), a number with a minimum of 0.

## Validation in a closed world

A SHACL validator checks the data as it is, which is called the closed-world assumption. A value that is missing from the data is reported as missing, and two IRIs are two different resources. With the shapes of the Customer entity, a validator reports a customer without a customer number, and a customer with two names. The validator does not change your data, and it does not infer new facts.

The [OWL](OWL.md) axioms of the same file describe the same rules for reasoners, which do not treat a missing value as an error, as described in [Reasoning in an open world](<https://hackolade.com/help/OWL.html#Reasoning%20in%20an%20open%20world>). The Turtle file contains both the OWL axioms and the SHACL shapes, so that reasoners and validators each use the part that they support.

## Node shapes and targets

A node shape (`sh:NodeShape`) groups the rules for a set of resources, called its focus nodes. The target of the shape selects these resources, and `sh:targetClass` selects each instance of a class. Hackolade Studio generates one node shape for each entity, with the class of the entity as target. The IRI of the shape is the base IRI, followed by `shapes/` and the name of the entity. For the Customer entity, Hackolade Studio generates this node shape, shown here without its key check:

```turtle
<https://ontology.test/skg/shapes/Customer> a sh:NodeShape ;
    sh:targetClass <https://ontology.test/skg/Customer> ;
    sh:nodeKind sh:IRI ;
    sh:property
        [
            sh:path <https://ontology.test/skg/Customer#customer_number> ;
            sh:datatype xsd:string ;
            sh:maxCount 1 ;
            sh:minCount 1
        ] ,
        [
            sh:path <https://ontology.test/skg/Customer#name> ;
            sh:datatype xsd:string ;
            sh:maxLength 200 ;
            sh:maxCount 1 ;
            sh:minCount 1
        ] ,
        [
            sh:path <https://ontology.test/skg/Customer#loyalty_tier> ;
            sh:datatype xsd:string ;
            sh:in ( "Bronze" "Silver" "Gold" ) ;
            sh:maxCount 1
        ] ,
        [
            sh:path <https://ontology.test/skg/Customer#credit_limit> ;
            sh:datatype xsd:decimal ;
            sh:minInclusive 0 ;
            sh:maxCount 1
        ] .
```

`sh:nodeKind sh:IRI` requires each customer to be identified by an IRI, and not by a blank node, which is a resource without a global identifier.

The shape applies to the resources that your data declares as customers with an `rdf:type` triple, such as `<https://data.test/customer/C-1001> a <https://ontology.test/skg/Customer>`. It also applies to the instances of a subclass of the Customer class, when your data contains the `rdfs:subClassOf` statement. A validator does not check a resource that has no such triple.

## Property shapes

Each `sh:property` of the node shape holds a property shape. Its `sh:path` gives the property, and its other statements give the rules for the values of that property. With the shape above, a validator checks that each customer has:

- exactly one customer number, which is a string (`sh:minCount 1`, `sh:maxCount 1`, and `sh:datatype xsd:string`);
- exactly one name, which is a string of 200 characters at most (`sh:maxLength 200`);
- one loyalty tier at most, with the value Bronze, Silver, or Gold (`sh:in`);
- one credit limit at most, which is a decimal number of 0 or more (`sh:minInclusive 0`).

`sh:datatype` compares the data type of each value exactly. In Turtle, the value `5000` has the data type `xsd:integer`, so a validator reports it for the `Credit limit` attribute, whose data type is `xsd:decimal`. Write `5000.0` or `"5000"^^xsd:decimal` instead.

For a nested object or an array of objects, Hackolade Studio generates a node shape without a target, and the property shape of the attribute refers to it with `sh:node`. Each value must be a blank node (`sh:nodeKind sh:BlankNode`) that belongs to one parent only.

Hackolade Studio does not generate a property shape for a relationship yet. The foreign key attribute, such as the `Customer number` attribute of the Order entity, is checked like any other attribute, but a validator does not check the link from an order to a customer.

Hackolade Studio does not set a severity (`sh:severity`) in the shapes, so each problem that a validator finds has the default severity, `sh:Violation`.

## Keys

SHACL Core, the main part of SHACL, has no direct rule for unique values, and no rule for a composite key. To check the primary keys and the unique keys of your data model, Hackolade Studio generates SHACL-SPARQL constraints, which are SPARQL queries that the validator runs on the data. For the primary key of the Customer entity, the node shape also contains:

```turtle
    sh:sparql
        [
            a sh:SPARQLConstraint ;
            sh:prefixes <https://ontology.test/skg/> ;
            sh:message "Duplicate primary key (customer_number) in Customer" ;
            sh:select """
                SELECT $this ?value WHERE {
                    $this
                        Customer:customer_number ?value .
                    ?other a db:Customer ;
                        Customer:customer_number ?value .
                    FILTER (?other != $this)
                }"""
        ] .
```

The query looks for another customer with the same customer number, and the validator reports each customer that the query returns, with the message of the constraint. The query uses the prefixes `Customer` and `db`. They are declared with `sh:declare` at the start of the file, on the ontology, and `sh:prefixes` gives the IRI of the ontology.

> [!NOTE]
> [SHACL-SPARQL](<https://www.w3.org/TR/shacl/#sparql-constraints> "target=\"_blank\"") is an optional part of the SHACL specification, and not every SHACL validator supports it. With a validator that runs SHACL Core only, the uniqueness of keys is **not** checked.

## Validate data

A SHACL validator has two inputs: the shapes graph and the data graph. Give it the forward-engineered file as the shapes graph, and your data as the data graph. Validators are available as libraries, such as pySHACL for Python, or Apache Jena and TopBraid SHACL for Java. Many triple stores, such as GraphDB and Stardog, also validate the data that you load against SHACL shapes.

For example, the following data describes a customer without a name, and with the loyalty tier Platinum:

```turtle
<https://data.test/customer/C-1001> a <https://ontology.test/skg/Customer> ;
    <https://ontology.test/skg/Customer#customer_number> "C-1001" ;
    <https://ontology.test/skg/Customer#loyalty_tier> "Platinum" .
```

The validator returns a report with one result for each problem. The SHACL specification defines the structure of the report, and each validator adds its own messages. The report looks like the following, shortened here:

```turtle
[] a sh:ValidationReport ;
    sh:conforms false ;
    sh:result
        [
            a sh:ValidationResult ;
            sh:focusNode <https://data.test/customer/C-1001> ;
            sh:resultPath <https://ontology.test/skg/Customer#name> ;
            sh:resultSeverity sh:Violation ;
            sh:sourceConstraintComponent sh:MinCountConstraintComponent
        ] ,
        [
            a sh:ValidationResult ;
            sh:focusNode <https://data.test/customer/C-1001> ;
            sh:resultPath <https://ontology.test/skg/Customer#loyalty_tier> ;
            sh:value "Platinum" ;
            sh:resultSeverity sh:Violation ;
            sh:sourceConstraintComponent sh:InConstraintComponent
        ] .
```

`sh:conforms false` means that the data does not conform to the shapes. Each result gives the resource concerned (`sh:focusNode`), the property (`sh:resultPath`), the value when there is one (`sh:value`), and the rule that the value breaks (`sh:sourceConstraintComponent`). Here, the first result reports the missing name, and the second one reports a loyalty tier that is not in the allowed values.

## Mapping from Polyglot to SHACL

The following table lists the SHACL statements that Hackolade Studio generates for each object of your Polyglot data model:

| Polyglot data model | SHACL |
| --- | --- |
| Data model | Prefixes for the key checks (`sh:declare`) |
| Entity | Node shape on the class (`sh:targetClass`); each instance is an IRI (`sh:nodeKind sh:IRI`) |
| Attribute | Property shape (`sh:property`) with the property (`sh:path`) and the data type (`sh:datatype`) |
| Required, primary key | At least one value (`sh:minCount 1`) |
| Scalar attribute | At most one value (`sh:maxCount 1`) |
| Array of scalar values | No maximum |
| Several data types | One of the data types (`sh:or`) |
| Enum | Allowed values (`sh:in`) |
| Pattern | Pattern (`sh:pattern`), with the flags `s`, `m`, and `i` (`sh:flags`) |
| Length | Length (`sh:minLength`, `sh:maxLength`) |
| Numeric range | Value range (`sh:minInclusive`, `sh:maxInclusive`, or their exclusive forms) |
| Primary key, unique key | Duplicate check in SHACL-SPARQL (`sh:sparql`) |
| Nested object, array of objects | Node shape without a target (`sh:node`); each value is a blank node with one parent (`sh:nodeKind sh:BlankNode`) |
| Relationship | Not written yet |

## Known limitations

The shapes have the following limits:

- Hackolade Studio does not close the shapes with `sh:closed`, so a validator does not report a property that your data model does not have, such as a property from another ontology.
- The shapes do not check relationships yet, so a validator does not report an order linked to a resource that is not a customer, or to two customers.
- For a JSON Schema choice (`allOf`, `anyOf`, `oneOf`, `not`), Hackolade Studio generates only the first subschema, as described in [Known limitations](<https://hackolade.com/help/Turtle.html#Known%20limitations>).
