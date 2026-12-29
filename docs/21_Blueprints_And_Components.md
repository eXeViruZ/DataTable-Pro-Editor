# Blueprints and Components

DataTable Pro shows the default values of many Blueprints side by side. Every Blueprint is a row. Its variables and the values of its components are columns.

## Open Blueprints

1. Click **Blueprints** above the list on the left. The list shows the classes that Blueprints of your project are made from.
2. Click a class, for example the base class of your enemies. The table shows every Blueprint made from it, also the ones made from other Blueprints of this class.

In the Content Browser you have two more ways:

- Right-click a Blueprint and choose **Edit All '…' Blueprints in DataTable Pro** to open all Blueprints with the same parent class.
- Select some Blueprints, right-click, and choose **Edit in DataTable Pro** to open only these.

DataTable Pro asks first when 100 or more of the Blueprints are not loaded yet.

## Choose the Columns

The table starts with the variables of these Blueprints and a few component values that are often needed. To add others, for example the mesh, the intensity of a light, or the walk speed:

1. Choose **Columns > Choose Columns...**.
2. Type a component, a property, or a category, for example `mesh material`. The number beside a property says how many of the Blueprints have it.
3. Check what you want to see and click **Apply**.

**Parent Class**, **Folder**, and **Status** are in the same list. **Status** says whether the file has unsaved changes, and what source control said about it last.

A cell stays empty when the Blueprint does not have this variable or component.

## Edit the Values

Edit the cells as in every other table, one by one or many at once. See [Editing Values and Rows](03_RowEditor.md) and [Spreadsheet Editing](11_Spreadsheet_Editing.md).

A change is written to the class defaults of the Blueprint, or to its component. Child Blueprints and actors in the level that still have the old default follow, as in the Blueprint editor. **Ctrl+Z** undoes the change.

Some components that come from a parent class cannot be changed in the child Blueprints. The message then names the component; change it in the parent.

To change the actors in a level instead of the Blueprint, open them on the [Level](22_Level_And_Running_Game.md) page.

## Compile

The icon beside each name shows the state of the Blueprint: compiled, changed since it was compiled, compiled with warnings, or compiled with errors.

- Click **Compile (n)** in the toolbar to compile all Blueprints of the table that have changes. Parents are compiled first.
- To compile only some of them, select their rows, right-click, and choose **Compile**.
- Double-click a row to open the Blueprint, for example to read its errors.

Then save with **Ctrl+S** or **Save (n)**.

## Change Components of Many Blueprints

You can add, rename, or remove a component on several Blueprints at once.

1. Select the rows.
2. Right-click and open **Components**.
3. To add a component, open **Add** and choose its class.
4. To rename or remove one, open it in the list and choose **Rename...** or **Remove**.

The change is one Undo step for all rows. Numbers such as *(2 of 5)* behind a name say that only some of the selected Blueprints have this component.

A component that comes from the parent class is listed, but it can only be renamed or removed in that class.

After you added a component, use **Columns > Choose Columns...** to show its values.

## Create, Duplicate, Rename, and Delete

**Add Blueprint** creates a new Blueprint made from the class of the table. The other commands work as for Data Assets, and like them they **cannot be undone**. See [Create, Duplicate, Rename, and Delete](20_Data_Assets_And_Other_Assets.md#create-duplicate-rename-and-delete).

Previous: [Data Assets and Other Assets](20_Data_Assets_And_Other_Assets.md) · [Documentation Index](INDEX.md) · Next: [Level and Running Game](22_Level_And_Running_Game.md)
