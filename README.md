# DataTable Pro Editor

DataTable Pro Editor provides a project-wide Unreal Engine panel for browsing, editing, comparing, and exporting DataTables without opening each asset separately. Version 1.2.0 adds typed column filters, safe bulk numeric operations, export of filtered rows, and quick numeric statistics for working with large DataTables.

| Product | Details |
|---|---|
| Version | 1.2.0 |
| Unreal Engine | 5.8 |
| Plugin Type | Editor-only C++ plugin |
| Platforms | Built and tested on Win64 (Unreal Engine 5.8.4). Mac and Linux are declared in the plugin descriptor but have not been independently tested. |
| Runtime | No runtime gameplay dependency or runtime overhead |
| Blueprint Setup | No Blueprint modification required |
| Third-party Dependencies | None |

## What's in Version 1.2.0

- **Typed Column Filters** — filter by number, text, Boolean, or enum value per column, combine several filters with Browse search, and remove them as chips. See [Column Filters, Bulk Edit, Filtered Export, and Statistics](docs/10_Filters_Bulk_Edit_And_Statistics.md).
- **Safe Bulk Numeric Operations** — **Set**, **Add**, **Subtract**, or **Multiply** a numeric column for selected, filtered, or all rows, with a preview first. Overflow rejects the whole operation, and one Undo reverts it.
- **Export Filtered** — export only the rows that match the current search and filters to CSV.
- **Quick Numeric Statistics** — Count, Min, Max, Sum, and Average for the current results.
- **Localization protection** — inline edits of Text cells that carry a localization identity (namespace/key, string-table reference, or generated text) are refused and the original value is kept.

## Main Features

- Edit `String`, `Name`, `Text`, integer, `Float`, `Double`, `Boolean`, and `Enum` values directly in the table.
- Edit Structs, Arrays, Sets, Maps, Object References, Soft Object References, Class References, and Soft Class References through Unreal Engine's built-in property editor.
- Select multiple rows with **Ctrl+Click** or **Shift+Click**, then duplicate, delete, or paste compatible values across the selection.
- Use table-wide **Find and Replace** with Match Case, column targeting, previous/next navigation, Replace, and Replace All.
- Control individual column visibility, restore all columns, reset the layout, and keep a separate layout for each DataTable.
- Compare compatible DataTables with Added, Modified, Removed, and Unchanged results plus field-level differences.
- Export the complete loaded DataTable to CSV, copy an individual row as CSV, and export Diff results to CSV or JSON.
- Filter rows by typed column filters, change numeric columns in bulk with a preview, export the filtered rows, and read quick statistics.
- Use keyboard navigation and clipboard workflows including **Ctrl+F**, **F3**, **Shift+F3**, **Ctrl+G**, **Ctrl+C**, **Ctrl+V**, **Ctrl+Z**, and **Ctrl+Y**.

Complex values use compact table previews. The plugin does not claim support for every Unreal Engine property type.

## Quick Start

1. Install and enable the plugin for Unreal Engine 5.8.
2. Click the **DataTable Pro** button in the Unreal Editor toolbar.
3. Select a DataTable in the project browser.
4. Edit a simple value directly in the table, or use **Edit** for a complex property.
5. Select multiple rows and press **Ctrl+V** to paste a compatible clipboard value into the active data column.
6. Narrow the table with a column filter from a column header's drop-down arrow, then try **Statistics**, **Bulk Edit**, or **Export Filtered**.
7. Save the modified DataTable through Unreal Engine's normal save workflow, such as **Ctrl+S**.

Read the full [Quick Start and Browse Workflow](docs/02_Browse.md) for the complete first-use sequence.

## Documentation

- [Documentation Index](docs/INDEX.md)
- [Installation](docs/01_Installation.md)
- [Quick Start and Browse Workflow](docs/02_Browse.md)
- [Property Editing and Row Workflows](docs/03_RowEditor.md)
- [Search, Find and Replace, Columns, and Navigation](docs/04_Search_Filter_Sort.md)
- [DataTable Diff](docs/05_Diff.md)
- [Exports and Clipboard Data](docs/06_Export.md)
- [Column Filters, Bulk Edit, Filtered Export, and Statistics](docs/10_Filters_Bulk_Edit_And_Statistics.md)
- [Project Settings](docs/07_Settings.md)
- [Changelog](docs/08_Changelog.md)
- [Troubleshooting, FAQ, and Limitations](docs/09_Troubleshooting_And_FAQ.md)

## Product Links

- [Fab Listing](https://www.fab.com/listings/1021a6d3-16de-4a89-a2af-981c89f36b18)
- [Version 1.2 Overview Video](https://youtu.be/drFV3SRUMbQ)
- [Earlier Workflow Video](https://youtu.be/QIXhvCRBN_Y) (made for earlier versions)
- [Earlier Product Overview Video](https://youtu.be/h22nwkMBxDY) (made for earlier versions)

## Support

Discord is the primary channel for support, bug reports, and feature requests.

- [Discord Support and Community](https://discord.gg/vgpmnN6nCR)
- [Email Support](mailto:Tom.Hanke.Official@web.de)

## Copyright

Copyright © 2026 Tom Leon Vincent Hanke. All rights reserved.
