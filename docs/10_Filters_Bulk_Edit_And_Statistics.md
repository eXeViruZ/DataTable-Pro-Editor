# Column Filters, Bulk Edit, and Statistics

This page explains how to show only the rows you need, change a number column for many rows, and read the most important numbers. The three work together: filter the table, check the numbers, and change exactly these rows.

## Column Filters

A column filter shows only the rows whose value in this column matches a condition.

### Set a Filter

1. Click the arrow in the title of the column, or right-click the title.
2. Choose a condition under **Filter** and enter the value.
3. Click **Apply**.

Every filter is shown above the table, for example *Damage >= 50*. The title of the column gets a filter icon.

You can filter several columns. Only rows that match all filters and the text in **Search rows...** are shown.

### Conditions

| Column | Conditions |
|---|---|
| Numbers, also calculated columns | `=`, `!=`, `>`, `>=`, `<`, `<=`, `between` |
| Texts and names | `contains`, `does not contain`, `equals`, `does not equal`, `matches regex`, `is empty`, `is not empty` |
| Booleans | `is True`, `is False` |
| Enums | `is`, with one or more values from the list |
| Flags | `has any of`, `has all of`, `has none of` |
| Gameplay Tags | `has tag`, `does not have tag`, `is empty`, `is not empty` |
| Assets, structs, lists, and maps | `contains`, `does not contain`, `matches regex`, `is empty`, `is not empty`. They look at the value as text |

- **Match case** is there for texts. Without it, upper and lower case do not matter.
- For Gameplay Tags, choose one under **Used in this column**, or type several with commas. The filter finds rows with at least one of them. A parent also finds its children: `Damage` finds `Damage.Fire`.
- To filter by a part of a struct, list, or map, [split the column](24_Split_Columns.md) and filter the new column.
- The column with the row names has no filter. Use **Search rows...** for it.

### Remove a Filter

Click the **x** of a filter above the table. **Clear All** removes all filters, but keeps the text in the search field.

When no row matches, the table shows **Show All Rows**. It removes the filters and the search text.

Filters end when you open another table. To keep them, save a view. See [Saved Views](14_Saved_Views_Favorites_And_Search.md#saved-views).

## Bulk Edit

Bulk Edit changes one number column for many rows, with a preview.

1. Click **Bulk Edit** in the toolbar.
2. Choose the **Column**. Hidden columns are in the list too, marked with *(hidden)*.
3. Choose the **Operation**: **Set**, **Add**, **Subtract**, or **Multiply**.
4. Enter the **Value**. For example, **Multiply** with `1.1` adds ten percent.
5. Choose the rows under **Apply to**:
   - **Selected rows**: the rows you selected in the table
   - **Filtered rows**: the rows that match the search and the filters
   - **All rows**: every row, also hidden ones
6. Check the list and click **Apply**.

The list shows the current value, the new value, and the status of every row. The whole change is one Undo step.

In a column with whole numbers, the result of **Multiply** is rounded. The status then says, for example, *Will change, rounded from 27.5*.

When a result does not fit into the column or is outside the allowed range, the row is *Blocked* and **Apply** is off. You can:

- turn on **Leave out the … blocked values** below the list. These rows stay as they are, and all others are changed.
- enter another value, or choose other rows.

The check box is off again after every change in this window, because the list is then a new one.

## Statistics

Click **Statistics** in the second toolbar line and choose a number column. The bar shows **Count**, **Min**, **Max**, **Sum**, and **Average** of the rows that match the search and the filters.

- Sums and averages of decimal numbers are marked with `~`, because decimal numbers are not exact.
- Values that are not a valid number are skipped and counted.

For the numbers of a few cells, just mark the cells and read the line below the table. For a histogram, outliers, and percentiles, use the [Analyze page](15_Analyze_And_Calculated_Columns.md#balance-analyzer).

## Export Filtered Rows

**Export** writes all rows or only the filtered rows to an Excel, CSV, TSV, or JSON file. See [Exports, Reports, and Clipboard Data](06_Export.md#export-the-table).

## Example

You want to make all swords with little damage 20 % stronger:

1. Type `Sword` into **Search rows...**.
2. Set the filter `<` `50` on the column Damage.
3. Click **Bulk Edit** and choose Damage, **Multiply**, `1.2`, and **Filtered rows**.
4. Check the list and click **Apply**.
5. Press **Ctrl+S** to save.

Previous: [Search, Find and Replace, Columns, and Navigation](04_Search_Filter_Sort.md) · [Documentation Index](INDEX.md) · Next: [Row Operations](17_Row_Operations.md)
