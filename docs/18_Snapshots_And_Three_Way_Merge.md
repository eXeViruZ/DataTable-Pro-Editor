# Snapshots and Three-Way Merge

A snapshot is a copy of a table at one moment. Take one before a larger change. Later you can see what has changed, and bring back single values or rows.

Snapshots work for every table that you can open in **Browse**.

## Create a Snapshot

1. Open the table in **Browse**.
2. Open the **Snapshots** page.
3. Click **Create Snapshot...**.
4. Enter a **Label**, for example *Before balance pass*, and a **Note** if you like.
5. Click **Create Snapshot**.

The snapshot contains the values as you see them now, also the ones that are not saved yet. The table is not changed.

## Compare and Restore

1. Select the snapshot on the **Snapshots** page and click **Compare / Restore...**, or double-click it.
2. The **Compare** page opens. **A** is the snapshot, and **B** is the table as it is now.
3. Check the lines you want to bring back.
4. Click **Apply n to B...**, look at the preview, and click **Apply (n)**.

This is one Undo step. Save the table when you are done. All details are in [Compare Tables](05_Diff.md#selective-diff-apply).

- A snapshot can only be restored into the table it was taken from. The snapshot itself never changes.
- In tables of assets, Blueprints, and actors, values can be restored. Assets that were deleted since then do not come back.
- When a row contains objects of its own (instanced objects), the snapshot keeps only a reference to them, not a copy. Changes inside these objects cannot be brought back. The page tells you when this is the case.

### When the Columns Have Changed

You can still use a snapshot after you added or removed columns in the row struct. Columns that are new, or have another type now, show the current values and are never restored. The **Compare** page names them. A variable that was only renamed in a Blueprint struct keeps its values.

## Where Snapshots Are Stored

Snapshots are files in `Saved/DataTablePro/Snapshots` in the project folder. **Open Folder** shows them. They are on your computer only: they are not assets, not part of source control, and not in the packaged game.

The line below the list shows how many files there are and how much space they need. To remove some, select them and click **Delete...**. This cannot be undone.

A snapshot cannot be read when a newer version of Unreal Engine or DataTable Pro wrote it. A damaged snapshot is recognized and refused. Snapshots from versions before 2.0 still work, but damage in them cannot be recognized.

## Three-Way Merge

Use a merge when a table was changed in two places at the same time, for example by you and by a colleague. DataTable Pro compares both versions with their common starting point, so it knows who changed what.

A merge works for DataTables and String Tables. For every other table, bring values back with **Compare / Restore**.

You need three versions:

| Name | What it is |
|---|---|
| **Base** | A snapshot from before both of you made changes |
| **Mine** | The table that **Browse** shows. It receives the changes |
| **Theirs** | The other version: another DataTable with the same row struct, or another snapshot of this table. For a String Table, it is another snapshot |

### Merge Two Versions

1. Open your table in **Browse**.
2. Select the base snapshot on the **Snapshots** page and click **Three-Way Merge...**.
3. Choose the other version under **Theirs (the other version):**.
4. Click **Analyze**. The list shows every difference. Nothing is changed yet.
5. Choose **Mine** or **Theirs** for each line. **Mine** keeps the value of your table. **Theirs** takes the other one.
6. Click **Preview and Apply...**, look at the preview, and click **Merge (n)**.

The merge is one Undo step. The other version and the snapshots are not changed.

When the preview shows **Blocked** values, turn on **Leave out the … blocked values** to merge everything else. For these values, your table keeps what it has.

The filters **All**, **Conflicts**, and **Other version's changes** shorten the list. **Theirs for All Non-Conflicts** and **Mine for All** set many lines at once.

### What Is Chosen at First

| Change | At first |
|---|---|
| **Changed in other version** | **Theirs** |
| **Row added in other version** | **Theirs** |
| **Row removed in other version** | **Mine**. The row stays |
| **Conflict: changed in both** | **Mine** |
| **Conflict: added in both** | **Mine** |
| **Conflict: removed there, changed here** | **Mine**. The row stays |
| **Conflict: removed here, changed there** | **Mine**. The row stays removed |

Values that only you changed are kept and not listed.

- A row is removed only when you choose **Theirs (remove)** and confirm it again in the preview.
- A renamed row appears as one removed and one added row.
- Columns that are newer than the base snapshot have no common starting point. Every difference in them is a conflict.
- When a table changes after **Analyze**, nothing is merged. The list is updated and keeps your choices where it can. Check it and apply again.

Once you have chosen a side, **Esc** no longer closes the window, so that your choices are not lost. Click **Close** to leave without merging.

Previous: [Compare Tables](05_Diff.md) · [Documentation Index](INDEX.md) · Next: [References](16_References.md)
