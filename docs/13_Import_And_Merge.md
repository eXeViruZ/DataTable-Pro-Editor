# Import and Merge

**Import...** merges rows from a CSV, TSV, or DataTable JSON file into the DataTable shown in **Browse**. Rows are matched by row name and columns by column name. Existing rows can be updated and new rows can be added, but rows are never removed or renamed. Like every DataTable Pro write, the import shows a typed preview first and is one Undo step.

## Supported Files

| Format | File extensions | Structure |
|---|---|---|
| CSV | `.csv` | Comma-separated. The first line holds the column names |
| Tab-separated text (TSV) | `.tsv`, `.txt` | Tab-separated, for example saved from a spreadsheet application. The first line holds the column names |
| DataTable JSON | `.json` | An array of row objects. Each object has a `Name` and the column values, the format Unreal Engine writes when it exports a DataTable as JSON |

In CSV and TSV files, values in quotes can contain commas, tabs, quotation marks (written twice), and line breaks. A byte order mark at the start of the file is ignored, and empty lines are skipped.

A CSV file written by **Export CSV** or **Export Filtered** starts with the `RowName` column and can be merged back.

Files must be UTF-8 text, with or without a byte order mark; UTF-16 files with a byte order mark are also read. A file saved in a legacy code page, such as Windows-1252, is refused and nothing is imported. In Excel, save the file as **CSV UTF-8**. When a file cannot be imported, a dialog titled **Import not possible** explains why. See [Import Profiles, Batch Export, and Source Control](19_Import_Profiles_Batch_Export_And_Source_Control.md#file-encoding).

## The Key Column

Every file needs a column with the row names. DataTable Pro uses the first column whose header is one of:

- `RowName`
- `Name`
- `Row Name`
- `---` (the header Unreal Engine writes for the row-name column in its CSV export)

The header is not case-sensitive. In a JSON file, the row name comes from the `Name` field of each object.

If no such column exists, the file cannot be imported and a message explains why.

## Column Matching

- Every other column of the file is matched by name to a column of the DataTable, as DataTable Pro shows it. The comparison is not case-sensitive, and the order of the columns does not matter.
- Columns of the file that do not exist in the DataTable are not imported. The preview lists them.
- Columns of the DataTable that are not in the file keep their current values.
- If the file contains the same column twice, nothing is imported until each column appears once.
- If no column of the file matches the DataTable, nothing is imported.

## Import a File

1. Load the target DataTable in **Browse**.
2. Select **Import...** in the Browse toolbar.
3. Choose the file. The file dialog starts in the project's `Saved` folder and lists table files (`.csv`, `.tsv`, `.txt`, `.json`).
4. The **Import and Merge** dialog shows the file name, the format, the number of data rows and columns, and the target table. Choose the options (see below) and select **Preview...**.
5. Review the preview (**Import and Merge - Preview**).
6. Select **Import (n)** to write the changes, or **Cancel** to close without changing the DataTable.

## Options

| Option | Default | Effect |
|---|---|---|
| **Update existing rows (rows matched by name)** | On | Rows of the file that already exist in the DataTable get the file's values in the matched columns |
| **Add rows that do not exist yet** | On | New rows start with the row struct's default values; then the file's values are written |
| **Skip empty cells (keep the current values)** | On | An empty cell in the file leaves the target value unchanged instead of writing an empty value. New rows keep their default values |

At least one of the first two options must be on; otherwise **Preview...** is disabled.

## The Preview

The preview works like the paste preview (see [Spreadsheet Editing](11_Spreadsheet_Editing.md#the-typed-preview)):

- The summary repeats the file, format, row and column count, and target table.
- The counts show **Targets**, **Will change**, **Unchanged**, **Blocked**, and **Rows added**.
- Notes list how many existing rows were matched and how many new rows will be added, rows that were left out because of the options, and skipped empty cells.
- **Not imported** lists data that is in the file but will not be written: columns that do not exist in the DataTable (with the number of their values) and JSON `null` values. While this list is not empty, check the confirmation *I understand that the data listed under "Not imported" (n value(s)) stays out of this DataTable.* before you can import.
- Every target is listed with **Row**, **Column**, **Current value**, **New value**, **Status**, and **Reason**. New rows appear as **Add row** with the status **Will add row**.

Every value is converted strictly to the type of its column. A value that does not fit, for example text in a numeric column or a number outside the range of the column, is **Blocked**. While any target is blocked, **Import** is disabled and nothing is written.

When you select **Import (n)**, every target is checked again against the live DataTable. If the table changed since the preview, nothing is written.

## Rules

- **Rows are never removed or renamed.** Rows of the DataTable that are not in the file stay unchanged.
- **Rows are matched by name.** Row names are not case-sensitive in Unreal Engine, so a file that contains the same row name twice (in any case) is refused until each row appears once.
- **Invalid new row names are refused.** A new row name that contains characters Unreal Engine does not allow in row names, is empty, or is too long blocks the whole import with a message that names the row. DataTable Pro does not strip characters, so a row never gets a different name than in the file.
- **Nested JSON values are converted for their column.** A JSON object or array (a struct, array, set, or map value) is converted exactly for the type of its column and checked like every other cell; a value that does not fit is blocked. A fixed-size array member inside a struct cannot be imported from JSON.
- **JSON `null` values are not written.** The target value stays unchanged (new rows keep the default), and the preview lists them under **Not imported**.
- **No value is cut off.** A file with a value to the right of the last header column is refused, because that value would be lost; empty trailing cells, such as a trailing comma, are ignored. A line with fewer cells than the header leaves the missing cells unchanged, and the preview says so.
- **Numbers are taken exactly.** The text of every number is used as written in the file. JSON numbers are not converted through floating point first, so large `int64` and `uint64` values stay exact.
- **Localized Text is protected.** A Text cell with a localization identity is blocked instead of being overwritten with plain text.
- **All or nothing.** The whole import is one Unreal Engine transaction and one Undo step. Press **Ctrl+Z** to undo it.
- **No automatic saving.** The DataTable is marked dirty; save it through Unreal Engine's normal save workflow.

## Example

A CSV file for a DataTable with the columns `Damage`, `Weight`, and `DisplayName`:

```text
RowName,Damage,Weight,DisplayName
Sword,25,3.5,Iron Sword
Axe,40,,Battle Axe
Bow_Long,18,2.0,"Longbow, Yew"
```

With the default options, `Sword` and `Axe` are updated if they exist, `Bow_Long` is added if it does not exist, and the empty `Weight` of `Axe` keeps its current value.

## Limitations

- **Import...** merges into the DataTable shown in Browse. It does not create DataTables.
- Rows cannot be removed or renamed through an import.
- Only the first key column is used.
- To repeat an import with the same file, column renames, and options, use an import profile (see [Import Profiles, Batch Export, and Source Control](19_Import_Profiles_Batch_Export_And_Source_Control.md#import-profiles)).

Previous: [Validation and Data Quality Center](12_Validation_And_Data_Quality_Center.md) · [Documentation Index](INDEX.md) · Next: [Saved Views, Column Order, Favorites, and Search](14_Saved_Views_Favorites_And_Search.md)
