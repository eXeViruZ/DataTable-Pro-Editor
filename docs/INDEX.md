# DataTable Pro Editor Documentation

This documentation covers DataTable Pro Editor version 1.3.0 for Unreal Engine 5.7, 5.8 and 5.9.

| Product | Details |
|---|---|
| Version | 1.3.0 |
| Unreal Engine | 5.7, 5.8 and 5.9 |
| Plugin Type | Editor-only C++ plugin |
| Platforms | Win64, Linux, Mac |
| Runtime Setup | None |
| Blueprint Setup | None |
| Engine Plugin Dependency | Data Validation (included with Unreal Engine) |
| External Dependencies | None |

## Documentation Pages

| No. | Page | Contents |
|---:|---|---|
| 01 | [Installation](01_Installation.md) | Fab installation, activation, restart, verification, update, and removal |
| 02 | [Quick Start and Browse Workflow](02_Browse.md) | Open the editor, select a table, edit values, use the Browse toolbar and the tabs, and save |
| 03 | [Property Editing and Row Workflows](03_RowEditor.md) | Supported editing workflows, row operations, active cell and cell ranges, context menu, shortcuts, Undo/Redo, and saving |
| 04 | [Search, Find and Replace, Columns, and Navigation](04_Search_Filter_Sort.md) | Browse search, table-wide replacement, sorting, column layouts, Jump to Row, refresh, and counters |
| 05 | [DataTable Diff and Selective Diff Apply](05_Diff.md) | Compare two DataTables in the Compare tab, inspect field differences, apply selected differences to A or B, and navigate back to Browse |
| 06 | [Exports, Reports, and Clipboard Data](06_Export.md) | Complete-table CSV, filtered-rows CSV, batch export, cell ranges as tab-separated text, row CSV, Diff CSV/JSON, and validation reports |
| 10 | [Column Filters, Bulk Edit, Filtered Export, and Statistics](10_Filters_Bulk_Edit_And_Statistics.md) | Typed column filters, Bulk Edit with preview, Export Filtered, and Quick Numeric Statistics |
| 11 | [Spreadsheet Editing](11_Spreadsheet_Editing.md) | Cell ranges, spreadsheet copy and paste with a typed preview, Paste Special, Fill Down, Fill Right, and Clear Cells |
| 12 | [Validation and Data Quality Center](12_Validation_And_Data_Quality_Center.md) | Validation profiles and rule kinds, built-in checks, the Quality tab, reports, Unreal Data Validation, and the `DTPValidate` command line |
| 13 | [Import and Merge](13_Import_And_Merge.md) | Merge CSV, TSV, or DataTable JSON files into a DataTable with a preview |
| 14 | [Saved Views, Column Order, Favorites, and Search](14_Saved_Views_Favorites_And_Search.md) | My Views and Project Views, Default View, column order and pinned columns, favorite and recent DataTables, and search across DataTables |
| 15 | [Balance Analyzer, Calculated Columns, and Conditional Formatting](15_Analyze_And_Calculated_Columns.md) | Statistics, histogram, outliers, and column comparison in the Analyze tab, nested struct values, formula columns, and cell tints |
| 16 | [References](16_References.md) | Outgoing row handles and asset references, incoming references through the Asset Registry, static and dynamic Blueprint usage, and the limits of the scan |
| 17 | [Row Operations](17_Row_Operations.md) | Create rows, rename rows with row-handle updates, move rows in the table order, and find duplicate rows |
| 18 | [Snapshots and Three-Way Merge](18_Snapshots_And_Three_Way_Merge.md) | Labeled local snapshots, compare and restore, row struct changes, deleting snapshots, and three-way merge |
| 19 | [Import Profiles, Batch Export, and Source Control](19_Import_Profiles_Batch_Export_And_Source_Control.md) | File encoding, saved import profiles, deterministic batch export, and source-control status and check-out |
| 07 | [Project Settings](07_Settings.md) | Editor settings and validation settings |
| 08 | [Changelog](08_Changelog.md) | Public version history through v1.3.0 |
| 09 | [Troubleshooting, FAQ, and Limitations](09_Troubleshooting_And_FAQ.md) | Paste and import problems, validation questions, views, analysis, references, row operations, snapshots, export, updating the plugin, saving, complex properties, version support, and support details |

## I Need To...

| I need to... | Go to |
|---|---|
| Install and enable the plugin | [01: Installation](01_Installation.md) |
| Get my first edited and saved value | [02: Quick Start and Browse Workflow](02_Browse.md) |
| Edit complex properties or multiple rows | [03: Property Editing and Row Workflows](03_RowEditor.md) |
| Find, replace, sort, hide columns, or jump to a row | [04: Search, Find and Replace, Columns, and Navigation](04_Search_Filter_Sort.md) |
| Compare two DataTables or copy selected differences between them | [05: DataTable Diff and Selective Diff Apply](05_Diff.md) |
| Filter rows, change a numeric column in bulk, or see column statistics | [10: Column Filters, Bulk Edit, Filtered Export, and Statistics](10_Filters_Bulk_Edit_And_Statistics.md) |
| Copy cells to a spreadsheet, or paste cells from a spreadsheet | [11: Spreadsheet Editing](11_Spreadsheet_Editing.md) |
| Fill, clear, or paste many cells at once | [11: Spreadsheet Editing](11_Spreadsheet_Editing.md) |
| Check DataTables for missing values, ranges, duplicates, or broken references | [12: Validation and Data Quality Center](12_Validation_And_Data_Quality_Center.md) |
| Validate DataTables in a build script or CI | [12: Validation and Data Quality Center](12_Validation_And_Data_Quality_Center.md#command-line-and-ci-dtpvalidate) |
| Merge rows from a CSV, TSV, or JSON file | [13: Import and Merge](13_Import_And_Merge.md) |
| Save a view of a table, pin columns, or mark favorite tables | [14: Saved Views, Column Order, Favorites, and Search](14_Saved_Views_Favorites_And_Search.md) |
| Find a text in all DataTables | [14: Saved Views, Column Order, Favorites, and Search](14_Saved_Views_Favorites_And_Search.md#search-across-datatables) |
| See statistics, outliers, or a formula column for my balancing values | [15: Balance Analyzer, Calculated Columns, and Conditional Formatting](15_Analyze_And_Calculated_Columns.md) |
| Find out which assets use a row | [16: References](16_References.md) |
| Create, rename, reorder, or deduplicate many rows | [17: Row Operations](17_Row_Operations.md) |
| Keep a copy of a table, restore old values, or merge two versions | [18: Snapshots and Three-Way Merge](18_Snapshots_And_Three_Way_Merge.md) |
| Repeat a file import, export many tables, or see the source-control status of a table | [19: Import Profiles, Batch Export, and Source Control](19_Import_Profiles_Batch_Export_And_Source_Control.md) |
| Export table, Diff, or validation data | [06: Exports, Reports, and Clipboard Data](06_Export.md) |
| Change plugin settings or validation rules | [07: Project Settings](07_Settings.md) |
| Review version changes | [08: Changelog](08_Changelog.md) |
| Resolve a problem or check a limitation | [09: Troubleshooting, FAQ, and Limitations](09_Troubleshooting_And_FAQ.md) |

## Keyboard Shortcuts

The complete shortcut references are in [Property Editing and Row Workflows](03_RowEditor.md#keyboard-shortcuts) (including **Alt+Up** and **Alt+Down** to move rows), [Search, Find and Replace, Columns, and Navigation](04_Search_Filter_Sort.md#related-shortcuts), and [Spreadsheet Editing](11_Spreadsheet_Editing.md#keyboard-and-mouse-reference).

## Compatibility Notes

DataTable Pro Editor v1.3.0 supports Unreal Engine 5.7, 5.8 and 5.9. Install the package that matches your engine version. On Unreal Engine 5.7, version 1.3.0 also contains the workflows added in version 1.2.0 (typed column filters, Bulk Edit, Export Filtered, Statistics, and protection of localized Text cells).

The plugin is editor-only. It does not add a runtime gameplay dependency, does not require Blueprint modification, and has no external third-party dependencies. It uses Unreal Engine's built-in Data Validation plugin.

## Support and Product Links

- [Repository README](../README.md)
- [Fab Listing](https://www.fab.com/listings/1021a6d3-16de-4a89-a2af-981c89f36b18)
- [DataTable Pro Editor 1.3 Overview](https://youtu.be/pOR-ztSrp7A)
- [What's New in 1.3](https://youtu.be/hJGA1cTgyo8)
- [Quick Start](https://youtu.be/B4SfRKH4TzQ)
- [Complete Guide playlist (all tutorials)](https://www.youtube.com/playlist?list=PLRaK-Mfrrbac)
- [Version 1.2 Overview Video](https://youtu.be/drFV3SRUMbQ) (made for version 1.2)
- [Earlier Workflow Video](https://youtu.be/QIXhvCRBN_Y) (made for earlier versions)
- [Discord Support and Community](https://discord.gg/vgpmnN6nCR)
- [Email Support](mailto:Tom.Hanke.Official@web.de)

[Repository README](../README.md) · [Installation](01_Installation.md)
