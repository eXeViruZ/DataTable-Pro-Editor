# Row Operations

This page explains how to create, copy, rename, and move several rows at once, make Data Assets of them, and find duplicates. All commands are under **Rows** in the toolbar. You also find them in the context menu of a row, under **Row Operations**.

To add or delete single rows, see [Add, Copy, Rename, and Delete Rows](03_RowEditor.md#add-copy-rename-and-delete-rows).

A composite DataTable has no rows of its own. Change its parent tables instead.

## Create Rows

1. To copy a row, or to insert the new rows after it, select that row first.
2. Choose **Rows > Create Rows...**.
3. Set the names:

| Field | Meaning |
|---|---|
| **Prefix** | The text before the number, for example `Enemy_` |
| **Start** | The first number |
| **Step** | The difference between two numbers |
| **Digits** | The least number of digits. With 3, the number 1 becomes `001`. 0 adds no zeros |
| **Next Free Number** | Starts after the highest number that the table already uses with this prefix and suffix |
| **Suffix** | The text after the number |
| **Rows** | How many rows to create, up to 1,000 |

4. Choose the **Values**: **Row struct defaults**, or a copy of the selected row.
5. Choose the **Position**: **At the end**, or after the selected row.
6. Check the names in the list. A name that cannot be used is marked with the reason.
7. Click **Create … Rows**.

The new rows are selected. **Ctrl+Z** removes all of them.

## Copy and Paste Rows

You can copy complete rows into another table, or into a spreadsheet and back.

1. Click beside a row name to select the row. Use **Ctrl+click** and **Shift+click** for more rows.
2. Press **Ctrl+C**, or choose **Rows > Copy Selected Rows**. All columns are copied, also hidden ones.
3. Open the other table.
4. Press **Ctrl+V**, or choose **Rows > Paste Rows...**.
5. Check the preview and click **Paste**.

- Rows are matched by name. A row that the table has already is updated. In a DataTable or String Table, the others are added.
- Columns are matched by name. Columns that the other table does not have are listed as *Not imported*.
- Between tables with the same row struct, the values are copied exactly.
- When you paste rows into the table they come from, you get copies with new names.
- Lines from a spreadsheet work too. The first line must have the column names, and one column the row names. See [Tables With Headings](11_Spreadsheet_Editing.md#tables-with-headings).

A table of assets does not get new rows this way. To create an asset for each line, use [Import and Merge](13_Import_And_Merge.md#create-data-assets-from-rows).

## Rename Rows

To rename a single row, click its name, change it, and press **Enter**. To rename several rows:

1. Select the rows.
2. Press **F2**, or choose **Rows > Rename Selected Rows...**.
3. Choose how:

| Mode | What it does |
|---|---|
| **Find and Replace** | Replaces a text in every name. **Replace with** may be empty |
| **Prefix / Suffix** | Adds a text before or after every name |
| **Renumber** | Gives the rows new numbered names, in the order that the table shows |

4. Check the list with the old and new names.
5. If other assets use these rows, click **Find References** and see [Update Row Handles in DataTables](#update-row-handles-in-datatables).
6. Click **Rename … Rows**.

The rows keep their place in the table. The whole renaming is one Undo step.

### What a Rename Allows

- Two rows can swap their names in one step.
- You can change only upper and lower case, for example `sword` to `Sword`.
- A name that is empty, too long, already taken, or has characters that are not allowed is marked in the list. As long as there is one, you cannot rename.

### Update Row Handles in DataTables

Other tables and assets find a row by its name. When you rename it, they still have the old name.

1. In the rename window, click **Find References**. DataTable Pro looks through the assets that use the table, up to 500 of them.
2. Keep **Update row handles in DataTables (same Undo step)** on. The list shows every row handle with its old and new name.
3. Rename the rows. The row handles in the list get the new names.

When you rename a single row in the table and other assets use the table, a message appears with the button **Update References...**. It opens the same search. You can rename several rows first and then click it once.

### Manual Follow-Up

DataTable Pro changes only row handles in DataTables. It lists everything else it finds, for example Blueprint nodes and default values, so that you can change these yourself. **Copy List** copies the list.

The search cannot find rows that are named in C++ code, in config files, or in names that are put together while the game runs. See [What the Scan Cannot Find](16_References.md#what-the-scan-cannot-find).

For keys of a String Table, see [Keys That Are in Use](23_String_Tables_And_Translations.md#keys-that-are-in-use).

### Rename Assets, Blueprints, and Actors

The same window renames assets, Blueprints, and actors.

- **Assets and Blueprints** are renamed as in the Content Browser: assets that use them are updated and may be saved with them. This cannot be undone.
- **Actors** get the new name in the Outliner. Several actors can have the same name.

## Move Rows in the Table Order

Drag the selected rows with the handle that appears at the end of the row name while the pointer is on the row. Near the upper and lower edge, the table scrolls.

Or use the menu **Rows**:

| Entry | What it does |
|---|---|
| **Move Up  (Alt+Up)**, **Move Down  (Alt+Down)** | Moves the selected rows one place |
| **Move to Top**, **Move to Bottom** | Moves the selected rows to the start or the end |
| **Store Sorted Order in Table** | Stores the order in which the table is sorted at the moment |

To move rows, the table must show its real order: end the sorting, and clear the search and the filters. For **Store Sorted Order in Table**, sort by a column first. Every move is one Undo step.

Assets, Blueprints, actors, and the rows of several tables in one view have no order of their own that you could change.

## Create Data Assets From Rows

**Rows > Create Data Assets from Rows** makes a Data Asset of every selected row, or updates the assets that exist already. See [Create Data Assets From Rows](13_Import_And_Merge.md#create-data-assets-from-rows).

## Find Duplicate Rows

1. Choose **Rows > Find Duplicate Rows...**.
2. Choose **Compare all columns**, or **Compare chosen columns** and turn on the columns.
3. Check the groups. Double-click a row to see it in the table.
4. Click **Select Duplicates (Keep First)** to select every row of a group except the first one, or **Select All in Groups** to select all of them.

Nothing is deleted. To remove the duplicates, check the selection and press **Ctrl** and **-**.

**Copy Report** copies the groups as text.

Previous: [Column Filters, Bulk Edit, and Statistics](10_Filters_Bulk_Edit_And_Statistics.md) · [Documentation Index](INDEX.md) · Next: [Saved Views, Saved Sheets, Favorites, and Search](14_Saved_Views_Favorites_And_Search.md)
