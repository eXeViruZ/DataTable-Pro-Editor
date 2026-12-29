# Saved Views, Saved Sheets, Favorites, and Search

This page explains how to keep an arrangement of columns and filters, come back to the same table quickly, and search a text in many DataTables. None of this changes your data.

## Saved Views

A saved view remembers how a table is shown:

- the search text and the column filters
- the sorting
- which columns are shown, their order, and the pinned columns
- split columns, and the columns you chose for assets, Blueprints, and actors
- calculated columns and formatting rules

A view can be used in every table with the same row struct or asset class. The widths of the columns are not part of it.

### Save a View

1. Set up the table the way you want to see it.
2. Open **Views** in the second toolbar line.
3. Choose **Save as My View...** or **Save as Project View...**.
4. Enter a name and confirm.

A view with the same name is replaced.

| Kind | Who sees it | File in the project folder |
|---|---|---|
| **My View** | Only you | `Saved/DataTablePro/Workspace.json` |
| **Project View** | Your team, when you check in the file | `Config/DataTablePro/SharedViews.json` |

### Apply, Update, Rename, or Delete a View

Open **Views** and click the name of a view to apply it. The button then shows its name.

The arrow beside the name opens more commands:

| Entry | What it does |
|---|---|
| **Apply** | Shows the table with this view |
| **Update with Current View** | Saves what you see now under this name |
| **Rename...** | Gives the view another name |
| **Delete...** | Deletes the view, after a question |

When the table does not have all columns of the view, the rest is applied and a message names the missing columns.

### Default View

**Views > Default View** removes the search, the filters, and the sorting, shows all columns in their normal order, and joins split columns. The widths, calculated columns, and formatting rules stay.

### Reload View Files

Choose **Views > Reload View Files** after you got a new `SharedViews.json` from source control.

If a message says that the file is read-only, check it out first. DataTable Pro does not change read-only files. It also does not change a view file that is damaged or was written by a newer version, and shows the problem in the **Views** menu.

## Saved Sheets

A saved sheet remembers a view and also what it shows: a table, all assets of a class, a group of assets, or several tables together. With one click you are back in the same place.

1. Open the table, the class, or the assets, and set up the view.
2. Choose **Views > Save as My Sheet...** or **Views > Save as Project Sheet...**. The two are stored in the same files as the views.
3. Enter a name and confirm.

To open it, click **Saved** above the list on the left and click the sheet.

Right-click a saved sheet for more:

| Entry | What it does |
|---|---|
| **Open with Saved View** | Opens the sheet as it was saved, also when you changed the view since |
| **Replace with Current Table and View** | Saves what you see now under this name |
| **Lock**, **Unlock** | A locked sheet cannot be replaced, renamed, or deleted. You can still edit the values in it |
| **Rename...**, **Delete...** | Changes the name or deletes the sheet. The tables and assets stay |

- The values are not saved with the sheet. It always shows the current ones.
- When an asset of the sheet was deleted since, the others open and a message names the missing one.
- To save actors, open all actors of a class. A view of a few selected actors cannot be saved.

## Column Order and Pinned Columns

Drag the title of a column to move it. To keep a column at the front, open its menu and choose **Pin Column**. Pinned columns come right after the row names. They scroll with the other columns; only the row names always stay in view.

**Columns > Arrange and Pin** does the same with a menu:

| Entry | What it does |
|---|---|
| **Original Order, No Pins** | Brings back the normal order |
| **Pin (show first)**, **Unpin** | Pins or unpins this column |
| **Move Left**, **Move Right** | Moves this column one place |

## Favorites and Recent DataTables

Click the star of an entry in the list on the left to make it a favorite. This works for DataTables, String Tables, and classes.

- **Favorites** shows only the entries with a star.
- **Recent** shows the last 15 tables and classes you opened.

Both are stored for you only.

## Search Across DataTables

The **Search** page finds a text in the row names and values of many DataTables.

1. Open the **Search** page and type the text.
2. Choose where to search:
   - **All DataTables**: every DataTable of the project
   - **Listed DataTables**: the DataTables that the list on the left shows
   - **Favorite DataTables**: only your favorites
3. Press **Enter**.
4. Double-click a result to go to the cell.

| Option | Effect |
|---|---|
| **Match case** | Upper and lower case must be the same |
| **Whole cell** | The whole cell or row name must be equal to the text |
| **Row names** | Searches the row names |
| **Values** | Searches the values |

- The search loads every DataTable it looks into. In a large project this can take a while. **Cancel** stops it and keeps the results found so far.
- It stops at 10,000 matches. Use a longer text then.
- It searches DataTables only. In a table of assets or a String Table, use **Search rows...** in **Browse**.

Previous: [Row Operations](17_Row_Operations.md) · [Documentation Index](INDEX.md) · Next: [Import and Merge](13_Import_And_Merge.md)
