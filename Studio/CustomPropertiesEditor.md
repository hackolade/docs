---
description: Create and maintain user-defined custom properties in Hackolade Studio with a graphical editor, without editing the JSON configuration files.
seoTitle: Custom Properties Editor
image: lib/Custom props editor window.png
---
# Custom Properties Editor

The Custom Properties Editor is a dialog of Hackolade Studio to help you create and maintain [user-defined custom properties](Userdefinedcustomproperties.md) without editing the JSON configuration files by hand. You add properties and tabs, set their controls and choices, and write the rules that show or disable them.

The editor reads and writes the same `<level>LevelConfig.json` files that you would otherwise edit in a text editor, in the folder of each target under `.hackolade/options`. Files that you edit with the editor can be kept in Git and shared with your team, as described in [Share customization with team members](<https://hackolade.com/help/Userdefinedcustomproperties.html#Share%20customization%20with%20team%20members>).

> [!NOTE]
> The Custom Properties Editor is available in the desktop application only. In the browser application, custom properties are still configured as described in [User-defined custom properties](<https://hackolade.com/help/Userdefinedcustomproperties.html#Browser%20deployment>).

## Open the editor

Click **Help > Custom Properties Editor**. You do not need to first open a data model. The editor opens in the **Custom Properties - Properties Pane** window.

The editor lists all the targets of Hackolade Studio. A target that you have never customized has no configuration files yet: its levels are empty, and the editor creates the files when you save.

<img src="lib/Custom props editor Help menu.png" alt="Custom properties editor Help menu" width="137">

The editor reads the folder set in **Tools > Options > Default Paths > Custom properties**, by default the `.hackolade/options` folder, the same way that Hackolade Studio does everywhere else.

Click the **?** button at the top right of the editor to open this page.

## The editor window

From top to bottom, the window is made of these different parts:

- Header: the **Target** dropdown selects the target whose custom properties you can edit. It opens on the target of the current data model, and you can type in it to find a target.
- The level buttons **Model**, **Container**, **Entity**, **View** and **Attribute** let you select which configuration file to edit. Each level is named as the target names it, for example **Table** and **Column** for a relational target. The number next to each name is the number of custom properties defined at that level. An orange dot shows that the level has unsaved changes, and an exclamation mark `!` that its file could not be read.
- The left pane lists the tabs of the selected level, and the custom properties in each tab, in the order that the Properties Pane shows them. Type in **Filter properties** to find a property by its label or its key. At the **Attribute** level, the **Data type** dropdown shows the properties of one data type, as described in [Custom properties by data type](Custompropertiesbydatatype.md). Click the **+** button of a tab to add a property to it, and click the **Add tab** button to add a tab to the selected level.
- The right pane displays the settings of the property that you selected in the left pane.
- The footer shows a folder button on the left, displaying the `properties_pane` folder of the target in Windows Explorer or the Mac Finder, and creates it if needed. On the right, it has the **Save**, **Discard changes** and **Cancel** buttons. While you have unsaved changes, it also shows on the right how many levels and targets are concerned.

![Custom properties editor window](<lib/Custom props editor window.png>)

You can switch to another target or to another level while you have unsaved changes. The editor keeps them, and shows a dot next to each target, level and property that has unsaved changes. A property that you only moved is not marked.

## Save your changes

Click the **Save** button to write all your unsaved changes at once, in all levels and all targets. Before you save, the footer shows how many levels and targets are concerned, for example *Unsaved changes in 2 levels in 1 target*.

When it saves a configuration file, the editor changes only the parts that you edited. Comments, blank lines and the layout of a file that you wrote by hand are kept, so the diff stays small if you keep your configuration files in Git.

Click **Discard changes** to drop all your unsaved changes, in all levels and all targets, after confirming.

**Save** stays disabled while a property has an empty key or a key already used at its level by a custom or an out-of-the-box property, an accepted pattern that is not a valid regular expression or a step that is not above 0, or while a rule written as JSON is not valid. The field concerned explains the problem.

> [!IMPORTANT]
> Hackolade Studio reads custom properties when it starts. After a save, Hackolade Studio asks whether to restart now (**Restart now**) or later (**Restart later**, which closes the editor). **Your changes appear in the Properties Pane of Hackolade Studio only after a restart.**

After the restart, the Properties Pane of the Oracle table shown in the editor window above displays its custom tab, with its block and its properties:

<img src="lib/Custom props editor - result.png" alt="Properties Pane of an Oracle table with a custom tab that holds a block, a long text and a dropdown" width="1000">

If you click **Cancel** or close the editor while you have unsaved changes, Hackolade Studio asks whether to close without saving (**Discard and close**) or go back to the editor (**Keep editing**).

> [!WARNING]
> The editor reads the configuration files each time you open it. If you change a file by hand while the editor is open, close the editor without saving and open it again: otherwise, the editor shows the content that it read earlier, and a save action would overwrite your manual changes.

## The editor cannot change some properties

It is not possible to edit out-of-the-box properties (those shipped with Hackolade Studio). Only your custom properties can be created and edited.

Additionally, some advanced configurations contain constructs that the editor cannot manipulate yet. It does not show them, or shows them in a simpler form, and saves them unchanged:

- settings such as a minimum length or an abbreviation;
- a control the editor does not create, shown as a **Short text**;
- a tooltip defined by rules, until you type a tooltip in the editor;
- a list of attributes whose values are defined in a richer form than a simple list;
- a rule that the editor cannot show as a list of conditions, shown as JSON, as described in [Rules shown as JSON](<https://hackolade.com/help/Dependencyanddisablementrules.html#Rules%20shown%20as%20JSON>).

To change one of those advanced custom properties, you are still required to manually edit the JSON file as described in [User-defined custom properties](Userdefinedcustomproperties.md).

When a configuration file cannot be read, for example because of a missing quote, its level shows an exclamation mark `!`, the editor shows the path of the file instead of its properties, and it does not change the file when you save. Correct the file in a text editor, then close the Custom Properties Editor and open it again. Comments and a comma after the last item of a list are accepted.
