---
description: Add custom properties and tabs with the Custom Properties Editor of Hackolade Studio, and set their controls, choices, defaults and settings.
seoTitle: Create and edit custom properties
image: lib/Custom props editor - add property.png
---
# Create and edit custom properties

This page describes how you can add, change, move and delete custom properties and tabs in the [Custom Properties Editor](CustomPropertiesEditor.md).

## Add a property

1. Select the target, then the level: **Model**, **Container**, **Entity**, **View** or **Attribute**.
2. Click the **+** button of the tab of the Properties Pane where the property should appear. When no property is selected, you can also click **Add property** in the right pane, which adds the property to the first tab of the level.
3. Under **Choose a control**, click the desired [control](<https://hackolade.com/help/Createandeditcustomproperties.html#Controls>): **Short text**, **Long text**, **Dropdown**, **Yes / No**, **Number**, **Block of properties** or **List of attributes**.
4. Type the **Label** that the Properties Pane will show.
5. Check the key generated from the label, shown below it. See [The key of a property](<https://hackolade.com/help/Createandeditcustomproperties.html#The%20key%20of%20a%20property>).
6. Click **Create property**.

![Custom properties editor - add property](<lib/Custom props editor - add property.png>)

Once the new property is selected, you can define its parameters in the right pane.

The control of a property cannot be changed after you create it. To change it, delete the property and create it again.

To add a property inside a block of properties, click the **+** button of the block in the left pane, or select the block and click **Add property** at the top of the right pane.

## Controls

<table>
<colgroup><col style="width:19%"><col style="width:81%"></colgroup>
<thead>
<tr>
<th>Control</th>
<th>What the user enters in the Properties Pane</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Short text</strong></td>
<td>One line of text</td>
</tr>
<tr>
<td><strong>Long text</strong></td>
<td>Several lines of text, in a pop-up. With a syntax, the pop-up is a code editor: <strong>SQL</strong>, <strong>PostgreSQL</strong>, <strong>JSON</strong>, <strong>YAML</strong> and other languages. Without a syntax, the text can be formatted with <strong>Markdown</strong> (with an HTML preview pane)</td>
</tr>
<tr>
<td><strong>Number</strong></td>
<td>A number or an integer, with an optional minimum and maximum, plus a step.</td>
</tr>
<tr>
<td><strong>Yes / No</strong></td>
<td>A checkbox</td>
</tr>
<tr>
<td><strong>Dropdown</strong></td>
<td>One value from a list of choices, or several values when <strong>Several values can be selected</strong> is selected</td>
</tr>
<tr>
<td><strong>Block of properties</strong></td>
<td>One optional set of properties, or several sets, each with its own values, when <strong>Allow several blocks</strong> is selected</td>
</tr>
<tr>
<td><strong>List of attributes</strong></td>
<td>Attributes chosen among the attributes of the object, optionally with a value from a list for each attribute</td>
</tr>
</tbody>
</table>

The JSON form of each control is described in [Property controls](Propertycontrols.md).

> [!WARNING]
> Changing a dropdown between one choice and several choices, or a block of properties between one block and several blocks, is not backward compatible. Data models that already have a value for this property no longer show it in the Properties Pane: the values stay in the data model files, but they are not converted. If the property is already used in data models, create another property instead, and migrate the values to it. For a property already saved, the editor asks you to confirm the change. The default value of a dropdown is reset.

## Property settings

When you select a property in the left pane, the right pane shows its settings, in the **Placement**, **General**, **Validation** and **Rules** sections. The settings depend on the control.

| Setting | Use |
| --- | --- |
| **Label** | The caption of the property in the Properties Pane |
| **Key** | The name under which data models store the value. See [The key of a property](<https://hackolade.com/help/Createandeditcustomproperties.html#The%20key%20of%20a%20property>) |
| **Applies to** | At the **Attribute** level, **All types**, several data types or one data type. See [Custom properties by data type](Custompropertiesbydatatype.md) |
| **Tooltip** | The text shown when the user hovers the property |
| **Help link** | A full web address, such as `https://hackolade.com/help`. The Properties Pane shows a **?** icon next to the label, which opens that address |
| **Allow several blocks** | For a block of properties: lets users add several blocks of these properties, each with its own values. See the warning above |
| **Maximum number of blocks** | For a block of properties with **Allow several blocks**: how many blocks a user may add. Leave it empty for no limit |
| **Values offered for each attribute** | For a list of attributes: values the user picks for each attribute, such as a sort order or a masking method. Leave it empty for a plain list of attributes |
| **Syntax highlighting** | For a long text: **Text**, or a code language such as **SQL**, **PostgreSQL**, **JSON** or **YAML** |
| **Markdown** | For a long text with the **Text** syntax: lets users format the text with Markdown |
| **Add timestamp button** | For a long text: adds a button that inserts the date and time in the text |
| **Placeholder** | For a short text: an example shown in the empty property |
| **Value type** | For a short text: the type of the value, such as string, number or boolean. For a number: **Number** or **Integer** |
| **Minimum**, **Maximum**, **Step**, **Allow negative values** | For a number: the values the user may enter. The step must be above 0 |
| **Default value** | The value the property starts with. Not offered for a block, a list of attributes, or a dropdown with several values |
| **Choices** | For a dropdown: the values the user picks from. A new dropdown starts with no choices. Type a value in **New choice** and click **Add**; drag a choice to change the order |
| **Required** | In the **Validation** section: shows an asterisk next to the label and flags an empty value. Not offered for a **Yes / No** property or a block |
| **Accepted pattern** | In the **Validation** section, for a short text, or a long text with the **Text** syntax: a regular expression. A value that does not match shows a warning badge in the Properties Pane |
| **Message** | In the **Validation** section: the tooltip of the warning badge, when the property is required and empty or its value does not match the accepted pattern |
| **Several values can be selected** | For a dropdown: changes it from one value to several values. See the warning above |
| **Include an empty option** | For a dropdown: adds an empty choice at the top of the list, so that a user can express "not yet decided" |
| **Read-only** | Shows the property without letting the user change it |
| **Hidden** | Keeps the value in the data model without showing the property |
| **Mock data token** | For a short text, or a long text with the **Text** syntax: the token that generates sample values for the property in mock data |
| **Check against the target's standard patterns** | Also flags values that do not fit the patterns the target database expects. Not offered for a block or a list of attributes |
| **Editable on references** | Keeps the property enabled on an attribute that is a reference |
| **Show this property only when** | When the property is shown. See [Dependency and disablement rules](Dependencyanddisablementrules.md) |
| **Disable this property when** | When the property is disabled. See [Dependency and disablement rules](Dependencyanddisablementrules.md) |

Settings that the editor does not edit, such as a minimum length or an abbreviation, are not shown. They are saved unchanged. See [The editor cannot change some properties](<https://hackolade.com/help/CustomPropertiesEditor.html#The%20editor%20cannot%20change%20some%20properties>).

## The key of a property

The key is the technical name under which each data model stores the value of the property. The editor derives it from the human-friendly label, for example `dataOwner` for the label *Data owner*, and avoids conflicts with the keys already used at that level, and with the keys of the target's out-of-the-box properties.

After the property is created, the key is locked. To change it, click **Edit** next to the key, type the new key, and click **Lock**. A key contains letters and digits only, and must be unique at its level.

> [!WARNING]
> If you change the key of a custom property in the editor, that action does NOT migrate values in data model files created with the old key. Values already captured under the old key are no longer matched by the property. They stay in the data model files, and the Properties Pane shows them in its **Custom** tab, as described in [Models with custom properties lacking configuration](<https://hackolade.com/help/Userdefinedcustomproperties.html#Models%20with%20custom%20properties%20lacking%20configuration>).

## Tabs

The left pane shows the tabs of the level, in the order of the Properties Pane.

- An out-of-the-box Properties tab, such as **Details**, has a lock icon. You may add custom properties to an OOTB tab, and they appear under the OOTB properties. The name of an OOTB tab cannot be changed, and it cannot be moved or deleted.
- To add a tab, click **Add tab** at the bottom of the editor's left pane, type its name, and click **Add**. The name must be different from the names of the other tabs of the level, including the OOTB tabs. The editor then opens the form of the first property of the new tab: create the property, or click **Cancel** to keep the tab empty.
- To rename a custom tab, click its pencil button, type the new name, and click the save button. The name must not be empty, and must be different from the names of the other tabs of the level. The properties of the tab keep their keys, so the values already captured in data models still match them.
- To change the order of custom tabs, click the arrows of the tab. Custom tabs are always positioned before the **Options** tab.
- To collapse or expand a tab in the editor's left pane, click the toggle next to its name.
- To delete a tab and the properties defined in it, click the delete button of the tab, then confirm. Values already captured in data models are kept in the data model files.

## Move, duplicate, or delete a property

![Custom properties editor window](<lib/Custom props editor window.png>)

- To change the order of the properties in a tab, drag the property in the editor's left pane, click its up or down arrow in the left pane, or select it and click **Move up** or **Move down** in the **Placement** section of the right pane.
- To move a property to another tab of the same level, or into or out of a block of properties, drag it in the editor's left pane, or select it and choose the destination in **Tab**, under the **Placement** section of the right pane. The key does not change, so the values already captured in data models still match the property.
- Using the buttons at the top of the right pane:
  - To create a copy of a property, select it and click **Duplicate**. The copy gets its own key.
  - To delete a property, select it, click **Delete**, then confirm. Deleting a block deletes the properties it contains. Values already captured in data models are kept in the data model files, and the Properties Pane shows them in its **Custom** tab.

A property cannot move to another level: to have it at another level, create it there.
