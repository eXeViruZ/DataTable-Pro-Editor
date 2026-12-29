# DataTable Pro Editor

DataTable Pro Editor is an editor plugin for Unreal Engine. It opens the data of your project as tables and lets you edit them like a spreadsheet: DataTables, Data Assets, Blueprints with their components, the actors of a level, String Tables, and most other asset types. A row is a DataTable row, an asset, a Blueprint, or an actor. A column is a property.

| Product | Details |
|---|---|
| Version | 2.0.0 |
| Unreal Engine | 5.6, 5.7, 5.8, and 5.9 |
| Platforms | Win64, Mac, Linux |
| Plugin type | Editor-only C++ plugin. None of its code or assets goes into the packaged game |
| Setup in the project | None |
| Engine plugin used | Data Validation (included with Unreal Engine) |
| Third-party dependencies | None |
| Publisher | Hanke Interactive |

## Five-Minute Start

1. [Install the plugin](docs/01_Installation.md), enable it, and restart the editor.
2. Click the DataTable Pro button beside the Play buttons, or choose **Window > DataTable Pro**.
3. Open a DataTable: click **DataTables** above the list on the left, then click a table.
4. Change a value: click a cell with a number, type the new value, and press **Enter**. The value is written at once.
5. Open a Data Asset class: click **Data Assets** above the list, then click a class. Every asset of the class is one row.
6. Change many values: click the first cell of a number column, **Shift+click** the last one, type `*1.1`, and press **Ctrl+Enter**. All marked values are multiplied by 1.1.
7. Undo it: press **Ctrl+Z**. The whole change goes back in one step.
8. Save: press **Ctrl+S**, or click **Save** in the toolbar.

On a Mac, use **Cmd** where this documentation says **Ctrl**.

The [Quick Start](docs/02_Browse.md) goes through the same steps in more detail.

## What You Can Do

- **Open most of your data as a table.** [DataTables](docs/02_Browse.md), [Data Assets and other assets](docs/20_Data_Assets_And_Other_Assets.md), [Blueprints and their components](docs/21_Blueprints_And_Components.md), [level actors](docs/22_Level_And_Running_Game.md), and [String Tables](docs/23_String_Tables_And_Translations.md). [Several tables](docs/02_Browse.md#several-tables-in-one-view) can be shown in one view.
- **Edit like in a spreadsheet.** Mark cells, copy and paste from and to Excel or Google Sheets, fill, continue a series, and [calculate in a cell](docs/11_Spreadsheet_Editing.md#calculate-in-a-cell).
- **Look inside lists and structs.** Give list elements, map entries, flags, struct members, and translations [their own columns](docs/24_Split_Columns.md).
- **Import.** Read [Excel files, CSV, TSV, JSON, the clipboard, or a Google Sheets link](docs/13_Import_And_Merge.md), and create Data Assets from the rows.
- **Export.** Write [Excel, CSV, TSV, or JSON files](docs/06_Export.md), one table or many.
- **Check changes before they are written.** Paste, fill, import, and bulk changes show a preview first and are one Undo step.
- **Change a running game.** See the values of the running game, change them, and [keep the good ones in the level](docs/22_Level_And_Running_Game.md#running-game).
- **Check your data.** Use [built-in checks and your own rules](docs/12_Validation_And_Data_Quality_Center.md) in the editor, on save, and from the command line.
- **Compare and restore.** [Compare](docs/05_Diff.md) two tables, keep [snapshots](docs/18_Snapshots_And_Three_Way_Merge.md), and merge two versions of a table.
- **Find your way in large tables.** [Search, sort](docs/04_Search_Filter_Sort.md), [filter](docs/10_Filters_Bulk_Edit_And_Statistics.md), color, and save your [views and sheets](docs/14_Saved_Views_Favorites_And_Search.md).
- **Balance values.** Use [statistics, calculated columns, and colors](docs/15_Analyze_And_Calculated_Columns.md).
- **See what uses a row.** Follow [references](docs/16_References.md) in both directions.

## Upgrading from 1.3

Layouts, saved views, snapshots, rules, and import profiles of earlier versions keep working. A few things behave differently, for example the command-line check and Replace. Read [Upgrading from 1.3](docs/01_Installation.md#upgrading-from-13) before you update a team or a build server.

## Documentation

The [Documentation Index](docs/INDEX.md) lists all pages by topic.

**Start**

- [Installation](docs/01_Installation.md)
- [Quick Start and Browse Workflow](docs/02_Browse.md)

**What you can open as a table**

- [Data Assets and Other Assets](docs/20_Data_Assets_And_Other_Assets.md)
- [Blueprints and Components](docs/21_Blueprints_And_Components.md)
- [Level and Running Game](docs/22_Level_And_Running_Game.md)
- [String Tables and Translations](docs/23_String_Tables_And_Translations.md)

**Edit**

- [Editing Values and Rows](docs/03_RowEditor.md)
- [Spreadsheet Editing](docs/11_Spreadsheet_Editing.md)
- [Split Columns](docs/24_Split_Columns.md)
- [Search, Find and Replace, Columns, and Navigation](docs/04_Search_Filter_Sort.md)
- [Column Filters, Bulk Edit, and Statistics](docs/10_Filters_Bulk_Edit_And_Statistics.md)
- [Row Operations](docs/17_Row_Operations.md)
- [Saved Views, Saved Sheets, Favorites, and Search](docs/14_Saved_Views_Favorites_And_Search.md)

**Bring data in and out**

- [Import and Merge](docs/13_Import_And_Merge.md)
- [Exports, Reports, and Clipboard Data](docs/06_Export.md)
- [Import Profiles, Batch Export, and Source Control](docs/19_Import_Profiles_Batch_Export_And_Source_Control.md)

**Check, compare, and balance**

- [Validation and Data Quality Center](docs/12_Validation_And_Data_Quality_Center.md)
- [Compare Tables](docs/05_Diff.md)
- [Snapshots and Three-Way Merge](docs/18_Snapshots_And_Three_Way_Merge.md)
- [References](docs/16_References.md)
- [Balance Analyzer, Calculated Columns, and Colors](docs/15_Analyze_And_Calculated_Columns.md)

**Reference**

- [Project Settings and Files](docs/07_Settings.md)
- [Changelog](docs/08_Changelog.md)
- [Troubleshooting and FAQ](docs/09_Troubleshooting_And_FAQ.md)

## Product Links

- [Fab Listing](https://www.fab.com/listings/1021a6d3-16de-4a89-a2af-981c89f36b18)

The videos show earlier versions. The basic steps are the same, but the interface looks different in 2.0.

- [DataTable Pro Editor 1.3 Overview](https://youtu.be/pOR-ztSrp7A) (made for version 1.3)
- [What's New in 1.3](https://youtu.be/hJGA1cTgyo8) (made for version 1.3)
- [Quick Start](https://youtu.be/B4SfRKH4TzQ) (made for version 1.3)
- [Complete Guide playlist](https://www.youtube.com/playlist?list=PLRaK-Mfrrbac) (made for earlier versions)
- [Version 1.2 Overview Video](https://youtu.be/drFV3SRUMbQ) (made for version 1.2)
- [Earlier Workflow Video](https://youtu.be/QIXhvCRBN_Y) (made for earlier versions)
- [Earlier Product Overview Video](https://youtu.be/h22nwkMBxDY) (made for earlier versions)

## Support

Discord is the primary channel for support, bug reports, and feature requests.

- [Discord Support and Community](https://discord.gg/vgpmnN6nCR)
- [Email Support](mailto:Tom.Hanke.Official@web.de)

## Copyright

Copyright © 2026 Tom Leon Vincent Hanke. All rights reserved.
