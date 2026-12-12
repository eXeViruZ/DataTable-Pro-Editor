# DataTable Diff and Selective Diff Apply

The **Compare** tab (DataTable Diff) compares two DataTables, reports row-level and field-level differences, and can apply selected differences from one table to the other. It also compares a snapshot with the current table (see [Snapshots and Three-Way Merge](18_Snapshots_And_Three_Way_Merge.md#compare-and-restore)).

## Run a Comparison

1. Open the **Compare** tab.
2. Choose table **A** in the first selector (**Select Table A...**).
3. Choose table **B** in the second selector (**Select Table B...**).
4. Select **Compare**.

Rows are matched by row name. Fields are matched by column name. The summary line shows the number of Added, Modified, Removed, and Unchanged rows.

If the two tables use different row structs, the summary starts with **Struct mismatch!** and only fields with the same name are compared. A field that exists in only one of the tables is shown as **(field missing)** on the other side.

## Result Types

| Result | Meaning |
|---|---|
| Added | The row exists in table B but not in table A |
| Modified | The row exists in both tables and one or more fields differ |
| Removed | The row exists in table A but not in table B |
| Unchanged | The row and compared fields match |

Modified rows are listed with one line per changed field, with the values from table A (**Value A**) and table B (**Value B**).

## Text Columns Can Show as Modified When the Text Looks the Same

A Text value has a displayed text and, in many projects, a localization identity (a namespace and key, or a string-table reference). Diff compares the stored Text value including this identity. When two rows show the same text but use a different namespace or key, the field is listed as **Modified**. The **Value A** and **Value B** columns show the stored form of the text, so the differing namespace or key is visible there.

This is expected: the rows really differ in their localization identity, even though the displayed text is equal. If you apply such a difference, the Text value is copied together with its identity.

## Search and Filtering

Use the Diff filter field (**Filter by row or field name...**) to narrow the result list. Unchanged rows are included or excluded with **Show Unchanged**.

Filtering changes the visible Diff results; it does not modify either DataTable.

## Navigate Back to Browse

Click a Diff result to return to the corresponding row in **Browse**.

The editor loads the relevant DataTable, selects the row, and scrolls it into view. This allows the difference to be reviewed or edited in the normal Browse workflow.

## Selective Diff Apply

Selective Diff Apply copies only the differences you choose from one table into the other. Every apply shows a preview first, changes only the target table, and is one Undo step.

### Select Differences

Each Added, Modified, or Removed line has a check box in the first column. Unchanged rows have none.

- A **Modified** row has one line, and therefore one check box, per changed field. You can apply single fields.
- An **Added** or **Removed** row has one line for the whole row.
- **Select Shown** checks every difference currently shown. It respects the filter field and **Show Unchanged**.
- **Clear Selection** unchecks all differences.

### Choose the Direction

| Button | Effect |
|---|---|
| **Apply n to B...** | Make table B like table A for the selected differences |
| **Apply n to A...** | Make table A like table B for the selected differences |

`n` is the number of selected differences. What happens per difference:

| Selected difference | Apply to B | Apply to A |
|---|---|---|
| Modified field | A's value is copied into B | B's value is copied into A |
| Removed row (only in A) | The row is added to B as a copy of A's row | The row is removed from A |
| Added row (only in B) | The row is removed from B | The row is added to A as a copy of B's row |

Values are copied exactly from the source table, without a text round trip. Rows are never renamed. New rows are added with the row name they have in the source table.

### Review the Preview

The preview window (**Apply Differences to B - Preview** or **Apply Differences to A - Preview**) shows:

- the target and source table and the number of selected differences
- the counts **Targets**, **Will change**, **Unchanged**, **Blocked**, and, when rows are added or removed, **Rows added** and **Rows removed**
- notes, for example about fields that are left out
- one line per target with **Row**, **Column**, **Current value**, **New value**, **Status**, and **Reason**. The status is **Will change**, **Unchanged**, **Blocked**, **Will add row**, or **Will remove row**
- **Show:** buttons to list **All**, only **Changes**, or only **Blocked** entries

Select **Apply (n)** to write the changes, or **Cancel** to close without changing anything. **Apply** is disabled while any entry is blocked.

### Row Removals Need a Separate Confirmation

When the selection removes rows from the target table, the preview shows a note and a check box: *I understand that n row(s) will be removed from this DataTable (Undo restores them).* **Apply** stays disabled until you check it.

### Out-of-Date Comparisons Are Refused

A comparison describes the tables at the moment you selected **Compare**. When one of the compared tables changes afterwards (an edit, an Undo or Redo, or another apply), the Compare tab shows the banner *Out of date: a compared DataTable changed after this comparison. Press Compare to update it.*

Apply always compares the two tables again first. If a selected difference changed since the comparison, the preview reports it and nothing is applied, for example: *Row 'Sword' changed since the comparison. Press Compare again before applying; nothing was changed.* The target table is also checked again when you select **Apply**: if it changed after the preview, nothing is written.

### After Applying

- The changes are one Undo step. Press **Ctrl+Z** to undo the whole apply.
- A notification confirms the target table, and the comparison runs again so the list shows the current state.
- If Browse shows the target table, it reloads to show the stored values.
- The target DataTable is marked dirty but not saved. Save it through Unreal Engine's normal save workflow.

### Tables with Different Row Structs

When table A and table B use different row structs:

- Only fields that exist in both tables with the same name and the same type are copied. The preview notes that the tables use different row structs.
- A selected field that is missing in one of the tables, or has a different type there, is blocked in the preview.
- Rows cannot be added, because a whole row can only be copied between tables with the same row struct. Such entries are blocked.

Because **Apply** is all-or-nothing, clear the blocked entries from the selection and open the preview again.

## Export Diff Results

Use **Export...** to save the Diff results shown in the list as:

- CSV
- JSON

The default format used by the Diff export dialog is controlled by **Default Export As JSON** in Project Settings.

This exports the Diff results only. To export complete DataTables, use **Export CSV** or **Transfer** > **Batch Export...**. See [Exports, Reports, and Clipboard Data](06_Export.md) for the full export matrix.

## Saving

Diff is a comparison workflow. Applying differences, or editing a DataTable after navigating back to Browse, marks that DataTable dirty but does not automatically save it.

Previous: [Search, Find and Replace, Columns, and Navigation](04_Search_Filter_Sort.md) · [Documentation Index](INDEX.md) · Next: [Exports, Reports, and Clipboard Data](06_Export.md)
