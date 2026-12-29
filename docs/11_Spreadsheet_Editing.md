# Spreadsheet Editing

This page explains how to mark cells, write one value into many cells, calculate, fill, copy, paste, and clear. It works the same in every table: DataTables, assets, Blueprints, actors, and String Tables.

Commands that write many cells show a preview first. The whole command is one Undo step.

## Cell Ranges

A cell range is a rectangle of cells. It can cover several rows and columns.

### Start and Extend a Range

1. Click the first cell.
2. Hold **Shift** and click the last cell.

With the keyboard, hold **Shift** and press an arrow key, Page Up, Page Down, Home, or End. With **Ctrl+Shift** and one of these keys, the range goes to the edge of the table. While you type in a cell, Shift+Left and Shift+Right mark text. **Alt+Shift+Left** and **Alt+Shift+Right** mark cells there too.

The line below the table shows the size of the range, for example `4 × 3 cells`. When it contains numbers, you also see their count, minimum, maximum, sum, and average.

The column with the row names is not part of a range.

### End a Range

Click a cell without **Shift**, press **Esc**, or choose **End Cell Range** in the **Cells** menu.

A range also ends when a filter, a search, or a hidden column takes one of its corners away.

### What an Operation Targets

The commands on this page work on the first of these that exists:

1. The cell range
2. Several selected rows, in the column of the active cell. The rows do not have to be next to each other: select them with **Ctrl+click**
3. The active cell

Rows hidden by the search or a filter, and hidden columns, are never written.

## Cells Menu

Open it with **Cells** in the toolbar, or right-click a cell and choose **Cells**.

| Entry | What it does |
|---|---|
| **Copy Cells** | Copies the cells as text for a spreadsheet (**Ctrl+C**) |
| **Copy Cells with Column Names** | Copies the cells with a first line of column names |
| **Paste Cells...** | Pastes the cells of the clipboard, with a preview (**Ctrl+V**) |
| **Paste Special...** | Pastes with options (**Ctrl+Shift+V**). See [Paste Special](#paste-special) |
| **Fill Down...** | Copies the first row of the range into the rows below |
| **Fill Right...** | Copies the first column of the range into the columns to its right |
| **Fill Series...** | Fills the cells with numbers that go up by the same step, or with numbered texts |
| **Clear Cells...** | Sets the cells back to their default values |
| **Add Element**, **Remove Element** | Adds or removes this element in the selected rows. Shown for the column of a list element or map entry. See [Split Columns](24_Split_Columns.md) |
| **End Cell Range** | Ends the range. Shown while there is one |

## Write One Value Into Many Cells

1. Mark the cells.
2. Type the value.
3. Press **Ctrl+Enter**.

All marked cells get the value at once, as one Undo step. If some cells cannot take it, a preview opens and shows why.

If you press **Ctrl+Enter** without typing, the value of the active cell is written into the other marked cells. This also works for values that you cannot type, such as a color or a list.

## Calculate in a Cell

In a cell with a number you can type a calculation instead of a value:

| Type | Result |
|---|---|
| `*1.1` or `=*1.1` | The value of the cell, plus 10 % |
| `/2` | Half of the value |
| `+=5` | 5 more |
| `-=5` | 5 less |
| `=Damage*2` | Twice the value of the column Damage in the same row |
| `=[Max HP]/2` | Half of the column Max HP. Names with a space need brackets |

Press **Enter** to calculate this cell, or **Ctrl+Enter** to calculate all marked cells. Every row uses its own values.

- `+5` and `-5` are plain numbers with a sign. To add 5, type `+=5`.
- The cell keeps the result, not the calculation.
- In a column with whole numbers, the result is rounded. A message tells you how many results were rounded.
- You can use calculated columns and all functions that calculated columns know, for example `=round(Damage * 1.15)`. See [Formula Language](15_Analyze_And_Calculated_Columns.md#formula-language).

For a value that is always calculated from other columns, add a [calculated column](15_Analyze_And_Calculated_Columns.md#calculated-columns). To change a whole column with a preview, use [Bulk Edit](10_Filters_Bulk_Edit_And_Statistics.md#bulk-edit).

## Fill Down and Fill Right

1. Mark a range. The first row (or the first column) has the values to copy.
2. Choose **Cells > Fill Down...** or **Cells > Fill Right...**.
3. Check the preview and click **Fill**.

Between columns of the same type, the value is copied exactly. Between columns of different types, the text is converted, and a value that does not fit is blocked. Every text keeps its own translation key. A text that shows an entry of a String Table shows the same entry in the copy.

## Fill Series

1. Mark at least two rows of one column, for example with **Shift+click**.
2. Choose **Cells > Fill Series...**.
3. Enter **First value** and **Step**. The window shows the values you will get.
4. Click **Preview...**, check the list, and click **Fill**.

DataTable Pro suggests the step from the first two values. A text must end in a number: `Level_01` with step 1 gives `Level_01`, `Level_02`, `Level_03`, and so on. Leading zeros stay.

The rows are numbered in the order that the table shows, so sort first if the order matters.

## Copy to a Spreadsheet

1. Mark the cells.
2. Press **Ctrl+C**.
3. Paste them into Excel, Google Sheets, or another program.

Numbers are copied with all their digits and with a decimal point. **Ctrl+X** copies the cells and then sets them back to their default values.

To copy whole rows with all columns, click beside a row name first, or use **Rows > Copy Selected Rows**. See [Copy and Paste Rows](17_Row_Operations.md#copy-and-paste-rows).

## Paste From a Spreadsheet

1. Copy the cells in Excel, Google Sheets, or another program.
2. Click the first target cell in DataTable Pro.
3. Press **Ctrl+V**.
4. Check the preview and click **Paste**.

A single value goes directly into the active cell, without a preview. When several cells are marked, or when the clipboard has several cells, the preview opens.

### Tables With Headings

When you copy a table together with its headings, DataTable Pro uses them to find the right columns, wherever these are. The two ways below say when.

**With row names.** The rows are matched by name when the first heading is `RowName`, `Row Name`, `---`, or `Name`, or when the first column holds names of rows. It does not matter which cell is active. In a DataTable or String Table, new names become new rows. Empty cells are skipped. Columns with an unknown heading are listed as *Not imported* in the preview. The other columns are pasted.

| RowName | Damage | Stats.Speed |
|---|---|---|
| Sword | 25 | 1.2 |
| Axe | 40 | 0.8 |

**Without row names.** When the first line has at least two headings, and every one of them names a shown column, the values fill these columns, starting in the row of the active cell. Otherwise the first line is pasted as values too, from the active cell on. For a single column, use **Paste Special** with *First clipboard row contains column names*. Cells that were copied with **Copy Cells with Column Names** always go to the columns with their names.

A heading can be:

- The name of the column, for example `Damage`
- A member of a struct, for example `Stats.Damage`
- The title that the table shows, with or without the unit, for example `Attack Speed (s)`

### Where the Values Go

Without headings, the values start at the active cell or at the top left cell of the range:

| Copied | Target | Result |
|---|---|---|
| One value | Several cells | The value fills all of them |
| A block | One cell | The block goes down and to the right from there |
| A block | A range that is an exact multiple of its size | The block is repeated |
| A block | A range of another size | The block is pasted once, from the top left cell of the range |
| Several rows | Several selected rows | One row after the other, from the active column on |

If the block needs more rows or columns than the table shows from there, nothing is pasted. Clear the filters, show the hidden columns, or add rows first. To add new rows by pasting, also copy the column with the row names and the headings.

### Numbers From Another Region

Excel copies numbers the way it shows them. DataTable Pro understands these forms:

| In the spreadsheet | Read as |
|---|---|
| `0,9` | 0.9 |
| `2.600,50` or `2 600,50` | 2600.5 |
| `WAHR`, `FALSCH`, `VRAI`, `FAUX`, and the words of other languages | True, False |

The preview says *Read from '0,9'.* for every such value. Please check them.

A number such as `1,234` can be 1.234 or 1234. The other numbers of the same paste decide. If they do not help, the region that is set on your computer decides. Numbers with a currency sign or a percent sign are refused.

### The Typed Preview

The preview lists every cell with its current value, its new value, and a status. Nothing is written until you click **Paste**.

| Status | Meaning |
|---|---|
| **Will change** | The cell gets the new value |
| **Unchanged** | The cell has this value already |
| **Blocked** | The cell cannot take the value. **Reason** says why |

Use **All**, **Changes**, and **Blocked** to see only a part of the list. When something is blocked, the list starts with it.

### Blocked Cells

Typical reasons are:

- A text in a number column, or a decimal number in a column with whole numbers
- A number outside the range that the column allows
- A word that is not in the list of the enum
- An asset or Gameplay Tag that does not exist
- An empty cell for a number. Use [Clear Cells](#clear-cells) to reset values
- A text that shows an entry of a String Table. Change it in the String Table

You have two ways to go on:

- Turn on the check box **Leave out the … blocked values**. These cells stay as they are, and all others are written.
- Click **Cancel**, correct the values, and paste again.

### Apply

**Paste** writes all values as one Undo step. If a cell has changed since the preview was made, nothing is written and a message asks you to start again.

The table is not saved yet. Press **Ctrl+S** when you are done.

### Single Spreadsheet Cell

A single cell from a spreadsheet replaces the value of the active cell. While you edit a text and the cursor is inside it, **Ctrl+V** pastes at the cursor.

## Paste Special

Press **Ctrl+Shift+V** or choose **Cells > Paste Special...**:

| Option | What it does |
|---|---|
| **Skip empty clipboard cells (keep the current values)** | An empty cell of the clipboard leaves its target as it is |
| **First clipboard row contains column names (match by name)** | Every column of the clipboard goes to the shown column with the same name |

Click **Preview...** to continue.

### Match Columns by Header

With this option, every heading must name a shown column, and only one. An unknown name, a hidden column, or a name that is there twice stops the paste with a message. The values start in the row of the active cell.

Use **Cells > Copy Cells with Column Names** to get a table with fitting headings.

### Skip Empty Cells

The preview says how many empty cells were skipped.

## Clear Cells

Press **Delete** to set the active cell back to its default value.

With several marked cells, **Delete** or **Cells > Clear Cells...** opens a preview. Click **Clear** to apply it. The default is the value that a new row, asset, or actor starts with.

Clear Cells never deletes rows.

### Delete With a Range

After you clicked beside a row name, the rows are selected and not the cells. **Delete** then deletes the rows. See [Delete Rows](03_RowEditor.md#delete-rows).

## Safety Rules

- **Only what you see is written.** Hidden rows and hidden columns stay as they are. The only exception is a paste with row names: it also finds rows that are hidden.
- **Nothing is cut or rounded in silence.** A value that does not fit is blocked. Only calculated results are rounded in columns with whole numbers.
- **Large whole numbers stay exact**, with all digits.
- **Texts keep their translation key**, and texts of a String Table are not overwritten. See [Localized Text Is Protected](03_RowEditor.md#localized-text-is-protected).
- **One Undo step** for each command.

## Keyboard and Mouse Reference

| Input | Action |
|---|---|
| Shift+click | Mark the range from the active cell to this cell |
| Shift + arrow key, Page Up, Page Down, Home, or End | Extend the range |
| Ctrl+Shift + arrow key, Home, or End | Extend the range to the edge of the table |
| Alt+Shift+Left, Alt+Shift+Right | Extend the range while you type in a cell |
| Esc | Drop what was typed. Press it again to end the range |
| Enter, Shift+Enter | Write the value and go down or up |
| Ctrl+Enter | Write the value into all marked cells |
| Ctrl+C, Ctrl+X, Ctrl+V | Copy, cut, and paste |
| Ctrl+Shift+V | Paste Special |
| Delete | Set the marked cells back to their default values |
| Ctrl+Z, Ctrl+Y | Undo and redo |

The full list is in [Keyboard Shortcuts](03_RowEditor.md#keyboard-shortcuts).

Previous: [Editing Values and Rows](03_RowEditor.md) · [Documentation Index](INDEX.md) · Next: [Split Columns](24_Split_Columns.md)
