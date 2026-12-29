# DataTable Pro Editor Documentation

This documentation describes DataTable Pro Editor 2.0.0 for Unreal Engine 5.6, 5.7, 5.8, and 5.9.

| Product | Details |
|---|---|
| Version | 2.0.0 |
| Unreal Engine | 5.6, 5.7, 5.8, and 5.9 |
| Platforms | Win64, Mac, Linux |
| Plugin type | Editor-only C++ plugin. None of its code or assets goes into the packaged game |
| Setup in the project | None |
| Engine plugin used | Data Validation (included with Unreal Engine) |
| Third-party dependencies | None |

- Are you new to DataTable Pro? Start with the [Quick Start](02_Browse.md#quick-start).
- Do you come from version 1.3? Read [Upgrading from 1.3](01_Installation.md#upgrading-from-13).
- Do you work on a Mac? Use **Cmd** where this documentation says **Ctrl**.

## All Pages

### Start

| Page | Contents |
|---|---|
| [Installation](01_Installation.md) | Install, open, update, and remove the plugin, and what is different since 1.3 |
| [Quick Start and Browse Workflow](02_Browse.md) | Open a table, change values, and save. The list on the left, the pages, the toolbar, and several tables in one view |

### What You Can Open as a Table

| Page | Contents |
|---|---|
| [Data Assets and Other Assets](20_Data_Assets_And_Other_Assets.md) | All assets of a class as one table: edit, create, rename, and delete them, choose columns, and see facts about meshes, textures, and sounds |
| [Blueprints and Components](21_Blueprints_And_Components.md) | The default values of many Blueprints and their components side by side, and one component added, renamed, or removed on many Blueprints |
| [Level and Running Game](22_Level_And_Running_Game.md) | The actors of a level as a table. Change values while the game runs, and keep the good ones |
| [String Tables and Translations](23_String_Tables_And_Translations.md) | Texts, keys, and metadata, and the translations beside the source text |

### Edit

| Page | Contents |
|---|---|
| [Editing Values and Rows](03_RowEditor.md) | Change single values, use the **Details** area, add, rename, and delete rows. With all keyboard shortcuts |
| [Spreadsheet Editing](11_Spreadsheet_Editing.md) | Mark cells, calculate, fill, copy and paste with Excel or Google Sheets, and clear cells |
| [Split Columns](24_Split_Columns.md) | Show the parts of structs, lists, maps, and flags as own columns |
| [Search, Find and Replace, Columns, and Navigation](04_Search_Filter_Sort.md) | Find rows and texts, replace text, sort, and arrange the columns |
| [Column Filters, Bulk Edit, and Statistics](10_Filters_Bulk_Edit_And_Statistics.md) | Show only some rows, change a number column for many rows, and see sums and averages |
| [Row Operations](17_Row_Operations.md) | Create, copy, rename, and move many rows, and find duplicates |
| [Saved Views, Saved Sheets, Favorites, and Search](14_Saved_Views_Favorites_And_Search.md) | Keep and share an arrangement of columns and filters, and search in all DataTables |

### Bring Data In and Out

| Page | Contents |
|---|---|
| [Import and Merge](13_Import_And_Merge.md) | Read Excel, CSV, TSV, and JSON files, the clipboard, or a Google Sheets link, and create Data Assets from rows |
| [Exports, Reports, and Clipboard Data](06_Export.md) | Write Excel, CSV, TSV, and JSON files, and save reports |
| [Import Profiles, Batch Export, and Source Control](19_Import_Profiles_Batch_Export_And_Source_Control.md) | Repeat an import with one click, export many tables at once, and see the source control state |

### Check, Compare, and Balance

| Page | Contents |
|---|---|
| [Validation and Data Quality Center](12_Validation_And_Data_Quality_Center.md) | Built-in checks, your own rules, marks in the table, and the check on the command line |
| [Compare Tables](05_Diff.md) | See the differences between two tables, and copy the ones you choose |
| [Snapshots and Three-Way Merge](18_Snapshots_And_Three_Way_Merge.md) | Keep copies of a table, bring back old values, and merge two versions |
| [References](16_References.md) | See what a row points to, and what uses it |
| [Balance Analyzer, Calculated Columns, and Colors](15_Analyze_And_Calculated_Columns.md) | Statistics, histogram, outliers, formulas, and colors |

### Reference

| Page | Contents |
|---|---|
| [Project Settings and Files](07_Settings.md) | All settings, and the files that DataTable Pro keeps in your project |
| [Changelog](08_Changelog.md) | What changed in each version |
| [Troubleshooting and FAQ](09_Troubleshooting_And_FAQ.md) | Help when something does not work, and answers to common questions |

## I Need To...

| I need to... | Go to |
|---|---|
| Write one value into many cells | [Write One Value Into Many Cells](11_Spreadsheet_Editing.md#write-one-value-into-many-cells) |
| Raise or lower many numbers | [Calculate in a Cell](11_Spreadsheet_Editing.md#calculate-in-a-cell) or [Bulk Edit](10_Filters_Bulk_Edit_And_Statistics.md#bulk-edit) |
| Paste cells from Excel or Google Sheets | [Paste From a Spreadsheet](11_Spreadsheet_Editing.md#paste-from-a-spreadsheet) |
| Read a file or a Google Sheets document into a table | [Import and Merge](13_Import_And_Merge.md) |
| Import the same file again and again | [Import Profiles](19_Import_Profiles_Batch_Export_And_Source_Control.md#import-profiles) |
| Make a Data Asset of every row | [Create Data Assets From Rows](13_Import_And_Merge.md#create-data-assets-from-rows) |
| Edit many Data Assets side by side | [Data Assets and Other Assets](20_Data_Assets_And_Other_Assets.md) |
| Add a component to many Blueprints | [Change Components of Many Blueprints](21_Blueprints_And_Components.md#change-components-of-many-blueprints) |
| Tune values while the game runs | [Running Game](22_Level_And_Running_Game.md#running-game) |
| See the elements of a list as columns | [Split Columns](24_Split_Columns.md) |
| Find texts that are not translated yet | [Show Translations](23_String_Tables_And_Translations.md#show-translations) |
| See the rows of several tables together | [Several Tables in One View](02_Browse.md#several-tables-in-one-view) |
| Rename rows without breaking row handles | [Rename Rows](17_Row_Operations.md#rename-rows) |
| Find out what uses a row | [References](16_References.md) |
| Find a text in all DataTables | [Search Across DataTables](14_Saved_Views_Favorites_And_Search.md#search-across-datatables) |
| Share an arrangement of columns with my team | [Saved Views](14_Saved_Views_Favorites_And_Search.md#saved-views) |
| Define rules for my data | [Project Settings: DataTable Pro Validation](12_Validation_And_Data_Quality_Center.md#project-settings-datatable-pro-validation) |
| Check the data in a build | [Command Line and CI](12_Validation_And_Data_Quality_Center.md#command-line-and-ci-dtpvalidate) |
| Bring back old values | [Compare and Restore](18_Snapshots_And_Three_Way_Merge.md#compare-and-restore) |
| Merge the changes of two people | [Three-Way Merge](18_Snapshots_And_Three_Way_Merge.md#three-way-merge) |
| Add a column with a formula | [Calculated Columns](15_Analyze_And_Calculated_Columns.md#calculated-columns) |
| Solve a problem | [Troubleshooting and FAQ](09_Troubleshooting_And_FAQ.md) |

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| Shift+click | Mark a range of cells |
| Ctrl+Enter | Write the value into all marked cells |
| Ctrl+C, Ctrl+V | Copy and paste, also from and to a spreadsheet |
| Ctrl+Z | Undo |
| Ctrl+F | Find and replace |
| Ctrl+S | Save |

The full list is in [Keyboard Shortcuts](03_RowEditor.md#keyboard-shortcuts). In the editor, the help icon at the end of the second toolbar line shows it too.

## Support and Product Links

- [Discord Support and Community](https://discord.gg/vgpmnN6nCR)
- [Email Support](mailto:Tom.Hanke.Official@web.de)
- [Fab Listing](https://www.fab.com/listings/1021a6d3-16de-4a89-a2af-981c89f36b18)

The videos show earlier versions. The basic steps are the same, but the interface looks different in 2.0.

- [DataTable Pro Editor 1.3 Overview](https://youtu.be/pOR-ztSrp7A) (made for version 1.3)
- [What's New in 1.3](https://youtu.be/hJGA1cTgyo8) (made for version 1.3)
- [Quick Start](https://youtu.be/B4SfRKH4TzQ) (made for version 1.3)
- [Complete Guide playlist](https://www.youtube.com/playlist?list=PLRaK-Mfrrbac) (made for earlier versions)
- [Version 1.2 Overview Video](https://youtu.be/drFV3SRUMbQ) (made for version 1.2)
- [Earlier Workflow Video](https://youtu.be/QIXhvCRBN_Y) (made for earlier versions)
- [Earlier Product Overview Video](https://youtu.be/h22nwkMBxDY) (made for earlier versions)

[Repository README](../README.md) · Next: [Installation](01_Installation.md)
