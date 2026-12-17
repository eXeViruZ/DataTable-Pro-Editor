# DataTable Pro Editor

DataTable Pro Editor is a DataTable workbench for the Unreal Editor: edit, validate, compare, connect, balance, and manage your project's DataTables in one dockable panel instead of opening each asset separately. Version 1.3.0 adds spreadsheet-style cell ranges with spreadsheet copy and paste (tab-separated text) and a typed preview, configurable validation rules with a Data Quality Center and a command line validator, selective application of Compare results, and Import and Merge from CSV, TSV, or DataTable JSON files. It also adds Saved Views, favorites, and search across DataTables, a Balance Analyzer with calculated columns and conditional formatting, a References tab, row operations, snapshots with three-way merge, import profiles, batch export, and a source-control status display.

| Product | Details |
|---|---|
| Version | 1.3.0 |
| Unreal Engine | 5.7, 5.8 and 5.9 |
| Plugin Type | Editor-only C++ plugin |
| Platforms | Win64, Linux, Mac |
| Runtime | No runtime gameplay dependency or runtime overhead |
| Blueprint Setup | No Blueprint modification required |
| Engine Plugin Dependency | Data Validation (included with Unreal Engine) |
| Third-party Dependencies | None |
| Publisher | Hanke Interactive |

## What's in Version 1.3.0

- **Spreadsheet Editing:** select a rectangular cell range, copy it as tab-separated text (the clipboard format of spreadsheet applications), and paste cells back from a spreadsheet with a typed preview. Fill Down, Fill Right, Clear Cells, and Paste Special (skip empty cells, match columns by header name) work the same way. Nothing is written until you select **Apply**, and every change is one Undo step. See [Spreadsheet Editing](docs/11_Spreadsheet_Editing.md).
- **Validation Rules and Data Quality Center:** define validation profiles per row struct or table in Project Settings, combine them with built-in checks, and review the findings in the new **Quality** tab with filters, jump-to-cell navigation, and JSON, CSV, or Markdown reports. Validation only reads data. See [Validation and Data Quality Center](docs/12_Validation_And_Data_Quality_Center.md).
- **Command Line Validation:** run `-run=DTPValidate` in build scripts or CI and use its exit codes to stop a build when DataTables contain errors.
- **Selective Diff Apply:** check individual differences in the **Compare** tab and apply them to table A or table B with a preview. Row removals need a separate confirmation. See [DataTable Diff](docs/05_Diff.md).
- **Import and Merge:** merge a CSV, TSV, or DataTable JSON file into a DataTable by row name with a typed preview. Rows are never removed or renamed. Files that cannot be imported, for example because they are not UTF-8, are explained in a dialog. See [Import and Merge](docs/13_Import_And_Merge.md).
- **Saved Views, Favorites, and Search:** save the search, filters, sort, and columns as personal or project views, pin columns so they are shown first, mark favorite DataTables, and search text across DataTables in the **Search** tab. See [Saved Views, Column Order, Favorites, and Search](docs/14_Saved_Views_Favorites_And_Search.md).
- **Balance Analyzer, Calculated Columns, and Conditional Formatting:** see statistics, a histogram, outliers, and a column comparison in the **Analyze** tab, add read-only formula columns, and tint cells that meet a condition. Values inside nested structs, such as `Stats.Attack`, can be analyzed. See [Balance Analyzer, Calculated Columns, and Conditional Formatting](docs/15_Analyze_And_Calculated_Columns.md).
- **References:** list the row handles and asset references of a table, and find the DataTables, Blueprints, and assets that reference its rows. The static scan is read-only and states what it cannot find. See [References](docs/16_References.md).
- **Row Operations:** create many numbered rows, rename selected rows with a preview and update the row handles in DataTables in the same Undo step, move rows in the table order, and find duplicate rows. See [Row Operations](docs/17_Row_Operations.md).
- **Snapshots and Three-Way Merge:** save labeled local snapshots of a table, restore selected values or rows through the **Compare** tab, and merge another version of a table with conflict choices and a preview. See [Snapshots and Three-Way Merge](docs/18_Snapshots_And_Three_Way_Merge.md).
- **Import Profiles, Batch Export, and Source Control:** repeat file imports with saved settings, export many DataTables to CSV, TSV, or DataTable JSON with deterministic content, and see the source-control state of a DataTable. See [Import Profiles, Batch Export, and Source Control](docs/19_Import_Profiles_Batch_Export_And_Source_Control.md).
- **Unreal Engine 5.7, 5.8 and 5.9:** version 1.3.0 supports all three engine versions. On Unreal Engine 5.7 it also brings the workflows added in version 1.2.0.

## Main Features

- Edit `String`, `Name`, `Text`, integer, `Float`, `Double`, `Boolean`, and `Enum` values directly in the table.
- Edit Structs, Arrays, Sets, Maps, Object References, Soft Object References, Class References, and Soft Class References through Unreal Engine's built-in property editor.
- Select rows with **Ctrl+Click** or **Shift+Click**, or a rectangular cell range with **Shift+Click**, **Shift+Up/Down**, and **Alt+Shift+Left/Right**.
- Copy cells as tab-separated text for spreadsheet applications, paste cells with a typed preview, and use Fill Down, Fill Right, Clear Cells, and Paste Special.
- Import and merge rows from CSV, TSV, or DataTable JSON files, matched by row name and column name.
- Validate DataTables with built-in checks and your own rule profiles, review findings in the Data Quality Center, and run the same validation from the command line.
- Compare DataTables with Added, Modified, Removed, and Unchanged results plus field-level differences, and apply selected differences to either table.
- Filter rows by typed column filters, change numeric columns in bulk with a preview, export the filtered rows, and read quick statistics.
- Use table-wide **Find and Replace** with Match Case, column targeting, previous/next navigation, Replace, and Replace All with a preview.
- Control individual column visibility, change the column order, pin columns, restore all columns, reset the layout, and keep a separate layout for each DataTable.
- Save named views for yourself or for the team, mark favorite DataTables, open recent DataTables, and search across DataTables.
- Analyze numeric columns and nested struct values with statistics, a histogram, outliers, and a column comparison, add read-only calculated columns, and use conditional formatting.
- List outgoing references and find incoming references from DataTables, Blueprints, and other assets.
- Create, rename, reorder, and deduplicate rows with previews; renames can update row handles in DataTables.
- Keep labeled local snapshots, restore selected values from them, and run a three-way merge.
- Export the complete loaded DataTable or the filtered rows to CSV, export many DataTables to CSV, TSV, or DataTable JSON with **Batch Export**, copy an individual row as CSV, export Diff results to CSV or JSON, and export validation reports to JSON, CSV, or Markdown.
- Repeat file imports with import profiles, and see the source-control state of a DataTable.
- Use keyboard navigation and clipboard workflows including **Ctrl+F**, **F3**, **Shift+F3**, **Ctrl+G**, **Ctrl+C**, **Ctrl+V**, **Ctrl+Shift+V**, **Ctrl+Z**, and **Ctrl+Y**.

Complex values use compact table previews. The plugin does not claim support for every Unreal Engine property type.

## Quick Start

1. Install and enable the plugin for Unreal Engine 5.7, 5.8, or 5.9.
2. Click the **DataTable Pro** button in the Unreal Editor toolbar.
3. Select a DataTable in the project browser.
4. Edit a simple value directly in the table, or use **Edit...** for a complex property.
5. Shift+click a second cell to select a cell range, press **Ctrl+C**, and paste the cells into a spreadsheet application. Copy cells from the spreadsheet, click the start cell in DataTable Pro, press **Ctrl+V**, review the preview, and select **Paste (n)**.
6. Select **Validate** in the Browse toolbar to check the table in the **Quality** tab.
7. Save the modified DataTable through Unreal Engine's normal save workflow, such as **Ctrl+S**.

Read the full [Quick Start and Browse Workflow](docs/02_Browse.md) for the complete first-use sequence.

## Documentation

- [Documentation Index](docs/INDEX.md)
- [Installation](docs/01_Installation.md)
- [Quick Start and Browse Workflow](docs/02_Browse.md)
- [Property Editing and Row Workflows](docs/03_RowEditor.md)
- [Search, Find and Replace, Columns, and Navigation](docs/04_Search_Filter_Sort.md)
- [DataTable Diff and Selective Diff Apply](docs/05_Diff.md)
- [Exports, Reports, and Clipboard Data](docs/06_Export.md)
- [Column Filters, Bulk Edit, Filtered Export, and Statistics](docs/10_Filters_Bulk_Edit_And_Statistics.md)
- [Spreadsheet Editing](docs/11_Spreadsheet_Editing.md)
- [Validation and Data Quality Center](docs/12_Validation_And_Data_Quality_Center.md)
- [Import and Merge](docs/13_Import_And_Merge.md)
- [Saved Views, Column Order, Favorites, and Search](docs/14_Saved_Views_Favorites_And_Search.md)
- [Balance Analyzer, Calculated Columns, and Conditional Formatting](docs/15_Analyze_And_Calculated_Columns.md)
- [References](docs/16_References.md)
- [Row Operations](docs/17_Row_Operations.md)
- [Snapshots and Three-Way Merge](docs/18_Snapshots_And_Three_Way_Merge.md)
- [Import Profiles, Batch Export, and Source Control](docs/19_Import_Profiles_Batch_Export_And_Source_Control.md)
- [Project Settings](docs/07_Settings.md)
- [Changelog](docs/08_Changelog.md)
- [Troubleshooting, FAQ, and Limitations](docs/09_Troubleshooting_And_FAQ.md)

## Product Links

- [Fab Listing](https://www.fab.com/listings/1021a6d3-16de-4a89-a2af-981c89f36b18)
- [DataTable Pro Editor 1.3 Overview](https://youtu.be/pOR-ztSrp7A)
- [What's New in 1.3](https://youtu.be/hJGA1cTgyo8)
- [Quick Start](https://youtu.be/B4SfRKH4TzQ)
- [Complete Guide playlist (all tutorials)](https://www.youtube.com/playlist?list=PLRaK-Mfrrbac)
- [Version 1.2 Overview Video](https://youtu.be/drFV3SRUMbQ) (made for version 1.2)
- [Earlier Workflow Video](https://youtu.be/QIXhvCRBN_Y) (made for earlier versions)
- [Earlier Product Overview Video](https://youtu.be/h22nwkMBxDY) (made for earlier versions)

## Support

Discord is the primary channel for support, bug reports, and feature requests.

- [Discord Support and Community](https://discord.gg/vgpmnN6nCR)
- [Email Support](mailto:Tom.Hanke.Official@web.de)

## Copyright

Copyright © 2026 Tom Leon Vincent Hanke. All rights reserved.
