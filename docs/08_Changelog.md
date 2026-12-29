# Changelog

This page lists what changed in every version of DataTable Pro.

## 2.0.0 — 2026-12-29

**Unreal Engine:** 5.6, 5.7, 5.8, and 5.9

Do you come from version 1.3? [Upgrading from 1.3](01_Installation.md#upgrading-from-13) shows how to update and what works differently now.

### Added

- Support for Unreal Engine 5.6.
- Data Assets, Blueprints with their components, String Tables, level actors, and most other asset types open as tables, next to DataTables. See [Data Assets and Other Assets](20_Data_Assets_And_Other_Assets.md), [Blueprints and Components](21_Blueprints_And_Components.md), [Level and Running Game](22_Level_And_Running_Game.md), and [String Tables and Translations](23_String_Tables_And_Translations.md).
- [Several tables in one view](02_Browse.md#several-tables-in-one-view).
- Array elements, map entries, flags, struct members, and translations as columns. See [Split Columns](24_Split_Columns.md).
- Import from Excel files, the clipboard, or a Google Sheets link. Imports and table rows can create Data Assets. See [Import and Merge](13_Import_And_Merge.md).
- Export to Excel files.
- Create, duplicate, batch rename, and delete assets.
- Live values during Play In Editor, with **Keep in Level...**. See [Running Game](22_Level_And_Running_Game.md#running-game).
- Saved sheets, row colors, color scales, series fill, calculations in cells, choice lists, thumbnails, and sums of marked cells.

### Improved

- Spreadsheet keys, columns that you can drag, a second sort column, new filters, and a reworked interface.
- Pasted and imported numbers may use the format of another region, such as `0,9`.
- Validation, comparison, and snapshots for every kind of table. The command-line checks also cover Data Assets and String Tables.

### Changed

- **Delete** resets a cell. **Ctrl** and **-** deletes rows.
- Command-line checks now fail for assets that cannot be read, for folders that do not exist, for a named profile that matches nothing, and for misspelled switches.
- Limits in validation rules need a decimal point. `0,5` was read as 0 and is now reported.
- **Replace** changes only the text that was found. **Find** skips hidden rows. **Replace All** still includes them.
- Unknown assets in hard references and unknown Gameplay Tags are refused. Before, they cleared the cell.
- Rules for assets and String Tables need version 2.0 in the whole team. See [Upgrading from 1.3](01_Installation.md#upgrading-from-13).

### Fixed

- Exports could replace a file without asking.
- Snapshots left out values of Blueprint structs that were equal to the default. Take new snapshots after the update.
- Struct values lost zeros, empty texts, and decimals in exports.
- Typed values were lost when the row scrolled out of view.
- Undo did nothing for some tables, and **Replace All** stopped after columns were pinned or reordered.
- Crashes with `//` in asset paths, broken JSON files, and very long names.

### Compatibility

- Unreal Engine 5.6, 5.7, 5.8, and 5.9.
- Layouts, snapshots, rules, and profiles of earlier versions keep working.

## 1.3.0 for Unreal Engine 5.9 — 2026-12-17

**Engine:** Unreal Engine 5.9
**Release Type:** Compatibility Release
**Previous Public Version:** none for Unreal Engine 5.9 (first release on this engine)
**Version:** 1.3.0 (the same version as on Unreal Engine 5.7 and 5.8)

### Compatibility

- Added Unreal Engine 5.9 support. Features are unchanged from version 1.3.0 on Unreal Engine 5.7 and 5.8.
- The package for Unreal Engine 5.9 is a separate download on the Fab listing. Install the package that matches your engine version.

### Documentation

- Updated the supported engine versions in the README, the documentation index, installation, version compatibility, and the filters page, and the engine path example in the command line validation page. The 1.3.0 entry below is kept as published on 2026-12-12.

## 1.3.0 — 2026-12-12

**Engine:** Unreal Engine 5.7 and Unreal Engine 5.8
**Release Type:** Minor Release
**Previous Public Version:** 1.2.0 (Unreal Engine 5.8), 1.1.1 (Unreal Engine 5.7)

### Release Summary

Version 1.3.0 turns DataTable Pro Editor into a DataTable workbench: edit, validate, compare, connect, balance, and manage DataTables in one panel. It adds spreadsheet-style cell ranges with spreadsheet copy and paste, configurable validation rules with a Data Quality Center and a command line validator, selective application of Compare results, snapshots with three-way merge, and Import and Merge from CSV, TSV, or DataTable JSON files, plus saved views, search across DataTables, numeric column analysis, a References tab, and row operations. Every multi-cell change opens a typed preview first and is one Undo step.

### Added

- Added rectangular cell ranges in Browse (**Shift+Click**, **Shift+Up/Down**, **Alt+Shift+Left/Right**), allowing users to copy cells as tab-separated text, the clipboard format of spreadsheet applications, with **Ctrl+C** or **Copy Cells**, optionally with column names.
- Added multi-cell paste with a typed preview: every value is converted to its column's type, blocked cells are explained, and nothing is written until **Apply**. Paste never writes hidden rows or columns and never cuts a block off.
- Added **Paste Special** (**Ctrl+Shift+V**) to skip empty clipboard cells or to match clipboard columns to table columns by their header names.
- Added **Fill Down**, **Fill Right**, and **Clear Cells** in the new **Cells** toolbar menu and the row context menu, each with a preview. With a cell range, the **Delete** key clears the cells instead of deleting rows.
- Added validation profiles under **Project Settings > Plugins > DataTable Pro Validation**, with eleven declarative rule kinds per row struct, table, or content folder, row conditions, severities, and nested column paths such as `Stats.Damage` and `Drops[].Weight`.
- Added built-in checks for broken row handles and asset references, non-finite numbers, invalid enum values, and unknown gameplay tags.
- Added the **Data Quality Center** (**Quality** tab) and the **Validate** button, allowing users to validate one, the listed, or all DataTables, filter the findings, jump to the affected cell, recheck out-of-date results, and export reports as JSON, CSV, or Markdown.
- Added the `DTPValidate` commandlet (`-run=DTPValidate`) for build scripts and CI, with report files and defined exit codes.
- Added optional integration with Unreal Engine's Data Validation: profile rules run when the editor validates a DataTable, and errors fail the asset.
- Added **Selective Diff Apply**: check individual differences and apply them to table A or table B with a preview. Row removals need a separate confirmation, and out-of-date comparisons are refused.
- Added **Import and Merge** (**Import...**) for CSV, TSV, and DataTable JSON files: rows are matched by name and columns by name, existing rows can be updated and new rows added, with a typed preview. Rows are never removed or renamed. Data that stays out of the table is listed under **Not imported** and needs a confirmation, and a file that cannot be imported, for example because it is not UTF-8, is explained in a dialog.
- Added Saved Views (**Views**), allowing users to save the search, column filters, sort, hidden, ordered, and pinned columns, calculated columns, and formatting rules as personal views or as project views in `Config/DataTablePro/SharedViews.json`. Views written by a newer version are kept unchanged.
- Added column order and pinned columns (**Columns** > **Arrange and Pin**). Pinned columns are shown first, directly after Row Name.
- Added a sticky Row Name: while the grid is scrolled sideways, the row names stay visible at its left edge.
- Added favorite DataTables (star in the project browser) and the **All**, **Favorites**, and **Recent** list modes.
- Added the **Search** tab to search row names and cell values across all, the listed, or the favorite DataTables, with a bounded and cancellable search and double-click navigation to the cell.
- Added the Balance Analyzer (**Analyze** tab) with statistics, a histogram, outliers, and a comparison of two columns, including values inside nested structs such as `Stats.Attack`.
- Added calculated columns (**Columns** > **Calculated Columns...**): read-only formula columns with a closed formula language, shown in the table and in the Balance Analyzer and never written into the DataTable.
- Added conditional formatting (**Columns** > **Conditional Formatting...**) to tint cells that meet a condition.
- Added the **References** tab to list outgoing row handles and asset references and to find incoming references from DataTables, Blueprints, and other assets, including static and dynamic Blueprint usage. The scan states what it cannot find.
- Added the **Rows** menu with **Create Rows...**, **Rename Selected Rows...** (with optional row-handle updates in DataTables in the same Undo step and a list of manual follow-ups), moving rows in the table order (**Alt+Up**, **Alt+Down**, **Store Sorted Order in Table**), and **Find Duplicate Rows...**.
- Added the **Snapshots** tab with labeled local snapshots, compare and restore through the **Compare** tab, and **Three-Way Merge...** with conflict choices and a preview.
- Added the **Transfer** menu with import profiles, **Batch Export...** to CSV, TSV, or DataTable JSON with deterministic content, and the source-control status of the loaded DataTable.

### Improved

- Improved Diff with an out-of-date banner that appears when a compared DataTable changes after the comparison.
- Improved the Browse layout: the toolbar groups the row and cell actions, CSV export is one **Export** menu, actions that do not fit move into an overflow menu, and the row counters are shown in a status bar below the grid.
- Improved scrolling in Browse: the mouse wheel scrolls the rows, and **Shift** + mouse wheel scrolls the columns sideways.
- Improved dialogs at a higher editor Application Scale: they open large enough for their content.
- Renaming a row to a name that another row already has now shows a notification. The row keeps its name.
- Improved the **Row Name** column: it opens wide enough for the longest row name of the table (up to a limit), so long names are no longer cut off when a table is opened or when Analyze, Search, Quality, or References opens a row in Browse.

### Fixed

- Fixed column headers that switched from the property's display name (for example `Min Damage`) to its internal name (`MinDamage`) after showing or hiding columns or applying a view.
- Fixed the open DataTable closing in Browse when clicking empty space or the header of the DataTable list.

### Changed

- Changed **Ctrl+V** with several selected rows so that it opens the typed paste preview before anything is written. The paste is still one Undo step.
- Renamed the **Diff** tab to **Compare**. It works as before and also compares snapshots with the current table.

### Compatibility

- Supports Unreal Engine 5.7 and 5.8. On Unreal Engine 5.7, version 1.3.0 also brings the workflows added in version 1.2.0: typed column filters, Bulk Edit, Export Filtered, Statistics, and protection of localized Text cells.
- Uses Unreal Engine's built-in Data Validation plugin, which is listed as a plugin dependency.
- Editor-only C++ plugin with no runtime gameplay dependency.
- Supported platforms: Win64, Linux, Mac.

### Migration / Required Action

- If you copied the plugin into a project's `Plugins` folder, close the editor, replace the whole `DataTablePro` folder, and delete the project's `Intermediate` folder before building. See [UPG-1](09_Troubleshooting_And_FAQ.md#upg-1-build-errors-after-updating-a-copy-in-the-project-plugins-folder). Engine installs from Fab need no action. Project settings, column layouts, and DataTables are kept.

### Documentation

- Added the pages [Spreadsheet Editing](11_Spreadsheet_Editing.md), [Validation and Data Quality Center](12_Validation_And_Data_Quality_Center.md), [Import and Merge](13_Import_And_Merge.md), [Saved Views, Column Order, Favorites, and Search](14_Saved_Views_Favorites_And_Search.md), [Balance Analyzer, Calculated Columns, and Conditional Formatting](15_Analyze_And_Calculated_Columns.md), [References](16_References.md), [Row Operations](17_Row_Operations.md), [Snapshots and Three-Way Merge](18_Snapshots_And_Three_Way_Merge.md), and [Import Profiles, Batch Export, and Source Control](19_Import_Profiles_Batch_Export_And_Source_Control.md).
- Added installation guidance for Blueprint-only projects and troubleshooting entries for decimal-comma spreadsheets and for comparing Text values across different DataTables.
- Added the upgrade note [UPG-1](09_Troubleshooting_And_FAQ.md#upg-1-build-errors-after-updating-a-copy-in-the-project-plugins-folder) for updating a copy in the project's `Plugins` folder.
- Updated README, installation, Quick Start, row editing, search, Diff, export, filters, settings, troubleshooting, navigation, and version history for v1.3.0.

## 1.2.0 — 2026-11-04

**Engine:** Unreal Engine 5.8
**Release Type:** Minor Release
**Previous Public Version:** 1.1.1

### Release Summary

Version 1.2.0 adds typed column filters, safe bulk numeric operations, export of filtered rows, and quick numeric statistics for faster, safer work in large DataTables.

### Added

- Added typed column filters: numeric (including exact 64-bit integers and `between` ranges), text (`contains`, `equals`, optional Match case), Boolean, and enum filters per column. Filters combine with Browse search, show as removable chips, and can be cleared with **Clear All**.
- Added **Bulk Edit**: **Set**, **Add**, **Subtract**, or **Multiply** a numeric column for the selected, filtered, or all rows, with a preview before **Apply**. Overflow rejects the whole operation, and one Undo reverts it.
- Added **Export Filtered**: export only the rows that match the current search and filters to CSV.
- Added quick numeric statistics (**Statistics**): Count, Min, Max, Sum, and Average for the current results.

### Improved

- **Replace All** now opens a preview of every matching cell and applies only when all of them are valid, as one Undo step.
- Column widths and visibility are now kept per DataTable across editor sessions.
- `int64` and `uint64` values are edited as exact whole numbers.

### Changed

- Inline edits of Text cells that carry a localization namespace/key, a string-table reference, or generated text are refused with a message. The original value is kept.

### Compatibility

- Version 1.2.0 requires Unreal Engine 5.8. For Unreal Engine 5.7, version 1.1.1 remains available.
- Built and tested with Unreal Engine 5.8.4.
- Editor-only C++ plugin with no runtime gameplay dependency.

### Documentation

- Updated README, installation, Quick Start, row editing, search, export, settings, troubleshooting, navigation, and version history for v1.2.0. Added the page [Column Filters, Bulk Edit, Filtered Export, and Statistics](10_Filters_Bulk_Edit_And_Statistics.md).

## 1.1.1

**Engine:** Unreal Engine 5.7 and Unreal Engine 5.8
**Release Type:** Maintenance Release
**Previous Public Version:** 1.1.0

### Compatibility

- Full v1.1 feature support for Unreal Engine 5.7 alongside Unreal Engine 5.8.

### Improved

- Improved keyboard navigation between table cells, including same-column Up and Down movement.
- Improved stability and consistency for cell editing, clipboard workflows, and Undo/Redo.
- Improved multi-row editing and active-cell behavior.

### Fixed

- Fixed row duplication cases where complex property values could be lost.
- Fixed String and Name editing cases that could store unintended quotation marks.
- Added safe validation for oversized Name values to prevent invalid edits.

## 1.1.0

**Engine:** Unreal Engine 5.8  
**Release Type:** Minor Release  
**Previous Public Version:** 1.0.1

### Release Summary

Version 1.1.0 expands DataTable Pro Editor with complex property editing, multi-row workflows, table-wide Find and Replace, persistent column management, navigation and clipboard tools, and a clearer export workflow.

### Added

- Added editing for Structs, Arrays, Sets, Maps, Object References, Soft Object References, Class References, and Soft Class References through Unreal Engine's built-in property editor.
- Added compact table previews for complex values.
- Added multi-row selection with **Ctrl+Click** and **Shift+Click**.
- Added multi-row duplication and deletion, including confirmation before deleting more than one row.
- Added **Ctrl+V** paste into the active data column across selected rows.
- Added table-wide Find and Replace with Match Case, previous/next navigation, Replace, Replace All, all-column search, and selected-column search.
- Added individual column visibility controls, **Show All**, **Reset Layout**, and per-DataTable layout persistence.
- Added **Jump to Row** with **Ctrl+G**.
- Added **Copy Row Name**, **Copy Cell Value**, **Copy Row as CSV**, manual **Refresh**, and displayed-row and selected-row counters.
- Added complete loaded DataTable export to CSV.

### Improved

- Improved row workflows with keyboard shortcuts for add, duplicate, delete, copy, paste, Undo, Redo, Find, navigation, and standard Unreal Engine saving.
- Improved Diff-to-Browse navigation by returning to the corresponding row from a Diff result.
- Improved complex-property readability through compact previews while keeping editing in the built-in property editor.

### Fixed

- Fixed integer columns displaying unnecessary decimal places while preserving decimal formatting for Float and Double.
- Fixed `int64` and `uint64` columns using the generic integer type badge instead of the `int64` badge.

### Compatibility

- Supports Unreal Engine 5.8 for version 1.1.0.
- Editor-only C++ plugin with no runtime gameplay dependency or runtime overhead.
- Supported platforms: Win64, Linux, Mac.
- No Blueprint modification required.
- No external third-party dependencies.

### Documentation

- Updated README, installation, Quick Start, Browse, row editing, Find and Replace, Diff, export, settings, troubleshooting, FAQ, navigation, and public version history for v1.1.0.

### Known Limitations

- Complete DataTable JSON export is not available.
- Individual-row JSON export is not available.
- Property support is documented by workflow and does not claim every Unreal Engine property type.

## 1.0.1

**Release Type:** Maintenance Release

Version 1.0.1 is retained as the previous public comparison version. Detailed public release notes were not present in the repository documentation before this v1.1.0 documentation update, so no unverified changes are listed here.

## 1.0.0 — 2026-04-15

**Release Type:** Initial Release

### Release Summary

Initial public documentation for the project-wide DataTable Browse and Diff workflows.

### Added

- Added a project-wide DataTable browser.
- Added inline editing for the initially supported simple property workflows.
- Added row add, duplicate, delete, and rename workflows.
- Added search, filtering, and sorting.
- Added compatible DataTable comparison with Added, Modified, Removed, and Unchanged results.
- Added field-level Diff details.
- Added Diff export to CSV and JSON.
- Added Unreal Engine transaction support for documented editing operations.

### Compatibility

- Initial documentation targeted Unreal Engine 5.7.
- Editor-only plugin.

Previous: [Project Settings and Files](07_Settings.md) · [Documentation Index](INDEX.md) · Next: [Troubleshooting and FAQ](09_Troubleshooting_And_FAQ.md)
