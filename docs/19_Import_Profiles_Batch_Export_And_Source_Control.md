# Import Profiles, Batch Export, and Source Control

The **Transfer** menu in the Browse toolbar collects the file workflows: import from a file, import profiles, batch export of DataTables, and the source-control state of the loaded DataTable.

Nothing runs automatically. Every import opens the typed Import and Merge preview, every export is checked before anything is written, and source control is only asked when you choose an entry. Transfer works with local files and with the source-control provider that is connected in the Unreal Editor; DataTable Pro does not sync anything and does not ask for account credentials.

## The Transfer Menu

| Section | Entry | Action |
|---|---|---|
| **Import into this DataTable** | **Import from File...** | The same as **Import...** in the toolbar (see [Import and Merge](13_Import_And_Merge.md)) |
| | **Import Profiles...** | Create, edit, check, and run import profiles for this DataTable |
| | **Run Profile:** *name* | Run one profile of this DataTable directly |
| **Export** | **Batch Export...** | Export one or more DataTables to CSV, TSV, or DataTable JSON files |
| **Source control** | *Status line* | The source-control state of this DataTable |
| | **Refresh Status** | Ask the provider for the current state |
| | **Check Out...** | Shown when a provider is connected; asks for confirmation and passes the request to that provider (see below) |

## File Encoding

Import files must be UTF-8 text, with or without a byte order mark. UTF-16 files with a byte order mark are also read. A file saved in a legacy code page, such as Windows-1252, is refused and nothing is imported, so special characters are never imported as `?`.

In Excel, save the file as **CSV UTF-8**.

When an import cannot start, a dialog titled **Import not possible** explains why, for example:

- the file is not UTF-8 text (the message names the first invalid byte and its line)
- the file cannot be read, is empty, or has a header but no data rows
- the first line does not name a row-name column
- a line has a value to the right of the last header column (the value would be lost, so nothing is imported)
- a JSON file is not an array of row objects or cannot be read
- a profile's row-name column or column mapping does not fit the file or the table

## Import Profiles

An import profile remembers how one file is merged into one DataTable: the file, its format, the row-name column, column renames, deliberately ignored columns, and the Import and Merge options. Running a profile is always the normal Import and Merge: a typed preview first, rows are never removed or renamed, and the import is one Undo step.

Profiles are local files under `Saved/DataTablePro/ImportProfiles` in the project folder, in one subfolder per DataTable.

### Create or Edit a Profile

1. Load the DataTable in **Browse**.
2. Open **Transfer** > **Import Profiles...**.
3. Select **New...**, or select a profile and **Edit...**.
4. Fill in the fields:

| Field | Description |
|---|---|
| **Name** | The profile name. Two profiles of the same DataTable cannot have the same name |
| **File** | The CSV, TSV, or DataTable JSON file. Use **Browse...** to pick it. A file inside the project folder is stored with a path relative to the project folder |
| **Format** | **From extension**, **CSV**, **TSV**, or **JSON** |
| **Row-name column** | The header of the column with the row names. Empty means `RowName`, `Row Name`, `Name`, or `---` |
| **Column mapping** | One line per renamed column: `file column = table column`. File column names are compared without case |
| **Ignored file columns** | One file column per line, compared without case. These columns are never imported, and the preview lists them |
| **Table columns** | The columns of the DataTable, for reference |
| **Merge** | **Update existing rows**, **Add new rows**, and **Skip empty cells**, as in [Import and Merge](13_Import_And_Merge.md#options) |

5. Select **Save Profile**.

A mapping is refused when it targets a column the table does not have, or when two file columns would be imported into the same table column. A mapped column that the file does not contain is noted in the preview.

### Check Whether a File Changed

Select **Check for Changes** in the **Import Profiles** window. DataTable Pro reads each profile's file and compares it with the file last imported through that profile (MD5 checksum). Nothing is imported.

| File state | Meaning |
|---|---|
| **Not checked** | **Check for Changes** has not been run in this window |
| **Not imported yet** | No import was applied through this profile |
| **Unchanged since last import** | The file is identical to the file last imported through the profile |
| **Changed since last import** | The file differs |
| **File not found** | The file does not exist at the stored path |

The **Last import** column shows when an import through the profile was last applied. The record is only updated after you apply an import with **Import (n)**.

### Run a Profile

1. Select the profile and **Run...**, or choose **Transfer** > **Run Profile:** *name*.
2. The **Import and Merge - Preview** opens directly with the profile's options. Its summary names the profile, and its notes list the column renames and the ignored columns.
3. Select **Import (n)**, or **Cancel** to change nothing.

If the profile's file is missing, a message names the path and nothing is imported.

**Delete...** removes a profile after a confirmation. The imported file and the DataTable are not affected.

## Batch Export

Batch export writes one file per DataTable with deterministic content, so exports can be compared and versioned.

1. Open **Transfer** > **Batch Export...**.
2. Check the DataTables to export. The loaded table is checked already. Use **Filter DataTables**, **Select Shown**, and **Select None** to change the selection.
3. Choose the **Folder**. The default is `Saved/DataTablePro/Export` in the project folder; during an editor session, the last folder you exported to is suggested.
4. Choose the **Format**: **CSV**, **TSV**, or **DataTable JSON**.
5. Select **Check**. DataTable Pro builds every file and compares it with the file in the folder. Nothing is written.
6. Review the list (**State**, **DataTable**, **File**, **Rows**, **Note**) and the summary, for example *2 new, 5 unchanged, 1 differ from the existing file, 0 read-only, 0 error(s).*
7. Turn on **Replace existing files that differ** only if those files should be replaced.
8. Select **Export**. **Copy Report** copies the full list after the export.

### File Content and Location

- Rows are written in the table's row order and columns in the row struct's column order, as UTF-8 text with LF line ends.
- CSV and TSV files start with the `RowName` column, like **Export CSV**, so they can be merged back with **Import...**. DataTable JSON uses Unreal Engine's DataTable JSON export.
- The folder structure mirrors the content path. For example, `/Game/Data/DT_Items` is written to `<Folder>/Game/Data/DT_Items.csv`, so two tables with the same name in different folders never share a file.

### File States and Safety

| State | What Export does |
|---|---|
| **New file** | Writes the file |
| **Unchanged** | Leaves the file untouched |
| **Differs from the file** | Replaces the file only when **Replace existing files that differ** is on. Otherwise the file stays as it is and is reported as **Not overwritten** |
| **Read-only, skipped** | Never changes the file, for example a file checked in to source control |
| **Error** | Writes nothing for this table. **Note** explains why |

- **Export** checks again first and writes exactly what the last **Check** showed. If tables or files changed since the check, nothing is written and the updated list is shown.
- Files are written to a temporary file first. When a file is replaced, the old file is kept until the new one is in place.
- Changing the selection, the folder, or the format discards the last check.

## Source Control

The **Source control** section of the **Transfer** menu shows the state of the loaded DataTable's package from the source-control provider's cache:

| Status line | Meaning |
|---|---|
| *Source control: not connected* | No source-control provider is connected in the editor |
| *Source control: state not known yet (Refresh Status)* | Select **Refresh Status**, then open the menu again |
| *Source control: checked out by* ... | Another user has checked out the DataTable |
| *Source control: not under source control* | The DataTable is not under source control |
| *Source control:* ... *(not the latest revision)* | A newer revision exists |
| *Source control:* ... | The provider's state, for example checked out |

**Refresh Status** and **Check Out...** are shown when a source-control provider is connected. **Refresh Status** asks the provider for the current state in the background; open the menu again to see it.

**Check Out...** is available when the provider reports that the DataTable can be checked out. It asks for confirmation first and then passes the check-out request to the connected provider, so the result depends on that provider; if it fails, a message refers to the Source Control log. You can always check files out with your provider's own tools instead.

DataTable Pro never submits, reverts, or syncs files.

Previous: [Snapshots and Three-Way Merge](18_Snapshots_And_Three_Way_Merge.md) · [Documentation Index](INDEX.md) · Next: [Project Settings](07_Settings.md)
