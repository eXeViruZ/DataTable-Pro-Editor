# Project Settings and Files

DataTable Pro works without any setup. This page lists its settings and the files it keeps in your project.

The settings are under **Edit > Project Settings > Plugins**, on two pages: **DataTable Pro Editor** and **DataTable Pro Validation**.

## DataTable Pro Editor

| Setting | Default | What it does |
|---|---|---|
| **Large Table Row Warning Threshold** | `10000` | When you open a table with this many rows or more, a message says that changes can take a moment. It does not block anything. The smallest value is `100` |
| **Default Export as JSON** | Off | Off: the export of a comparison suggests CSV. On: it suggests JSON. All other exports ask for the format themselves |

## DataTable Pro Validation

| Setting | Default | What it does |
|---|---|---|
| **Built-in Checks** | On | Looks for broken references, invalid values, and unknown Gameplay Tags |
| **Broken Reference Severity** | Warning | How serious a broken row handle, a missing asset, or an unknown Gameplay Tag is |
| **Run in Data Validation** | On | Your own rules also run when Unreal Engine validates an asset |
| **Include Built-in Checks in Data Validation** | Off | The built-in checks run there too |
| **Profiles** | Empty | Your own rules |

All of them are explained in [Validation and Data Quality Center](12_Validation_And_Data_Quality_Center.md#project-settings-datatable-pro-validation).

## What Is Remembered for Each Table

DataTable Pro remembers for every table how you arranged it:

- the widths, the order, and the hidden, pinned, and split columns
- the columns that you added with **Choose Columns...**
- calculated columns and formatting rules

Only you see this layout. It is kept in Unreal's own editor settings on your computer, in the folder `Saved/Config` of the project. The column with the names always starts wide enough for the longest name, up to a limit.

The search, the filters, and the sorting are not part of the layout. To keep them, or to give an arrangement to your team, save a [view](14_Saved_Views_Favorites_And_Search.md#saved-views).

**Columns > Reset Layout** brings back the arrangement that the table had at first. Calculated columns and formatting rules stay.

The row height, the statistics below the table, the **Details** area, and **Mark in table** on the **Quality** page are the same for all tables. DataTable Pro remembers them for you as well.

## Files in Your Project

| File or folder | Contents | For the team |
|---|---|---|
| `Config/DefaultDataTablePro.ini` | Settings of the page **DataTable Pro Editor** | Yes |
| `Config/DefaultDataTableProValidation.ini` | Validation settings and rules | Yes |
| `Config/DataTablePro/SharedViews.json` | Project views and project sheets | Yes |
| `Saved/DataTablePro/Workspace.json` | Your own views and sheets, favorites, and recent tables | No |
| `Saved/DataTablePro/ImportProfiles/` | Your import profiles | No |
| `Saved/DataTablePro/Snapshots/` | Snapshots | No |
| `Saved/DataTablePro/Export/` | The folder that **Batch Export** suggests | No |

- Add the files marked **Yes** to source control, so that everyone in the team has the same rules, views, and sheets.
- Everybody who shares the rules needs version 2.0. See [Upgrading from 1.3](01_Installation.md#upgrading-from-13).
- The folder `Saved` is normally not in source control. If you delete it to clean up the project, your snapshots, import profiles, own views, and favorites are gone too. Copy `Saved/DataTablePro` first if you still need them.

Your data itself is only in your assets. They stay normal Unreal assets that work without DataTable Pro.

### Settings Files in a Packaged Game

When Unreal packages a game, it copies every `.ini` file of the folder `Config` that it does not know, and writes a warning for each one. This also happens with the two settings files of DataTable Pro. The game never reads them. To leave them out, add these lines to `Config/DefaultGame.ini`, with the name of your project folder instead of `MyGame`:

```ini
[Staging]
+DisallowedConfigFiles=MyGame/Config/DefaultDataTableProValidation.ini
+DisallowedConfigFiles=MyGame/Config/DefaultDataTablePro.ini
```

Previous: [Balance Analyzer, Calculated Columns, and Colors](15_Analyze_And_Calculated_Columns.md) · [Documentation Index](INDEX.md) · Next: [Changelog](08_Changelog.md)
