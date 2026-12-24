---
description: Reverse-engineer MEGA Hopex logical and physical models from .xmg files into Hackolade Studio Polyglot and Db2 for z/OS models, one by one or in bulk.
seoTitle: Import MEGA Hopex models
image: lib/Mega Hopex reverse-engineering progress dialo.png
---
# MEGA Hopex

MEGA HOPEX (now integrated or branded under [Bizzdesign Hopex](<https://bizzdesign.com/transformation-suite/hopex> "target=\"_blank\"")) is a leading platform for Enterprise Architecture (EA) and Governance, Risk, and Compliance (GRC). It connects business strategy, IT infrastructure, data governance, and risk management into a unified single source of truth.

If your organization previously maintained data models in MEGA HOPEX, you can migrate them into a Hackolade Studio [Polyglot model](PolyglotDataModel.md) instead of having to recreate them by hand. From the Polyglot model, you can then derive the physical models of your targets. You can also reverse-engineer the physical layer of the export directly into a Db2 for z/OS model.

## MEGA logical models stored in .xmg files

> [!NOTE]
> Starting with Hackolade Studio v8.13.6

Hackolade Studio reads the XML exchange files exported from MEGA HOPEX, with the `.xmg` extension, and reverse-engineers their logical layer.

Inside MEGA files, the different objects are mapped to equivalent objects in a Hackolade Studio model, mainly:

- packages, mapped to containers;
- classes, mapped to entities, with their technical names and descriptions;
- attributes and their data types (with length, precision and scale where applicable), technical names, descriptions and default values;
- constraints: required, unique keys, (composite) primary keys, relationships with their cardinality and verbs, and [check constraints](<https://hackolade.com/help/MEGAHopex.html#Check%20constraints>).

Hackolade Studio reverse-engineers only the classes drawn on the class diagrams of the export, and the associations drawn between them.

Some transformations occur, and extraneous information is ignored. When names and comments have several translations, Hackolade Studio uses [the English one if it exists](<https://hackolade.com/help/MEGAHopex.html#Names%20and%20comments%20in%20several%20languages>). You can also reverse-engineer the properties that you added in MEGA HOPEX [into custom properties](<https://hackolade.com/help/MEGAHopex.html#Custom%20properties>).

Hackolade Studio converts MEGA data types to the equivalent Polyglot types. When an attribute has no data type in the export, or a type that cannot be mapped, it gets the default data type, and a warning in the log names the attribute.

To reverse-engineer a MEGA model from the GUI application, first create a Polyglot model. Then go to Tools > Reverse-Engineer > MEGA Files... You may select one or more MEGA files to reverse-engineer into your open Hackolade Studio data model, including the definition file of your data types when your model uses them:

![Mega Hopex reverse-engineering file picker](<lib/Mega Hopex reverse-engineering file picker.png>)

At the end of the reverse-engineering, the dialog window shows the number of containers, entities, and relationships added to the model, including possible warnings. Click **`Open log file`** to read the full list. Each warning starts with the path of the attribute (container, entity and attribute) and its MEGA ID, then gives the reason: the export states no data type for the attribute, or its MEGA type is not mapped to a type of the target.

![Mega Hopex reverse-engineering progress dialog](<lib/Mega Hopex reverse-engineering progress dialo.png>)

## MEGA physical models for Db2 for z/OS

> [!NOTE]
> Starting with Hackolade Studio v8.13.7, and with v0.2.3 of the Db2 for z/OS plugin

Hackolade Studio also reverse-engineers the physical layer of the .xmg exchange files into a Db2 for z/OS model. This covers every database of the export whose DBMS name starts with "DB2 OS" or "DB2 for z/OS". If the export contains no such database, the reverse-engineering stops with an error message.

Inside MEGA files, the different objects are mapped to equivalent objects in a Hackolade Studio model, mainly:

- **databases**: mapped to containers, with their names and comments;
- **tables:** mapped to entities, with their business and technical names and comments;
- **columns and their data types** (with length, precision and scale where applicable);
- **business and technical names and comments**;
- **constraints:** primary keys, unique keys, foreign keys mapped to relationships with their ON DELETE rule, and [check constraints](<https://hackolade.com/help/MEGAHopex.html#Check%20constraints>);
- **indexes**.

Hackolade Studio converts MEGA data types, or their pivot types, to the equivalent Db2 for z/OS types. When a column has no data type in the export, or a type that cannot be mapped, it gets the default data type, and a warning in the log names the column. A foreign key between tables of different databases is not reverse-engineered.

To reverse-engineer a MEGA physical model from the GUI application, first create a Db2 for z/OS model. Then go to Tools > Reverse-Engineer > MEGA Files... and select the files to reverse-engineer, as for logical models.

The rules for [names and comments in several languages](<https://hackolade.com/help/MEGAHopex.html#Names%20and%20comments%20in%20several%20languages>) and for [custom properties](<https://hackolade.com/help/MEGAHopex.html#Custom%20properties>) are the same as for logical models.

## Names and comments in several languages

MEGA HOPEX supports several languages, so the name and the comment of an object can have several translations, for example in English, French, and Spanish.

A Hackolade Studio data model holds a single translation of each name and comment. When there are several translations, Hackolade Studio uses the English one. When there is no English translation, Hackolade Studio uses the name or the comment in another language.

## Custom properties

> [!NOTE]
> Starting with Hackolade Studio v9.1.1

In MEGA HOPEX, you may have added your own properties to your objects, for example a data steward on each class. You can reverse-engineer their values into [custom properties](Userdefinedcustomproperties.md) of your Hackolade Studio data model, instead of entering them again by hand.

MEGA files contain many properties, and make no distinction between the standard properties of MEGA HOPEX and the ones you added. Before you reverse-engineer your MEGA files, you must therefore define the corresponding custom properties in Hackolade Studio. This is how you tell Hackolade Studio which MEGA properties to reverse-engineer.

### Define the custom properties first

Use the [Custom Properties Editor](CustomPropertiesEditor.md) to [create a custom property](<https://hackolade.com/help/Createandeditcustomproperties.html#Add%20a%20property>) for each MEGA property that you want to reverse-engineer. Create it for the target of your data model (Polyglot or Db2 for z/OS), and at the level where you want to see the value: container, entity, or attribute. For relationships, use the **Relationships** tab of the **Model** level.

Then save, restart Hackolade Studio, and reverse-engineer your MEGA files.

Choose a control that suits the values in MEGA, for example **Short text** for a name, or **Yes / No** for a yes/no value. For a **Dropdown**, add the MEGA values as choices.

> [!NOTE]
> Custom properties are defined for one target, on your computer. The reverse-engineered values are stored in the data model file. To let your colleagues see them in the same way, [share your customization](<https://hackolade.com/help/Userdefinedcustomproperties.html#Share%20customization%20with%20team%20members>).

### Choose the right key

The [key of the custom property](<https://hackolade.com/help/Createandeditcustomproperties.html#The%20key%20of%20a%20property>) is important, because Hackolade Studio uses it to detect the MEGA property to reverse-engineer. The key must match the name of the property in the MEGA file. Spaces, punctuation, and the difference between uppercase and lowercase do not matter.

The simplest way is to type the MEGA name as the label of the custom property. The editor then generates a key that matches:

| Property in the MEGA file | Label you type | Key generated by the editor |
| --- | --- | --- |
| Data Steward | Data Steward | `dataSteward` |
| Retention Period | Retention Period | `retentionPeriod` |

You can change the label afterwards, as long as you keep the key.

If you are not sure of the exact name, open the `.xmg` file in a text editor and search for a value that you know. The name is in `metaattribute.name`:

```xml
<Attribute metaattribute.name="Data Steward" metaattribute.id="A1B2C3D4E5F60718">Jane Smith</Attribute>
```

We recommend the name, because the key stays readable. If the name may change in MEGA HOPEX, you can use the value of `metaattribute.id` as the key instead.

### Origin of the values

The values come from the MEGA object that corresponds to each level of your data model:

| Level | Polyglot | Db2 for z/OS |
| --- | --- | --- |
| Container | Package | Database |
| Entity | Class | Table |
| Attribute | Attribute | Column |
| Relationship | Association | Foreign key |

For example, a data steward entered on a MEGA class is reverse-engineered into a Polyglot model. To have it in a Db2 for z/OS model, it must be entered on the MEGA table.

## Check constraints

> [!NOTE]
> Starting with Hackolade Studio v9.1.0, and with v0.2.9 of the Db2 for z/OS plugin

In MEGA HOPEX, you write check constraints as SQL in the `Column add-ons` and `Table add-ons` properties, for example `CONSTRAINT CK_ORDER_STATUS CHECK (ORDER_STATUS IN ('OPEN', 'SHIPPED', 'CLOSED'))`. Hackolade Studio reverse-engineers them:

- in a Db2 for z/OS model, in the **Check Constraints** tab of the table, with their name, their condition and, when the SQL sets it, the **Enforced** property;
- in a Polyglot model, in the **Check** and **Check name** properties of the attribute. An attribute holds only one check, and an entity none, so Hackolade Studio keeps the first check of each column and leaves out the checks of the tables.

The log shows a warning for each check that is left out or that Hackolade Studio cannot read.

## User-defined data types

In MEGA, you can define your own data types and use them on attributes. These definitions are usually exported in a separate `.xmg` file.

When you select this definition file together with the model file, Hackolade Studio replaces each user-defined type with the data type it is based on, and converts it like any other MEGA type. If you do not select it, the log shows a warning such as `MEGA type "<type name>" is not mapped to a type of the target` for each attribute concerned, and the attribute gets the default data type.

## Known limitations

Currently, the following MEGA concepts are not reverse-engineered:

- generalizations (supertypes and subtypes);
- abstract classes and classes used as stereotypes, together with the associations that point to them.

The reverse-engineering works in Polyglot and Db2 for z/OS models. We enable reverse-engineering target by target: if you need one not yet supported, please contact [helpdesk@hackolade.com](mailto:helpdesk@hackolade.com?subject=Request%20for%20MEGA%20Hopex%20import%20feature).

## Bulk reverse-engineering

Using the [Command-Line Interface](CommandLineInterface.md), you can orchestrate the reverse-engineering of a batch of MEGA files into Polyglot or Db2 for z/OS models, with the command `revEngDiagram`. In the argument `--file`, separate several files with a semicolon, for example a model file and the definition file of your data types, or use the `*` wildcard to select the matching files of a folder. The command also fills the [custom properties](<https://hackolade.com/help/MEGAHopex.html#Custom%20properties>) defined on the computer where it runs.
