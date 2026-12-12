# Row Operations

The **Rows** menu in the Browse toolbar creates several rows at once, renames selected rows with a preview, moves rows in the table order, and finds duplicate rows. The same entries are available in the row context menu under **Row Operations**, and **Rename Rows...** is also in the context menu directly.

**Create Rows** and **Rename Rows** show a preview first. When you confirm, DataTable Pro checks the preview again against the live DataTable and refuses if anything changed (*The table changed since the preview*). Every row operation that changes the table is one Undo step. The DataTable is marked dirty but not saved.

Row operations are not available for composite DataTables, because their rows come from their parent tables. Edit the parent tables instead.

## Create Rows

1. Load a DataTable in **Browse**. Select a row first if the new rows should copy it or follow it.
2. Open **Rows** > **Create Rows...**.
3. Set the names:

| Field | Description |
|---|---|
| **Prefix** | Text before the number, for example `Enemy_` |
| **Number** > **Start** | The first number |
| **Number** > **Step** | The difference between two numbers |
| **Number** > **Digits** | The minimum number of digits; shorter numbers get leading zeros (3 becomes `001`). 0 means no padding |
| **Next Free Number** | Start after the highest number the table already uses with this prefix and suffix |
| **Suffix** | Optional text after the number |
| **Rows** | How many rows to create (1 to 1,000) |

4. Choose the **Values**: **Row struct defaults**, or **Copy of** the selected row (the selected row is the template).
5. Choose the **Position**: **At the end**, or **After** the selected row.
6. Check the preview. It lists every new name with **OK** or the reason why the name cannot be used, for example *A row with this name already exists.*
7. Select **Create n Row(s)**.

The new rows are selected. If some of them are hidden by the search or filters, the notification says so. Press **Ctrl+Z** to undo the whole creation.

## Rename Rows

1. Select the rows to rename in **Browse**.
2. Open **Rows** > **Rename Selected Rows...**, or right-click and choose **Rename Rows...**.
3. Choose the mode:

| Mode | Fields |
|---|---|
| **Find and Replace** | **Find**, **Replace with** (may be empty), **Match case**. Every occurrence of the text in the selected row names is replaced |
| **Prefix / Suffix** | **Add prefix**, **Add suffix** |
| **Renumber** | **Prefix**, **Number** (**Start**, **Step**, **Digits**), **Suffix**. The selected rows get new numbered names in their current order |

4. Check the preview: *Preview: n row(s) renamed, n unchanged, n with a problem*, with every old and new name.
5. Optionally search the references (see below).
6. Select **Rename n Row(s)**, or **Rename n Row(s) and Update n Handle(s)** when row handles will be updated.

The renamed rows keep their position in the table. The rename is one Undo step.

### What a Rename Allows

- **Swaps and cycles.** Two rows can exchange their names in one step (`A` becomes `B` and `B` becomes `A`).
- **Case-only changes.** `sword` can become `Sword`.
- **Checks before writing.** A new name that is empty, too long, `None`, or contains characters that are not allowed in row names is refused. A name that another row keeps, or that two rows would both get, is refused (*A row named ... already exists.*, *Two rows would both be named ...*). While any name has a problem, the rename is disabled.

### Update Row Handles in DataTables

Without a reference search, row handles that point to a renamed row would point to a missing row afterwards. The dialog says so.

1. In the section **References to the renamed rows**, select **Find References**. DataTable Pro asks the Asset Registry which assets reference the table and inspects them (read-only, at most 500 assets). **Cancel Search** stops the search; the results are then incomplete.
2. The result says how many row handles in how many DataTables can be updated and how many references need manual follow-up.
3. Keep **Update row handles in DataTables (same Undo step)** on to point the listed row handles at the new names. The list shows each handle as `Table : Row . Path` and `old -> new`.
4. Rename. Each listed handle is checked again right before the rename. If any of them changed, nothing is renamed and a message asks you to search the references again.

Only row handles stored in DataTable rows are updated. Row handles inside set elements or map keys, and row handles in composite DataTables, are not changed; they are listed for manual follow-up.

If you turn the option off, the found row handles stay unchanged, and the result notification says how many now point at old names.

### Manual Follow-Up

Everything else that was found is listed under **Manual follow-up (never changed automatically)**: Blueprint nodes and Blueprint defaults, other assets, and nodes that choose the row at runtime. Select **Copy List** to copy the list.

DataTable Pro never rewrites:

- Blueprint pins and nodes
- names in `Name` or `String` values
- C++ code
- config files

The reference search is a static scan of saved assets and can miss references (see [References](16_References.md#what-the-scan-cannot-find)). After a rename, check these places yourself.

## Move Rows in the Table Order

These entries change the row order stored in the DataTable:

| Entry | Action |
|---|---|
| **Move Up  (Alt+Up)** | Move the selected rows one place up |
| **Move Down  (Alt+Down)** | Move the selected rows one place down |
| **Move to Top** | Move the selected rows to the top, keeping their order |
| **Move to Bottom** | Move the selected rows to the bottom, keeping their order |
| **Store Sorted Order in Table** | Rewrite the table's row order to match the current column sort |

- Moving needs the table order on screen: no column sort and no rows hidden by the search or filters. Otherwise the entries are disabled; their tooltips name the requirement. Clear the sort and the filters first. **Alt+Up** and **Alt+Down** work while keyboard focus is in the table.
- **Store Sorted Order in Table** needs a column sort and no hidden rows.
- Each move is one Undo step.

## Find Duplicate Rows

**Rows** > **Find Duplicate Rows...** lists rows whose values are identical. It only reads; nothing is deleted.

1. Choose **Compare all columns** (texts are also compared by their localization identity) or **Compare chosen columns** and check the columns.
2. Read the summary: *n group(s) of identical rows; n row(s) beyond the first of each group*, or *No duplicate rows.*
3. Review the groups. The first row of each group is marked **(first)**. Double-click a row to close the dialog and show the row in Browse.
4. Optionally close the dialog and select rows in Browse:
   - **Select Duplicates (Keep First)** selects every row of each group except the first one.
   - **Select All in Groups** selects every row of every group.
5. **Copy Report** copies the groups as text. **Close** closes the dialog without selecting anything.

To remove duplicates, select them with **Select Duplicates (Keep First)**, check the selection, and use **Delete** as usual.

Previous: [References](16_References.md) · [Documentation Index](INDEX.md) · Next: [Snapshots and Three-Way Merge](18_Snapshots_And_Three_Way_Merge.md)
