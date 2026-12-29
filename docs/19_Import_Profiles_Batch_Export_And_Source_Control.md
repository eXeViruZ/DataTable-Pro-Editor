# Import Profiles, Batch Export, and Source Control

This page explains the **Transfer** menu: how to import the same file or link again and again, how to export many tables at once, and how to see the source control state of a table.

Nothing here runs by itself. Every import shows a preview, and every export shows first which files it will write.

## The Transfer Menu

| Entry | What it does |
|---|---|
| **Import from File...** | The same as **Import...** in the toolbar. See [Import and Merge](13_Import_And_Merge.md) |
| **Import from Clipboard...** | Imports copied cells of a spreadsheet, or CSV or JSON text |
| **Import from Link...** | Imports a Google Sheets document or a file on the web. See [Import From a Link](13_Import_And_Merge.md#import-from-a-link) |
| **Import Profiles...** | Creates, edits, checks, and runs import profiles for this table |
| **Run Profile:** *name* | Runs this profile |
| **Batch Export...** | Exports many tables at once |
| **Source control:** *state* | Shows the state of the files behind this table |
| **Refresh Status**, **Check Out...** | See [Source Control](#source-control) |

## Import Profiles

An import profile remembers a file or a link together with all settings of the import. Use one when you get the same spreadsheet again and again, or when its columns have other names than the ones in your table.

### Create a Profile

1. Open the table in **Browse**.
2. Choose **Transfer > Import Profiles...** and click **New...**.
3. Fill in the fields:

| Field | Meaning |
|---|---|
| **Name** | The name of the profile |
| **File or link** | The file, or a link to a Google Sheets document. A relative path starts at the project folder |
| **Format** | **Automatic** fits nearly always. Or choose **Excel**, **CSV**, **TSV**, or **JSON** |
| **Worksheet** | The worksheet of an Excel file. When it is empty, DataTable Pro uses the one that is named like the table, or else the first |
| **Row-name column** | The heading of the column with the row names. When it is empty, `RowName`, `Row Name`, `Name`, or `---` is used |
| **Column mapping** | One line for each column with another name: `Attack Power = Damage`. For a member of a struct: `Attack Power = Stats.Damage` |
| **Ignored file columns** | One line for each column of the file that should not be imported |
| **Table columns** | The names of the columns of your table, to look up |
| **Merge** | The same [options](13_Import_And_Merge.md#options) as for every import |

4. Click **Save Profile**.

Profiles are files in `Saved/DataTablePro/ImportProfiles` in the project folder. They belong to one table and are stored for you only.

### Run a Profile

Choose **Transfer > Run Profile:** *name*, or select the profile in the window and click **Run...**. The preview opens at once, because the profile has all settings already.

### See Whether a File Has Changed

Click **Check for Changes** in the window. Nothing is imported.

| State | Meaning |
|---|---|
| **Not checked** | You did not click **Check for Changes** yet |
| **Not imported yet** | This profile was never used |
| **Unchanged since last import** | The file is still the same |
| **Changed since last import** | There is something new to import |
| **File not found** | The file was moved or deleted |
| **Loaded when it runs** | The profile has a link. It is read when you run the profile |

## Batch Export

Batch Export writes one file for every table you choose: DataTables, String Tables, Data Asset classes, and Blueprint classes.

1. Choose **Transfer > Batch Export...**.
2. Check the tables. The open table is checked already. You can filter the list by name, folder, or type, and use **Select Shown** and **Select None**.
3. Choose the **Folder** and the **Format**: **Excel (.xlsx)**, **CSV**, **TSV**, or **JSON**.
4. Click **Check**. DataTable Pro compares the tables with the files in the folder and shows what would happen. Nothing is written.
5. Click **Export**.

| State | What Export does |
|---|---|
| **New file** | Writes the file |
| **Unchanged** | Leaves the file alone |
| **Differs from the file** | Replaces the file only when **Replace existing files that differ** is on |
| **Read-only, skipped** | Never changes the file, for example one that is checked in to source control |
| **Error** | Writes nothing. **Note** says why |

- The folders follow the Content Browser: `/Game/Data/DT_Items` becomes `Game/Data/DT_Items.csv` in your folder.
- The same data always gives the same file. You can check the exports in to source control and compare versions there.
- If a table or a file changes after the check, **Export** writes nothing and shows the new list. Look at it and click **Export** again.
- When many assets have to be loaded for the export, DataTable Pro asks first.
- **Copy Report** copies the list as text.

## File Encoding

CSV, TSV, and JSON files must be saved as UTF-8. If Excel or another program saved a file in an older format, the import is refused, so that no special character is lost. In Excel, choose **CSV UTF-8** when you save, or use an Excel workbook (`.xlsx`), which has no such problem.

A CSV file needs commas. Excel uses semicolons in some languages. Use an Excel workbook then.

## Source Control

The **Transfer** menu shows what the source control that is connected in Unreal says about the files behind the table. For assets, Blueprints, and actors, it shows the files of the selected rows, or all files when no row is selected.

- **Refresh Status** asks for the current state. Open the menu again to see it.
- **Check Out...** is available when a file can be checked out. It asks first and then passes the request on to your source control.

DataTable Pro never submits, reverts, or syncs files.

In a table of assets or Blueprints, the column **Status** shows the state of every file. See [Choose the Columns](20_Data_Assets_And_Other_Assets.md#choose-the-columns).

Previous: [Exports, Reports, and Clipboard Data](06_Export.md) · [Documentation Index](INDEX.md) · Next: [Validation and Data Quality Center](12_Validation_And_Data_Quality_Center.md)
