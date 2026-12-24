---
description: The Hackolade Studio object browser shows the tree of objects in your data model, with search in names, data types, and property values.
seoTitle: Object browser pane
image: lib/Object browser.png
---
# Object browser pane

The left-hand pane shows a dynamic tree representing the hierarchy of objects maintained in your current model. The tree is collapsible, but expanded by default. For large models, it can be quite long.

![Object browser](<lib/Object browser.png>)

You may adjust the width of the pane by moving the vertical ellipse ![Central pane - ellipse hovered](<lib/Central pane - ellipse hovered.png>)separating the Object Browser and central panes. You may toggle the appearance of the Object Browser pane by choosing the menu option View > Object Browser, or by double-clicking on the vertical ellipse.

To collapse a tree branch, click on ![Object browser - Minus](<lib/Object browser - Minus.png>). To expand a tree branch, click on ![Object browser - Plus](<lib/Object browser - Plus.png>).

It is possible to toggle the appearance of the Object Browser pane from the workspace by choosing the menu View > Object Browser.Pane.

A **single-click** on an object increases the ERD zoom on the selected object, and displays the corresponding properties in the Properties Pane.

A **double-click** on an object opens the hierarchical schema view and zooms in on the selected object.

An exclamation mark in a circle next to an object, with the tooltip "Has error", means that a property of the object has a value that does not satisfy the rules of the target. Select the object to see the invalid property in the Properties pane. See [Validation of property values](<https://hackolade.com/help/Propertiespane.html#Validation%20of%20property%20values>).

A **right-click** displays a contextual menu of actions possible for the selected object.\
![Object browser - contextual menu](<lib/Object browser - contextual menu.png>)

## Find and Replace

At the top of the Object browser pane, a handy search bar lets you type any part of an object name:\
![Object browser - search box](<lib/Object browser - search box.png>)

and the tree will be filtered to display only strings matching the entry:

![Object browser - search and filter results](<lib/Object browser - search and filter results.png>)

All instance of objects matching the entry are displayed in the tree, including the Diagram Views for the data model.  So if you type the name of an entity, the tree shows this entity together with all the Diagram Views in which it appears. This is the quickest way to find which Diagram Views use a given table.

There are several controls available to fine-tune the find and replace function:\
![Find - Case sensitive](<lib/Find - Case sensitive.png>) press this button if you want to enable case sensitive search\
![Find - complete word](<lib/Find - complete word.png>) press this button if you want to match only complete words\
![Find - Regular Expression](<lib/Find - Regular Expression.png>) press this button if you want to match according to a regular expression (see [RegEx cheatsheet by example](<https://medium.com/factory-mind/regex-tutorial-a-simple-cheatsheet-by-examples-649dc1c3f285> "target=\"_blank\""))\
![Find - word part](<lib/Find - word part.png>) if match is not on complete words, you may specify to match only on the beginning or the end of the word\
![Find - object type](<lib/Find - object type.png>) you may restrict the search to one type of object, or search in data types or property values (see [Choose what to search](<https://hackolade.com/help/Objectbrowserpane.html#Choose%20what%20to%20search>))\
![Find - navigation](<lib/Find - navigation.png>) you may navigate through search results using the F3 (next) or Shift+F3 (previous) keys or the arrows\
![Find - clear search expression](<lib/Find - clear search expression.png>) clears the current search expression\
![Find - search history](<lib/Find - search history.png>) displays a list of previous search expressions in the current session

In the Replace tab:\
![Find - replace matched](<lib/Find - replace matched.png>) replace the selected matched word\
![Find - replace all matched](<lib/Find - replace all matched.png>) replace all matched words

### Choose what to search

The object type list of the search bar sets where Hackolade Studio looks for the text you type:

- **All objects** (the default): the names of all objects;
- an object type, such as entities or attributes: the names of the objects of that type;
- **Data types**: the data types of attributes;
- **Properties**: the names of all objects and their text properties (see [Search in properties](<https://hackolade.com/help/Objectbrowserpane.html#Search%20in%20properties>)).

The search looks at the names that the tree shows, business names or technical names. To search the other names, first switch the display in **View > Display Options**.

### Search in properties

With **Properties**, you find the objects whose description, comments, or another text property contains a word. For example, type `customer` to find all the entities and attributes whose description mentions a customer.

The search covers the properties that you enter in a text box of the Properties pane, your custom properties included, and the values of attribute enumerations. The filtered tree shows each match after the name of the object, for example `[Description: ...customer...]`, and the Replace tab replaces it too.

Find in files lets you search Hackolade models on the file system. The searched model files must be of the same target as the one of the open model. With a right-click, the contextual menu allows to open the searched model in a separate instance of the application.
