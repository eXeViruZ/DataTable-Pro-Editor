# Search, Find and Replace, Columns, and Navigation

This page covers row filtering, table-wide Find and Replace, sorting, column layouts, Jump to Row, refresh, and row counters.

## Browse Search and Filtering

The Browse search field (**Search rows...**) filters the displayed rows as you type.

- Search across **All Columns** or choose a specific column.
- Clear the search field to restore the full displayed result set.
- Filtering changes what is displayed; it does not remove rows from the loaded DataTable.
- Search can be combined with typed column filters from the column header drop-down arrows. A row is shown only when it matches the search and all active column filters. See [Column Filters, Bulk Edit, Filtered Export, and Statistics](10_Filters_Bulk_Edit_And_Statistics.md).
- Column filters are not saved with the column layout. They can be saved in a Saved View (**Views**).
- To search across several DataTables, use the **Search** tab (see [Saved Views, Column Order, Favorites, and Search](14_Saved_Views_Favorites_And_Search.md#search-across-datatables)).
- Spreadsheet operations (paste, Fill Down, Fill Right, Clear Cells) only write rows that are currently displayed. Rows hidden by search or filters are never written by them. See [Spreadsheet Editing](11_Spreadsheet_Editing.md).

## Find and Replace

Press **Ctrl+F** to open Find and Replace for the loaded DataTable.

Available controls include:

- **Match Case**
- **Previous** and **Next** (tooltips: *Previous Match (Shift+F3)*, *Next Match (F3)*)
- **Replace**
- **Replace All**
- Search across all columns or a selected column

Keyboard navigation:

- **F3**: next result
- **Shift+F3**: previous result
- **Escape** (while the Find bar has focus): close Find and Replace

Find and Replace operates across the loaded DataTable, including rows currently hidden by Browse search or filtering. **Replace All** opens a preview of every matching cell and applies only when all of them are valid, as one Undo step. Review the selected column and replacement text before applying.

## Column Sorting

Click a sortable column header to change the displayed order.

Numeric columns sort by numeric value. Text-based columns sort by their displayed text. Sorting changes the view and does not rewrite the underlying DataTable row order. To store the sorted order in the DataTable, use **Rows** > **Store Sorted Order in Table** (see [Row Operations](17_Row_Operations.md#move-rows-in-the-table-order)).

## Column Management

Open the **Columns** menu to manage the current Browse layout.

- Toggle individual data columns.
- Use **Show All** to make every data column visible.
- Use **Reset Layout** to restore the default column widths and visibility, the row struct column order, and no pinned columns. Calculated columns and formatting rules are kept.
- Use **Calculated Columns...** and **Conditional Formatting...** to add read-only formula columns and cell tints. See [Balance Analyzer, Calculated Columns, and Conditional Formatting](15_Analyze_And_Calculated_Columns.md).
- Use **Arrange and Pin** to change the column order and to pin columns so that they are shown first. See [Saved Views, Column Order, Favorites, and Search](14_Saved_Views_Favorites_And_Search.md#column-order-and-pinned-columns).
- Column layout is persisted separately for each DataTable.
- The **Row Name** column always remains visible.

To save a complete view (search, column filters, sort, and columns) under a name, use **Views**. See [Saved Views, Column Order, Favorites, and Search](14_Saved_Views_Favorites_And_Search.md#saved-views).

Hidden columns are never written by spreadsheet operations. A paste fills the visible columns in the order shown, so a hidden column is skipped. With **Paste Special** header matching, a clipboard column whose name belongs to a hidden column blocks the paste. Show the column first if it should receive values.

## Jump to Row

Press **Ctrl+G** to open Jump to Row.

1. Enter the target Row Name.
2. Confirm the request.
3. Browse selects the matching row and scrolls it into view.

Diff results and Data Quality Center findings also return to Browse: a Diff result selects the corresponding row, and a finding opens the corresponding cell.

## Manual Refresh

Use the refresh icon (tooltip: *Reload rows from disk*) to reload the current DataTable view when external changes are not yet represented in the panel. Save pending edits before refreshing when necessary.

## Row Counters

Browse displays:

- the number of rows currently displayed after search or column filters, shown in the status bar below the grid as `N of M shown` while a filter is active
- the number of currently selected rows, shown as `N selected`
- the size of the active cell range, shown as `rows × columns cells`
- the total number of rows, shown as `N rows`

Use these counters to verify the target scope before multi-row duplication, deletion, paste, fill, or clear.

## Related Shortcuts

| Shortcut | Action |
|---|---|
| Ctrl+F | Open Find and Replace |
| F3 | Find next |
| Shift+F3 | Find previous |
| Escape | Close Find and Replace (while the Find bar has focus) |
| Ctrl+G | Jump to Row |

Previous: [Property Editing and Row Workflows](03_RowEditor.md) · [Documentation Index](INDEX.md) · Next: [DataTable Diff and Selective Diff Apply](05_Diff.md)
