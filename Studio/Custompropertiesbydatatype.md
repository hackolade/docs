---
description: Define attribute-level custom properties for one data type, or for all of them, with the Custom Properties Editor of Hackolade Studio.
seoTitle: Custom properties by data type
image: lib/Custom props editor - data type.png
---
# Custom properties by data type

It is generally preferable to create a custom tab at the attribute level, applying to all data types.

For some some use case, it may be required to create a custom property can be created for a single data type data type, for several data types, or for all data types. A property for a masking method, for example, makes sense for strings, and not for booleans.

## Choose the data type of a property

Select a property, then open **Applies to**, in the **Placement** section. The list shows **All types**, then the data types of the target from A to Z. Check **All types**, one data type, such as `string`, or several data types, such as `char` and `varchar` but not `number`. When you uncheck every data type, the property still applies to all data types.

A new property starts with the data type selected in **Data type**, at the top of the left pane, or with all data types when **Common properties** is selected there. **Applies to** sets the data types of a property at the top level of a tab, or of a whole block of properties: the properties inside a block follow the block.

A configuration file written by hand can repeat a key in several data types: the editor keeps such keys as they are.

## A different list of custom properties per data type

Attributes of different data types often call for different metadata. A string attribute may need a masking method for personal data, while a number attribute needs a unit of measure. When you limit each custom property to the data type it concerns, the Properties Pane of an attribute shows only the custom properties of its data type, and users do not have to skip properties that do not apply to the attribute they are documenting.

To set up a different list of custom properties for each data type, for example in the JSON target:

1. Select the **Attribute** level.
2. Click the **+** button of the **Details** tab, and create a dropdown labeled **Masking method**. A new property applies to the data type selected in **Data type**, at the top of the left pane, or to all data types when **Common properties** is selected.
3. Under **Applies to**, uncheck **All types**, then check `string`, so that **Masking method** applies to `string` only.
4. Create a short text labeled **Unit of measure**, and under **Applies to**, check only `number`, so that it applies to `number` only.

A custom property that concerns every data type, such as **Data owner**, keeps **All types** under **Applies to**. A property that concerns some data types only gets each of them checked.

In the Properties Pane, a tab of the attribute level that has no property for the data type of the selected attribute is not shown for that attribute.

## Show the properties of one data type

To check the result, choose each data type in **Data type**, at the top of the left pane. You can type in it to find a data type, and each entry shows how many properties it lists:

- **Common properties** shows the properties of all data types and the properties of several data types.
- A data type shows the properties of an attribute of that data type: the properties of all data types or of several data types, marked **common**, and the properties of that data type only. They appear in the order that the Properties Pane shows them for an attribute of that data type.

In this example, `char` is selected in **Data type** at the **Column** level of an Oracle target. *Owner* applies to all data types and *Masking method* to `char` and `lobs`, so both are marked **common**, while *Pattern* applies to `char` only. The **Applies to** list of *Masking method* is open:

<img src="lib/Custom props editor - data type.png" alt="Column level of Oracle with char selected in Data type, and the Applies to list of a property for the char and lobs data types" width="1000">

## Order the properties of one data type

The common properties can take a different position for each data type. Select a data type in **Data type**, then drag the properties in the left pane, or use **Move up** and **Move down** under **Placement**. The order that you set applies to that data type only. With **Common properties** selected, you change the order of the common properties among themselves, and the positions set for each data type stay as they are.

When you delete a tab of the attribute level, the editor deletes the properties of all data types in that tab, and its confirmation message says so.
