# Saved Views, Column Order, Favorites, and Search

This page covers the workspace features: Saved Views, column order and pinned columns, favorite and recent DataTables, and the search across DataTables in the **Search** tab. None of these features change DataTable data.

## Saved Views

A Saved View is a named combination of the following Browse settings:

- the Browse search text and the column it searches
- the typed column filters
- the sort
- the hidden columns
- the column order and the pinned columns
- the calculated columns and the conditional formatting rules (see [Balance Analyzer, Calculated Columns, and Conditional Formatting](15_Analyze_And_Calculated_Columns.md))

Column widths are not part of a view; they stay in the table's layout. A view is offered for every DataTable that uses the same row struct as the table it was saved from.

### My Views and Project Views

| Scope | Stored in | Use |
|---|---|---|
| **My Views** | `Saved/DataTablePro/Workspace.json` in the project folder | Personal views, stored for you only. The file also holds your favorites and recent tables. It is not meant for source control |
| **Project Views** | `Config/DataTablePro/SharedViews.json` in the project folder | Views for the whole team. Check the file in to share it. DataTable Pro writes it only when you save, update, rename, or delete a project view |

### Save a View

1. Load a DataTable in **Browse** and set up the search, filters, sort, and columns.
2. Open **Views** in the Browse toolbar.
3. Select **Save as My View...** or **Save as Project View...**.
4. Enter the **View name:** and select **OK**.

A view with the same name, scope, and row struct is replaced. View names can have at most 64 characters and cannot contain line breaks or tabs.

The name of the view you saved or applied last is shown in parentheses next to **Views**.

### Apply, Update, Rename, or Delete a View

Open **Views**. The menu lists the views for the row struct of the loaded table under **My Views** and **Project Views**. Each view has a submenu:

| Entry | Action |
|---|---|
| **Apply** | Show this table with the view's search, filters, sort, columns, calculated columns, and formatting rules |
| **Update with Current View** | Replace the saved view with the current search, filters, sort, and columns |
| **Rename...** | Give the view a new name |
| **Delete...** | Delete the view after a confirmation. The DataTable is not changed |

When you apply a view to a table whose columns differ (for example after a column was renamed or removed), the view is applied without those columns and a notification names them. A search that was saved for a column that no longer exists is not widened to all columns; it is left out. Filter values are checked again against the current column types.

### Default View

**Default View** clears the search, the column filters, and the sort, and shows all columns in row struct order without pinned columns. Column widths, calculated columns, and formatting rules are kept.

### Reload View Files

Select **Reload View Files** after the view files changed outside the editor, for example after a source control update of `SharedViews.json`. Before every write, DataTable Pro also reads the file again, so views that a teammate or another editor added in the meantime are kept.

### View Files from Newer Versions, Damaged Files, and Read-Only Files

- **Views that this version cannot read are kept unchanged.** A view written by a newer version of DataTable Pro, or edited by hand in a way this version does not understand, stays in the file as it is. It is never removed or converted.
- **A file this version cannot read is never changed.** If a view file was written with a newer file format or is not valid JSON, the **Views** menu shows the problem, and DataTable Pro does not change the file until it is fixed or removed.
- **Read-only files are not forced writable.** If `SharedViews.json` is read-only, for example because it is not checked out, nothing is written and a message asks you to check the file out or make it writable.
- Calculated columns and formatting rules stored in a view that this version cannot read are kept unchanged and are not applied; the current ones stay.

## Column Order and Pinned Columns

Open **Columns** > **Arrange and Pin** in the Browse toolbar.

| Entry | Action |
|---|---|
| **Row Struct Order, No Pins** | Show the columns in row struct order without pinned columns |
| *Column name* > **Pin (show first)** | Pin the column |
| *Column name* > **Unpin** | Remove the pin (pinned columns are marked **(pinned)** in this menu) |
| *Column name* > **Move Left** / **Move Right** | Move the column one place. Pinned columns move among the pinned columns, the other columns among the other columns |

Pinned columns are shown first, directly after **Row Name**, in the order you pinned them. Their header starts with a dot (`•`).

**Pinned columns are not frozen.** Pinning changes the column order only: pinned columns scroll horizontally together with the other data columns.

**Row Name stays visible.** When you scroll the grid sideways, the row names stay at the left edge of the grid. Click a name there to select the row (the active cell moves to that row in its column); double-click it to go to the row's **Row Name** cell, for example to rename the row. The mouse wheel scrolls the rows there as well. The row context menu is only on the grid itself.

Column order and pinned columns are stored with the table's layout, like column widths and hidden columns. **Columns** > **Reset Layout** restores the row struct order and removes all pins; it keeps calculated columns and formatting rules.

## Favorites and Recent DataTables

The project browser on the left has a star column.

1. Click the star next to a DataTable to add it to your favorites. Click it again to remove it.
2. Use the toggles next to the browser search field:

| Toggle | Shows |
|---|---|
| **All** | All DataTables of the project |
| **Favorites** | Only your favorite DataTables |
| **Recent** | The DataTables you opened last, most recent first (up to 15) |

The toggles combine with the browser search field (**Search DataTables...**). Favorites and recent tables are stored for you only, in `Saved/DataTablePro/Workspace.json`.

## Search Across DataTables

The **Search** tab finds text in row names and cell values of many DataTables at once. It only reads; nothing is changed.

1. Open the **Search** tab.
2. Enter the text in the search field.
3. Choose which DataTables to search:
   - **All DataTables**: every DataTable of the project. Each one is loaded while it is searched.
   - **Listed DataTables**: the DataTables the project browser currently lists, with its search and its **All**, **Favorites**, or **Recent** mode.
   - **Favorite DataTables**: only your favorites.
4. Set the options:

| Option | Effect |
|---|---|
| **Match case** | Upper and lower case must match |
| **Whole cell** | The whole cell, or the whole row name, must equal the search text |
| **Row names** | Search row names |
| **Values** | Search cell values. Structs, arrays, and references are searched in their text form, as the table shows them |

5. Press **Enter** or select **Search**.
6. Double-click a result to open the cell in **Browse**.

The result list has the columns **DataTable**, **Row**, **Column**, and **Value**. A match in a row name shows **(row name)** in the **Column** column.

### Limits

- **The result is bounded.** The search stops at 10,000 matches and says that the result is incomplete. Make the search more specific in that case.
- **The search can be cancelled.** DataTables are loaded and searched one at a time. While the search runs, the button shows **Cancel**. After a cancel, the status says that not every DataTable was searched.
- **Incomplete asset list.** If the Asset Registry is still scanning the project, the status says so, because DataTables it has not found yet were not searched. Search again when the scan is complete.
- **Assets that cannot be loaded** as DataTables are reported in the status and were not searched.
- Calculated columns are not searched.

Previous: [Import and Merge](13_Import_And_Merge.md) · [Documentation Index](INDEX.md) · Next: [Balance Analyzer, Calculated Columns, and Conditional Formatting](15_Analyze_And_Calculated_Columns.md)
