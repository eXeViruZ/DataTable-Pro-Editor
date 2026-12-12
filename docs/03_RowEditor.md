# Property Editing and Row Workflows

Browse displays the loaded DataTable as a multi-column editor. Columns are generated from the DataTable row struct.

## Property Editing

### Direct Inline Editing

The following property groups are edited directly in the table:

| Property Group | Editing Workflow |
|---|---|
| String, Name, Text | Inline text editing |
| Integer types | Inline numeric editing |
| Float, Double | Inline numeric editing with decimal formatting |
| Boolean | Checkbox |
| Enum | Enum selection control |

Text cells that carry a localization identity are protected; see [Localized Text Is Protected](#localized-text-is-protected) below.

Integer columns display integer values without unnecessary decimal places. Float and Double columns retain decimal formatting. `int64` and `uint64` columns use the `int64` type badge and are edited as exact whole numbers.

### Localized Text Is Protected

A Text cell can carry a localization identity: a namespace and key, a string-table reference, or generated text. Replacing such a value with plain text would remove that identity. DataTable Pro Editor therefore refuses the inline edit of these cells. A message explains that the cell has a localization identity this editor cannot preserve, and the original value is kept.

The same protection applies to every multi-cell workflow: paste, Fill Down, Fill Right, Clear Cells, Replace All, and Import and Merge block a Text cell with a localization identity instead of overwriting it.

Simple text, empty text, and culture-invariant text remain editable. To change localized text, edit it in its localization source, for example the string table.

### Built-in Property Editor

The following property groups use Unreal Engine's built-in property editor through **Edit...**:

- Struct
- Array
- Set
- Map
- Object Reference
- Soft Object Reference
- Class Reference
- Soft Class Reference

Struct examples include Gameplay Tags, Gameplay Tag Containers, Vector, Vector2D, Rotator, Transform, Linear Color, and Color.

Complex values show compact previews in the table. Property support depends on the property's compatibility with the provided editor workflow; the plugin does not claim support for every Unreal Engine property type.

## Row Selection

- **Click** selects a row.
- **Ctrl+Click** adds or removes individual rows.
- **Shift+Click** selects a continuous range of rows.

The interface shows displayed-row and selected-row counters.

## Active Cell, Active Column, and Cell Ranges

Several clipboard actions depend on the active cell:

1. Click a cell in a data column.
2. The clicked cell becomes the active cell.
3. Its column becomes the active column.

A **cell range** is a rectangle of cells. Start it from the active cell with **Shift+Click** on another data cell, or extend it with **Shift+Up** / **Shift+Down** (rows) and **Alt+Shift+Left** / **Alt+Shift+Right** (columns). The range is outlined and tinted, and its size is shown as `rows × columns cells`. A plain click on a cell ends the range. See [Spreadsheet Editing](11_Spreadsheet_Editing.md) for the complete range workflow.

The **Row Name** column is not part of cell ranges and is not a valid destination for pasting values.

## Row Actions

### Add Row

Use **Add Row** or press **Ctrl+N**. A new row is created with a unique row name and default property values.

### Duplicate Rows

1. Select one or more rows.
2. Use **Duplicate** or press **Ctrl+D**.

Each selected row is duplicated. Multi-row duplication is handled through an Unreal Engine transaction and supports Undo/Redo.

### Delete Rows

1. Select one or more rows.
2. Use **Delete** or press the **Delete** key.
3. Confirm the action when deleting more than one row.

Multi-row deletion supports Undo/Redo. Undo restores all rows deleted by the transaction.

When a cell range is active, the **Delete** key clears the cells of the range instead (with a preview) and never deletes rows. See [Clear Cells](11_Spreadsheet_Editing.md#clear-cells).

### Rename a Row

1. Select the target row.
2. Click into the **Row Name** cell.
3. Enter a unique row name and confirm.

Row names must remain unique. If another row of the DataTable already has the name you entered, DataTable Pro shows a notification and the row keeps its name.

To rename several rows at once, with a preview and optional updates of row handles in other DataTables, use **Rows** > **Rename Selected Rows...**. See [Row Operations](17_Row_Operations.md#rename-rows).

## Context Menu

Right-click a row to open the context menu:

| Entry | Action |
|---|---|
| **Add Row** | Add a new row (**Ctrl+N**) |
| **Duplicate Row** | Duplicate the selected row (**Ctrl+D**) |
| **Rename Rows...** | Rename the selected rows with a preview. See [Row Operations](17_Row_Operations.md#rename-rows) |
| **Row Operations** | Create rows, move rows in the table order, and find duplicates (the **Rows** toolbar menu) |
| **Copy Row Name** | Copy the selected row name to the clipboard |
| **Find References to Row** | Open the **References** tab and list the assets that reference this row. See [References](16_References.md) |
| **Copy Cell Value** | Copy the active cell value to the clipboard |
| **Cells** section | Copy Cells, Copy Cells with Column Names, Paste Cells..., Paste Special..., Fill Down..., Fill Right..., Clear Cells..., and End Cell Range (only while a range is active). The same entries are in the **Cells** toolbar menu |
| **Copy Row as CSV** | Copy the selected row's values as a CSV line |
| **Delete Row** | Delete the selected row (**Delete**) |

A right-click inside an active cell range opens the menu for that range without changing the range, the active cell, or the row selection.

## Clipboard Actions

- **Ctrl+C** copies the active cell value. With a cell range, **Ctrl+C** copies the whole range as tab-separated text for spreadsheet applications. If you selected part of the text inside a cell editor, **Ctrl+C** copies only that text.
- **Ctrl+V** with one selected row and a single clipboard value writes the value into the active cell. The value is validated first, and the change is one Undo step. A single cell copied from a spreadsheet application is pasted without the line break that spreadsheets add at its end.
- **Ctrl+V** with several clipboard cells, with a cell range, or with several selected rows opens a typed preview first. Nothing is written until you select **Paste (n)**, and the whole paste is one Undo step. See [Spreadsheet Editing](11_Spreadsheet_Editing.md#paste-from-a-spreadsheet).
- **Ctrl+Shift+V** opens **Paste Special** (skip empty clipboard cells, match clipboard columns by their header names).

While you edit text at a caret position inside a cell, **Ctrl+V** pastes into that text like in any text field.

See [Exports, Reports, and Clipboard Data](06_Export.md) for format scope.

## Undo, Redo, and Saving

- **Ctrl+Z**: Undo
- **Ctrl+Y**: Redo
- **Ctrl+S**: Unreal Engine's normal save behavior

Editing, paste, Fill Down, Fill Right, Clear Cells, Import and Merge, Selective Diff Apply, snapshot restore, Three-Way Merge, Bulk Edit, Replace All, Create Rows, Rename Rows, row moves, multi-row duplication, and multi-row deletion use Unreal Engine transactions. Every previewed operation is one Undo step.

Modified DataTables are marked dirty. Changes are not automatically saved. Save through Unreal Engine's normal save workflow.

## Keyboard Shortcuts

The shortcuts act while keyboard focus is inside the DataTable Pro table view. While a text field has focus (a cell editor, the row search box, or the Find bar), keys such as **Delete**, **Backspace**, **Ctrl+Z**, and **Ctrl+Y** edit the text in that field.

| Shortcut | Action |
|---|---|
| Ctrl+N | Add Row |
| Ctrl+D | Duplicate selected row or rows |
| Delete | Delete selected row or rows. With a cell range: Clear Cells with a preview, rows are not deleted |
| Ctrl+C | Copy the active cell value. With a cell range: copy the range as tab-separated text |
| Ctrl+V | Paste into the active cell. With several clipboard cells, a cell range, or several selected rows: paste with a typed preview |
| Ctrl+Shift+V | Paste Special |
| Shift+Click on a data cell | Select the cell range from the active cell to the clicked cell |
| Shift+Up / Shift+Down | Extend the cell range by rows |
| Alt+Shift+Left / Alt+Shift+Right | Extend the cell range by columns |
| Up / Down | Move the active cell to the same column in the row above or below |
| Tab / Shift+Tab | Move the active cell to the next or previous editable column of the row |
| Alt+Up / Alt+Down | Move the selected rows one place up or down in the table order (no column sort and no hidden rows) |
| Ctrl+Z | Undo |
| Ctrl+Y | Redo |
| Ctrl+S | Use Unreal Engine save behavior |

Search and navigation shortcuts (**Ctrl+F**, **F3**, **Shift+F3**, **Ctrl+G**) are listed in [Search, Find and Replace, Columns, and Navigation](04_Search_Filter_Sort.md#related-shortcuts).

Previous: [Quick Start and Browse Workflow](02_Browse.md) · [Documentation Index](INDEX.md) · Next: [Search, Find and Replace, Columns, and Navigation](04_Search_Filter_Sort.md)
