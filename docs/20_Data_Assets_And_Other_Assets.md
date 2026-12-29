# Data Assets and Other Assets

DataTable Pro opens all assets of a class as one table. Every asset is a row, and every property is a column. You compare and edit the values of many assets side by side instead of opening them one by one.

## Open the Assets of a Class

1. Click **Data Assets** above the list on the left. The list shows every Data Asset class that has assets in your project, and how many there are.
2. Click a class. The table shows all its assets, also the ones of its subclasses.

You can also right-click a Data Asset in the Content Browser and choose **Edit in DataTable Pro**. The table of its class opens and goes to this asset.

To open only some assets, select them in the Content Browser and choose **Edit in DataTable Pro**. The table then shows exactly these assets.

Search, filters, copy and paste, fill, calculations, Bulk Edit, import, export, validation, compare, and snapshots work as in a DataTable.

## Edit and Save

1. Change a value in its cell, or select rows and change it in the **Details** area.
2. Press **Ctrl+S** or click **Save (n)**. The number says how many files have unsaved changes. All of them are saved.

Values are written into the assets at once and can be undone with **Ctrl+Z**. When an asset was changed somewhere else in the meantime, DataTable Pro writes nothing and shows the new value. A material, a Material Instance, a material function, or a Niagara script, emitter, or parameter definition that is open in its own editor is locked in the table until you close that editor, because Unreal edits a copy there.

Two kinds of values cannot be edited in a cell:

- Properties that the class shows as read-only.
- Objects that belong to the asset (instanced objects). Edit them in **Details**, or show their properties as columns with **Choose Columns...**.

For Instanced Structs, the column shows the chosen type. **Show Members of Every Type as Columns** in the menu of the column adds the members. See [Split Columns](24_Split_Columns.md#structs-and-instanced-structs).

## Choose the Columns

A Data Asset class starts with all its editable properties as columns. To show more or fewer:

1. Choose **Columns > Choose Columns...**.
2. Search for a property, a component, or a category.
3. Check the properties that should be columns, and click **Apply**.

The list also has the properties that only some subclasses have, the properties of the objects inside an asset, and these read-only columns:

| Column | Shows |
|---|---|
| **Class** | The class of the asset |
| **Folder** | Its folder in the Content Browser |
| **Status** | Whether the file has unsaved changes, and what source control said about it last, for example *Not saved, Checked out*. **Transfer > Refresh Status** asks source control again |

## Create, Duplicate, Rename, and Delete

| To do this | Do that |
|---|---|
| Create an asset | Click **Add Asset** or press **Ctrl+N**. The asset is created in the folder of the selected one. Type its name |
| Duplicate assets | Select rows and press **Ctrl+D**. The copies are placed next to the originals |
| Rename one asset | Click its name, press **F2**, and type a new one |
| Rename several assets | Select their rows and press **F2**. A preview shows the new names. See [Rename Rows](17_Row_Operations.md#rename-rows) |
| Delete assets | Select rows and click **Delete**. Unreal shows what uses them and asks first |

These four work like in the Content Browser: **they cannot be undone**. References are updated when you rename an asset, and the assets that use it may be saved with it. New assets and copies are not saved until you save them.

When the class has subclasses, **Add Asset** asks which class the new asset should have. Assets that need a source file, such as meshes and textures, can only be created in the Content Browser.

To create many Data Assets at once, import a table with one row per asset, or create them from the rows of a DataTable. See [Create Data Assets From Rows](13_Import_And_Merge.md#create-data-assets-from-rows).

## Open and Find an Asset

Right-click a row for these commands:

| Entry | What it does |
|---|---|
| **Open Asset** | Opens the selected assets in their own editor. **Open Asset** in the toolbar and a double-click on a row do the same |
| **Show in Content Browser** | Selects the assets in the Content Browser |
| **Reference Viewer...** | Opens Unreal's Reference Viewer |
| **Find References to Asset** | Lists what uses the asset. See [References](16_References.md) |
| **Copy Asset Path** | Copies the path of the asset |

## Other Assets

**Assets** above the list shows all other types that have assets in your project, for example static meshes, skeletal meshes, textures, materials, and sounds. When you have several types of textures, materials, or sounds, there is also one entry for all of them together.

The table starts with facts about the assets and the settings that are used most. The facts depend on the type:

- Textures: dimensions, format, alpha channel
- Meshes: triangles, vertices, LODs, materials, collision, Nanite
- Animations and sounds: number of frames, duration
- All types: **Disk Size (KB)**, the size of the saved file

Facts are information from Unreal and cannot be edited. Click the title of a column to sort by it, for example to find the largest textures or the meshes with the most triangles. The settings beside them can be edited for many assets at once.

These assets are not in the list: Curve Tables, levels, enums, and structs.

## Pictures

Choose **Columns > Medium, with previews** or **Large, with previews** to see pictures in the table.

| Row | Picture |
|---|---|
| Data Asset | The texture, material, or brush of a property whose name contains *Icon*, *Thumbnail*, *Portrait*, or *Image*. If there is none: its mesh, then another texture, then the thumbnail that was captured for it in the Content Browser |
| Other assets and Blueprints | The same picture as in the Content Browser |
| Actor | The picture of its Blueprint, or of its mesh |

An asset that is not loaded and has no saved thumbnail shows the icon of its type. A Data Asset class without any property for a picture shows no pictures.

## Many Assets

Opening a class loads its assets. When 500 or more of them are not in memory yet, DataTable Pro asks before it loads them. For Blueprints it asks from 100, because a Blueprint loads its meshes and materials too.

To work on a part of a large class, select these assets in the Content Browser and open only them.

## Keep a Group of Assets

To open the same assets with the same columns again, save them as a sheet: **Views > Save as My Sheet...** or **Save as Project Sheet...**. See [Saved Sheets](14_Saved_Views_Favorites_And_Search.md#saved-sheets).

Previous: [Quick Start and Browse Workflow](02_Browse.md) · [Documentation Index](INDEX.md) · Next: [Blueprints and Components](21_Blueprints_And_Components.md)
