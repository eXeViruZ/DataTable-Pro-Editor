# Compare Tables

The **Compare** page shows the differences between two tables. You can then copy the differences you choose from one table to the other.

To compare a table with an older version of itself, use a snapshot. See [Snapshots and Three-Way Merge](18_Snapshots_And_Three_Way_Merge.md#compare-and-restore).

## Compare Two Tables

1. Open the **Compare** page.
2. Choose the first table in **Select Table A...** and the second one in **Select Table B...**.
3. Click **Compare**.

Both lists offer all DataTables of the project. A Data Asset class, a Blueprint class, the actors of a level, or a String Table is in the lists after you have opened it in **Browse**.

Rows are matched by their names, and values by the names of the columns.

| Change | Meaning |
|---|---|
| **+ Added** | The row is only in table B |
| **- Removed** | The row is only in table A |
| **~ Modified** | The row is in both tables, but a value differs. Every such value has its own line, with **Value A** and **Value B** |
| **Unchanged** | The row is the same in both tables. These rows are listed when **Show Unchanged** is on |

- Type in **Filter by row or column name...** to shorten the list.
- Click a line to go to the row in **Browse**.

## Selective Diff Apply

You can copy single values or whole rows to the other table:

1. Check the lines you want. **Select Shown** checks everything in the list, and **Clear Selection** removes all check marks.
2. Click **Apply n to B...** to make table B like table A, or **Apply n to A...** to make table A like table B.
3. Look at the preview. It shows the current and the new value of every cell.
4. Click **Apply (n)**.

What happens to a checked line:

| Line | **Apply to B** | **Apply to A** |
|---|---|---|
| **~ Modified** | Writes the value of A into B | Writes the value of B into A |
| **- Removed** | Adds the row to B | Removes the row from A |
| **+ Added** | Removes the row from B | Adds the row to A |

- When rows will be removed, the preview has a check box to confirm this.
- Everything is one Undo step. Press **Ctrl+Z** to take it back.
- Only the table you apply to is changed. Save it when you are done.
- When the preview shows **Blocked** values, **Apply** is off. **Reason** says why they do not fit. Turn on **Leave out the … blocked values** to copy everything else, or cancel and remove the check marks of these lines.

In tables of assets, Blueprints, and actors, only values can be copied. A comparison does not create or delete assets.

### Tables With Different Columns

When the two tables use different row structs, the page says *The columns are not the same.* For a column that only one table has, the other side shows **(no such column)**.

Only columns with the same name and the same type can be copied, and no rows can be added.

### When a Table Changes After the Comparison

The page then says *Out of date*. Click **Compare** again. If a checked line has changed in the meantime, nothing is applied and a message tells you.

## Text Columns Can Show as Modified When the Text Looks the Same

A text can show an entry of a String Table, or have a translation key that somebody chose. When this differs between the two tables, the line is **~ Modified** although both texts read the same. **Value A** and **Value B** then show the entry or the key. Keys that Unreal made up by itself do not count as a difference.

## Export the Differences

Click **Export...** to save the shown lines as CSV or JSON. See [Export a Comparison](06_Export.md#export-a-comparison).

Previous: [Validation and Data Quality Center](12_Validation_And_Data_Quality_Center.md) · [Documentation Index](INDEX.md) · Next: [Snapshots and Three-Way Merge](18_Snapshots_And_Three_Way_Merge.md)
