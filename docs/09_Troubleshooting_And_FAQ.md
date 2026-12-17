# Troubleshooting, FAQ, and Limitations

This page covers common v1.3.0 usage problems, frequently asked questions, and confirmed product boundaries.

## Paste, Fill, and Clear

### Why Is My Paste Blocked?

The paste preview shows **Apply is disabled** and lists entries with the status **Blocked**. Paste is all-or-nothing: while any target is blocked, nothing is written. The preview opens on the blocked entries, and the **Reason** column explains each one. Common causes:

- **A value does not fit the column type.** For example text in a numeric column, a decimal number in an integer column, a number outside the range the column can store, an unknown enum value, or a struct text that cannot be read completely. Values are never clamped or guessed. Fix the values in the spreadsheet and copy them again.
- **An empty clipboard cell targets a column that cannot be empty**, such as a numeric or enum column. Use **Paste Special** with **Skip empty clipboard cells (keep the current values)**, or **Clear Cells** to reset values to their defaults.
- **The block does not fit the visible rows or columns.** A message says how many rows or columns the paste needs and how many are visible from the start cell. Rows hidden by search or filters and hidden columns are never written, and a paste is never cut off. Clear filters, show columns, start higher up, or add rows first.
- **A header name does not match** (Paste Special with header matching). Every clipboard header must name exactly one visible column, and no header may appear twice. Show the hidden column or remove the column from the clipboard.
- **A Text cell has a localization identity.** DataTable Pro does not overwrite localized text with plain text. Edit it in its localization source.
- **The DataTable changed after the preview.** Nothing is written, and a message asks you to run the operation again.

See [Spreadsheet Editing](11_Spreadsheet_Editing.md#blocked-cells).

### Ctrl+V Does Not Change Any Rows

#### Likely Causes

- No data cell is active. Paste starts at the active cell.
- The active column is **Row Name** instead of a data column.
- The clipboard value is not valid for the destination property type, so the value is refused or the preview shows it as blocked.
- The preview was closed with **Cancel**.
- A text cell editor has focus with the caret inside the text, so **Ctrl+V** pasted into that text instead.

#### Resolution

1. Click a cell in the destination data column.
2. Select the target rows or a cell range if you want to paste into several cells.
3. Copy a value that is valid for the property type.
4. Press **Ctrl+V** and, if a preview opens, select **Paste (n)**.
5. Check the counters and the active column before retrying.

### Clipboard Content Is Rejected

Clipboard text must be compatible with the destination property type. For example, a numeric destination requires a valid number with a dot as the decimal separator, and an Enum destination requires a value of that enum.

Use the normal inline or built-in property editor when a clipboard representation is unclear.

### Decimal Numbers from My Spreadsheet Are Blocked

Spreadsheet applications copy numbers in the format of their language setting. In languages that use a decimal comma, for example German or French, `1.2` is copied as `1,2`. DataTable Pro Editor reads decimal numbers with a dot only, so the paste preview blocks such cells with *Value is not a valid number ... Use a dot as the decimal separator.* Nothing is written while a cell is blocked.

To paste decimal numbers, set the spreadsheet (or only the cells) to a language that uses a dot as the decimal separator, or format the cells as text with a dot. Whole numbers are not affected.

### Delete Removed Text Instead of Clearing the Range

With a cell range, **Delete** opens **Clear Cells** only while keyboard focus is in the grid but not inside a text field. When a cell's text editor has focus, **Delete** edits the text. Use **Clear Cells...** in the **Cells** menu or the context menu instead.

### The Cell Range Disappeared

A range ends when you click a cell without **Shift**, choose **End Cell Range**, or when one of its corners is no longer displayed (for example after filtering, hiding a column, or removing a row). After applying a paste, fill, or clear with an active sort or filter, the range also ends because rows can move.

## Import and Merge

### The File Cannot Be Imported

When an import cannot start, a dialog titled **Import not possible** names the reason.

- The file must be UTF-8 text (or UTF-16 with a byte order mark). See [Import Not Possible: The File Is Not UTF-8 Text](#import-not-possible-the-file-is-not-utf-8-text).
- The file needs a row-name column with the header `RowName`, `Name`, `Row Name`, or `---`. A JSON file must contain an array of row objects with a `Name`.
- A line must not have a value to the right of the last header column. Add a header for that column or remove the value.
- At least one column of the file must match a column of the DataTable by name.
- A row name or a column name that appears twice in the file blocks the import. Row names are compared without case.
- A new row name with characters that are not allowed in row names blocks the import. DataTable Pro does not rename rows.

See [Import and Merge](13_Import_And_Merge.md).

### Import Not Possible: The File Is Not UTF-8 Text

The file was saved in a legacy code page such as Windows-1252. DataTable Pro refuses it instead of importing special characters as `?`, and nothing is imported. The message names the first invalid byte and its line. Save the file again as UTF-8 text; in Excel, choose **CSV UTF-8**. Then import it again.

### A Column Was Not Imported

The preview lists data that is not imported under **Not imported**: columns that do not exist in the DataTable, and JSON `null` values. Check the confirmation to import the rest. Nested JSON values (structs, arrays, sets, and maps) are imported and converted for their column type; a value that does not fit is shown as **Blocked**.

### Import Is Disabled in the Preview

While the **Not imported** list is not empty, check the confirmation *I understand that the data listed under "Not imported" ... stays out of this DataTable.* **Import** is also disabled while any target is **Blocked**.

## Validation and Data Quality Center

### Why Does a Float Value Pass a Range Check Even Though It Is Not Exactly the Bound?

A Float column stores single-precision values. For example, a stored `0.2` is `0.20000000298...` in double precision. **Numeric Range** and **Compare Columns** therefore compare Float columns at single precision, so a stored `0.2` equals a bound of `0.2` and is not reported as above a maximum of `0.2`. Double columns are compared at double precision, and integer columns are compared exactly.

### My Regular Expression Does Not Match

A regular expression in **Text Pattern** or **Row Name Pattern** must match the **whole** text, not just a part. `Sword` matches only the text `Sword`, not `Iron Sword`. Use `.*Sword.*` to allow text before and after. Wildcard patterns (without **Regular Expression**) also match the whole text: use `*Sword*`.

If the expression itself is invalid, the rule is reported as a rule configuration error.

### Validation Does Not Start: "The asset registry is still discovering assets"

Right after the editor starts, Unreal Engine may still be scanning the project's assets. DataTable Pro waits for this scan so that every DataTable and every referenced asset is known; otherwise existing assets could be reported as missing. Wait until the scan has finished and select **Validate** again.

### The Commandlet Exits with Code 2

Exit code 2 means the run itself is not valid:

- a switch is wrong: an unknown `-FailOn` value, a `-Report` file without the extension `.json`, `.csv`, or `.md`, a `-Profile` name that does not exist or is disabled, or `-Paths`/`-Tables` that match no DataTable
- a report file could not be written
- **or a rule is configured wrongly** and could not be evaluated, for example a column that does not exist in the row struct or a rule kind that does not suit the column type

The log explains the cause. For a rule configuration error, it ends with `Result: RULE CONFIGURATION ERROR (exit 2)`, and the findings show *Rule configuration: ...*. Fix the rule under **Project Settings > Plugins > DataTable Pro Validation**. A wrongly configured rule always ends with exit code 2, whatever `-FailOn` says, because it checked nothing.

See [Command Line and CI](12_Validation_And_Data_Quality_Center.md#command-line-and-ci-dtpvalidate).

### A Profile Does Not Apply to My DataTable

- Check that the profile and the rule are **Enabled**.
- Check **Row Struct**: it must be the row struct of the DataTable, or list the DataTable under **Tables**.
- If **Path Prefixes** are set, the DataTable must be under one of these folders.
- When running the commandlet with `-Profile`, only that profile is used.

### A Table Is Listed as Not Validated

The DataTable could not be loaded, has no row struct, or was not checked because the run was cancelled. Such a table is never reported as passed. In the commandlet, it causes exit code 3.

### The Quality Results Say "Out of date"

A checked DataTable, an Undo or Redo, or the validation settings changed after the check. Select **Recheck**.

## Diff (Compare Tab)

### Where Is the Diff Tab?

The **Diff** tab is now called **Compare**. It works as before. See [DataTable Diff and Selective Diff Apply](05_Diff.md).

### A Text Field Is Listed as Modified, but the Text Looks the Same

The two rows have the same displayed text but a different localization identity (namespace and key, or string-table reference). Diff compares the stored Text value including this identity. The **Value A** and **Value B** columns show the stored form of the text, where the difference is visible. See [DataTable Diff](05_Diff.md#text-columns-can-show-as-modified-when-the-text-looks-the-same).

### Every Text Field Is Listed as Modified When I Compare Two Different DataTables

Unreal Engine gives each Text value a localization key that belongs to the asset it was created in. When the same data is created separately in two DataTable assets, for example by importing the same JSON file into both, every Text field gets a different key in each asset. Compare and Three-Way Merge compare the stored Text value exactly, so these fields are listed as **Modified** although the displayed text is equal. Numbers, names, enums, and other values are compared as usual.

For a comparison of values only:

- Compare a DataTable with its own snapshot ([Snapshots](18_Snapshots_And_Three_Way_Merge.md)). Snapshots keep the Text identity, so only real changes are listed.
- Use the filter field to narrow the list to the columns you want to review, and select only those differences for **Apply**.
- Import & Merge matches a Text cell by its displayed text: a file value that equals the current text is listed as unchanged and the cell keeps its identity ([Import and Merge](13_Import_And_Merge.md)).

### Apply Refuses the Selected Differences

- *Row '...' changed since the comparison*: one of the tables changed after **Compare**. Select **Compare** again, check the differences again, and apply.
- Entries are **Blocked** when the tables use different row structs and a field does not exist in both tables with the same type, or when a row would have to be added. Remove those differences from the selection.
- When rows would be removed, **Apply** stays disabled until you check the removal confirmation in the preview.

### Diff Does Not Produce a Useful Comparison

Diff matches rows by row name and fields by name. When the tables use different row structs, the summary shows **Struct mismatch!** and only fields with the same name are compared.

## Editing

### A Text Cell Cannot Be Edited Inline

If you edit a Text cell and DataTable Pro Editor refuses the change with a message about a localization identity, the cell carries a namespace/key, a string-table reference, or generated text. The editor keeps the original value to avoid removing that identity. Change such text in its localization source, for example the string table. Simple and empty text cells stay editable.

### A Complex Property Is Not Editable Inline

Structs, Arrays, Sets, Maps, Object References, Soft Object References, Class References, and Soft Class References use Unreal Engine's built-in property editor.

Use **Edit...** for the target value. The main table shows a compact preview rather than the full editing interface.

### Changes Disappear After Reopening the Project

DataTable Pro Editor marks modified DataTables dirty but does not automatically save them.

Use Unreal Engine's normal save workflow, such as **Ctrl+S**, before closing the editor or project.

### Undo After Deleting Multiple Rows

Multi-row deletion uses an Unreal Engine transaction. **Ctrl+Z** restores all rows deleted by that transaction.

When checking the result, clear filters or search text that could hide restored rows.

### A Column Border Moves Faster Than the Pointer

With Windows display scaling above 100 % or an editor **Application Scale** above 1.0, dragging a column border can move it further than the pointer. This comes from Unreal Engine's column header widget and is not specific to DataTable Pro Editor. Drag in small steps, or use **Columns** > **Reset Layout** to return to the default widths.

## Filters, Bulk Edit, and Export

### Column Filters Disappeared

Typed column filters are not saved with the table's layout. Set them again after reopening the table or the editor, or save them in a Saved View and apply the view (see [Saved Views](14_Saved_Views_Favorites_And_Search.md#saved-views)).

### No Rows Match, or Rows Seem Missing

- Check the filter chips and the `N of M shown` counter in the status bar. Select **Clear All** to remove column filters, and clear the Browse search field.
- A filter on a hidden column stays active.
- Select **Reset Layout** or **Show All** only to restore columns; they do not clear filters.

### A Column Cannot Be Filtered

Structs, Arrays, Sets, Maps, object and class references, and the **Row Name** column cannot be filtered.

### A Filter Is Not Applied

The filter menu shows a message when the value is incomplete or not valid for the column, for example a non-number in a numeric filter or a decimal in an integer filter. Correct the value and select **Apply**.

### Bulk Edit Is Disabled or Blocked

- **Bulk Edit** is disabled when the table has no writable numeric column.
- Choose a scope under **Apply to**. **Selected rows** with no selection changes nothing.
- If the status shows **Blocked**, a result would overflow or be clamped by the column type. Nothing is applied while any cell is blocked. Choose a smaller value or fewer rows.
- If the DataTable changed after the preview, nothing is applied. Open the dialog again.
- To revert an applied bulk edit, press **Ctrl+Z**.

### Export Filtered Is Disabled

**Export Filtered** requires an active search or column filter and at least one matching row. Use **Export CSV** to export all rows.

### Statistics Look Slightly Off

For Float and Double columns, Sum and Average are floating-point approximations, marked with `~`. NaN and Infinity values are skipped.

### Complete DataTable JSON Export

Use **Transfer** > **Batch Export...** and choose **DataTable JSON**. It writes one file per selected DataTable in Unreal Engine's DataTable JSON format. See [Batch Export](19_Import_Profiles_Batch_Export_And_Source_Control.md#batch-export).

Available outputs are:

- complete loaded DataTable to CSV
- filtered rows to CSV
- one or more complete DataTables to CSV, TSV, or DataTable JSON (**Batch Export**)
- cell ranges copied as tab-separated text
- individual row copied as CSV
- Diff results exported to CSV or JSON
- validation reports exported to JSON, CSV, or Markdown

DataTable JSON files can be imported with **Import...**.

### Batch Export Did Not Replace a File

- The file differs from the new content, but **Replace existing files that differ** was off. The file is reported as **Not overwritten**. Turn the option on, select **Check**, and **Export** again.
- The file is read-only, for example because it is checked in to source control. Read-only files are never changed. Check the file out or make it writable.

### Batch Export Wrote Nothing

The tables or the files changed after the last **Check**. DataTable Pro then writes nothing and shows the updated list. Review it and select **Export** again. Changing the selection, the folder, or the format also discards the last check; select **Check** first.

### Calculated Columns Are Missing in My Export

Calculated columns are never written into the DataTable and are not part of **Export CSV**, **Export Filtered**, **Batch Export**, or copied cells. **Copy Summary** in the **Analyze** tab copies the statistics of a calculated column.

## Saved Views, Favorites, and Search

### My View Is Not Offered for Another DataTable

A view is offered for every DataTable with the same row struct as the table it was saved from. Tables with another row struct need their own views.

### A View Was Applied Without Some Columns

The table has no column with that name (for example after a column was renamed or removed), or the column cannot be filtered. The notification names the columns. Update the view with **Update with Current View** if the new layout is correct.

### A Project View Was Not Saved

- `Config/DataTablePro/SharedViews.json` is read-only, for example because it is not checked out. Check it out or make it writable, then save again. DataTable Pro never makes files writable itself.
- The file was written by a newer version of DataTable Pro or is not valid JSON. The **Views** menu shows the problem. DataTable Pro does not change the file until it is fixed or removed.

### My Teammates Do Not See My View

**My Views** are stored for you only, in `Saved/DataTablePro/Workspace.json`. Save the view with **Save as Project View...** and check in `Config/DataTablePro/SharedViews.json`. After a teammate updated the file through source control, select **Views** > **Reload View Files**.

### Pinned Columns Scroll Out of View

Pinned columns are moved to the front, directly after **Row Name**, but they are not frozen. They scroll horizontally with the other data columns.

### The Search Result Says It Is Incomplete

- The search stopped at 10,000 matches. Make the search text more specific, use **Whole cell**, or narrow the scope.
- The search was cancelled.
- The Asset Registry was still scanning the project. Search again when the scan is complete.
- Some assets could not be loaded as DataTables. The status names the first one.

## Analysis, Calculated Columns, and Formatting

### A Calculated Column Shows #VALUE, #DIV/0, or Another Code

The cell shows an error code instead of a number. Hover the cell to see the reason. For example, `#VALUE` means that a referenced value is missing or not a number, and `#DIV/0` means a division by zero. Use `if()` or `iferror()` in the formula to handle such rows, for example `if(Cooldown == 0, 0, Damage / Cooldown)`. See [Error Values](15_Analyze_And_Calculated_Columns.md#error-values).

### I Cannot Apply My Calculated Columns

**Apply** is disabled while any calculated column has an error, for example an unknown column name, a single `=` instead of `==`, a name that is already used by a row struct column, or a circular reference. Select the column in the list to see its error.

### I Cannot Edit a Nested Struct Member as Its Own Column

Values inside nested structs, such as `Stats.Attack`, can be read by the Balance Analyzer, calculated columns, and conditional formatting, but they are not separate editable columns. Edit them through the struct column and **Edit...**. To see the value as a column, add a calculated column with the formula `Stats.Attack`.

### My Calculated Columns or Formatting Rules Are Gone for My Teammates

Calculated columns and formatting rules are stored with the table's layout for you. To share them, save a Project View.

### The Analyze Tab Says the Table Changed

*The table changed since this calculation.* means that the DataTable was edited after the statistics were calculated. Select **Refresh**.

### A Formatting Rule Colors a Different Column

A rule on a nested struct member tints its struct column, because the nested value has no column of its own. When several rules match a cell, the first rule wins.

## References

### A Reference I Know About Is Not Listed

The References tab is a static scan of saved assets and is not guaranteed to be complete. It cannot find rows chosen in C++ code, row names built at runtime, row names stored as plain text, config files, Blueprint component templates, instanced sub-objects, and assets the Asset Registry does not list as referencers. At most 500 referencing assets are inspected. See [What the Scan Cannot Find](16_References.md#what-the-scan-cannot-find).

### Why Is a Blueprint Node Listed as Dynamic (runtime)?

The node's `RowName` pin is connected, or the node chooses the row through another input, so the row is only known at runtime. DataTable Pro cannot tell which row it uses. Such entries stay visible under every row filter.

## Row Operations

### Move Up, Move Down, or Store Sorted Order Is Disabled

- **Move Up**, **Move Down**, **Move to Top**, and **Move to Bottom** need the table order on screen: clear the column sort and the search and filters.
- **Store Sorted Order in Table** needs a column sort and no hidden rows.
- No row is selected (for the move entries).

### Row Operations Are Not Available for This Table

The DataTable is a composite DataTable. Its rows come from its parent tables. Edit the parent tables instead.

### The Rename Was Refused

- A new name has a problem: it is empty, too long, `None`, contains characters that are not allowed, or another row has it or would get it. The preview shows the problem per row.
- *A reference changed since the preview*: a listed row handle changed after the reference search. Select **Search Again** and rename again. Nothing was renamed.

### After Renaming Rows, a Blueprint or Code Still Uses the Old Name

A rename updates only row handles in DataTables, and only when **Update row handles in DataTables (same Undo step)** is on. Blueprint nodes and defaults, other assets, `Name` and `String` values, C++ code, and config files are never rewritten. Use the **Manual follow-up** list (**Copy List**) and check the places the scan cannot find. Press **Ctrl+Z** to undo the whole rename if needed.

## Snapshots and Three-Way Merge

### Where Are Snapshots Stored, and Are They Shared?

Snapshots are local files under `Saved/DataTablePro/Snapshots` in the project folder. They are not assets, are not added to source control, and are not packaged. **Open Folder** in the **Snapshots** tab shows them.

### A Restored Column Still Shows the Current Value

The column was added or its type changed after the snapshot was taken. Such columns show the current values and are never restored from the snapshot. The summary in the **Compare** tab lists them.

### A Snapshot Cannot Be Opened

- It was written by a newer engine version or a newer version of DataTable Pro.
- It belongs to another DataTable or uses another row struct.
- The file is damaged. The list shows it as *unreadable* with the reason.

### Apply to A Is Disabled When Comparing a Snapshot

Snapshots are read-only. Select the differences and use **Apply n to B...** to restore them into the current table.

### The Merge Says the Tables Changed Since the Analysis

A table changed after **Analyze**. The list was updated and nothing was applied. Review the list (your choices are kept where the items still match) and select **Preview and Apply...** again.

## Import Profiles and Source Control

### A Profile Cannot Be Run

- *The file of profile '...' was not found*: the file was moved or renamed. Edit the profile and choose the file again. Relative paths start at the project folder.
- The profile maps a file column to a column the table does not have, or two file columns would be imported into the same column. Edit the profile mapping.

### Check for Changes Shows Not Imported Yet

No import was applied through this profile yet. The record is updated only after an import through the profile was applied with **Import (n)**.

### The Source-Control Status Is Unknown or Check Out Is Disabled

- *Source control: not connected*: no source-control provider is connected in the Unreal Editor.
- *Source control: state not known yet (Refresh Status)*: select **Refresh Status**, then open the **Transfer** menu again.
- The provider reports that the DataTable cannot be checked out now, for example because another user has it checked out.

DataTable Pro only reads the status and, on request, passes a check-out to your provider. It never submits, reverts, or syncs files.

## Updating the Plugin

### UPG-1: Build Errors After Updating a Copy in the Project Plugins Folder

**Applies to:** a copy of DataTable Pro Editor in your project's `Plugins` folder, for example a manually supplied package. An installation into the engine through Fab is not affected.

**Symptom:** after replacing the old version with the new one, the project fails to compile or link, for example with `EditorValidatorBase.h` not found or unresolved `FJsonValue` symbols.

**Cause:** This is not a defect of the new version. Unreal Engine can reuse stale build data of the old version. That data is in the old plugin folder and in the project's own `Intermediate` folder. Extracted files keep their original dates, so the build tools may not notice that the plugin's build rules changed. Deleting only the old plugin folder is not enough.

**Resolution:**

The update itself (required for every update):

1. Close the Unreal Editor.
2. Delete the old `DataTablePro` folder in the project's `Plugins` folder.
3. Copy or extract the new version into the `Plugins` folder.

Cleanup of generated build data (fixes this error):

4. Delete the project's `Intermediate` folder (next to the `.uproject` file). It only holds generated build data and is created again. Do not delete `Content`, `Config`, `Source`, or `Saved`.
5. Rebuild and open the project.

## General

### Version Compatibility

DataTable Pro Editor v1.3.0 supports Unreal Engine 5.7, 5.8 and 5.9. Install the package that matches your engine version. On Unreal Engine 5.7, version 1.3.0 also contains the workflows added in version 1.2.0.

### The Row I Need Is Hidden

- Clear Browse search or filtering.
- Use **Ctrl+G** to open Jump to Row.
- Check individual column visibility only when the row is visible but the required field is hidden.
- Use **Show All** or **Reset Layout** to restore columns.

Find and Replace still searches the loaded DataTable, including rows hidden by Browse search or filtering. Spreadsheet operations never write hidden rows.

## Known Limitations

- Complete DataTable JSON export is available only through **Batch Export**.
- Individual-row JSON export is not available.
- Complex values are edited through the built-in property editor rather than directly inline.
- Changes require manual saving through Unreal Engine.
- Property support is documented by supported workflows and examples; it is not described as universal support for every Unreal Engine property type.
- Typed column filters are not saved with the layout (only in Saved Views), and each column has one active filter.
- Bulk Edit works on numeric, writable columns only.
- Inline editing and multi-cell writes of Text cells with a localization identity are refused.
- A cell range is one rectangle and cannot include the **Row Name** column. Paste and fill never add rows.
- Import and Merge never removes or renames rows. Import files must be UTF-8 text (or UTF-16 with a byte order mark).
- Validation reports problems but never repairs them. The **Quality** tab checks DataTables under `/Game`.
- Selective Diff Apply cannot add rows between tables with different row structs.
- Pinned columns are shown first but are not frozen; they scroll horizontally with the other data columns.
- Nested struct members can be analyzed, used in formulas, and formatted, but they are not separate editable columns.
- Calculated columns are read-only, are never written into the DataTable, and are not exported.
- The References tab and the reference search of Rename Rows are static scans and are not guaranteed to be complete. At most 500 referencing assets are inspected.
- Rename Rows updates row handles in DataTables only. Blueprints, other assets, `Name` and `String` values, C++ code, and config files are never rewritten.
- Row operations and Three-Way Merge are not available for composite DataTables.
- Snapshots are local files: they are not added to source control and not packaged. Deleting a snapshot cannot be undone.
- Search across DataTables stops at 10,000 matches and does not search calculated columns.
- DataTable Pro does not sync, submit, or revert files and does not ask for account credentials. Source control is used only through the provider connected in the Unreal Editor, for the status and an explicit check-out.

## Still Not Working?

Provide the following information through Discord or email:

- DataTable Pro Editor version
- Unreal Engine version
- operating system
- the affected DataTable row struct
- exact reproduction steps
- screenshots of the panel, the preview, and any notification
- for validation problems: the exported report or the commandlet log and exit code
- whether the issue remains after reopening the editor

Support:

- [Discord Support and Community](https://discord.gg/vgpmnN6nCR)
- [Email Support](mailto:Tom.Hanke.Official@web.de)

Previous: [Changelog](08_Changelog.md) · [Documentation Index](INDEX.md) · [Repository README](../README.md)
