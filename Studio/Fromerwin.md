---
description: Export a data model and its subject areas from erwin Data Modeler as XSD, and import them into Hackolade Studio.
seoTitle: Import erwin data models via XSD
image: lib/ERwin XSD export parameters - physical.png
---
# From erwin

## Differences with Erwin

There are many differences between Hackolade Studio and Erwin DM. We do not use or even have a copy of that software. No one in our organization has ever worked with it. Hackolade's ambition is certainly not to copy Erwin, ... to the contrary! It should be expected, since Hackolade Studio is a different tool than Erwin, that some things would work differently, that we would name some things differently, that features we have don’t exist in Erwin, and vice versa.

Here are some examples, but there are many, many more…

- Erwin uses the term “Subject Areas”. We have “[Diagram Views](DiagramViews.md)”. The purpose may be somewhat similar. Terminology, and how they function may be different
- Erwin uses the term "domain", a term interpreted differently by different people, for sure to describe something quite different than what we describe as a [re-usable object definition](Reusableobjectsdefinitions.md) or user-defined type
- When creating foreign key relationships in Erwin, the convention is that you drag from the attribute PK in the parent entity towards the child entity. The attribute is automatically created in the child entity and the FK relationship is also created. Hackolade Studio also supports this approach, but it is not the default behavior. To work like Erwin, press and hold Ctrl (Cmd on macOS) before you click the parent attribute and until you drop it, or change the option **FK relationships drag&drop behavior** in **Tools > Options > General** to **From parent to child**. See [Create a relationship with drag-and-drop](<https://hackolade.com/help/RelationshiplinesinERdiagram.html#Create%20a%20relationship%20with%20drag-and-drop>).
- Erwin seems to have a "complete compare" wizard. With the [architecture of Hackolade Studio](WhylegacyandSaaSdatamodelingarch.md), models are in JSON format and are stored in Git repositories where versioning is automatic, and each commit and push results in an immutable version of the model. As a result, a [compare and merge](Compareandmergemodels.md) operation in Hackolade Studio always results in a "third" model, instead of an alteration of existing model versions. Note also that it is possible to [compare two arbitrary commits](<https://hackolade.com/help/Explorehistory.html#Compare%20commits>). Whatever the way Erwin compares models, for sure, Hackolade Studio's equivalent feature will work completely differently.
- Erwin allows to open multiple models in the same application instance. The architecture of Hackolade Studio being different, we allow to start multiple instances of the application, each with a single model. This is actually quite handy, as it allows to alt-tab to toggle between different models. As indicated in our [Tips and Tricks](Tipsandtricks.md), you may start multiple instances of Hackolade Studio on the same machine session, so as to work on multiple models simultaneously. You may also merge 2 Hackolade models, or combine elements from another model with copy/paste from one model in one application instance, to the other model in the second application instance. From within the application, this is easily done with the shortcut Ctrl+Shift+I (on Mac Cmd+Shift+I) or with the menu option File > Start New Application Instance. Or from the operating system, on Windows, right-click on the Hackolade icon in the toolbar then choose Hackolade...
- In Erwin, you adapt the generated DDL with the schema generation options of the Forward Engineer dialog, with pre-scripts and post-scripts on the model and its tables, and with forward engineering templates. In Hackolade Studio, you set the [script generation parameters](<https://hackolade.com/help/Target-specific.html#Script%20generation%20parameters>) to change how a statement is written, and you define [custom script hooks](<https://hackolade.com/help/Target-specific.html#Custom%20script%20hooks>) to add your own statements at the start or end of the script, or before or after each CREATE statement of a schema, a table or a view. Both are available for SQL and SQL-like targets. For a complete script of your own, you write a [custom script format](Elasticsearchcustomscriptformats.md), currently for the Elasticsearch v7 and above target only. The page [Customize forward-engineering scripts](Customizeforward-engineering.md) shows when to use each one.
- Erwin stores logical and physical in the same file. The architecture of our solution is very different from Erwin’s. Our model files are not binary in a proprietary format, but open in JSON format, and each file represents a single model. We purposely avoid Erwin’s approach of logical/physical models in order to provide for a more flexible modular approach, as described in [the flexibility of Polyglot data modeling](<https://hackolade.com/help/PolyglotDataModeling.html#Flexibility>). With our modular architecture, it is possible for a physical model to be derived from 1 or more (subsets of) polyglot models. It is also possible for any model to reference any part of any model, no matter the target on each side.

Legacy tools have been using the traditional concept of “logical” models, which is too constraining for the needs of non-RDBMS targets supported by Hackolade Studio. Hackolade had to invent the principles of [Polyglot Data Modeling](https://hackolade.com/polyglot-data-modeling.html) to support the needs of NoSQL, Avro, Parquet, REST APIs, etc… We name it Polyglot, as opposed to logical, to avoid any semantic confusion or discussion. But our Polyglot models are logical in the sense that they are technology-agnostic, and they can be fully normalized. But they can be much more than strict logical models in the sense that they can optionally support nested objects, polymorphism, and denormalization.\
Polyglot models can be purely "logical", in the traditional sense. But they can also be more of a "common physical model", including technical names or views that would be common across different physical targets. No dogma with Hackolade: you can be as rigorous in applying data modeling theory as you wish, or less rigorous in order to adhere to the reality of your organization.

Physical data models can be [derived from](PolyglotDataModel.md) polyglot models. It is also possible to start from a physical data model (either from scratch or created from the reverse-engineering of an instance) and convert it to a polyglot model.\
Once a target model is linked to one or more polyglot models, any change in the polyglot model can be reviewed through an [Impact Analysis](<https://hackolade.com/help/PolyglotDataModel.html#Impact%20Analysis>) screen to decide whether to include the changes, globally or individually.\
Polyglot models can be derived from (subsets of) other polyglot model(s), as described in [the flexibility of Polyglot data modeling](<https://hackolade.com/help/PolyglotDataModeling.html#Flexibility>). In the end, it is possible to create a graph of models.

- In Erwin when creating a physical model from a logical model, the physical model is "generated" (or "derived") from the logical model in a "**push**" process. In Hackolade Studio, the process is different, partly due to the fact that Hackolade Studio supports so many targets that are different than RDBMS. And also because in Hackolade Studio, it is possible to build an N-to-N graph of data models, where for example a model draws from more than one polyglot model. As a result in Hackolade Studio, the process follows a "**pull**" mechanism: you would first create a physical model for the target of our choice, then "derive" from the selected polyglot model or models.

Given the above, it should be expected that there is some learning curve to our tool. You will most likely avoid frustration if you don't assume, because you're a veteran user of Erwin DM, that you can use Hackolade Studio without learning about it. This learning curve can be greatly reduced by investing a little bit of time in reading or searching inside our [online documentation](WelcometoHackoladeStudio.md), going through [tutorials](Tutorial.md) and [how-to guides](How-toguides.md), and by watching some of the videos on our [eLearning platform](<https://community.hackolade.com/slides/all> "target=\"_blank\"").

## Export a data model from Erwin

> [!NOTE]
> Recently a customer migrating a large number of Erwin models to Hackolade reported that, in their opinion, an alternate approach leads to better results than through XSD files: use Erwin to export the model to a PowerDesigner format, then import the resulting PDM file using [these instructions](PowerDesigner.md). This operation does not require a PowerDesigner license. We suggest you test both the PowerDesigner and the XSD routes, and compare the results.

In any case, you should always validate the imported model, as some customers reported that their Erwin models were not up-to-date with reality anyway... This can be done for example by doing the reverse-engineering from the corresponding production database, then doing a [compare & merge](Compareandmergemodels.md) operation.

If you have data models in erwin and want to leverage them in Hackolade Studio, you need to first export them to XSD, following the instructions below. You should first consult [XSD (XML Schema Definition)](XSDXMLSchemaDefinition.md) for an overview of the import functionality in Hackolade Studio.

By default ERwin does not export primary key and foreign key constraints. If the XSD does not contain this information, this reverse-engineering process cannot import them, but it is still possible to use the functionality to [Infer PKs & FKs](InferPrimaryKeysandForeignKeyRel.md).

It is suggested to use the parameters below when exporting models to XSD,

- if from a physical model:

![ERwin XSD export parameters - physical](<lib/ERwin XSD export parameters - physical.png>)

- if from a logical model:

![ERwin XSD export parameters - logical](<lib/ERwin XSD export parameters - logical.png>)

## Import XSD into Hackolade Studio

After the successful export of your model to XSD, use the instructions in [XSD (XML Schema Definition)](XSDXMLSchemaDefinition.md) to import the XSD into a Hackolade Studio model for the target of your choice.

With logical models exported from erwin, spaces in object names are generally replaced with underscores. When importing those models into a Hackolade Studio polyglot model, it might be desirable to restore object names to a regular business name. To that effect, we provide the option to perform a case conversion upon import. Proper Case or Title Case are likely candidates for this option.

If your erwin models contains Erwin "domains", it is preferable to "resolve references" so that the properties in the Hackolade Studio model remain editable (while being originally created with the properties of the Erwin domains.)\
![Erwin reverse-engineer resolved references](<lib/Erwin reverse-engineer resolved references.png>)

If you want to keep the Erwin domains as Hackolade Studio User-Defined Types/Model Definitions for future use, then you should do a double import:\
1\) first you reverse-engineer the XSD without resolving the references\
2\) then you reverse-engineer the XSD immediately again, this time with resolution of the references, and when presented with the conflict resolution screen, make sure to use the Replace option:\
![Erwin model import conflict resolution](<lib/Erwin model import conflict resolution.png>)

## Export subject areas from erwin

For a given data model exported to XSD and imported into Hackolade Studio, you may also transfer the erwin subject areas to easily create the corresponding ERD Views (ERDVs) in the imported Hackolade Studio model.

The first step is to create in erwin a Subject Area report in CSV format, following the erwin [Report Designer](<https://bookshelf.erwin.com/bookshelf/public_html/2019R1/Content/Installation/Implementation/create_rep_report_designer.html> "target=\"_blank\"") instructions. For [Subject Area Reports](<https://bookshelf.erwin.com/bookshelf/public_html/2020R1/Content/Installation/Implementation/Subject%20Area%20Reports.html> "target=\"_blank\""), you should not include the \<model> subject area which is the main ERD and was already imported via the XSD step.

> [!IMPORTANT]
> Since the model name is not included when you generate a Subject Area report, you must be careful and possibly use corresponding naming of the CSV file.

## Import subject areas into Hackolade Studio

Like for all bulk operations in Hackolade Studio, this operation is performed via the [Excel export](Excelfile.md) and [import](Exceltemplate.md) capability.

The steps are as follows:\
1\) open in Hackolade Studio the data model previously imported from the XSD file\
2\) go to Tools > Forward-Engineer > Excel file... and choose the location for storing your Excel file\
3\) open in Excel the Subject Area Report.csv file. It contains 2 columns and several rows, for example:\
![ERwin - Subject Area Report CSV](<lib/ERwin - Subject Area Report CSV.png>)

4\) go to the ER Diagram Views tab of the Excel file for the model exported in step 2) and paste the 2 columns from the Subject Area report with the following mapping:

- "Subject Area Name" column of the Subject Area Report must copied and pasted into the "ERDV Name" column of the model Excel
- "Entity Name" column of the Subject Area Report must be copied and pasted into the "Entity Name" of the model Excel

![ERwin - Subject Area Report pasted in Excel](<lib/ERwin - Subject Area Report pasted in Excel.png>)

5\) save the Excel file\
6\) back in Hackolade Studio with the model file open, go to Tools > Reverse-Engineer > Excel Template... and select the model Excel saved in the previous step

Assuming that the Subject Area report matched the model file, the name matching of entities should work as expected and ERDVs will be created in the model:\
![ERwin - Subject Areas created as ERDVs](<lib/ERwin - Subject Areas created as ERDVs.png>)

## Export User-Defined Properties

In Erwin, you can define custom properties and assign them to the different classes of model objects. These user-defined properties (UDPs) are properties that you create to document and notate the logical and physical object classes. This is equivalent to our own Hackolade Studio [custom properties](Userdefinedcustomproperties.md). When migrating your library of Erwin models to Hackolade Studio, it is of course critical to keep those UDP's accumulated with our models.

![Erwin User-Defined Properties](<lib/Erwin User-Defined Properties.png>)

Unfortunately, the proprietary format of Erwin files complicates matters, plus the export to XSD does not include UDPs. It is therefore necessary to proceed with some additional steps outlined below:

One-time setup in Hackolade Studio:\
1\) Create custom properties for the target or targets, following instructions in this [how-to guide](Configurecustomproperties.md) and [video](https://community.hackolade.com/slides/slide/user-defined-custom-properties-8). This should be done at the entity/table level and attribute/column/field level. If you have many UDPs for each level, it may be useful to create a custom tab for your custom properties.

In Erwin:\
2\) From the model file, generate the XSD according to the instructions above in this page.\
3\) Use the Report Designer to create a report including UDPs at the entity/table level and attribute/column level, then create the export for your model.

In Hackolade Studio\
4\) Import the XSD into a Hackolade Studio data model. Save it.\
5\) Generate the Excel export for your Hackolade data model, using [these instructions](Excelfile.md).

In Excel:\
6\) The export will include empty Excel columns for each of the custom properties defined in step 1):\
![Erwin UDPs - HCK model export headings](<lib/Erwin UDPs - HCK model export headings.png>)

7\) For each cell of the custom props columns that you wish to populate, you can create an [XLOOKUP](<https://support.microsoft.com/en-us/office/xlookup-function-b7fd680e-6d10-43e6-84f9-88eae8bf5929> "target=\"_blank\"") Excel function to find the appropriate cell value in the Excel generated from the Erwin model, for example:

```text
=IF(XLOOKUP($B2,'[User Defined Property values.xlsx]Table Level UDP'!$C$3:$C$6,'[User Defined Property values.xlsx]Table Level UDP'!$K$3:$K$6)=0,"",XLOOKUP($B2,'[User Defined Property values.xlsx]Table Level UDP'!$C$3:$C$6,'[User Defined Property values.xlsx]Table Level UDP'!$K$3:$K$6))
```

Great care must be applied to ensure that the proper values are set in the right places. The above can be customized and enhanced with additional logic.

8\) Save the Excel file.

Back in Hackolade Studio:\
9\) Import the Excel file into the Hackolade Studio model, using [these instructions](Exceltemplate.md).\
10\) Double-check that the result corresponds to your expectations.
