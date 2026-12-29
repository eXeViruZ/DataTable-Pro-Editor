# Editing Values and Rows

This page explains how to change values, how to use the **Details** area, and how to add, rename, and delete rows. To edit many cells at once, see [Spreadsheet Editing](11_Spreadsheet_Editing.md).

## Edit a Cell

1. Click a cell. It is now the active cell.
2. Type the new value.
3. Press **Enter** to write it and go one row down, or **Tab** to write it and go to the next cell.

**Esc** drops what you typed. The value is written at once and is one Undo step, but the file is not saved yet.

In a number cell, and in every cell you reach with the keyboard, typing replaces the old value. When you click into a text, the cursor is where you clicked, so you can change a part of it. **F2** puts the cursor into the text without the mouse.

| Value | How to change it |
|---|---|
| Text, name | Type it. For line breaks, click the pen that appears in the cell while the pointer is on the row. It is there for columns with the setting **Multi-line Text** in the row struct (in C++: `meta = (MultiLine = "true")`) |
| Number | Type it, or drag left and right in the cell. You can also [calculate](11_Spreadsheet_Editing.md#calculate-in-a-cell): `*1.1` |
| Boolean | Click the check box |
| Enum | Choose from the list |
| Flags, and texts with a list of allowed values | Click the arrow and choose. For flags, **All** and **None** set all of them |
| Color | Click the color |
| Asset or class | Click the arrow and pick one, or drag an asset from the Content Browser onto the cell |
| Struct, list, map, Gameplay Tags, and all others | Click the arrow. Unreal's own editor for this value opens at the cell |

Write decimal numbers with a point. `0,5` is understood too, but a number such as `1,234` can mean two things and is refused with a message.

After you click a number, the mouse wheel over this cell changes it: by 1, or by 0.1 for decimal numbers. To scroll the table instead, move the pointer to another cell.

A list, map, or struct can also be shown [in several columns](24_Split_Columns.md).

### Values That Are Refused

DataTable Pro never cuts or guesses a value. When it does not fit, a message says why, and the old value stays. For example:

- The number is outside the range that the column allows. Point at the title of the column to see the range.
- The asset does not exist or has the wrong type.
- The Gameplay Tag does not exist in the project.
- The value may not be empty.

### Values That Are Not Used Right Now

Some values only matter when another setting is on. Such a cell is paler, and its tooltip says *Not used at the moment. Used when: …*. You can still edit it.

### Localized Text Is Protected

Unreal finds the translations of a text by its key. When you change a text in a cell, it keeps its key, as in Unreal's own editors. The translations stay, but they are outdated until somebody updates them. If another text of the table uses the same key, the changed text gets a new one.

Two kinds of text cannot be overwritten, neither in a cell nor with paste, fill, replace, or import:

- **A text that shows an entry of a String Table.** Change it in the String Table, or choose another entry in **Details**.
- **A text that Unreal puts together from other values**, for example a number or a date. Change it in **Details**.

## The Details Area

Click **Details** in the second toolbar line. The area beside the table shows all values of the selected row, as in Unreal's own **Details** panel. Use it for long texts, nested structs, and everything that is easier to edit with more room.

With several selected rows, a change is written to all of them. The title says so: *12 rows: a change is written to all of them*. This works for up to 500 rows. For more, use [Bulk Edit](10_Filters_Bulk_Edit_And_Statistics.md#bulk-edit) or [write a value into all marked cells](11_Spreadsheet_Editing.md#write-one-value-into-many-cells).

## Select Rows

- Click a cell or a row to select the row.
- **Ctrl+click** adds or removes a row.
- **Shift+click** beside the row names selects all rows in between.
- **Ctrl+A** selects all rows that are shown.

The number of selected rows is in the line below the table.

## Add, Copy, Rename, and Delete Rows

| To do this | Do that |
|---|---|
| Add a row | Click **Add Row** or press **Ctrl+N**, then type its name |
| Duplicate rows | Select them and press **Ctrl+D** |
| Copy rows into another table | See [Copy and Paste Rows](17_Row_Operations.md#copy-and-paste-rows) |
| Rename a row | Click its name, change it, and press **Enter** |
| Rename several rows | Select them and press **F2**. See [Rename Rows](17_Row_Operations.md#rename-rows) |
| Delete rows | Select them and press **Ctrl** and **-**, or click **Delete** in the toolbar |
| Change their order | Drag them with the handle that appears beside the row name, or press **Alt+Up** and **Alt+Down**. See [Move Rows](17_Row_Operations.md#move-rows-in-the-table-order) |

Every row needs its own name. When the name is already taken, a message says so and the row keeps its old name.

When other assets use the DataTable, a message after the renaming offers **Update References...**. See [Rename Rows](17_Row_Operations.md#update-row-handles-in-datatables).

### Delete Rows

DataTable Pro asks before it deletes more than one row. **Ctrl+Z** brings the rows back.

The **Delete** key does two different things:

- **In a cell**, it sets the value back to its default. With several marked cells it opens the preview of [Clear Cells](11_Spreadsheet_Editing.md#clear-cells).
- **After you clicked beside a row name**, it deletes the selected rows.

For assets, Blueprints, and actors, these commands work a little differently. See [Data Assets and Other Assets](20_Data_Assets_And_Other_Assets.md#create-duplicate-rename-and-delete), [Blueprints and Components](21_Blueprints_And_Components.md), and [Level and Running Game](22_Level_And_Running_Game.md#edit-actors).

## Context Menu

Right-click a row:

| Entry | What it does |
|---|---|
| **Add Row** | Adds a row (**Ctrl+N**) |
| **Copy Selected Rows** | Copies the selected rows with all columns and a line of column names, for another table or a spreadsheet |
| **Duplicate Row** | Duplicates the selected rows (**Ctrl+D**) |
| **Rename Rows...** | Renames the selected rows with a preview |
| **Row Operations** | The same entries as **Rows** in the toolbar. See [Row Operations](17_Row_Operations.md) |
| **Copy Row Name** | Copies the name of the row |
| **Find References to Row** | Lists what uses this row. See [References](16_References.md) |
| **Copy Cell Value** | Copies the value of the active cell |
| **Cells** | The same entries as **Cells** in the toolbar. See [Cells Menu](11_Spreadsheet_Editing.md#cells-menu) |
| **Copy Row as CSV** | Copies the values of the row as one CSV line |
| **Delete Row** | Deletes the selected rows |

Tables of assets, Blueprints, actors, and String Tables have more entries, for example **Show in Content Browser** or **Focus in Viewport**.

A double-click on a row opens the DataTable or the asset in Unreal's own editor. For an actor, it moves the camera to it.

## Undo and Save

- **Ctrl+Z** undoes the last change, and **Ctrl+Y** or **Ctrl+Shift+Z** does it again. While you type in a cell, **Ctrl+Z** first takes back your typing.
- **Ctrl+S** or **Save** in the toolbar saves the table that is shown. Nothing is saved before you do that.

Everything on this page is an Undo step, with one exception: creating, duplicating, renaming, and deleting assets and Blueprints cannot be undone.

## Keyboard Shortcuts

The help icon at the end of the second toolbar line shows this list in the editor. On a Mac, use **Cmd** instead of **Ctrl**.

| Shortcut | Action |
|---|---|
| **Move and select** | |
| Arrow keys, Page Up, Page Down | Go to another cell |
| Home, End | First or last column |
| Ctrl + arrow key, Home, or End | Edge of the table |
| Tab, Shift+Tab | Next or previous cell of the row that can be edited |
| Shift + one of the keys above except Tab, Shift+click | Mark a range of cells |
| Ctrl+A | Select all rows |
| **Edit** | |
| Enter, Shift+Enter | Write the value and go down or up |
| Ctrl+Enter | Write the value into all marked cells |
| `=Damage*2`, `*1.1`, `+=5` | Calculate in a cell with a number |
| F2 | Edit inside the text. With several rows: rename them |
| Delete | Back to the default value |
| Esc | Drop what was typed, end the marked range |
| Ctrl+C, Ctrl+X, Ctrl+V | Copy, cut, and paste, also from and to Excel and Google Sheets |
| Ctrl+Shift+V | Paste with options |
| Ctrl+Z, Ctrl+Y | Undo and redo |
| **Rows** | |
| Ctrl+N, Ctrl+D | Add a row, duplicate the selected rows |
| Ctrl+C, Ctrl+V after a click beside a row name | Copy the selected rows with all columns, paste them into any table |
| Ctrl and - | Delete the selected rows |
| Alt+Up, Alt+Down | Move the selected rows |
| **Table** | |
| Ctrl+S | Save |
| Ctrl+F, F3, Shift+F3 | Find and replace, next and previous match |
| Ctrl+G | Go to a row |
| Click a column title, drag it | Sort by the column, move the column |

While the cursor is inside a text, Left, Right, Home, and End move the cursor. The keys work while the table has the focus. In a search field or another text field they edit the text there.

In most windows that DataTable Pro opens, for example a preview, **Enter** clicks the main button and **Esc** cancels. To confirm a deletion, click its button.

Previous: [String Tables and Translations](23_String_Tables_And_Translations.md) · [Documentation Index](INDEX.md) · Next: [Spreadsheet Editing](11_Spreadsheet_Editing.md)
