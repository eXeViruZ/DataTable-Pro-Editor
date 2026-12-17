# Installation

This page explains how to install and enable DataTable Pro Editor v1.3.0 for Unreal Engine 5.7, 5.8, and 5.9.

## Requirements

- Unreal Engine 5.7, 5.8, or 5.9
- A project that uses Unreal Engine DataTables
- Supported platforms: Win64, Linux, Mac
- No runtime setup: the plugin is editor-only, and no DataTable Pro files are included in a packaged game
- No Blueprint modification
- No external third-party dependency

DataTable Pro Editor uses Unreal Engine's built-in **Data Validation** plugin. It is part of the engine and is listed as a dependency in the plugin descriptor, so no separate download is needed.

DataTable Pro Editor v1.3.0 is distributed as one package per engine version. Install the package that matches the engine version of your project.

## Install from Fab

1. Acquire **DataTable Pro Editor** from the [Fab listing](https://www.fab.com/listings/1021a6d3-16de-4a89-a2af-981c89f36b18).
2. Open the **Epic Games Launcher**.
3. Open your Fab Library and locate **DataTable Pro Editor**.
4. Select **Install to Engine** and choose your Unreal Engine version (5.7, 5.8, or 5.9). The launcher installs the plugin, already compiled, into that engine.
5. Open the project in Unreal Engine.
6. Open **Edit > Plugins**.
7. Search for **DataTable Pro Editor** and enable the plugin.
8. Restart the Unreal Editor when prompted.

An engine installation works for Blueprint-only projects and for C++ projects. Nothing is copied into your project.

## Install a Manually Supplied Package

Use these steps only when you received an authorized plugin package outside the launcher workflow. The package contains the plugin source code, so it is compiled for your project. This route needs a **C++ project** and an installed C++ toolchain (Visual Studio on Windows). A Blueprint-only project cannot compile project plugins; use the Fab engine installation instead, or add a C++ class to the project first.

1. Close the Unreal Editor.
2. Extract the package for your engine version and copy the `DataTablePro` folder into the project's `Plugins/` directory, so that the path is `Plugins/DataTablePro/DataTablePro.uplugin`.
3. Reopen the project and confirm the prompt to build the missing modules, or build the project from your IDE.
4. Enable **DataTable Pro Editor** under **Edit > Plugins** if it is not enabled yet.
5. Restart the editor when prompted.

Do not install the plugin in the engine and in the project at the same time.

No game module, Actor, Component, Blueprint, input mapping, or Project Settings setup is required. Validation profiles are optional and can be added later under **Project Settings > Plugins > DataTable Pro Validation** (see [Validation and Data Quality Center](12_Validation_And_Data_Quality_Center.md)).

## Open the Editor

Open the dockable panel with the **DataTable Pro** button in the Unreal Editor toolbar (tooltip: *Open the DataTable Pro Editor*).

The panel can be docked like other Unreal Editor tabs.

## Verify the Installation

The installation is successful when:

- The **DataTable Pro** toolbar button is available.
- The DataTable Pro panel opens without a plugin load error.
- The project browser lists DataTable assets from the project.
- The panel shows the **Browse**, **Compare**, **Snapshots**, **Quality**, **Analyze**, **References**, and **Search** tabs.

## Update the Plugin

These steps are required for every update:

1. Close the Unreal Editor.
2. Install the package for the target Unreal Engine version. For a copy in your project's `Plugins` folder, delete the old `DataTablePro` folder first and then copy or extract the new one. Do not copy the new version over the old folder.
3. Reopen the project.
4. Confirm that the plugin is enabled.
5. Review the [Changelog](08_Changelog.md) for version-specific behavior.

An update installed into the engine through Fab needs nothing else.

### Clean Up Generated Build Data (Copy in the Project Plugins Folder)

If your C++ project compiles DataTable Pro Editor from a copy in its `Plugins` folder, also delete the project's `Intermediate` folder (next to the `.uproject` file) before you reopen or rebuild the project. This is not an installation step of the plugin: the folder only holds generated build data, and Unreal Engine creates it again. Without this cleanup, the build tools can keep using the build rules of the old version, and the project fails to compile. See [UPG-1 in Troubleshooting](09_Troubleshooting_And_FAQ.md#upg-1-build-errors-after-updating-a-copy-in-the-project-plugins-folder).

Delete only `Intermediate`. Do not delete `Content`, `Config`, `Source`, or `Saved`: `Saved/DataTablePro` holds your saved views, favorites, snapshots, and import profiles.

Updating from an earlier version does not require any project setup; existing DataTables are not modified by the update. Validation profiles are stored in `Config/DefaultDataTableProValidation.ini` once you save them in Project Settings, so they can be shared through source control.

## Remove the Plugin

1. Disable **DataTable Pro Editor** under **Edit > Plugins**.
2. Restart the editor when prompted.
3. Remove the plugin package only after the project has closed.

Because the plugin is editor-only, removal does not remove a required runtime gameplay system.

## Support

- [Discord Support and Community](https://discord.gg/vgpmnN6nCR)
- [Email Support](mailto:Tom.Hanke.Official@web.de)

[Documentation Index](INDEX.md) · Next: [Quick Start and Browse Workflow](02_Browse.md)
