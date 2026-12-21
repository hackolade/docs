---
description: "Polymorphism in JSON and NoSQL data: choices, multiple data types and complex types, and how Hackolade Studio models them."
seoTitle: What is polymorphism in JSON data models?
image: lib/Polymorphism.png
---
# What is polymorphism?

Polymorphism in data modeling refers to the ability of data instances within the same collection or dataset to conform to different schemas or structural variations. In MongoDB, for example, documents within a single collection may have different fields, data types, or nested structures. These variations may represent different business subtypes, alternative representations of the same concept, or successive [versions of a schema](Schemaversioning.md) coexisting as applications evolve. Data polymorphism provides flexibility while introducing the need to explicitly model, document, validate, and govern the different structural variations.

> [!NOTE]
> In relational modeling, polymorphism is achieved through supertype-subtypes and [inheritance strategies](Inheritancestrategies.md).

## Choices

One of the great features of JSON as applicable to NoSQL and Big Data, is the ability to deal with evolving and flexible schemas, both at the level of the general document structure, and at the level of the type of a single field.\
This is known as ‘schema combination’, and can be represented in JSON Schema with the use of subschemas and the keywords: anyOf, allOf, oneOf, not\
Let's take the example of a field that evolves from being just a string type, to sub-document, or with the co-existence of both field types\
Traditional ER tools have a hard time dealing graphically with subschemas, whereas with Hackolade:\
![Polymorphism](lib/Polymorphism.png)

## Multiple data types

A simpler form of JSON's flexibility is for a field to have multiple simple types, i.e. a string in some documents and a numeric in others, or boolean, or null. Hackolade Studio easily deals with that as well. An example is with [Union types in Avro Schema](<https://hackolade.com/help/Avroschema.html#Union%20types>).

Combining a null type with a scalar data type (**boolean**, **int**, **long**, **float**, **double**, **bytes**, and **string**) is very simple, you must click on the + sign to the right of the type property to become:\
![Multi-type creation](<lib/Multi-type creation.png>)\
which results in multiple blocks of properties appearing below in the Properties Pane:\
![Multiple-type block](<lib/Multiple-type block.png>)

### Complex types

If at least one data type is complex (**record**, **enum**, **array**, **map**, **union**, or **fixed**), then you must use a oneOf choice, for example:\
![Avro oneOf choice](<lib/Avro oneOf choice.png>)
