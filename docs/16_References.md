# References

The **References** page answers two questions about the table in **Browse**:

- **Outgoing**: What do its rows point to?
- **Incoming**: What in the project uses its rows, assets, or texts?

It only reads. Nothing is changed.

## What a Table Points To

1. Open the table in **Browse** and go to the **References** page.
2. Click **Outgoing**.

The list shows the row handles and the assets that the rows point to, also inside structs, lists, sets, and maps.

- Turn on **Problems only** to find missing rows, missing tables, and missing assets.
- Turn off **Asset references** to see only row handles.
- Turn on **Empty references** to see also the references that are not set.
- **Rescan** reads the table again.

## What Uses a Row, an Asset, or a Text

For one row: right-click it in **Browse** and choose **Find References to Row**. In a table of assets or Blueprints, the entry is called **Find References to Asset**. The **References** page opens and searches.

For the complete table:

1. Open the table in **Browse** and go to the **References** page.
2. Click **Incoming**, then **Find Incoming**.

| Open table | What is found |
|---|---|
| DataTable | Row handles in other DataTables, in Data Assets and other assets, in Blueprints and their components, and in the actors of saved levels. Blueprint nodes such as **Get Data Table Row** |
| Assets or Blueprints | The saved assets that use them |
| String Table | The saved assets whose texts show an entry of it |

- **Cancel** stops the search. The results so far stay in the list.
- **Selected rows only** shows only the references to the rows you selected in **Browse**.
- When you came from one row, a button *Row: … (clear)* shows the filter. Click it to see all references.

For a DataTable, up to 500 assets that use it are opened and inspected. When there are more, the page says how many were left out.

An asset can use a table without naming a row. It is then listed without a row, because it may use any of them.

## The List

| Column | Content |
|---|---|
| **Status** | **OK**, or the problem: **Missing row**, **Missing table**, **No row name**, **Missing asset**, **Empty**. **Dynamic (runtime)** means that the row is chosen while the game runs |
| **Kind** | **Row handle**, **Soft reference**, **Hard reference**, **Blueprint node**, or **Text entry** |
| **Source** | The asset that has the reference |
| **Source Row** | The row, when the source is a table |
| **Location** | The value or the Blueprint node, for example `Loot[2].Item` |
| **Target** | The row or the asset it points to |

- Double-click a line to open its source. For a DataTable, **Browse** goes to the cell. For a Blueprint node, the Blueprint editor shows the node.
- **Copy Report** copies the shown lines as text with tabs, for example for a spreadsheet.

## What the Scan Cannot Find

The search looks at saved assets. It cannot find:

- rows that C++ code uses
- row names that are put together while the game runs. A Blueprint node whose row name comes from another node is listed as **Dynamic (runtime)**
- row names that are stored as a plain text or name instead of a row handle
- names in config files
- changes that are not saved yet
- under **Outgoing**: references inside objects that belong to a row (instanced objects)

Use the result as a strong hint, not as proof that nothing else uses a row. Check these places yourself before you rename or delete rows. To rename a row and update the row handles that use it, see [Rename Rows](17_Row_Operations.md#rename-rows).

Previous: [Snapshots and Three-Way Merge](18_Snapshots_And_Three_Way_Merge.md) · [Documentation Index](INDEX.md) · Next: [Balance Analyzer, Calculated Columns, and Colors](15_Analyze_And_Calculated_Columns.md)
