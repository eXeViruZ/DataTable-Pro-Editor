# Search, Find and Replace, Columns, and Navigation

This page explains how to find rows and values, replace text, sort, and arrange the columns.

## Search Rows

Type into **Search rows...** above the table. The table then shows only the rows that contain the text, in their name or in a value. Upper and lower case do not matter.

To search in one column only, choose it in the list beside the field instead of **All Columns**.

Clear the field to see all rows again. The line below the table shows how many rows are left, for example `12 of 480 rows`.

- To compare numbers, choose enum values, or combine several conditions, use [column filters](10_Filters_Bulk_Edit_And_Statistics.md#column-filters).
- To search in many DataTables at once, use the [Search page](14_Saved_Views_Favorites_And_Search.md#search-across-datatables).

## Find and Replace

Press **Ctrl+F**. A bar opens above the table.

### Find

1. Type the text into **Find:**.
2. Choose a column under **In:**, or keep **All Columns**.
3. Press **F3** for the next match and **Shift+F3** for the previous one.

The bar shows which match you are at, for example `3 of 17`. Find goes only to matches that you can see. Matches in filtered rows and hidden columns are counted: `17 matches, 5 hidden`.

Turn on **Match Case** when upper and lower case matter. Row names are never searched.

### Replace

Type the new text into **Replace:** and click one of these:

- **Replace** changes the current match and goes to the next one.
- **Replace All** shows a preview of all changes. Click **Apply** to write them as one Undo step.

Only the text that was found is replaced. The rest of the value stays. For example, replacing `Iron` with `Steel` turns `Iron Sword` into `Steel Sword`.

**Replace All** also changes matches in filtered rows and hidden columns. The preview lists every cell with its current value, its new value, and a status:

| Status | Meaning |
|---|---|
| **Will change** | The cell gets the new value |
| **Unchanged** | The value stays the same |
| **Blocked** | The cell cannot take the new value. **Reason** says why |

While a cell is blocked, **Apply** is off. You have two ways to go on:

- Turn on the check box **Leave out the … blocked cells**. These cells stay as they are, and all others are changed.
- Click **Cancel**. Then choose one column under **In:**, or make the search text longer, so that the blocked cells are not found any more.

Matches in read-only columns are left out. The preview shows how many.

To rename rows, use [Rename Rows](17_Row_Operations.md#rename-rows).

## Column Sorting

Click the title of a column to sort by it. The first click sorts ascending, the second descending, and the third ends the sorting.

To sort rows with the same value by a second column, **Shift+click** the title of that column.

Sorting changes only what you see. To store the order in the DataTable, use **Rows > Store Sorted Order in Table**. See [Move Rows in the Table Order](17_Row_Operations.md#move-rows-in-the-table-order).

## Column Management

### The Column Menu

Click the arrow in the title of a column, or right-click the title:

| Entry | What it does |
|---|---|
| **Sort Ascending**, **Sort Descending** | Sorts by this column. Choose the entry again to end the sorting |
| **Fit Column to Content** | Makes the column as wide as its name and values need |
| **Fit All Columns** | Does the same for every column |
| **Color Scale** | Tints the numbers from the lowest to the highest. See [Colors](15_Analyze_And_Calculated_Columns.md#color-scale) |
| **Color Rows by Value** | Gives every row the color of its value in this column. See [Colors](15_Analyze_And_Calculated_Columns.md#color-rows-by-value) |
| **Show Previews** | Makes all rows taller and shows a picture of every asset. Choose it again for compact rows |
| **Pin Column**, **Unpin Column** | Keeps the column at the front, right after the row names |
| **Hide Column** | Hides the column |
| Entries to split the column | See [Split Columns](24_Split_Columns.md) |
| **Filter** | See [Column Filters](10_Filters_Bulk_Edit_And_Statistics.md#column-filters) |

The entries depend on the type of the column.

### Move, Resize, and Hide Columns

- **Move a column:** drag its title to the new place. You can also use **Columns > Arrange and Pin**.
- **Change its width:** drag the right edge of the title.
- **Show or hide a column:** open **Columns** and click the name of the column. **Show All** shows all of them.
- **Choose other columns:** in tables of assets, Blueprints, and actors, use **Columns > Choose Columns...**.

Calculated columns always stay at the end.

### Reset the Layout

**Columns > Reset Layout** brings back the widths, the order, the hidden and pinned columns, and the split columns that the table had at first. Calculated columns and formatting rules stay.

DataTable Pro remembers the layout for each table and only for you. To keep several layouts or to share one with your team, save a view. See [Saved Views](14_Saved_Views_Favorites_And_Search.md#saved-views).

### What the Title Shows

Point at a title to see the type of the column, its description, its unit, and the range of allowed values. Small icons show that the column is sorted, filtered, or pinned.

## Go to Row

1. Press **Ctrl+G**.
2. Type the name of the row, or a part of it.
3. Press **Enter**.

When a search or a filter hides the row, it is ended so that you can see the row.

## Reload

Click the reload icon in the second toolbar line to read the rows again, for example after another tool changed the DataTable.

## Related Shortcuts

| Shortcut | Action |
|---|---|
| Ctrl+F | Open Find and Replace |
| F3, Shift+F3 | Next and previous match |
| Esc in the Find bar | Close the bar |
| Ctrl+G | Go to a row |
| Click a title | Sort by the column |
| Shift+click a title | Sort equal rows by this column |
| Shift + mouse wheel | Scroll the columns |

Previous: [Split Columns](24_Split_Columns.md) · [Documentation Index](INDEX.md) · Next: [Column Filters, Bulk Edit, and Statistics](10_Filters_Bulk_Edit_And_Statistics.md)
