# Column Filters, Bulk Edit, Filtered Export, and Statistics

This page covers four workflows for working with large DataTables: typed column filters, safe bulk numeric editing, export of filtered rows, and quick numeric statistics. They were added in version 1.2.0 and are available in **Browse** on Unreal Engine 5.7, 5.8 and 5.9. They work together: filter the table, check the numbers, change or export exactly those rows.

None of these workflows adds a keyboard shortcut. Use the toolbar buttons and dialogs described below. For pasting, filling, or clearing many cells of any type, see [Spreadsheet Editing](11_Spreadsheet_Editing.md).

## Typed Column Filters

Column filters narrow the displayed rows by the value of one or more columns. They are combined with the Browse search field: a row is shown only when it matches the search text **and** every active column filter. Filtering changes what is displayed; it does not remove rows from the DataTable.

### Open a Filter

1. Open the drop-down arrow in the header of a filterable column.
2. Choose an operator and enter a value.
3. Select **Apply**.

The column header then shows **(filtered)**, and a removable chip describes the filter.

### Supported Columns and Operators

| Column type | Operators | Notes |
|---|---|---|
| Integer (8, 16, 32, 64 bit, signed and unsigned) | `=`, `!=`, `>`, `>=`, `<`, `<=`, `between` | Enter an exact integer. 64-bit values are compared exactly. |
| Float, Double | `=`, `!=`, `>`, `>=`, `<`, `<=`, `between` | Enter a number. |
| String, Name, Text | `contains`, `equals` | Optional **Match case** setting. |
| Boolean | `is True`, `is False` | |
| Enum | `is` | Select one or more enum values from the list. |

`between` uses two values joined by **and**.

If the operand is incomplete or not valid for the column, the filter menu shows a message and no filter is applied.

Structs, Arrays, Sets, Maps, Object References, Soft Object References, Class References, Soft Class References, and the **Row Name** column cannot be filtered.

### Multiple Filters

You can have one active filter per column and filters on several columns at the same time. All active filters and the search text must match. A filter on a column that is currently hidden stays active.

### Remove and Clear Filters

- Remove a single filter with the clear button on its chip.
- Select **Clear All** to remove all column filters. **Clear All** does not change the Browse search text.
- Clear the search field separately to remove the text search.

The row counter in the status bar below the grid shows how many rows match, for example `12 of 480 shown`. If nothing matches, the table shows **No rows match the current filters.**

### Limitations

- Column filters are not persistent. They are not stored in the column layout or the DataTable, so set them again in a new session.
- Only one filter per column is active at a time.

## Bulk Edit (Safe Bulk Numeric Operations)

**Bulk Edit** changes one numeric column for many rows in a single, previewed operation.

### Open the Dialog

Select **Bulk Edit** in the Browse toolbar. The button is available when the loaded table has at least one writable numeric column. The **Bulk Numeric Edit** dialog opens and must be closed before you return to the main panel.

### Settings

| Setting | Choices |
|---|---|
| **Column** | A numeric, writable column. Enum, text, and Boolean columns are not offered. Hidden columns are listed as `(hidden)`. |
| **Operation** | **Set**, **Add**, **Subtract**, **Multiply** |
| **Value** | The number to use, for example `10` or `1.5` |
| **Apply to** | **Selected rows (n)**, **Filtered rows (n)**, **All rows (n)** |

No scope is chosen by default. **Selected rows** only changes the rows you selected in the grid; with no selection nothing is changed, and the dialog never falls back to another scope. **Filtered rows** are the rows that match the current search and column filters (without an active filter this is every row). **All rows** includes rows hidden by search or filters.

### Preview and Apply

The dialog lists every target row with its **Current value**, **New value**, and **Status**: **Will change**, **Unchanged**, or **Blocked** with the reason. The summary line shows the target count and how many cells will change, stay unchanged, or are blocked.

Select **Apply** to write the previewed result. Select **Cancel** to close the dialog without changing the DataTable. Before writing, every cell is checked again against the live DataTable; if anything changed since the preview, nothing is applied.

### Overflow and Rejection

- If any target cell would overflow, underflow, or be clamped by the column type, the whole operation is blocked. Nothing is applied while any cell is blocked.
- If every target cell already has the resulting value, the dialog reports that nothing would change.
- Results are stored in the column's own type, for example a Float column keeps Float precision.

### Atomic Operation, Undo and Redo

A bulk edit is all-or-nothing and is recorded as one Undo step. After applying, the notification reads **Bulk Edit changed N cell(s)** and states that **Ctrl+Z** undoes the whole change. Use **Ctrl+Z** to undo and **Ctrl+Y** to redo.

The DataTable is marked dirty but not saved automatically. Save through Unreal Engine's normal save workflow.

### Limitations

- Only numeric, writable columns are supported.
- The dialog is modal.
- In the dialog, long status messages can appear cut off. Hover over the text to read it in full.

## Export Filtered Rows

**Export Filtered** writes only the rows that match the current search and column filters to a CSV file. **Export CSV** continues to export all rows of the loaded table.

| | Export CSV | Export Filtered |
|---|---|---|
| Rows | Complete loaded DataTable | Rows currently shown after search and filters |
| Format | CSV | CSV |
| Default file name | `<TableName>.csv` | `<TableName>_filtered.csv` |

### Workflow

1. Load a DataTable in **Browse**.
2. Apply a search and/or column filters.
3. Check the row counter in the status bar below the grid, for example `12 of 480 shown`.
4. Open **Export** and select **Export Filtered**.
5. Choose a file name and location. The default folder is the project's `Saved` folder.

The rows are written in the order shown. The completion message reads **Exported N filtered of M rows**.

### Limitations

- **Export Filtered** is available only while a search or column filter is active. Without a filter, use **Export CSV**.
- If no row matches, nothing is exported. The export never falls back to all rows.
- The export format is CSV. Complete DataTables can be exported as CSV, TSV, or DataTable JSON with **Transfer** > **Batch Export...** (see [Import Profiles, Batch Export, and Source Control](19_Import_Profiles_Batch_Export_And_Source_Control.md#batch-export)).

## Quick Numeric Statistics

The statistics bar summarizes one numeric column.

1. Select **Statistics** in the Browse toolbar to show or hide the bar.
2. Choose a numeric column from the column list.

The bar shows **Count**, **Min**, **Max**, **Sum**, and **Average**, followed by a scope line:

- **Scope: current results, N of M rows** when a search or filter is active
- **Scope: all N rows** when no filter is active

The values follow the current search and column filters, so you can filter first and then read the statistics for exactly those rows. Statistics are read-only and do not change the DataTable.

### Precision

Integer columns give exact results. For Float and Double columns, **Sum** and **Average** are floating-point approximations and are marked with `~`. Values that are NaN, Infinity, or not a number are skipped and counted in the bar, for example `(2 skipped: NaN/Infinity)`.

If the current results contain no rows, the bar shows **No rows in the current results.**

## Example: Filter, Check, Change, Export

1. Filter the `Damage` column with `>=` `50`.
2. Open **Statistics**, choose `Damage`, and read the count and average.
3. Open **Bulk Edit**, choose `Damage`, **Multiply**, `1.1`, **Filtered rows**, and review the preview.
4. Select **Apply**. Use **Ctrl+Z** if the result is not what you wanted.
5. Open **Export** and select **Export Filtered** to save exactly those rows as CSV.
6. Save the DataTable with **Ctrl+S**.

Previous: [Exports, Reports, and Clipboard Data](06_Export.md) · [Documentation Index](INDEX.md) · Next: [Spreadsheet Editing](11_Spreadsheet_Editing.md)
