# Installation

This page explains how to install, open, update, and remove DataTable Pro Editor 2.0.0.

## Requirements

- Unreal Engine 5.6, 5.7, 5.8, or 5.9
- Win64, Mac, or Linux
- Nothing else: no change to a Blueprint, a game module, or the project settings, and no third-party software

DataTable Pro uses the **Data Validation** plugin of Unreal Engine. It is part of the engine and is turned on together with DataTable Pro.

DataTable Pro is an editor-only plugin. None of its code or assets goes into the packaged game. Unreal can copy its two settings files; see [Settings Files in a Packaged Game](07_Settings.md#settings-files-in-a-packaged-game).

There is one package for each engine version. Install the one that matches the engine version of your project.

## Install from Fab

1. Get **DataTable Pro - Data Table & Data Asset Spreadsheet** from the [Fab listing](https://www.fab.com/listings/1021a6d3-16de-4a89-a2af-981c89f36b18).
2. Open the **Epic Games Launcher**.
3. Open your Fab Library and find **DataTable Pro - Data Table & Data Asset Spreadsheet**.
4. Select **Install to Engine** and choose your engine version. The launcher installs the plugin, already compiled, into that engine.
5. Open your project in Unreal Engine.
6. Open **Edit > Plugins**.
7. Search for **DataTable Pro Editor** and enable it. This is the name of the plugin inside the editor.
8. Restart the editor when it asks for it.

This works for Blueprint-only projects and for C++ projects. Nothing is copied into your project.

## Install a Package by Hand

Use these steps only when you received an authorized package outside of the launcher. The package contains source code, so it is compiled for your project. This needs a **C++ project** and an installed C++ toolchain, for example Visual Studio on Windows. For a Blueprint-only project, use the installation from Fab, or add a C++ class to the project first.

1. Close the Unreal Editor.
2. Extract the package for your engine version, and copy the `DataTablePro` folder into the `Plugins` folder of the project. The path is then `Plugins/DataTablePro/DataTablePro.uplugin`.
3. Open the project and confirm that the missing modules are built, or build the project in your IDE.
4. Enable **DataTable Pro Editor** under **Edit > Plugins** if it is not enabled yet.
5. Restart the editor when it asks for it.

Do not install the plugin in the engine and in the project at the same time.

## Open DataTable Pro

There are three ways:

- Click the DataTable Pro button beside the Play buttons (tooltip: *Open the DataTable Pro Editor*).
- Choose **Window > DataTable Pro**.
- Right-click an asset in the Content Browser and choose **Edit in DataTable Pro**. See [Open From the Content Browser or the Level](02_Browse.md#open-from-the-content-browser-or-the-level).

The panel can be docked like every other editor tab.

## Check the Installation

The installation works when the panel opens and the list on the left shows the DataTables of your project. If the button is missing, check under **Edit > Plugins** that the plugin is enabled, and restart the editor.

## Update the Plugin

1. Close the Unreal Editor.
2. Install the package for your engine version. For a copy in the `Plugins` folder of your project, delete the old `DataTablePro` folder first and then copy the new one. Do not copy the new version over the old folder.
3. Open the project and check that the plugin is enabled.
4. Read what changed in the [Changelog](08_Changelog.md).

An update that Fab installed into the engine needs nothing else.

### Clean Up Generated Build Data (Copy in the Project Plugins Folder)

If your C++ project compiles DataTable Pro from a copy in its `Plugins` folder, also delete the `Intermediate` folder of the project (beside the `.uproject` file) before you open or build the project again. The folder holds only generated build data, and Unreal Engine creates it again. Without this step the build tools can keep using the build rules of the old version, and the project does not compile. See [UPG-1 in Troubleshooting](09_Troubleshooting_And_FAQ.md#upg-1-build-errors-after-updating-a-copy-in-the-project-plugins-folder).

Delete only `Intermediate`. Do not delete `Content`, `Config`, `Source`, or `Saved`: `Saved/DataTablePro` holds your saved views, favorites, snapshots, and import profiles.

## Upgrading from 1.3

Your DataTables are not changed by the update. Layouts, saved views, snapshots, validation rules, and import profiles of earlier versions keep working.

**Update the whole team together.** Version 1.3 does not know rules for assets and String Tables: it applies them to the DataTables of the same folders, and removes their target when it saves the rules.

These things behave differently in 2.0:

| What | Now |
|---|---|
| Command-line check | It fails when an asset cannot be read, when a folder in `-Paths` does not exist, when the profile named with `-Profile` matches no table or asset, and when a switch is misspelled. A build script that passed before can stop now. See [Exit codes](12_Validation_And_Data_Quality_Center.md#exit-codes). |
| Limits in validation rules | They need a decimal point. `0,5` was read as 0 and is now reported as a mistake in the rule. Write `0.5`. |
| Replace | It changes only the text that was found, not the whole value of the cell. |
| Find | It skips rows that a search or a filter hides, and shows how many matches are hidden. **Replace All** still includes them. |
| References and Gameplay Tags | An asset that does not exist in a hard reference and an unknown Gameplay Tag are refused. Before, they cleared the cell. |
| **Delete** key | In a cell it sets the value back to its default. Rows are deleted with **Ctrl** and **-**, or with **Delete** after you clicked beside the row name. |
| **Ctrl+S** in the panel | It saves the table that is shown. |
| Export button | It offers Excel, CSV, TSV, and JSON, each for all rows or for the filtered rows. |

Snapshots that were made before 2.0 can still be compared and restored. They have no check against damaged files; new snapshots have one. If your tables use Blueprint structs, take new snapshots after the update: the old ones leave out values that were equal to the default.

## Remove the Plugin

1. Disable **DataTable Pro Editor** under **Edit > Plugins**.
2. Restart the editor when it asks for it.
3. Close the project before you remove the plugin package.

Your assets do not depend on the plugin. They keep their values and open in Unreal's own editors.

## Support

- [Discord Support and Community](https://discord.gg/vgpmnN6nCR)
- [Email Support](mailto:Tom.Hanke.Official@web.de)

[Documentation Index](INDEX.md) · Next: [Quick Start and Browse Workflow](02_Browse.md)
