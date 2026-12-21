---
description: Show or disable a custom property depending on the values of other properties, with the rules of the Custom Properties Editor of Hackolade Studio.
seoTitle: Dependency and disablement rules
image: lib/Custom props editor - rules.png
---
# Dependency and disablement rules

A custom property can depend on the value(s) of one or more other properties. In the [Custom Properties Editor](CustomPropertiesEditor.md), a property has two rules, in the **Rules** section:

- **Show this property only when** sets when the Properties Pane shows the property. A property without this rule is always shown. In the configuration file, this is written with the `dependency` keyword.
- **Disable this property when** sets when the Properties Pane disables the property: the user sees its value but cannot change it. A property without this rule is never disabled. In the configuration file, this is written with the `disabledOnCondition` keyword.

For example, a *Personal data categories* dropdown can be shown only when the *Contains personal data* checkbox is checked.

It is possible to create no-code cascading and embedded logic, if planned carefully...

In the left pane, a property with a rule is marked with an icon.

## Write a rule

1. Select the property.

2. Under **Show this property only when** or **Disable this property when**, click the **Add condition** button.

3. In the first condition, choose the property the rule tests, among the other properties of the same level, custom or out-of-the-box. You can type in the list to find it. A dropdown with several values, a list of attributes and the properties inside a block of properties cannot be tested.

4. Choose the test, and the value when the test needs one. The tests offered depend on the control of the property you test:

   | Control tested | Tests |
   | --- | --- |
   | **Yes / No** | **is checked**, **is unchecked** |
   | **Block of properties** | **is set**, **is never set** |
   | **Short text**, **Long text**, **Dropdown**, **Number** | **is**, **is not**, **is set**, **is never set** |

   For a dropdown, you pick the value among its choices. For a number, you type a number.

5. To test the value in additional properties, click the **Add condition** button again. The conditions combine with **and**: click **and** to switch to **or**, and back.

![Custom properties editor rules](<lib/Custom props editor - rules.png>)

To delete a condition, click the x at the end of its row. When you delete the last condition, the property is again always shown, or never disabled.

When you delete a property that a condition tests, the condition stays, and shows the key of the property followed by **(missing)**. Choose another property, or delete the condition.

A property hidden by its rule keeps its value in the data model.

## Rules on properties that have a rule of their own

When the property you test is itself shown by a rule, your property can stay hidden even when its own rule is satisfied, because the property it tests is itself hidden because it does not satisfy its own dependency rule.

## Rules shown as JSON

The editor shows simple rules as a list of conditions. A configuration file can also contain more advanced rules, for example a rule that tests a pattern or a length, or a rule that combines conditions in nested groups. For such a rule, the editor falls back to JSON: it shows the rule as JSON, with a message, and you can edit it there. The rule is valid, and the Properties Pane applies it.

The editor saves the JSON as you wrote it. When the rule fits the list form, the editor shows it as a list the next time you open it.

![Custom properties editor rule as JSON](<lib/Custom props editor - rule as JSON.png>)

While the JSON of a rule is not valid, the editor reports the error, and **Save** stays disabled. To start again from an empty rule, click **Reset rule**.
