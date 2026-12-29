# Quick Start and Browse Workflow

This page takes you from opening DataTable Pro to a changed and saved table. After that it explains the parts of the panel.

## Quick Start

### 1. Open DataTable Pro

Click the DataTable Pro button beside the Play buttons, or choose **Window > DataTable Pro**.

The list on the left shows what you can open. The pages on the right are **Browse**, **Compare**, **Snapshots**, **Quality**, **Analyze**, **References**, and **Search**.

### 2. Open a Table

1. Click **DataTables** above the list. The other buttons are **Data Assets**, **Assets**, **Blueprints**, **Level**, and **String Tables**.
2. Click an entry. Its rows appear in **Browse**.

### 3. Change a Value

1. Click a cell with a number.
2. Type the new value.
3. Press **Enter** to write it and go one row down, or **Tab** to write it and go to the next cell.

The value is written at once. Press **Ctrl+Z** to undo it.

Check boxes, choice lists, colors, and assets are changed directly in the cell too. See [Editing Values and Rows](03_RowEditor.md).

### 4. Change Many Values

1. Click the first cell of a number column.
2. **Shift+click** the last cell. The cells between them are marked.
3. Type `*1.1` and press **Ctrl+Enter**. All marked values are multiplied by 1.1.

This is one Undo step. See [Calculate in a Cell](11_Spreadsheet_Editing.md#calculate-in-a-cell).

### 5. Copy and Paste With a Spreadsheet

1. Mark cells and press **Ctrl+C**.
2. Paste them into Excel or Google Sheets, change them there, and copy them again.
3. Click the first target cell in DataTable Pro and press **Ctrl+V**.
4. Check the preview. It shows the current and the new value of every cell, and says why a value does not fit.
5. Click **Paste (n)** to write the values, or **Cancel** to change nothing.

See [Spreadsheet Editing](11_Spreadsheet_Editing.md).

### 6. Check the Table

Click **Validate** in the toolbar. The **Quality** page lists what the built-in checks and the rules of your project find. Double-click a finding to go to its cell. A check never changes data. See [Validation and Data Quality Center](12_Validation_And_Data_Quality_Center.md).

### 7. Save

Press **Ctrl+S**, or click **Save** in the toolbar. Nothing is saved before you do that.

## The List on the Left

Six buttons choose what the list shows:

| Button | The list shows | Opens |
|---|---|---|
| **DataTables** | All DataTables of the project, with row struct and number of rows | The rows of the DataTable |
| **Data Assets** | The Data Asset classes, with the number of assets | All assets of the class. See [Data Assets and Other Assets](20_Data_Assets_And_Other_Assets.md) |
| **Assets** | All other asset types, for example meshes, textures, materials, and sounds | All assets of the type. See [Data Assets and Other Assets](20_Data_Assets_And_Other_Assets.md#other-assets) |
| **Blueprints** | The parent classes of the Blueprints in the project | All Blueprints made from the class. See [Blueprints and Components](21_Blueprints_And_Components.md) |
| **Level** | The classes of the actors in the open level | All actors of the class. See [Level and Running Game](22_Level_And_Running_Game.md) |
| **String Tables** | The String Tables of the project | The keys and texts. See [String Tables and Translations](23_String_Tables_And_Translations.md) |

The list contains the content of your project and of the plugins in your project folder. Content of the engine is not listed.

Three more buttons show a selection of these entries:

- **Favorites**: what you marked with the star in the list.
- **Recent**: what you opened last.
- **Saved**: saved sheets, which are tables, classes, or groups of assets together with a view. See [Saved Sheets](14_Saved_Views_Favorites_And_Search.md#saved-sheets).

The search field above the list finds entries by name.

Double-click a DataTable or a String Table to open it in Unreal's own editor. Right-click it for the same command, **Open in Unreal's Table Editor**.

To get more room for the table, click the arrow beside the page tabs. It hides the list and shows it again.

When a class has many assets that are not loaded yet, DataTable Pro asks before it loads them.

## Several Tables in One View

You can show the rows of several DataTables or String Tables together, for example to balance the weapons of three tables side by side.

1. Click the first table in the list.
2. **Ctrl+click** more tables, or **Shift+click** to select all tables in between.
3. Click **Open n Tables in One View** under the list.

You can also select the tables in the Content Browser, right-click, and choose **Edit in DataTable Pro**.

- The view shows the columns that all these tables have, with the same name and the same type. A message names the columns that are left out.
- An extra column shows which table a row comes from.
- A change goes to the table the row belongs to.
- To add, rename, move, or delete rows, open the single table. The view follows.
- Composite DataTables cannot be part of such a view. Open their parent tables instead.

## Open From the Content Browser or the Level

Right-click an asset in the Content Browser:

| Entry | Opens |
|---|---|
| **Edit in DataTable Pro** | The table. For one Data Asset: all assets of its class, and the view goes to this asset. For several selected assets: exactly these assets |
| **Edit All '…' Blueprints in DataTable Pro** | All Blueprints made from the same parent class |
| **Edit All '…' Assets in DataTable Pro** | All assets of the same type |
| **Always Open Tables in DataTable Pro** | Turns on that a double-click on a DataTable or String Table opens it in DataTable Pro. It is off at first |
| **Open in Unreal's Table Editor** | Unreal's own editor, once. This entry is shown while tables open in DataTable Pro |

Right-click actors in the level or in the Outliner for **Edit in DataTable Pro** and **Edit All '…' Actors in DataTable Pro**.

## Pages

| Page | Use it to |
|---|---|
| **Browse** | See and edit the table |
| **Compare** | Compare two tables and copy selected differences. See [Compare Tables](05_Diff.md) |
| **Snapshots** | Keep copies of a table, restore values, and merge two versions. See [Snapshots and Three-Way Merge](18_Snapshots_And_Three_Way_Merge.md) |
| **Quality** | Check one table, the tables in the list, or the whole project. See [Validation and Data Quality Center](12_Validation_And_Data_Quality_Center.md) |
| **Analyze** | See statistics, a histogram, and outliers. See [Balance Analyzer, Calculated Columns, and Colors](15_Analyze_And_Calculated_Columns.md) |
| **References** | See what a row points to and what uses it. See [References](16_References.md) |
| **Search** | Search a text in many DataTables. See [Search Across DataTables](14_Saved_Views_Favorites_And_Search.md#search-across-datatables) |

## Browse Toolbar

The first line works on the table, its rows, and its cells:

| Button | What it does |
|---|---|
| **Save** | Saves the table. For assets, Blueprints, and actors it shows how many files have unsaved changes, and saves them all |
| **Add Row** | Adds a row with default values. The button is called **Add Asset**, **Add Blueprint**, or **Add Actor** in tables of these |
| **Duplicate** | Copies the selected rows |
| **Rows** | Creates several rows, renames, copies, pastes, and moves rows, creates Data Assets from rows, and finds duplicates. See [Row Operations](17_Row_Operations.md) |
| **Delete** | Deletes the selected rows |
| **Cells** | Copies, pastes, fills, and clears cells, and adds or removes list elements. See [Spreadsheet Editing](11_Spreadsheet_Editing.md) |
| **Bulk Edit** | Sets, adds to, subtracts from, or multiplies a number column. See [Bulk Edit](10_Filters_Bulk_Edit_And_Statistics.md#bulk-edit) |
| **Import...** | Reads an Excel, CSV, TSV, or JSON file into the table. See [Import and Merge](13_Import_And_Merge.md) |
| **Export** | Writes all rows or the filtered rows to an Excel, CSV, TSV, or JSON file. See [Exports, Reports, and Clipboard Data](06_Export.md) |
| **Transfer** | Imports from the clipboard or a link, import profiles, batch export, and source control. See [Import Profiles, Batch Export, and Source Control](19_Import_Profiles_Batch_Export_And_Source_Control.md) |
| **Validate** | Checks the table and opens the **Quality** page |

Some buttons appear only for some kinds of tables:

| Button | Shown for | What it does |
|---|---|---|
| **Open Asset** | Assets, Blueprints, String Tables | Opens the selected assets, or the String Table, in their own editor |
| **Parent Tables** | Composite DataTables | Opens the parent tables together |
| **Compile** | Blueprints | Compiles the Blueprints that changed. See [Compile](21_Blueprints_And_Components.md#compile) |
| **Focus**, **Sync Selection**, **Running Game**, **n Game Changes** | Actors | See [Level and Running Game](22_Level_And_Running_Game.md) |
| **Metadata** | String Tables | Adds or removes a metadata column. See [Metadata](23_String_Tables_And_Translations.md#metadata) |

The second line controls what you see:

| Control | What it does |
|---|---|
| **Search rows...** and **All Columns** | Searches the rows, in all columns or in one. See [Search, Find and Replace, Columns, and Navigation](04_Search_Filter_Sort.md) |
| **Statistics** | Shows count, minimum, maximum, sum, and average of a number column |
| **Views** | Applies and saves views. The button shows the name of the view that is applied. See [Saved Views](14_Saved_Views_Favorites_And_Search.md#saved-views) |
| **Details** | Shows all values of the selected rows beside the table. See [The Details Area](03_RowEditor.md#the-details-area) |
| **Columns** | Shows, hides, moves, and splits columns, sets the row height, and opens calculated columns and formatting rules |
| Reload icon | Reads the rows again, for example after another tool changed them |
| Help icon | Lists the keyboard shortcuts, and opens the documentation and the support page |

When the panel is too narrow, the buttons that do not fit move into a menu at the end of the toolbar.

## Status Line

The line below the table shows:

- the number of rows, or `n of m rows` while a search or a filter is active
- the number of selected rows, or the size of the marked cells, for example `3 × 2 cells`
- for marked cells with numbers: their count, minimum, maximum, sum, and average
- for a cell with a finding of the last check: what is wrong
- for a changed cell: the value it had when the table was opened, for example *Damage was 20*

*Read-only* appears for a composite DataTable.

## Row Height and Pictures

Choose **Columns** and then a row height:

| Row height | Shows |
|---|---|
| **Compact** | One line per row |
| **Medium, with previews** | A picture of every asset, and up to three lines of a text |
| **Large, with previews** | Large pictures with the name below, and long texts |

Medium and large rows also show a picture beside the name of assets, Blueprints, and actors. See [Pictures](20_Data_Assets_And_Other_Assets.md#pictures).

## Composite DataTables

A composite DataTable gets its rows from its parent tables. DataTable Pro shows it, but does not change it. Click **Parent Tables** to open the parent tables together and edit the rows there.

## Scrolling

- The mouse wheel scrolls the rows.
- **Shift** and the mouse wheel scroll the columns. The first column with the row names stays in view.

## Next Steps

- [Editing Values and Rows](03_RowEditor.md)
- [Spreadsheet Editing](11_Spreadsheet_Editing.md)
- [Search, Find and Replace, Columns, and Navigation](04_Search_Filter_Sort.md)
- [Troubleshooting and FAQ](09_Troubleshooting_And_FAQ.md)

Previous: [Installation](01_Installation.md) · [Documentation Index](INDEX.md) · Next: [Data Assets and Other Assets](20_Data_Assets_And_Other_Assets.md)
