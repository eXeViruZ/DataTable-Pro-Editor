# Project Settings

DataTable Pro Editor exposes two customer-facing settings pages under **Edit > Project Settings > Plugins**:

| Page | Contents |
|---|---|
| **DataTable Pro Editor** | Large-table warning threshold and default Diff export format |
| **DataTable Pro Validation** | Built-in checks, Unreal Engine Data Validation integration, and validation profiles with their rules |

## DataTable Pro Editor

`Edit > Project Settings > Plugins > DataTable Pro Editor`

### Large Table Row Warning Threshold

The large-table warning threshold controls when DataTable Pro Editor warns that the loaded DataTable contains a large number of rows.

- Default: `1000`
- Minimum: `100`

Lower values show the warning for smaller DataTables. This setting does not block loading or editing.

### Default Export As JSON

**Default Export As JSON** controls the initial format selected by the Diff export dialog.

- `false`: Diff export defaults to CSV
- `true`: Diff export defaults to JSON

This setting applies only to Diff export. The complete loaded DataTable and the filtered rows export to CSV, an individual row can be copied as CSV, and **Batch Export** chooses its format in its own dialog.

## DataTable Pro Validation

`Edit > Project Settings > Plugins > DataTable Pro Validation`

The settings icon in the **Quality** tab opens this page directly. The settings are saved in `Config/DefaultDataTableProValidation.ini`, so validation profiles can be shared through source control.

| Setting | Default | Description |
|---|---|---|
| **Built-in Checks** | On | Run the built-in checks: broken row handles and asset references, non-finite numbers, invalid enum values, unknown gameplay tags |
| **Broken Reference Severity** | Warning | Severity of broken row handles, missing assets, and unregistered gameplay tags |
| **Run in Data Validation** | On | Run the profile rules when Unreal Engine validates a DataTable. Errors fail the asset |
| **Include Built-in Checks in Data Validation** | Off | Also report the built-in checks to Unreal Engine's Data Validation |
| **Profiles** | Empty | Validation profiles: rule sets per row struct, table, or content folder |

Changing these settings marks the results in the **Quality** tab as out of date. Select **Recheck** to update them.

The complete reference for profiles, rule kinds, conditions, and column paths is in [Validation and Data Quality Center](12_Validation_And_Data_Quality_Center.md#project-settings-datatable-pro-validation).

## Column Layout Persistence

Column visibility and layout choices are stored per DataTable through the editor configuration used by the plugin.

Use **Show All** or **Reset Layout** in Browse when a saved layout no longer matches the preferred view. The **Row Name** column remains visible.

Column widths, the column order, pinned columns, calculated columns, and conditional formatting rules are also part of the saved layout. The width of the **Row Name** column is not saved; each time a table is opened it starts wide enough for the longest row name of the table (up to a limit, longer names end in an ellipsis and show in full as a tooltip). **Reset Layout** restores widths, visibility, and the row struct order and removes pins; it keeps calculated columns and formatting rules.

Typed column filters and cell ranges are not part of the layout. Typed column filters can be saved in a Saved View together with the search, sort, and columns (see [Saved Views, Column Order, Favorites, and Search](14_Saved_Views_Favorites_And_Search.md)).

The workspace files are separate from Project Settings:

| File | Contents |
|---|---|
| `Saved/DataTablePro/Workspace.json` | Your personal views, favorites, and recent tables |
| `Config/DataTablePro/SharedViews.json` | Project views for the team |
| `Saved/DataTablePro/Snapshots/` | Snapshot files (see [Snapshots and Three-Way Merge](18_Snapshots_And_Three_Way_Merge.md)) |
| `Saved/DataTablePro/ImportProfiles/` | Import profiles (see [Import Profiles, Batch Export, and Source Control](19_Import_Profiles_Batch_Export_And_Source_Control.md)) |

## Saving Settings

Project Settings are persisted through Unreal Engine's configuration workflow. Validation settings are written to `Config/DefaultDataTableProValidation.ini`. For the **DataTable Pro Editor** page, the exact config file used in a source-controlled project depends on how the setting is changed and saved by the editor.

## Related Documentation

- [Quick Start and Browse Workflow](02_Browse.md)
- [Search, Find and Replace, Columns, and Navigation](04_Search_Filter_Sort.md)
- [Exports, Reports, and Clipboard Data](06_Export.md)
- [Validation and Data Quality Center](12_Validation_And_Data_Quality_Center.md)

Previous: [Import Profiles, Batch Export, and Source Control](19_Import_Profiles_Batch_Export_And_Source_Control.md) · [Documentation Index](INDEX.md) · Next: [Changelog](08_Changelog.md)
