# Snapshots and Three-Way Merge

A snapshot is an exact, labeled copy of a DataTable's rows in a local file. Compare a snapshot with the current table to restore selected values or rows, or use a snapshot as the common base of a three-way merge. Creating a snapshot never changes the DataTable, and the table itself is only changed through a preview.

## Where Snapshots Are Stored

Snapshots are stored in the project folder under `Saved/DataTablePro/Snapshots`, in one subfolder per DataTable. Each snapshot is one file whose name starts with the creation time (UTC) and the label and ends with `.dtpsnap.json`.

- **Never overwritten.** Every snapshot gets a new file. An existing snapshot file is never replaced.
- **Local files.** Snapshots are not assets. They are not added to source control and not packaged.
- **Exact.** A snapshot stores the rows in Unreal Engine's own property serialization, so values such as the localization identity of Text, large `uint64` values, and floating-point values inside structs are kept exactly.

The **Snapshots** tab shows the number and total size of the table's snapshot files. **Open Folder** shows them in the file explorer.

## Create a Snapshot

1. Load the DataTable in **Browse**.
2. Open the **Snapshots** tab. The header shows **Snapshots -** and the table name.
3. Select **Create Snapshot...**.
4. Enter a **Label** (for example *Before balance pass*) and, optionally, a **Note (optional)**. An empty label becomes `Snapshot`.
5. Select **Create Snapshot**.

The snapshot contains the rows as they are in the editor at that moment, including unsaved changes.

The list shows **Created**, **Label**, **Rows**, **Size**, and **Note** for every snapshot of the table, newest first. A file that cannot be read is listed as *unreadable* with the reason.

**Instanced sub-objects:** if the row struct contains instanced sub-objects, the tab shows a warning. A snapshot stores a reference to each sub-object, not a copy of it, so later edits inside a sub-object are not captured and cannot be restored.

## Compare and Restore

1. In the **Snapshots** tab, select one snapshot.
2. Select **Compare / Restore...**, or double-click the snapshot.
3. The **Compare** tab opens with the snapshot as table **A** (read-only) and the current table as table **B**. The summary starts with *A = snapshot (read-only), B = current table.*
4. Check the differences you want to restore.
5. Select **Apply n to B...**.
6. Review the preview and select **Apply (n)**.

Restoring works like Selective Diff Apply (see [DataTable Diff and Selective Diff Apply](05_Diff.md#selective-diff-apply)):

- Only the current table (B) is changed. **Apply n to A...** is disabled, because snapshots are read-only.
- When rows would be removed, the preview asks for a separate confirmation.
- The restore is one Undo step. Press **Ctrl+Z** to undo it.
- A snapshot can only be restored into the table it was taken from.
- The DataTable is marked dirty but not saved.

## When the Row Struct Changed

A snapshot remembers the columns and their types at the time it was taken.

- A snapshot of another row struct, or of another DataTable, is refused.
- Columns that were added or whose type changed since the snapshot show the current values of the table. They are never restored from the snapshot, so a restore can never write default values into them.
- In snapshot rows that no longer exist in the table, those columns show default values.
- Columns that no longer exist are not shown.
- A snapshot written by a newer engine version or by a newer version of DataTable Pro cannot be read.

The summary in the **Compare** tab lists the affected columns.

## Delete Snapshots

1. Select one or more snapshots.
2. Select **Delete...**.
3. Confirm the message. It lists the snapshots and says that this cannot be undone.

Deleted snapshot files are removed permanently. **Undo** does not restore them. The DataTable is not affected. Only snapshot files in the snapshot folder can be deleted this way.

## Three-Way Merge

A three-way merge brings the changes of another version of the table into the current table, relative to a common starting point:

| Role | Meaning |
|---|---|
| **Base** | A snapshot taken before both versions were edited (the common starting point) |
| **Mine** | The DataTable shown in Browse. It receives the changes |
| **Theirs** | The other version: another DataTable with the same row struct, or another snapshot of this table |

### Run a Merge

1. In the **Snapshots** tab, select the snapshot that serves as the base.
2. Select **Three-Way Merge...**. The **Three-Way Merge** window shows the base and **Mine**.
3. Under **Theirs (the other version):**, choose a DataTable (**DataTable: ...**) or a snapshot (**Snapshot: ...**).
4. Select **Analyze**. Nothing is changed until you apply.
5. Review the list. Every item shows **Use**, **Change**, **Row**, **Column**, **Base**, **Mine**, and **Theirs**. Use the filters **All**, **Conflicts**, and **Other version's changes**.
6. For each item, choose **Mine** (keep this table's value) or **Theirs** (take the other version's value). **Theirs for All Non-Conflicts** and **Mine for All** set many items at once.
7. Select **Preview and Apply...**. DataTable Pro analyzes the tables again first. If anything changed since the analysis, the list is updated, your choices are kept where the items still match, and nothing is applied; review it and apply again.
8. Review the **Three-Way Merge - Preview** and select **Merge (n)**.

The merge is one Undo step. A notification states how many changes were merged and how many rows were added and removed.

### Kinds of Changes and Defaults

| Change | Default | Choosing Theirs |
|---|---|---|
| **Changed in other version** | Theirs | Takes the other version's value |
| **Conflict: changed in both** | Mine | Takes the other version's value |
| **Conflict: added in both** | Mine | Takes the other version's value of this field |
| **Row added in other version** | Theirs | Adds the row |
| **Row removed in other version** | Mine (the row is kept) | **Theirs (remove)** removes the row |
| **Conflict: removed there, changed here** | Mine (the row is kept) | **Theirs (remove)** removes the row |
| **Conflict: removed here, changed there** | Mine (the row stays removed) | Adds the row back |

Fields that were changed only in this table are kept and not listed. Fields that were changed the same way in both versions need nothing. The summary counts both.

### Merge Rules

- **Removals only on request.** A row removed in the other version is never removed silently. It is removed only when you set it to **Theirs (remove)**, directly or through **Theirs for All Non-Conflicts**, and confirm the removal again in the preview.
- **Rows are never renamed.** A renamed row shows as one removed and one added row.
- **Values are compared exactly.** When two values differ only in something the table does not show, such as the localization key of a Text value or the upper and lower case of a Name, the list shows the full stored text of every side, so the difference is visible.
- **Row struct changes since the base.** Columns that were added or retyped after the base snapshot have no base value. Every difference in them is listed as a conflict, with the default **Mine**.
- The base, this table, and the other version must use the same row struct, and the other version must differ from this table.
- Only this table (**Mine**) is changed. The other version and the snapshots are never changed.
- Composite DataTables cannot receive a merge.

Previous: [Row Operations](17_Row_Operations.md) · [Documentation Index](INDEX.md) · Next: [Import Profiles, Batch Export, and Source Control](19_Import_Profiles_Batch_Export_And_Source_Control.md)
