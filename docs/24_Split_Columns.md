# Split Columns

Some values have several parts: a struct, a list, a map, flags. Split such a column, and every part gets a column of its own. You can then edit, sort, filter, fill, and paste the parts like every other column. The data does not change, only the view.

## Split and Join

1. Choose **Columns > Split into Columns**.
2. Check the column. Its parts appear in its place.
3. To join it again, uncheck it.

The menu of a column has the same commands. Point at the title of the column and click its arrow, or right-click the title:

| Value | Entry in the column menu | You get |
|---|---|---|
| Struct | **Show Members as Columns** | One column for each member, for example *Stats > Damage* |
| List (array) | **Show Elements as Columns** | One column for each element, for example *Tags [0]*. For a list of structs, one for each member: *Drops [0] > Weight* |
| Map | **Show Entries as Columns** | One column for each key, for example *Resistances [Fire]* |
| Flags | **Show Flags as Columns** | One column for each flag, to turn on and off |
| Instanced Struct | **Show Members of Every Type as Columns** | The type, and one column for each member of every type in use |
| Text | **Show Languages as Columns** | The translations. See [String Tables and Translations](23_String_Tables_And_Translations.md#show-translations) |

**Collapse '…' into One Column** joins the parts again. A part that has parts of its own, for example a struct inside a struct, can be split further.

DataTable Pro remembers split columns for each table. [Saved views](14_Saved_Views_Favorites_And_Search.md#saved-views) keep them too. **Columns > Reset Layout** joins all of them.

## Lists

There are as many columns as the longest list has elements. A row with a shorter list shows an empty cell with **+**.

- **Add an element in one row:** click **+**, or type a value. Fill the elements in order: element 2 needs element 1.
- **Add or remove elements in many rows:** select the cells, then choose **Cells > Add Element** or **Cells > Remove Element**. When you remove an element, the ones behind it move up. With several rows, a preview opens first.
- **Make the lists longer:** choose **Add Column for '…'** in the column menu. It shows one more place. Nothing is written until you enter a value.

A list can be split into up to 200 columns. When it has more, a message says how long the longest list is.

## Maps

There is a column for every key that at least one row uses. When the keys are the values of an enum with up to 16 entries, all of them are shown.

- **Add an entry in one row:** click **+**, or type a value.
- **Use a new key:** type it under **Add Column for Key** in the column menu and press **Enter**. Nothing is written until you enter a value.
- **Remove an entry:** select the cells and choose **Cells > Remove Element**.

When the message *No row has an entry yet.* appears, there is no key to show. Add the first entry in **Details**.

## Structs and Instanced Structs

A struct has the same members in every row, so every row has all the columns.

An Instanced Struct can hold a different type in every row. After splitting:

- The column that ends in *[Type]* shows the type of each row. It only shows it. To choose or change the type, select the row and use **Details**, or join the column and click the arrow in its cell.
- The members of all types that are in use have columns.
- A cell is locked when the row holds another type. Its tooltip names the type the row holds.

## What Cannot Be Split

- Sets
- Maps whose keys are structs other than Gameplay Tags, decimal numbers, or Booleans
- Lists of objects that belong to the asset itself. Edit them in **Details**

Previous: [Spreadsheet Editing](11_Spreadsheet_Editing.md) · [Documentation Index](INDEX.md) · Next: [Search, Find and Replace, Columns, and Navigation](04_Search_Filter_Sort.md)
