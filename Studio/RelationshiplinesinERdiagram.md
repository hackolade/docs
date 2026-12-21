---
description: Create foreign key relationships in Hackolade Studio ER diagrams, name them, and adjust their lines, including composite relationships.
seoTitle: Relationship lines in the ER diagram
image: lib/ER lines - orthogonal.png
---
# Relationship lines in ER diagram

Relationship lines in Entity Relationship diagrams are useful to understand the relationship in the data, and to define Foreign Key constraints used in query joins, and to ensure data consistency.\
Note that in NoSQL databases FK relationships are not declared to the database instance and hence not enforced. They are nevertheless useful to understand relationships in the data as well as denormalization when data is repeated in different places.

Note also that in analytics databases, primary key and foreign key constraints may be absent for performance purposes. If you have reverse-engineered in OLAP store and your model does not show any PK and FK relationship lines, it may still be possible to discover them using our [Infer PKs & FKs](InferPrimaryKeysandForeignKeyRel.md) feature.

For conceptual and Logical modeling with Polyglot relationships, make sure to read [Conceptual to Logical with Polyglot relationships](ConceptualtoLogicalwithPolyglotr.md).

## Create a Foreign Key relationship line

There are several ways to create a new relationship line between the attributes of two entity boxes in the ER diagram of a model:

- with a **drag-and-drop** action in the ERD, from the child attribute to the parent attribute or the other way around, as described in [Create a relationship with drag-and-drop](<https://hackolade.com/help/RelationshiplinesinERdiagram.html#Create%20a%20relationship%20with%20drag-and-drop>)
- via the **Actions menu**:

![Menu - Add relationship](<lib/Menu - Add relationship.png>)

- by pressing the **shortcut Ctrl+T** and filling the properties in the right Pane
- with a click of the **toolbar icon** ![Icons - addRelationship](<lib/Icons - addRelationship.jpeg>)
- with a **right-click** anywhere in the central pane to display the **contextual menu**

![ER Diagram - contextual menu - add relationsh](<lib/ER Diagram - contextual menu - add relationsh.png>)

and choose 'Add Relationship'.

- from the Properties Pane of a child attribute

![Properties - Foreign Key relationship](<lib/Properties - Foreign Key relationship.png>)

### Create a relationship with drag-and-drop

> [!NOTE]
> By default in Hackolade Studio, a relationship created with a drag-and-drop mouse action is from an attribute in the child entity towards a primary key in the parent entity.  A parameter described below allows to change this behavior.

Click an attribute in an entity box, hold the mouse button, and drop it on an attribute of another entity, or of the same entity for a recursive relationship. While you drag, Hackolade Studio highlights the attributes with a compatible data type.

Two options in **Tools > Options > General** set the direction of the drag, as described in [Options dialog](Optionsdialog.md):

- **FK relationships drag&drop behavior**: by default **From child to parent**, so you drag the attribute of the child entity onto the parent attribute.
- **FK relationships ctrl+drag&drop behavior**: by default **From parent to child**, so you press Ctrl (Cmd on macOS) while you drag the primary key of the parent entity towards the child entity.

You can use both directions without changing the parameters: a plain drag goes one way, and a drag with Ctrl or Cmd goes the other way. Press and hold Ctrl or Cmd before you click the attribute, and keep it pressed until you release the mouse button. When you change one of the two parameters, Hackolade Studio automatically sets the other one to the opposite direction.

#### From child to parent

Drop the child attribute exactly on the parent attribute. The child attribute must exist before you drag it.

#### From parent to child

You choose the child attribute by where you release the mouse button:

- on an existing attribute of the child entity: that attribute becomes the child attribute of the relationship.
- anywhere else in the child entity box, for example between two attributes, where a line shows the position: if the child entity has an attribute with the same name as the parent attribute and a compatible data type, Hackolade Studio uses it; otherwise, it inserts in the mouse cursor position a copy of the parent attribute, with the same data type. You can rename the new attribute afterwards.

This direction is useful in dimensional modeling: in one action, you add the primary key of a dimension table to a fact table and create the foreign key relationship.

#### Key of the parent attribute

In relational targets, and other targets where a foreign key must point to a primary key or a unique key, the parent attribute of the relationship is a primary key or, when the target allows it, a unique key. When the parent attribute is neither a primary nor a unique key:

- if the parent entity has no primary key, Hackolade Studio makes the parent attribute the primary key of the parent entity.
- if the parent entity already has a primary key, Hackolade Studio does not create the relationship. When you drop on the parent attribute, a warning tells you so. Make the parent attribute a key first, or create the relationship from the Properties Pane.

#### Composite keys

With drag-and-drop, you create a relationship between one parent attribute and one child attribute. For a composite primary key, create the relationship on one attribute, then add the other pairs of attributes in the Properties Pane of the relationship, as described in [Define composite key constraints](<https://hackolade.com/help/Definecompositekeyconstraints.html#Foreign%20key%20relationships>).

### Relationship name

Since version v8.4.2, the technical name property can be derived automatically based on [naming conventions](Namingconventions.md) rules, just like other model objects.

When creating a relationship manually (via the Actions menu, the Ctrl+T shortcut, the toolbar icon, the contextual menu), you are free to enter any name for the new relationship in the properties pane.

When creating a relationship via drag-and-drop, the relationship name is automatically assembled, based on a configuration in Tools > Options > General\
![FK relationship name configuration](<lib/FK relationship name configuration.png>)\
where the possible variable keywords are\
![FK relationship name configuration keywords](<lib/FK relationship name configuration keywords.png>)

In the configuration, you may enter constants before, in between, and after the keywords. For example:\
*FK \<childEntity> to \<parentEntity> \<parentAttribute>*

Remember that you may want a different configuration, depending on whether or not naming conventions are enabled. The above example, with naming convention with conversion to snake_case could result in this example:\
*fk_orders_customers_cust_id*

Note also that when creating a new relationship with a name conflicting with an existing one, the new name will be automatically appended with a number.

You may edit a relationship name created automatically with drag-and-drop.

### Relationship lines

Hackolade documents and helps visualize 2 types of relationships: foreign key and foreign master. The foreign key relationship is the unique identifier of the data. The foreign master relationship identifies the master for the duplicated field of the denormalized data.

Hackolade adopts an IE-like notation (Information Engineering with [crow's foot](<https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model#Crow's_foot_notation> "target=\"_blank\"") notation) applied to physical models in order to display multiplicities on each side of the relationship to represent the cardinality:

<table style="width:20%">
<colgroup><col style="width:29%"><col style="width:71%"></colgroup>
<thead>
<tr>
<th>Symbol</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="lib/Relationship cardinality - one.png" alt="Relationship cardinality - one"></td>
<td>only one</td>
</tr>
<tr>
<td><img src="lib/Relationship cardinality - many.png" alt="Relationship cardinality - many"></td>
<td>many</td>
</tr>
<tr>
<td><img src="lib/Relationship cardinality - zero-to-one.png" alt="Relationship cardinality - zero-to-one"></td>
<td>zero or one</td>
</tr>
<tr>
<td><img src="lib/Relationship cardinality - zero-to-many.png" alt="Relationship cardinality - zero-to-many"></td>
<td>zero or more</td>
</tr>
<tr>
<td><img src="lib/Relationship cardinality - one-to-many.png" alt="Relationship cardinality - one-to-many"></td>
<td>one or more</td>
</tr>
</tbody>
</table>

You may have noticed that one side of the relationship has crow's foot cardinality displayed in blue on the parent side, and red on the child side.

<table style="width:20%">
<colgroup><col style="width:29%"><col style="width:71%"></colgroup>
<thead>
<tr>
<th>Symbol</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="lib/Relationship child cardinality - one.png" alt="Relationship child cardinality - one"></td>
<td>only one</td>
</tr>
<tr>
<td><img src="lib/Relationship child cardinality - many.png" alt="Relationship cardinality - many"></td>
<td>many</td>
</tr>
<tr>
<td><img src="lib/Relationship child cardinality - zero-to-one.png" alt="Relationship child cardinality - zero-to-one"></td>
<td>zero or one</td>
</tr>
<tr>
<td><img src="lib/Relationship child cardinality - zero-to-many.png" alt="Relationship child cardinality - zero-to-many"></td>
<td>zero or more</td>
</tr>
<tr>
<td><img src="lib/Relationship child cardinality - one-to-many.png" alt="Relationship child cardinality - one-to-many"></td>
<td>one or more</td>
</tr>
</tbody>
</table>

Typically, a relationship identifies a parent field within a parent collection on one side, and a child field within a child collection. Below is a simplified example... Say we have a master collection of customers, each identified by a unique id. When creating a document for each sales order, the customer name and address are repeated so as to avoid having to perform joins each time an order is accessed.

![Relationships and denormalization](<lib/Relationships and denormalization.png>)\
Three relationships can be documented in the model:

- a foreign key relationship for the customerID in the customers collection
- a foreign master relationship for the customerName
- a foreign master relationship for the customer address

Occasionally, it might be needed to model recursive relationships where the parent and child collections are identical. In effect they are siblings:\
![Relationships - siblings](<lib/Relationships - siblings.png>)

The ERD entity boxes have been enriched with visual indicators. Here is a list of abbreviations:\
**fk:** foreign key\
**fm:** foreign master\
**dk:** destination or denormalized key (parent of a foreign key.) Marks keys that are the parent of a foreign key or are denormalized elsewhere in the model.\
**dm:** destination or denormalized master (parent of a foreign master.) Marks non-key attributes that are the parent of a foreign attribute or are denormalized elsewhere in the model.

Both dk and dm attributes allow access to the Where-Used function in the contextual menu to find all the places in the model where they are denormalized.

## Composite relationships

In RDBMS plugins, it is possible to represent composite (aka compound) foreign key relationships

![Relationships - composite foreign keys](<lib/Relationships - composite foreign keys.png>)

## Adjust relationship lines

With large and complex relational models, the automatic positioning of foreign key relationship lines might look insufficiently organized. As a user, you might want to adjust the lines differently.

### Automatic or manual adjustments

You may move entity boxes around by dragging the box title bar, in which case the existing lines follow and auto-adjust. Or you may choose to adjust lines separately, as described below.

![Adjustable_relationship_lines_medium](lib/Adjustable_relationship_lines_medium.gif)

### Line geometries

In ERDs (hence excluding here graph diagrams, where edges tend to be curved), there are 2 geometries: orthogonal or oblique.

An orthogonal line is one where the segments can only be vertical or horizontal. As a result, the angle between the line and the entity boxes can only be 90 degrees. An orthogonal line can be straight if it has a single segment. If multi-segment, the segments can only have a 90-degree angled elbow between them.\
![ER lines - orthogonal](<lib/ER lines - orthogonal.png>)

An oblique line must have a single segment and be straight. The angle between the line and an entity box can be anything, including 90 degrees in some cases. Oblique lines are often used in star schemas, but not only.\
![ER lines - oblique](<lib/ER lines - oblique.png>)

### Line anchors and segments

When you select a line, it gets highlighted, and nodes appear at each end, plus in middle segments, if any. Nodes are are used to move the anchors and segments, by click-and-drag. The mouse cursor when clicking indicates the possible direction(s) you may drag the node.

Each line has 2 anchors, one on each end and represented by a node, attached to their respective entity box. Middle segments, i.e. segment other than the ones at the end of the line, each have a node in the middle of the segment.

![ER lines - 3 segments](<lib/ER lines - 3 segments.png>)

A line may have one or more segments, depending on the relative positions of the entity boxes and the line anchors. We don't advise this, but it is possible for a line to have as many as 7 segments.\
![ER lines - max segments](<lib/ER lines - max segments.png>)

The number of segments is automatically adapted when you move anchors to a different side of its entity box.

### Movements

You may move:

- the whole line, whether orthogonal or oblique,
- each anchor,
- or each individual segment of a line.

To move a line, just grab anywhere in the line, and move in any direction. Depending on the direction you drag, segments and anchors are moved, anchors may change box sides, and the number of segments are automatically recalculated.\
![ER lines - moving entire line](<lib/ER lines - moving entire line.png>)

To move a single segment at a time, you may grab the node in the middle of the segment, or the anchor if it connects to an entity box. As you click on the node, the mouse cursor turns into a 2-headed arrow indicating the possible directions that you can drag.\
![ER lines - 3 segments movements](<lib/ER lines - 3 segments movements.png>)

As segments get extended past the anchor of the line, the number of segments may be recalculated, and the anchor moved accordingly. The application will not allow a line to be hidden by any part of an entity box to which it is attached.\
![ER lines - 4 segments movements](<lib/ER lines - 4 segments movements.png>)

Similarly, the number of segments can be reduced by aligning parallel segments, or by moving an anchor to a box side closer to the opposite anchor.

Since an oblique line can only have a single segment, the anchors on each end can only be attached to the one or maximum 2 sides of the entity box that are facing the other anchor.\
![ER lines - oblique movements](<lib/ER lines - oblique movements.png>)

Each anchor can be moved, but is restricted to the one or maximum 2 sides of the entity box, so as to avoid having the line covered by any part of the entity box.\
![ER lines - oblique movements horizontal](<lib/ER lines - oblique movements horizontal.png>)

At any time, you may switch geometry, which will restore the line to default anchors\
![ER lines - style and gemetries](<lib/ER lines - style and gemetries.png>)
