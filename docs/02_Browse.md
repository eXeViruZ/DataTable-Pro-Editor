# Quick Start and Browse Workflow

This page leads a new user from opening DataTable Pro Editor to editing and saving a DataTable, and gives an overview of the panel.

## Quick Start

### 1. Open DataTable Pro Editor

Click the **DataTable Pro** button in the Unreal Editor toolbar.

The dockable DataTable Pro panel opens with the project DataTable browser on the left and the tabs **Browse**, **Compare**, **Snapshots**, **Quality**, **Analyze**, **References**, and **Search** on the right.

### 2. Select a DataTable

Select a DataTable in the project browser. The selected asset loads in **Browse** and its rows appear in the table.

### 3. Edit a Simple Property

1. Click a directly editable cell such as a String, Name, Text, integer, Float, Double, Boolean, or Enum property.
2. Enter or select the new value.
3. Confirm the edit.

The DataTable package is marked dirty. The asset is not automatically saved.

### 4. Edit a Complex Property

1. Locate a Struct, Array, Set, Map, Object Reference, Soft Object Reference, Class Reference, or Soft Class Reference column.
2. Use **Edit...** for the target value.
3. Change the value through Unreal Engine's built-in property editor.
4. Confirm the property edit.

Complex values remain visible as compact previews in the main table.

### 5. Select Rows or a Cell Range

- Use **Ctrl+Click** to add or remove individual rows from the selection.
- Use **Shift+Click** on a row to select a continuous row range.
- Click a data cell, then **Shift+Click** another data cell to select the rectangular cell range between them. The size of the range is shown as `rows × columns cells` next to the row counters.

### 6. Copy and Paste Cells

1. Select a cell range and press **Ctrl+C**. The cells are copied as tab-separated text, the plain clipboard format that spreadsheet applications read and write.
2. Copy cells in your spreadsheet application.
3. Click the start cell in DataTable Pro and press **Ctrl+V**.
4. Review the preview. It shows the current and the new value of every target cell and blocks values that do not fit the column type.
5. Select **Paste** (the button shows the number of changes, for example **Paste (12)**) to write all values as one Undo step, or **Cancel** to change nothing.

See [Spreadsheet Editing](11_Spreadsheet_Editing.md) for ranges, Paste Special, Fill Down, Fill Right, and Clear Cells.

### 7. Validate the Table

Select **Validate** in the Browse toolbar. The **Quality** tab opens and lists the findings of the built-in checks and of your project's validation profiles. Double-click a finding to jump to the cell. Validation never changes data. See [Validation and Data Quality Center](12_Validation_And_Data_Quality_Center.md).

### 8. Try Filters, Statistics, Bulk Edit, and Export Filtered

1. Open the drop-down arrow in a column header and apply a filter, for example a number `>=` a value.
2. Select **Statistics** to see Count, Min, Max, Sum, and Average of a numeric column for the filtered rows.
3. Select **Bulk Edit** to change a numeric column for the selected, filtered, or all rows. A preview is shown before **Apply**, and **Ctrl+Z** undoes the whole change.
4. Select **Export Filtered** to save the filtered rows as CSV.

See [Column Filters, Bulk Edit, Filtered Export, and Statistics](10_Filters_Bulk_Edit_And_Statistics.md) for details.

### 9. Save the DataTable

Save through Unreal Engine's normal workflow, for example with **Ctrl+S** or the editor's standard save commands.

## Project Browser

The project browser provides a project-wide list of DataTable assets with the columns **DataTable**, **Row Struct**, and **Rows**. Select an entry to load it into Browse. Double-click an entry to open the DataTable in Unreal Engine's own DataTable editor.

Use the browser search field (**Search DataTables...**) to narrow the asset list by name. The large-table warning appears when the loaded row count exceeds the configured threshold.

Click the star next to a DataTable to mark it as a favorite. The toggles **All**, **Favorites**, and **Recent** next to the search field show all DataTables, only your favorites, or the DataTables you opened last. See [Saved Views, Column Order, Favorites, and Search](14_Saved_Views_Favorites_And_Search.md#favorites-and-recent-datatables).

The list also defines the scope **DataTables in the list** in the Data Quality Center, so you can validate exactly the tables that match the browser search.

## Tabs

| Tab | Use it to |
|---|---|
| **Browse** | Inspect, edit, add, duplicate, delete, rename, search, sort, filter, fill, paste, import, and export DataTable rows |
| **Compare** | Compare two DataTables, inspect Added, Modified, Removed, and Unchanged rows, and apply selected differences to either table. See [DataTable Diff and Selective Diff Apply](05_Diff.md) |
| **Snapshots** | Create labeled snapshots of the table shown in Browse, compare and restore them, and run a three-way merge. See [Snapshots and Three-Way Merge](18_Snapshots_And_Three_Way_Merge.md) |
| **Quality** | The Data Quality Center: validate one, the listed, or all DataTables and review the findings. See [Validation and Data Quality Center](12_Validation_And_Data_Quality_Center.md) |
| **Analyze** | The Balance Analyzer: statistics, histogram, outliers, and column comparison of the table shown in Browse. See [Balance Analyzer, Calculated Columns, and Conditional Formatting](15_Analyze_And_Calculated_Columns.md) |
| **References** | See what the table's rows point to and which DataTables, Blueprints, and assets reference its rows. See [References](16_References.md) |
| **Search** | Search text in row names and cell values across DataTables. See [Saved Views, Column Order, Favorites, and Search](14_Saved_Views_Favorites_And_Search.md#search-across-datatables) |

## Browse Toolbar

The first toolbar row holds the actions on rows and cells:

| Control | Action |
|---|---|
| **Add Row** | Add a new row with default values (**Ctrl+N**) |
| **Duplicate** | Duplicate the selected row or rows (**Ctrl+D**) |
| **Rows** | Create several rows, rename selected rows, move rows in the table order, and find duplicate rows. See [Row Operations](17_Row_Operations.md) |
| **Delete** | Delete the selected row or rows (**Delete**) |
| **Cells** | Spreadsheet cell operations: Copy Cells, Copy Cells with Column Names, Paste Cells..., Paste Special..., Fill Down..., Fill Right..., Clear Cells..., and End Cell Range |
| **Bulk Edit** | Set, add, subtract, or multiply a numeric column with a preview |
| **Import...** | Merge rows from a CSV, TSV, or DataTable JSON file into this DataTable with a preview. See [Import and Merge](13_Import_And_Merge.md) |
| **Export** | **Export CSV** exports all rows of the loaded DataTable; **Export Filtered** exports only the rows that match the current search and column filters. See [Export](06_Export.md) |
| **Transfer** | Import profiles, batch export, and the source-control state of this DataTable. See [Import Profiles, Batch Export, and Source Control](19_Import_Profiles_Batch_Export_And_Source_Control.md) |
| **Validate** | Check this DataTable and show the results in the **Quality** tab |

When the panel is too narrow for all of them, the actions that do not fit move into an overflow menu at the end of the toolbar.

The second row holds the search field and the view controls:

| Control | Action |
|---|---|
| Search field and **All Columns** | Search the rows, in all columns or in one column. See [Search, Find and Replace, Columns, and Navigation](04_Search_Filter_Sort.md) |
| **Statistics** | Show or hide the numeric statistics bar |
| **Views** | Save, apply, and manage Saved Views. The button shows the name of the applied view. See [Saved Views, Column Order, Favorites, and Search](14_Saved_Views_Favorites_And_Search.md) |
| **Columns** | Show or hide columns, **Show All**, **Reset Layout**, **Calculated Columns...**, **Conditional Formatting...**, and **Arrange and Pin** |
| Reload icon | Reload rows from disk (tooltip: *Reload rows from disk*) |

In a narrow panel the view controls move to their own line below the search field, so the search field keeps its width; controls that still do not fit move into the overflow menu at the end of that line.

The status bar below the grid shows the row counters: the total `N rows`, `N of M shown` while a search or filter is active, `N selected`, and the cell range size such as `3 × 2 cells`.

## Scrolling the Grid

- The mouse wheel scrolls the rows.
- Hold **Shift** and turn the mouse wheel to scroll the columns sideways. The **Row Name** stays visible at the left edge of the grid.

## Manual Refresh

Use the refresh icon when the loaded DataTable or its source data changed outside the current DataTable Pro workflow. Refresh reloads the table view; save pending changes before refreshing when necessary.

## Expected Result

After completing the Quick Start, the chosen value is changed in the DataTable, the package is marked dirty, and the saved asset retains the change after reloading.

## Next Steps

- Review detailed editing and row operations in [Property Editing and Row Workflows](03_RowEditor.md).
- Learn search, replacement, columns, and navigation in [Search, Find and Replace, Columns, and Navigation](04_Search_Filter_Sort.md).
- Work with cell ranges in [Spreadsheet Editing](11_Spreadsheet_Editing.md).
- See clipboard troubleshooting in [Troubleshooting, FAQ, and Limitations](09_Troubleshooting_And_FAQ.md).

Previous: [Installation](01_Installation.md) · [Documentation Index](INDEX.md) · Next: [Property Editing and Row Workflows](03_RowEditor.md)
