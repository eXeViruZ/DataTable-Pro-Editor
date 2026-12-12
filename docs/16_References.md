# References

The **References** tab shows what the rows of the DataTable shown in **Browse** point to (**Outgoing**) and which DataTables, Blueprints, and other assets point to its rows (**Incoming**). It is a static, read-only scan: nothing is changed.

**The result is not guaranteed to be complete.** Row names chosen in C++ code, names built at runtime, row names stored as plain text, config files, and assets that the Asset Registry does not list as referencers cannot be found. Use the results as a strong lead, not as proof that nothing else refers to a row. See [What the Scan Cannot Find](#what-the-scan-cannot-find).

## Outgoing References

1. Load a DataTable in **Browse**.
2. Open the **References** tab. The header shows **References -** and the table name.
3. Select **Outgoing**.

The list shows the references in every row of the table:

- row handles (a DataTable and a row name)
- with **Asset references** on (default): soft and hard references to assets and classes, such as icons, meshes, or Blueprint classes
- with **Empty references** on: also unset row handles and empty asset references

References are found inside nested structs, arrays, sets, maps, and fixed-size arrays. Other objects, including instanced sub-objects, are not entered.

Select **Rescan** to scan the table again.

## Incoming References

1. Load a DataTable in **Browse** and open the **References** tab.
2. Select **Incoming**.
3. Select **Find Incoming**.

DataTable Pro asks the Asset Registry which assets reference this DataTable, then loads and inspects them one at a time. The status shows the progress (`Inspecting n of m: ...`). The assets are only read, never modified.

- **Cancel** stops after the current asset. The status then says that the results are incomplete.
- **Selected rows only** shows only references to the rows selected in Browse.
- **Problems only** shows only missing rows, missing tables, missing assets, and handles without a row name. This option also works for outgoing references.

### What Is Inspected

| Source | What is found |
|---|---|
| The DataTable itself | Row handles between its own rows |
| Other DataTables | Row handles at any nesting depth |
| Blueprints | Row handles in the class defaults; **Get Data Table Row** nodes and other function nodes with a DataTable input and a `RowName` input; row handles typed into node pins |
| Other assets, such as Data Assets | Row handles in the asset's own properties |

An asset that the Asset Registry lists as a referencer, but in which no row-level reference was found, is still listed with the location *references the table (no row-level reference found)*. It uses the table as a whole, for example through a variable, so it may use any row.

### Limits of the Incoming Scan

- At most 500 referencing assets are inspected. The status reports how many more were not inspected.
- Assets that cannot be loaded are counted in the status.
- If the Asset Registry is still scanning the project, the status says that referencers may be missing. Run the scan again later.

### Find References to One Row

Right-click a row in **Browse** and choose **Find References to Row**. The **References** tab opens in **Incoming** mode, starts the scan, and filters the list to that row. The filter is shown as a button (`Row: <name>  (clear)`); click it to remove the filter. References without a known row, such as dynamic Blueprint nodes or assets that use the whole table, stay visible under every row filter, because they may use the row.

## Static and Dynamic Blueprint Usage

| Blueprint node | Status |
|---|---|
| The row name is typed into the node's `RowName` pin | Static: **OK**, **Missing row**, or **No row name**. **Target** shows the table and the row |
| The `RowName` pin is connected, so the row is computed at runtime | **Dynamic (runtime)**. The row cannot be determined |
| The node chooses the row through an input that is not called `RowName` | **Dynamic (runtime)**, with *(row chosen by an argument)* in **Location** |
| The node uses the table without choosing a row | **OK**, without a row |

## Result List

| Column | Contents |
|---|---|
| **Status** | **OK**, **Missing row**, **Missing table**, **No row name**, **Empty**, **Missing asset**, or **Dynamic (runtime)** |
| **Kind** | **Row handle**, **Soft reference**, **Hard reference**, or **Blueprint node** |
| **Source** | The asset that holds the reference |
| **Source Row** | The row of the source DataTable, when the source is a DataTable |
| **Location** | The property path inside the row or object, for example `Loot[2].Item`, or the Blueprint graph and node |
| **Target** | The referenced table and row, or the referenced asset |

The status line counts all references, problems, and dynamic entries, and how many are shown.

- Double-click an entry to open its source: a DataTable opens the cell in **Browse**, a Blueprint node is shown in the Blueprint editor, and other assets open in their editor.
- **Copy Report** copies the shown entries as tab-separated text.

## What the Scan Cannot Find

The scan reads saved data. It cannot find:

- rows chosen in C++ code
- row names built at runtime (a Blueprint node with a connected `RowName` pin is listed as **Dynamic (runtime)**, but the row it uses is unknown)
- row names stored as plain `Name` or `String` values instead of row handles
- Blueprint nodes whose DataTable input is connected instead of set directly to the table (the Blueprint itself can still be listed as using the whole table)
- config files
- Blueprint component templates and instanced sub-objects
- assets that the Asset Registry does not list as referencers
- referencing assets beyond the limit of 500

Check these places yourself before you rename or remove rows. See [Row Operations](17_Row_Operations.md#rename-rows) for a rename that updates the row handles it finds.

Previous: [Balance Analyzer, Calculated Columns, and Conditional Formatting](15_Analyze_And_Calculated_Columns.md) · [Documentation Index](INDEX.md) · Next: [Row Operations](17_Row_Operations.md)
