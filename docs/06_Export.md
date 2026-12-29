# Exports, Reports, and Clipboard Data

This page shows how to get data out of DataTable Pro: a whole table as a file, some cells on the clipboard, or the results of a check as a report. Exporting never changes your data.

## Overview

| What | Format | How |
|---|---|---|
| The open table, all rows or only the filtered ones | Excel, CSV, TSV, JSON | **Export** in the toolbar |
| Many tables at once | Excel, CSV, TSV, JSON | **Transfer > Batch Export...**, see [Batch Export](19_Import_Profiles_Batch_Export_And_Source_Control.md#batch-export) |
| Marked cells | Text for a spreadsheet | **Ctrl+C** |
| Selected rows with all columns | Text for a spreadsheet or another table | **Rows > Copy Selected Rows** |
| One row | One line of CSV text | **Copy Row as CSV** in the context menu |
| A comparison | CSV, JSON | **Export...** on the **Compare** page |
| The results of a check | JSON, CSV, Markdown | **Export Report** on the **Quality** page |
| Statistics of a column | Text | **Copy Summary** on the **Analyze** page |
| References | Text with tabs | **Copy Report** on the **References** page |

To bring data back in, see [Import and Merge](13_Import_And_Merge.md).

## Export the Table

1. Open the table in **Browse**. This can also be a Data Asset class, a Blueprint class, the actors of a level, or a String Table.
2. Click **Export**.
3. Choose a format under **All rows**, or under **Filtered rows** if you want only the rows that the search and the filters show, in the order shown.
4. Choose a file name.

The message after the export has a link to the folder.

| Format | Use it to |
|---|---|
| **Excel Workbook (.xlsx)...** | Edit the data in Excel or Google Sheets and [import it again](13_Import_And_Merge.md). Texts stay texts, and large whole numbers keep every digit |
| **CSV (.csv)...** | Give the data to other programs, or compare versions of a table in source control |
| **TSV (.tsv)...** | The same, with tabs instead of commas |
| **JSON (.json)...** | Use the format of Unreal's own DataTable export, with structs and lists as JSON values |

What the file contains:

- The first line has the names of the columns, and the first column, `RowName`, the names of the rows. For assets and actors, this is their path.
- All columns are exported, also hidden ones. Calculated columns are not.
- Struct members that are shown as columns are columns in the file too, for example `Stats.Damage`. A list, a map, or flags stay one column.
- CSV and TSV files are saved as UTF-8.

An Excel worksheet can hold 1,048,576 rows, 16,384 columns, and 32,767 characters in one cell. For larger tables or longer texts, DataTable Pro writes nothing and asks you to use CSV or JSON.

Excel locks a workbook that is open. If a file cannot be replaced, close it there first.

## Copy Cells for a Spreadsheet

1. [Mark the cells](11_Spreadsheet_Editing.md#cell-ranges).
2. Press **Ctrl+C**.
3. Paste them into your spreadsheet.

**Copy Cells with Column Names** in the **Cells** menu adds a line with the names of the columns. This helps when you want to paste the cells back later, even with the columns in another order.

To copy whole rows with all columns, use **Rows > Copy Selected Rows**. See [Copy and Paste Rows](17_Row_Operations.md#copy-and-paste-rows).

## Copy One Row or One Value

Right-click the row:

| Entry | Copies |
|---|---|
| **Copy Row Name**, **Copy Asset Path**, or **Copy Actor Path** | The name of the row, or the path of the asset or actor |
| **Copy Cell Value** | The value of the active cell |
| **Copy Row as CSV** | All values of the row as one line of CSV text |

## Export a Comparison

1. Compare two tables on the **Compare** page. See [Compare Tables](05_Diff.md).
2. Filter the list if you do not need everything.
3. Click **Export...**, choose CSV or JSON, and choose a file name.

The file contains the differences that the list shows. Which of the two formats is offered first is a [project setting](07_Settings.md).

## Validation Reports

1. Run a check on the **Quality** page. See [Validation and Data Quality Center](12_Validation_And_Data_Quality_Center.md).
2. Open **Export Report** and choose a format.
3. Choose a file name.

| Format | Contents |
|---|---|
| **JSON (.json)** | A summary, the checked tables and assets, the ones that could not be checked, and all findings. Good for scripts |
| **CSV (.csv)** | One line for each finding. Good for a spreadsheet |
| **Markdown (.md)** | A summary and a table that people can read, for example in a pull request |

A report always has all findings, not only the ones that the filter shows. The command line check can write the same reports. See [Command Line and CI](12_Validation_And_Data_Quality_Center.md#command-line-and-ci-dtpvalidate).

Previous: [Import and Merge](13_Import_And_Merge.md) · [Documentation Index](INDEX.md) · Next: [Import Profiles, Batch Export, and Source Control](19_Import_Profiles_Batch_Export_And_Source_Control.md)
