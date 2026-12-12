# Exports, Reports, and Clipboard Data

DataTable Pro Editor provides different output formats depending on whether the source is the complete loaded DataTable, the filtered rows, a cell range, an individual row, Diff results, or validation results.

## Export Matrix

| Source | Format | Destination |
|---|---|---|
| Complete loaded DataTable | CSV | File through **Export CSV** |
| Filtered rows (current search and column filters) | CSV | File through **Export Filtered** |
| One or more complete DataTables | CSV, TSV, or DataTable JSON | One file per DataTable through **Transfer** > **Batch Export...** |
| Cell range or active cell | Tab-separated text (TSV) | Clipboard through **Ctrl+C**, **Copy Cells**, or **Copy Cells with Column Names** |
| Individual row | CSV line | Clipboard through **Copy Row as CSV** |
| Diff results | CSV or JSON | File through **Export...** in the Compare tab |
| Validation results | JSON, CSV, or Markdown | File through **Export Report** in the Quality tab, or the `-Report` switch of the `DTPValidate` commandlet |
| Balance Analyzer results | Plain text | Clipboard through **Copy Summary** in the Analyze tab |
| Reference lists | Tab-separated text | Clipboard through **Copy Report** in the References tab |

A complete DataTable can be exported as DataTable JSON with **Batch Export** (see [Import Profiles, Batch Export, and Source Control](19_Import_Profiles_Batch_Export_And_Source_Control.md#batch-export)). To bring data into a DataTable, see [Spreadsheet Editing](11_Spreadsheet_Editing.md) (paste from a spreadsheet) and [Import and Merge](13_Import_And_Merge.md) (CSV, TSV, or DataTable JSON files).

## Export the Complete Loaded DataTable

1. Load the target DataTable in **Browse**.
2. Open **Export** in the Browse toolbar and select **Export CSV**.
3. Choose a file name and location.
4. Save the CSV file.

The export includes all rows of the loaded DataTable, regardless of search or filters. The first column is `RowName`, so an exported file can be merged back with **Import...** (see [Import and Merge](13_Import_And_Merge.md)). Calculated columns are not exported.

To export several DataTables at once, or as TSV or DataTable JSON, use **Transfer** > **Batch Export...**. It writes deterministic files, shows which files are new, unchanged, or different before anything is written, and never replaces an existing file without your consent.

## Export Filtered Rows

1. Apply a search and/or column filters in **Browse**.
2. Open **Export** in the Browse toolbar and select **Export Filtered**.
3. Choose a file name and location (default name `<TableName>_filtered.csv`).

Only the rows currently shown are written, in the order shown. **Export Filtered** is available only while a search or column filter is active; use **Export CSV** to export all rows. If no row matches, nothing is exported. See [Column Filters, Bulk Edit, Filtered Export, and Statistics](10_Filters_Bulk_Edit_And_Statistics.md).

## Copy Cells for a Spreadsheet

1. Select a cell range in **Browse** (see [Spreadsheet Editing](11_Spreadsheet_Editing.md#cell-ranges)).
2. Press **Ctrl+C**, or choose **Copy Cells** in the **Cells** menu or the context menu.
3. Paste into your spreadsheet application.

The cells are copied as tab-separated text, one line per row, each line ending with a line break as spreadsheets expect. Cells that contain a tab, a quotation mark, or a line break, or that start or end with a space, are quoted. Integer values, including `int64` and `uint64`, are copied as exact whole numbers.

**Copy Cells with Column Names** adds a first line with the column names. Such a block can be pasted back with **Paste Special** and header matching, even when the columns are in a different order.

Without a range, **Copy Cells** copies the active cell, and **Ctrl+C** copies the active cell value as plain text.

## Copy an Individual Row as CSV

1. Select the target row.
2. Open the row context menu.
3. Choose **Copy Row as CSV**.
4. Paste the clipboard content into the target application.

Individual-row JSON output is not available.

## Copy Row Name or Cell Value

The row context menu also provides:

- **Copy Row Name**
- **Copy Cell Value**

## Export Diff Results

1. Run a comparison in the **Compare** tab.
2. Apply Diff filtering when needed.
3. Use **Export...**.
4. Choose CSV or JSON.
5. Save the file.

Diff export follows the current Diff result list shown in the Compare tab.

### Default Diff Export Format

Open:

`Edit > Project Settings > Plugins > DataTable Pro Editor`

Use **Default Export As JSON** to choose whether the Diff export dialog defaults to JSON instead of CSV. This setting applies to Diff export only.

## Validation Reports

Validation results can be saved as a report from the **Quality** tab or written by the `DTPValidate` commandlet. Both use the same formats.

1. Run a validation in the **Quality** tab.
2. Open **Export Report** and choose **JSON (.json)**, **CSV (.csv)**, or **Markdown (.md)**.
3. Choose a file name and location. The default name is `DataTableProValidation.<extension>` in the project's `Saved` folder.

A report always contains all findings of the last run, not only the findings shown by the current filter.

| Format | Contents |
|---|---|
| JSON | A summary (tables validated and not validated, rows checked, errors, warnings, infos, rule configuration errors, whether the run was cancelled), the list of validated tables, the tables that could not be validated with the reason, and every finding with severity, table, row, column, source, rule, message, and value. The same format as the `DTPValidate` commandlet |
| CSV | One line per finding with the columns `Severity`, `Table`, `Row`, `Column`, `Source`, `Rule`, `Message`, and `Value`. Tables that could not be validated are listed with the severity `Skipped` |
| Markdown | A readable summary, the list of tables that could not be validated, and a table of findings, for example for a pull request |

For the same data and settings, the reports are identical from run to run. See [Validation and Data Quality Center](12_Validation_And_Data_Quality_Center.md).

## Clipboard Paste Is Not an Export

**Ctrl+V** brings clipboard values into the DataTable:

- A single value is written into the active cell after validation.
- Several clipboard cells, a cell range, or several selected rows open a typed preview first.

Paste needs an active data cell. See [Spreadsheet Editing](11_Spreadsheet_Editing.md) and, when paste is rejected or blocked, [Troubleshooting, FAQ, and Limitations](09_Troubleshooting_And_FAQ.md).

Previous: [DataTable Diff and Selective Diff Apply](05_Diff.md) · [Documentation Index](INDEX.md) · Next: [Column Filters, Bulk Edit, Filtered Export, and Statistics](10_Filters_Bulk_Edit_And_Statistics.md)
