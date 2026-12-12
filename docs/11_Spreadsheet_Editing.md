# Spreadsheet Editing

Version 1.3.0 lets you work with DataTable cells the way you work in a spreadsheet: select a rectangular cell range, copy it to a spreadsheet application, paste cells back, fill values down or right, and clear cells. Every operation that writes values opens a typed preview first. Nothing is written until you apply the preview, and the whole operation is one Undo step.

All spreadsheet operations are available in **Browse**, in the **Cells** toolbar menu, and in the **Cells** section of the row context menu.

## Cell Ranges

A cell range is a rectangle of cells between the **active cell** (the cell you clicked last) and a second cell. It covers the rows as they are currently displayed (after search, column filters, and sorting) and the visible data columns in the order shown. The **Row Name** column is never part of a range.

### Start and Extend a Range

| Action | Result |
|---|---|
| Click a data cell | The cell becomes the active cell and the anchor of a new range |
| **Shift+Click** another data cell | Selects the range from the active cell to the clicked cell |
| **Shift+Up** / **Shift+Down** | Extends the range by one row (while the active cell has keyboard focus) |
| **Alt+Shift+Left** / **Alt+Shift+Right** | Extends the range by one column (while the active cell has keyboard focus) |

Plain **Shift+Left** and **Shift+Right** keep selecting text inside the cell editor, which is why columns use **Alt+Shift**.

The range is drawn with an outline and a tint, also on editable cells. Its size is shown in the status bar below the grid as text, for example `4 × 3 cells` (rows × columns).

### End a Range

- Click a cell without **Shift**. The clicked cell becomes the new active cell.
- Choose **End Cell Range** in the **Cells** menu or the context menu. Only the active cell stays selected.

A range also ends when one of its corners is no longer displayed, for example because a filter hides its row, its column is hidden, or its row was removed. A range never stretches over rows or columns you cannot see.

A right-click inside the range opens the context menu for that range. The range, the active cell, and the row selection do not change.

### What an Operation Targets

The **Cells** operations use the first of these that applies:

1. the cell range
2. several selected rows (**Ctrl+Click** or **Shift+Click** on rows), in the active column
3. the active cell

## Cells Menu and Context Menu

| Entry | Action |
|---|---|
| **Copy Cells** | Copy the range (or the active cell) as tab-separated text for spreadsheet applications |
| **Copy Cells with Column Names** | Copy the cells with a first line of column names, ready for **Paste Special** with header matching |
| **Paste Cells...** | Paste tab-separated cells from the clipboard, starting at the active cell or filling the range, with a typed preview |
| **Paste Special...** | Paste with options: skip empty clipboard cells, or match clipboard columns to table columns by their header names (**Ctrl+Shift+V**) |
| **Fill Down...** | Copy the first selected row's values into every selected row below it, per column, with a preview |
| **Fill Right...** | Copy each selected row's first selected value into the selected columns to its right, with a preview |
| **Clear Cells...** | Reset the selected cells to the row struct's default values, with a preview. Rows are never deleted by this command |
| **End Cell Range** | Keep only the active cell selected (shown while a range is active) |

The **Cells** toolbar menu is available when a DataTable with at least one row is loaded.

## Copy to a Spreadsheet

1. Select a cell range.
2. Press **Ctrl+C**, or choose **Copy Cells**.
3. Paste into your spreadsheet application.

A notification confirms the size, for example *Copied 4 × 3 cells as tab-separated text.*

- The text is tab-separated with one line per row, the plain clipboard format of spreadsheet applications. Each line ends with a line break.
- Values are copied as DataTable Pro shows them. Integers, including `int64` and `uint64`, are copied as exact whole numbers. Decimal numbers use a dot as the decimal separator.
- A cell that contains a tab, a quotation mark, or a line break, or that starts or ends with a space, is quoted so that the spreadsheet reads it as one cell.
- **Copy Cells with Column Names** adds a first line with the column names.

Without a range, **Ctrl+C** copies the active cell value. If you selected part of the text inside a cell editor, **Ctrl+C** copies only that text.

## Paste from a Spreadsheet

### When the Preview Opens

**Ctrl+V** opens the paste preview when:

- the clipboard holds more than one cell, for example a block copied from a spreadsheet application, or
- a cell range is active, or
- several rows are selected.

**Paste Cells...** in the **Cells** menu always opens the preview. **Ctrl+Shift+V** or **Paste Special...** opens the options dialog first (see [Paste Special](#paste-special)).

Paste starts at the active cell, so click a cell first. If no cell is active, a message asks you to click a cell.

### Where the Values Go

Paste starts at the top-left cell of the range, or at the active cell when there is no range.

| Clipboard and target | Result |
|---|---|
| One clipboard value, range or several selected rows | The value fills every target cell |
| Range that is an exact multiple of the clipboard size | The clipboard block is repeated across the range |
| Range that is not an exact multiple | Exactly the clipboard block is pasted from the top-left cell of the range |
| Several selected rows, no range | The clipboard rows go into the selected rows in display order, starting in the active column |
| No range, one row | The clipboard block is pasted from the active cell down and to the right |

- Rows are counted in the order they are displayed. Rows hidden by search or filters are skipped, never written.
- Columns are counted in the order they are shown. Hidden columns are skipped, never written.
- If the block needs more rows or columns than are visible from the start cell, the whole paste is blocked. It is never cut off, and it never spills into hidden rows or columns. Clear filters, show columns, or add rows first.
- If some clipboard rows are shorter than others, their missing cells are treated as empty. The preview notes this.
- Paste never adds rows. Use **Add Row** or [Import and Merge](13_Import_And_Merge.md) to add rows.

### The Typed Preview

The preview window (**Paste Cells - Preview**) shows what will happen before anything is written:

- a summary with the clipboard size, the start cell, and the rule that only displayed rows and visible columns are written
- the counts **Targets**, **Will change**, **Unchanged**, and **Blocked**
- notes, for example that one value fills the whole selection or that empty cells were skipped
- one line per target cell with **Row**, **Column**, **Current value**, **New value**, **Status**, and **Reason**

Every value is converted strictly to the type of its column. **New value** shows the value as it will be stored, for example a number in the column's own numeric format. A long or multi-line value is shown on one line; hover over it to read it in full.

| Status | Meaning |
|---|---|
| **Will change** | The cell gets the new value |
| **Unchanged** | The cell already has this value and is not written |
| **Blocked** | The value cannot be stored in this cell. **Reason** explains why |

Use **Show:** **All**, **Changes**, or **Blocked** to filter the list. When any cell is blocked, the preview opens on the blocked entries.

### Blocked Cells

A blocked cell blocks the whole paste: **Apply** is disabled while any target is blocked, and nothing is written. Typical reasons:

- the text is not a valid number, or a decimal number is pasted into an integer column
- the number is outside the range the column can store (values are never clamped)
- the value is too small to be stored without becoming 0
- an empty clipboard cell targets a numeric or enum column, or a struct or container value that cannot be set from empty text (use **Clear Cells** to reset values, or **Paste Special** to skip empty cells). Empty text is allowed for String, Name, and Text columns, and an empty cell empties an array
- the text is not a value of the enum, or matches more than one enum entry
- the text is not a Boolean value (`true` or `false`)
- the text of a struct, array, or reference cannot be read completely, or names a struct member that does not exist
- the target Text cell has a localization identity that would be lost
- the column is a fixed-size array, which cannot be set from text

Fix the values in the spreadsheet and copy them again, or narrow the range so that the blocked cells are not included.

### Apply

Select **Paste (n)** to write all changes, or **Cancel** to close the preview without changing the DataTable.

- Before writing, every target is checked again against the live DataTable. If anything changed since the preview, nothing is written and a message asks you to run the operation again.
- All values are written in one transaction: one Undo step. Press **Ctrl+Z** to undo the whole paste.
- The DataTable is marked dirty but not saved.
- Without an active sort or filter, the range stays selected after applying, so you can see what was written. With a sort or filter, rows can move, so the range ends.

### Single Spreadsheet Cell

A single cell copied from a spreadsheet application usually ends with a line break. When you paste it into one active cell with **Ctrl+V**, DataTable Pro replaces the cell value with the copied value and drops that line break. The value is validated first, no preview is shown for a single cell, and the change is one Undo step. A copied value that the spreadsheet had to quote (because it contains a line break, tab, or quotation mark) is unquoted.

While you edit text at a caret position inside the cell, **Ctrl+V** pastes into that text like in any text field. With several selected rows or a range, the single value fills all targets through the preview.

## Paste Special

**Paste Special** (**Ctrl+Shift+V**, or **Paste Special...** in the **Cells** menu) opens a dialog with the clipboard size and two options:

| Option | Effect |
|---|---|
| **Skip empty clipboard cells (keep the current values)** | An empty clipboard cell leaves its target cell unchanged instead of being written |
| **First clipboard row contains column names (match by name)** | Each clipboard column is written to the visible column with the same name (not case-sensitive), wherever that column is |

Select **Preview...** to continue to the typed preview (**Paste Special - Preview**), or **Cancel**. As always, nothing is written until you apply the preview.

### Match Columns by Header

- The first clipboard line names the columns. The values start at the start row and go down the displayed rows.
- Every header must name exactly one visible column. An unknown name, the name of a hidden column, or a name that appears twice in the header blocks the paste with a message. Show the column or remove it from the clipboard.
- The clipboard rows are pasted once. The range height is not used to repeat them.
- **Copy Cells with Column Names** produces a matching header, so you can copy cells, rearrange or edit the columns in a spreadsheet, and paste them back by name.

### Skip Empty Cells

With this option, empty clipboard cells are counted and listed as a note, and their targets keep their current values. If every clipboard cell is empty, there is nothing to paste.

## Fill Down and Fill Right

| Command | Needs | Result |
|---|---|---|
| **Fill Down...** | At least two rows: a range, or several selected rows | The values of the first row are copied into every row below it, per column |
| **Fill Right...** | At least two columns: a range | In every row, the value of the first column is copied into the columns to its right |

- When the source and target columns have the same type, the value is copied exactly.
- For Text columns, and for columns of a different type, the displayed text is converted strictly. A value that does not fit is blocked. This means a localization identity is never duplicated into other cells.
- The preview (**Fill Down - Preview** or **Fill Right - Preview**) lists every target. Select **Fill (n)** to apply. The change is one Undo step.

## Clear Cells

**Clear Cells...** resets every selected cell to the default value of the row struct, the value a new row gets.

- The preview (**Clear Cells - Preview**) lists every cell with its current value and the default value. Select **Clear (n)** to apply. The change is one Undo step.
- Rows are never deleted by **Clear Cells**.
- A Text cell with a localization identity cannot be reset (unless it already has the default value). It is blocked.

### Delete with a Range

When a cell range is active, the **Delete** key opens **Clear Cells** for the range instead of deleting rows. This applies while keyboard focus is in the grid but not inside a text field. While a cell's text editor has focus, **Delete** edits the text in that cell. To be sure, use **Clear Cells...** from the **Cells** menu or the context menu.

Without a range, **Delete** deletes the selected rows as before. See [Property Editing and Row Workflows](03_RowEditor.md#delete-rows).

## Safety Rules

All spreadsheet operations follow the same rules:

- **Only what you see is written.** Rows hidden by search or filters and hidden columns are never written.
- **Nothing is cut off.** A paste that does not fit the visible rows and columns is blocked as a whole.
- **Nothing is clamped.** A value outside the range of the column type is blocked, not clamped. A decimal value in an integer column is blocked instead of being rounded.
- **Exact 64-bit integers.** `int64` and `uint64` values are read and written as exact whole numbers.
- **Localized Text is protected.** A Text cell that carries a localization identity is never overwritten with plain text.
- **All or nothing.** If any target is blocked, nothing is written.
- **No stale previews.** Every target is checked again against the live DataTable when you apply. If the table changed, nothing is written.
- **One Undo step.** Each applied preview is one Unreal Engine transaction.
- **No automatic saving.** The DataTable is marked dirty; save it through Unreal Engine's normal save workflow.

## Keyboard and Mouse Reference

These keys act while keyboard focus is inside the DataTable Pro grid.

| Input | Context | Action |
|---|---|---|
| **Shift+Click** on a data cell | An active cell exists | Select the range from the active cell to the clicked cell |
| **Shift+Up** / **Shift+Down** | Active cell has focus | Extend the range by rows |
| **Alt+Shift+Left** / **Alt+Shift+Right** | Active cell has focus | Extend the range by columns |
| Click without **Shift** | Any cell | End the range |
| **Ctrl+C** | Range active | Copy the range as tab-separated text |
| **Ctrl+C** | No range | Copy the active cell value |
| **Ctrl+V** | Several clipboard cells, a range, or several selected rows | Paste with a typed preview |
| **Ctrl+V** | Single value, one row | Paste into the active cell (validated, one Undo step) |
| **Ctrl+Shift+V** | Active cell exists | Paste Special |
| **Delete** | Range active, focus not in a text field | Clear Cells with a preview |
| Right-click inside the range | Range active | Context menu for the range |
| **Ctrl+Z** / **Ctrl+Y** | After applying | Undo or redo the whole operation |

## Limitations

- A range is one rectangle. Several separate areas cannot be combined.
- The **Row Name** column cannot be part of a range, and paste does not rename rows.
- Paste and fill never add rows. Use **Add Row** or [Import and Merge](13_Import_And_Merge.md).
- Clipboard text is read as tab-separated text, the format spreadsheet applications copy. To merge a CSV file, use [Import and Merge](13_Import_And_Merge.md).
- Fixed-size array columns cannot be set from text.

Previous: [Column Filters, Bulk Edit, Filtered Export, and Statistics](10_Filters_Bulk_Edit_And_Statistics.md) · [Documentation Index](INDEX.md) · Next: [Validation and Data Quality Center](12_Validation_And_Data_Quality_Center.md)
