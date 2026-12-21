---
description: What the OWL axioms mean in the Turtle file that Hackolade Studio forward-engineers from a Polyglot data model, and how reasoners use them.
seoTitle: OWL axioms from a Polyglot data model
---
# Web Ontology Language (OWL)

The [Web Ontology Language](<https://www.w3.org/TR/owl2-syntax/> "target=\"_blank\"") (OWL) is a W3C language for ontologies, built on [RDF Schema (RDFS)](RDFS.md). OWL adds axioms, which are statements with a formal logical meaning. A reasoner is a program that reads an ontology and data, and uses the axioms to infer facts that the data does not state, and to find facts that contradict each other.

When you [forward-engineer a Polyglot data model to Turtle](Turtle.md), Hackolade Studio generates OWL axioms for the number of values of each attribute, the allowed values, the keys, and the kind of each property. Ontology editors such as Protégé, reasoners, and triple stores that support reasoning, such as GraphDB or Stardog, read these axioms. The file uses OWL 2, the current version of OWL, and the W3C [OWL 2 Primer](<https://www.w3.org/TR/owl2-primer/> "target=\"_blank\"") introduces the whole language.

In the examples of this page, the base IRI of the data model is `https://ontology.test/skg/`, and the Customer entity has four attributes:

- the `Customer number` attribute, with the technical name `customer_number`, which is the primary key;
- the `Name` attribute (`name`), which is required, with a maximum length of 200;
- the `Loyalty tier` attribute (`loyalty_tier`), with the allowed values Bronze, Silver, and Gold;
- the `Credit limit` attribute (`credit_limit`), a number with a minimum of 0.

## Reasoning in an open world

OWL reasoners apply the open-world assumption. They treat the data as possibly incomplete, so a fact that the data does not state is unknown rather than false. In a database, a customer who is not in the Customer table does not exist, which is called the closed-world assumption. OWL reasoners also do not assume that two different IRIs identify two different individuals.

With these two assumptions, a reasoner reads the axioms that Hackolade Studio generates for your data model as the following table shows:

| Axiom of the ontology | Data | What a reasoner infers |
| --- | --- | --- |
| Each customer has exactly one customer number | A customer without a customer number | The customer has a customer number that the data does not contain. There is no error. |
| The customer number identifies a customer | Two customer IRIs with the customer number C-1001 | The two IRIs identify the same customer. There is no error, unless the two customers have different names, because each customer has exactly one name. |
| Each customer has exactly one name | A customer with the names "Acme" and "Acme Corporation" | The data is inconsistent, because two different strings cannot be the same value. |
| The loyalty tier of a customer is Bronze, Silver, or Gold | A customer with the loyalty tier "Platinum" | The data is inconsistent. |

A reasoner generally reports that the data is inconsistent as a whole. To get a list of each value that breaks a rule of your data model, including the missing values, validate the data with the [SHACL](SHACL.md) shapes of the same file.

## Classes and properties

OWL gives each class and each property a type, such as class, datatype property, or object property. Hackolade Studio generates these declarations:

- `owl:Class` for each entity, next to `rdfs:Class`;
- `owl:DatatypeProperty` for each attribute whose values are literals, such as strings, numbers, or dates;
- `owl:ObjectProperty` for each relationship, nested object, and array of objects, whose values are other resources.

For example, for the `Name` attribute of the Customer entity, Hackolade Studio generates:

```turtle
<https://ontology.test/skg/Customer#name> a rdf:Property , owl:DatatypeProperty , owl:FunctionalProperty ;
    rdfs:label "Name" ;
    rdfs:domain <https://ontology.test/skg/Customer> ;
    rdfs:range xsd:string .
```

## Property characteristics

OWL can give a property characteristics that apply to all its triples. Hackolade Studio generates two of them:

- `owl:FunctionalProperty` states that a subject has one value at most for the property. Hackolade Studio generates it for each attribute that is not an array, and for each relationship whose foreign key is required.
- `owl:InverseFunctionalProperty` states that a value belongs to one subject at most. Hackolade Studio generates it for each nested object and array of objects, because each nested value belongs to one parent.

## Restrictions

An OWL restriction describes the individuals that meet a condition on one property, for example the individuals that have exactly one customer number. To apply the condition to each instance of a class, the restriction is attached to the class with `rdfs:subClassOf`. For the Customer entity, Hackolade Studio generates:

```turtle
<https://ontology.test/skg/Customer> a rdfs:Class , owl:Class ;
    rdfs:label "Customer" ;
    rdfs:comment "A person or an organization that buys products from the company." ;
    owl:hasKey ( <https://ontology.test/skg/Customer#customer_number> ) ;
    rdfs:subClassOf
        [ a owl:Restriction ; owl:onProperty <https://ontology.test/skg/Customer#customer_number> ; owl:cardinality "1"^^xsd:nonNegativeInteger ] ,
        [ a owl:Restriction ; owl:onProperty <https://ontology.test/skg/Customer#name> ; owl:cardinality "1"^^xsd:nonNegativeInteger ] ,
        [
            a owl:Restriction ;
            owl:onProperty <https://ontology.test/skg/Customer#name> ;
            owl:allValuesFrom [
                a rdfs:Datatype ;
                owl:onDatatype xsd:string ;
                owl:withRestrictions (
                    [ xsd:maxLength "200"^^xsd:nonNegativeInteger ]
                )
            ]
        ] ,
        [ a owl:Restriction ; owl:onProperty <https://ontology.test/skg/Customer#loyalty_tier> ; owl:maxCardinality "1"^^xsd:nonNegativeInteger ] ,
        [
            a owl:Restriction ;
            owl:onProperty <https://ontology.test/skg/Customer#loyalty_tier> ;
            owl:allValuesFrom [
                a rdfs:Datatype ;
                owl:oneOf (
                    "Bronze"^^xsd:string
                    "Silver"^^xsd:string
                    "Gold"^^xsd:string
                )
            ]
        ] ,
        [ a owl:Restriction ; owl:onProperty <https://ontology.test/skg/Customer#credit_limit> ; owl:maxCardinality "1"^^xsd:nonNegativeInteger ] ,
        [
            a owl:Restriction ;
            owl:onProperty <https://ontology.test/skg/Customer#credit_limit> ;
            owl:allValuesFrom [
                a rdfs:Datatype ;
                owl:onDatatype xsd:decimal ;
                owl:withRestrictions (
                    [ xsd:minInclusive "0"^^xsd:decimal ]
                )
            ]
        ] .
```

The restrictions of the Customer class state that:

- each customer has exactly one customer number (`owl:cardinality 1`), because the `Customer number` attribute is the primary key;
- each customer has exactly one name, and every name is a string of 200 characters at most (`owl:allValuesFrom`, with the `xsd:maxLength` facet);
- each customer has one loyalty tier at most (`owl:maxCardinality 1`), and every loyalty tier is Bronze, Silver, or Gold (`owl:oneOf`);
- each customer has one credit limit at most, and every credit limit is a decimal number of 0 or more (`xsd:minInclusive`).

The cardinality restriction depends on the attribute:

| Polyglot attribute | OWL restriction |
| --- | --- |
| Required scalar attribute, primary key | Exactly one value (`owl:cardinality 1`) |
| Required array | At least one value (`owl:minCardinality 1`) |
| Optional scalar attribute | One value at most (`owl:maxCardinality 1`) |
| Optional array | No cardinality restriction |

A data type with constraints, such as a string of 200 characters at most, is written with `owl:onDatatype` and `owl:withRestrictions`, using the facets of XML Schema: `xsd:minLength`, `xsd:maxLength`, `xsd:pattern`, `xsd:minInclusive`, `xsd:maxInclusive`, `xsd:minExclusive`, and `xsd:maxExclusive`. Hackolade Studio generates the `xsd:pattern` facet only when XML Schema can express the regular expression of the attribute exactly. The [SHACL](SHACL.md) shapes always keep the pattern.

## Keys

`owl:hasKey` lists the properties whose values identify an individual of a class. Hackolade Studio generates one `owl:hasKey` axiom for each primary key and each unique key of the entity, simple or composite, as in the `owl:hasKey ( <https://ontology.test/skg/Customer#customer_number> )` line of the example above.

A reasoner uses a key to infer that two named individuals with the same key values are the same individual. For example, if two IRIs of your data have the customer number C-1001, a reasoner infers that they identify the same customer. A reasoner does not report duplicate key values. To find duplicates, Hackolade Studio generates a key check in the SHACL shapes, as described in [Keys](<https://hackolade.com/help/SHACL.html#Keys>).

## Ontology header

The file starts with the ontology itself, a resource of type `owl:Ontology` whose IRI is the base IRI of the data model. Hackolade Studio generates the name of the data model as its label, the description of the data model as its comment, and the version of the data model as `owl:versionInfo`:

```turtle
<https://ontology.test/skg/> a owl:Ontology ;
    rdfs:label "Sales" ;
    rdfs:comment "Customers, orders, and products of the company." ;
    owl:versionInfo "1.0" ;
    sh:declare
        [ sh:prefix "db" ; sh:namespace "https://ontology.test/skg/"^^xsd:anyURI ] ,
        [ sh:prefix "Customer" ; sh:namespace "https://ontology.test/skg/Customer#"^^xsd:anyURI ] ,
        [ sh:prefix "Order" ; sh:namespace "https://ontology.test/skg/Order#"^^xsd:anyURI ] .
```

The `sh:declare` statements belong to SHACL. They declare the prefixes that the key checks of the [SHACL](<https://hackolade.com/help/SHACL.html#Keys>) shapes use.

## OWL 2 DL and profiles

The OWL axioms of the file use only the constructs of [OWL 2 DL](<https://www.w3.org/TR/owl2-overview/> "target=\"_blank\""), the subset of OWL 2 that most OWL reasoners support. The SHACL shapes of the same file are not OWL axioms. OWL 2 DL accepts only some data types, and `xsd:date`, `xsd:time`, and `rdf:JSON` are not among them. For an attribute with one of these data types, the range of the property is `rdfs:Literal`, which accepts any literal value. The SHACL shapes keep the precise data type. All the data types are listed in [Data types](<https://hackolade.com/help/Turtle.html#Data%20types>).

The [OWL 2 profiles](<https://www.w3.org/TR/owl2-profiles/> "target=\"_blank\"") EL, QL, and RL are smaller subsets of OWL 2 DL, each designed to make reasoning faster for one kind of use. The file does not target a specific profile, so a reasoner built for one profile handles the axioms outside its profile in its own way, which differs from one reasoner to another. For example, OWL 2 RL, which rule-based triple stores often implement, supports `owl:hasKey`, `owl:FunctionalProperty`, and `owl:maxCardinality 1`, but not `owl:cardinality`, `owl:minCardinality`, or the facets and allowed values of a data type.

## Mapping from Polyglot to OWL

The following table lists the OWL axioms that Hackolade Studio generates for each object of your Polyglot data model:

<table>
<colgroup><col style="width:26%"><col style="width:74%"></colgroup>
<thead>
<tr>
<th>Polyglot data model</th>
<th>OWL</th>
</tr>
</thead>
<tbody>
<tr>
<td>Data model</td>
<td>Ontology (<code>owl:Ontology</code>), with its version (<code>owl:versionInfo</code>)</td>
</tr>
<tr>
<td>Entity</td>
<td>Class (<code>owl:Class</code>)</td>
</tr>
<tr>
<td>Scalar attribute</td>
<td>Datatype property (<code>owl:DatatypeProperty</code>), functional (<code>owl:FunctionalProperty</code>), with one value at most (<code>owl:maxCardinality 1</code>)</td>
</tr>
<tr>
<td>Required attribute</td>
<td>Exactly one value (<code>owl:cardinality 1</code>), or at least one for an array (<code>owl:minCardinality 1</code>)</td>
</tr>
<tr>
<td>Array of scalar values</td>
<td>Datatype property, with no maximum</td>
</tr>
<tr>
<td>Several data types</td>
<td>Union of the data types (<code>owl:unionOf</code>)</td>
</tr>
<tr>
<td>Enum</td>
<td>Allowed values (<code>owl:oneOf</code>)</td>
</tr>
<tr>
<td>Pattern, length, numeric range</td>
<td>Facets of the data type (<code>xsd:pattern</code>, <code>xsd:minLength</code>, <code>xsd:maxLength</code>, <code>xsd:minInclusive</code>, <code>xsd:maxInclusive</code>, <code>xsd:minExclusive</code>, <code>xsd:maxExclusive</code>)</td>
</tr>
<tr>
<td>Primary key, unique key</td>
<td>Key (<code>owl:hasKey</code>)</td>
</tr>
<tr>
<td>Nested object, array of objects</td>
<td>Class of its own, linked by an object property (<code>owl:ObjectProperty</code>, <code>owl:InverseFunctionalProperty</code>)</td>
</tr>
<tr>
<td>Relationship</td>
<td>Object property from the child entity to the parent entity (<code>owl:ObjectProperty</code>), functional when the foreign key is required, with a cardinality restriction on the class of the child entity</td>
</tr>
<tr>
<td>Scalar model definition</td>
<td>Data type (<code>rdfs:Datatype</code>), defined with <code>owl:equivalentClass</code></td>
</tr>
</tbody>
</table>

## Known limitations

OWL can express much more than a Polyglot data model records. Hackolade Studio does not yet generate the following axioms:

- equivalent classes and properties between your ontology and another one (`owl:equivalentClass`, `owl:equivalentProperty`), which state that two names have the same meaning;
- disjoint classes (`owl:disjointWith`), which state that no individual can belong to both classes;
- classes defined as the union, the intersection, or the complement of other classes;
- symmetric, transitive, and reflexive properties;
- the inverse of a relationship (`owl:inverseOf`), which is not written yet;
- the link between a subtype and its supertype (`rdfs:subClassOf`), which is not written yet, as described in [Known limitations](<https://hackolade.com/help/Turtle.html#Known%20limitations>).

Hackolade Studio uses `owl:equivalentClass` only to define the data type of each scalar model definition. If your ontology needs the axioms of the list above, you may add them yourself, for example in a separate Turtle file that you load with the forward-engineered file, so that you keep them when you forward-engineer again.
