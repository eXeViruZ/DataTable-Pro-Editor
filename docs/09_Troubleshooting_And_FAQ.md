# Troubleshooting and FAQ

Look for what you see on your screen. Every answer says why it happens and what to do.

- [Opening Tables](#opening-tables)
- [Editing Values](#editing-values)
- [Paste and Previews](#paste-and-previews)
- [Import](#import)
- [Level and Running Game](#level-and-running-game)
- [Pictures and Marks](#pictures-and-marks)
- [Checks and Command Line](#checks-and-command-line)
- [Rows, Columns, and Views](#rows-columns-and-views)
- [Compare, Snapshots, and References](#compare-snapshots-and-references)
- [Export and Source Control](#export-and-source-control)
- [Updating the Plugin](#updating-the-plugin)
- [General Questions](#general-questions)
- [Still Not Working?](#still-not-working)

## Opening Tables

### An Entry Is Missing in the List on the Left

- After the start of the editor, the list can show *Unreal is still looking for the assets of this project...* Wait a moment. The list fills by itself. Checks and searches in the whole project also need this to be finished.
- Look at the search field above the list, and at the button that is chosen. **Favorites**, **Recent**, and **Saved** show only a part.
- **Data Assets** lists the classes that have at least one asset. Create the first asset of a class in the Content Browser.
- The list has the content of your project and of the plugins in the project folder. Content of the engine is not listed.
- Curve Tables, levels, enums, and structs cannot be opened as a table.

### Several Tables Do Not Open in One View, or Rows Cannot Be Added There

| What you see | What to do |
|---|---|
| *These tables have no column in common* | Open them one by one. Only tables that share at least one column with the same name and type can be shown together |
| Some columns are missing | The view shows only the columns that all tables have. Open a single table to see the others |
| **Add Row**, **Duplicate**, and **Delete** are missing | Open the single table to add, rename, move, or delete rows. In the view of several tables, you can only change values |
| A composite DataTable is refused | Open its parent tables instead |

To go back to a single table, click it in the list. See [Several Tables in One View](02_Browse.md#several-tables-in-one-view).

### The Whole Table Is Read-Only

*Read-only* below the table means that it is a composite DataTable. Its rows come from other tables. Click **Parent Tables** to open these, and change the rows there.

## Editing Values

### A Value Is Refused

DataTable Pro never cuts or guesses a value. The message says why it does not fit, and the old value stays.

| Reason | What to do |
|---|---|
| The number is outside the allowed range | Point at the title of the column to see the range |
| The column holds whole numbers, and you typed a decimal number | Type a whole number. Only the results of calculations are rounded |
| The word is not a value of the enum | Choose from the list in the cell. Several flags are written as `A \| B` |
| There is no asset with this path | Pick the asset with the arrow in the cell |
| The project has no such Gameplay Tag | Add the tag to the project first, or choose another one |
| The value is always needed | Choose another value. This one cannot be empty |
| It was changed somewhere else in the meantime | The cell shows the new value now. Type yours again if you still want it |

### A Number Like 1,234 Is Refused

`1,234` means 1.234 in some countries and 1234 in others. When you type it into a cell, DataTable Pro does not guess. Type `1.234` or `1234`.

When you paste or import, the other numbers decide what is meant, or else the region that is set on your computer. The preview shows how every number was read. See [Numbers From Another Region](11_Spreadsheet_Editing.md#numbers-from-another-region).

### I Typed +5, but Nothing Was Added

`+5` is a number with a sign, so the value is now 5. To add 5, type `+=5`. To subtract 5, type `-=5`. See [Calculate in a Cell](11_Spreadsheet_Editing.md#calculate-in-a-cell).

### A Cell Cannot Be Edited

| Cell | Where to change it |
|---|---|
| A text that shows an entry of a String Table | In the String Table. To use another entry, choose it in **Details** |
| A translation | In Unreal's **Localization Dashboard** |
| Information from Unreal, for example the number of triangles | Nowhere. It follows from the asset |
| A property that is read-only in its class | In the class |
| Objects that belong to the asset | In **Details**, or as own columns with **Columns > Choose Columns...** |
| A member of an Instanced Struct when the row has another type | Choose the type in **Details** first |
| A component that comes from a parent Blueprint | In the parent, when the message says that it cannot be changed in the child |
| A locked actor | See the reasons in [Edit Actors](22_Level_And_Running_Game.md#edit-actors) |

A cell that is only paler than the others can be edited. Its value is not used at the moment, because another setting is off. The tooltip names this setting.

### Delete Removed a Row Instead of a Value

**Delete** sets the marked cells back to their default values. It deletes rows only after you clicked beside a row name. Press **Ctrl+Z** to bring everything back. To delete rows from anywhere in the table, press **Ctrl** and **-**.

### Ctrl+Z Does Not Take a Change Back

These changes cannot be undone:

- creating, duplicating, renaming, or deleting assets and Blueprints. This is the same in the Content Browser
- new Data Assets that an import created. **Ctrl+Z** brings back only the values
- changes in the running game

### My Changes Are Gone After I Restarted the Editor

A change is in the asset at once, but not in its file. Press **Ctrl+S** or click **Save** before you close the editor. For assets, Blueprints, and actors, **Save (n)** shows how many files have unsaved changes.

## Paste and Previews

### A Value Is Blocked in the Preview

The cell cannot take the value. The list says why, for example because a text does not fit into a number column. While a value is blocked, nothing can be written. You can:

- cancel, correct the value in the spreadsheet or file, and start again, or
- turn on the check box **Leave out the … blocked values** below the list. Everything else is then written as one Undo step. The cells of the blocked values stay as they are; in a new row, they get the default value.

This is the same for paste, fill, import, **Replace All**, **Bulk Edit**, **Compare**, and **Three-Way Merge**.

The check box is missing when nothing else is left to change, or when a complete row is blocked, for example because its name is not allowed.

### Ctrl+V Does Nothing or Pastes Into the Text

- Click the first target cell. Paste starts at the active cell.
- When the cursor is inside a text, a single value is pasted at the cursor. Press **Esc** first to replace the whole value.
- After the message *Nothing was copied: another program is using the clipboard*, copy the cells again.

### The Paste Needs More Rows or Columns

The copied block is larger than what the table shows from the start cell. DataTable Pro does not cut it off, so nothing is pasted. Clear the search and the filters, show the hidden columns, or start further up.

To add new rows by pasting, also copy the headings and the column with the row names. See [Tables With Headings](11_Spreadsheet_Editing.md#tables-with-headings).

## Import

### A File or Link Cannot Be Imported

DataTable Pro says what is wrong: in a message with the title **Import not possible**, in red at the top of the options, or in the preview after **Apply is disabled**. Nothing was imported.

| Problem | What to do |
|---|---|
| The columns are separated with semicolons | Excel saves CSV files like this in some languages. Save the table as an Excel workbook (`.xlsx`) and import that |
| There is no column with row names | The first line must have the names of the columns. Call the column with the row names `RowName` |
| The file is not UTF-8 text | In Excel, save it as **CSV UTF-8** or as an Excel workbook |
| It is an old Excel file (`.xls`), or it has a password | Save it as `.xlsx` without a password |
| The workbook could not be read | Open it in your spreadsheet program, save it as `.xlsx`, and import it again |
| The file could not be read | Another program may lock it. Close it there. A workbook that is open in Excel can be imported |
| None of the columns matches | Compare the headings with the columns of the table. [Export the table](06_Export.md#export-the-table) once to see the names |
| A row or a column is there twice | Every name may be there only once. Upper and lower case do not count as a difference |
| A line has more values than there are headings | Give the last column a heading too, or remove the value |
| A line has no row name | Enter one, or remove the line |
| The JSON data is not a list of rows | Use the format that Unreal writes when it exports a DataTable as JSON |

What a file should look like is explained in [Import and Merge](13_Import_And_Merge.md#what-the-file-must-look-like).

### A Google Sheets Link Cannot Be Read

DataTable Pro can only read a document that everyone with the link can open. It does not sign in.

| Message | What to do |
|---|---|
| *Google does not hand out this document* | In Google Sheets, choose **Share** and set **General access** to **Anyone with the link**. Check also that the document and its worksheet still exist |
| *This link does not lead to a Google Sheets document* | Open the document and copy the address from the browser, or choose **Share > Copy link** |
| *… only hands out this file after a sign-in* | Download the file and import it from your disk |
| *The link opens a web page, not a file* | Use the address of the file itself |
| *… did not answer* | Check the link and your internet connection |
| *The file is larger than 64 MB* | Download the file and import it from your disk |

If you may not share the document, download it as an Excel file and import this file.

### Something Was Not Imported

- **Not imported** in the preview lists what stays out: columns that the table does not have, rows that cannot be added, and cells with an error of the spreadsheet. Correct the heading or the cell and import again.
- Empty cells do not change anything while **Skip empty cells (keep the current values)** is on.
- New rows are only added when **Add rows that do not exist yet** is on. For assets, turn on **Create an asset for every row without one**. An import cannot add actors, or rows in a view of several tables.

### The Import Button Is Off

- Something is listed under **Not imported**. Turn on the check box that says that this data stays out of the table.
- Values are blocked. See [A Value Is Blocked in the Preview](#a-value-is-blocked-in-the-preview).
- The table has all these values already, so there is nothing to import.

### An Import Profile Does Not Run

- The file was moved or renamed. Edit the profile and choose the file again. A relative path starts at the project folder.
- The **Column mapping** names a column that the table does not have, or sends two columns of the file into the same one. Correct it in the profile.

## Level and Running Game

### My Values Are Gone After I Stopped the Game

This is normal in Unreal: the running game is a copy of the level, and it ends with all its values. DataTable Pro remembers the values you changed, so you can still keep them:

1. Open the actors in the table again. The toolbar shows **n Game Changes**.
2. Choose **n Game Changes > Keep in Level...**.
3. Check the preview, click **Keep (n)**, and save the level.

Do this before you close the editor. Only changes that you made in the table, or in a **Details** panel while a table of the running game was open, are remembered. See [Running Game](22_Level_And_Running_Game.md#running-game).

### A Value From the Game Cannot Be Kept

- The game created the actor, for example the player. There is no actor in the level that could keep the value. Change its Blueprint instead.
- The variable is not **Instance Editable**. Change its default value in the Blueprint.
- The actor is in a region of a World Partition level that is not loaded in the editor. Load the region, then choose **Keep in Level...** again.

### An Actor Is Missing in the Table

- The table shows only actors that are loaded and whose level is visible. In a World Partition level, load the region first.
- Actors inside a Level Instance are listed while the Level Instance is open for editing.
- You may have opened only some actors or one class. Click **Level** above the list and choose **All Actors**.

## Pictures and Marks

### I See No Pictures

1. Choose **Columns > Medium, with previews** or **Columns > Large, with previews**. **Compact** shows no pictures.
2. A Data Asset shows the picture of one of its properties: a texture, a material, or a brush whose name contains *Icon*, *Thumbnail*, *Portrait*, or *Image*, or else its mesh. If the class has no such property, there is no picture.
3. When you see only the icon of a type, the asset is not loaded and its file has no thumbnail. Open the asset once.

See [Pictures](20_Data_Assets_And_Other_Assets.md#pictures).

### Nothing Is Marked in the Table

- Click **Validate** first. The marks start with the first check after you opened DataTable Pro.
- **Mark in table** on the **Quality** page must be on.
- Tables with more than 10,000 rows and the values of a running game are not marked. Use the list on the **Quality** page.
- The column with the problem is hidden. Choose **Columns > Show All**.
- The check found nothing. The built-in checks do not look into maps, sets, Instanced Structs, the components of Blueprints and actors, and objects inside assets, and an empty value is not a problem for them. When a value must be set, [add a rule](12_Validation_And_Data_Quality_Center.md#add-a-rule).

### A Calculated Column Shows a Code Such as #VALUE

The row cannot be calculated. Point at the cell to read the reason. All codes are listed under [Error Values](15_Analyze_And_Calculated_Columns.md#error-values).

## Checks and Command Line

### My Rule Finds Nothing

- The profile and the rule must be **Enabled**.
- The profile must be for this table: check **Row Struct**, **Tables**, **Asset Class**, and **String Tables**. If **Path Prefixes** has entries, the asset must be in one of these folders.
- Look for an error that starts with *Rule configuration:* on the **Quality** page. It says why a rule cannot work, for example because of a misspelled column or a limit such as `0,5` instead of `0.5`.
- A rule with a condition checks only the rows that meet the condition.

### My Pattern Does Not Match

A pattern must fit the whole text. `Sword` fits only `Sword`, not `Iron Sword`. Write `*Sword*`, or `.*Sword.*` when **Regular Expression** is on.

### The Quality Page Says Out of Date or Not Validated

- *Out of date*: data or rules changed after the check. Click **Recheck**.
- **Not validated**: a table or an asset could not be read, or the check was cancelled. The message says why. Such an asset never counts as passed.

### The Command-Line Check Fails

| Exit code | Meaning |
|---|---|
| 0 | Passed |
| 1 | The check found problems. Correct the data |
| 2 | The command or a rule is wrong, for example a folder or a profile that does not exist, or a misspelled switch. Read the message in the log |
| 3 | A table or an asset could not be read. Look for *Not validated* in the log |

Since version 2.0, the check also fails when a folder does not exist, an asset cannot be read, the named profile matches nothing, or a switch is misspelled. A build script that passed with version 1.3 can stop because of this. All details are under [Exit Codes](12_Validation_And_Data_Quality_Center.md#exit-codes).

## Rows, Columns, and Views

### Rows Seem to Be Missing

- The line below the table says, for example, `12 of 480 rows`. A search or a filter is active. Clear the field **Search rows...**, and click **Clear All** beside the filters.
- You opened only some assets. Click the class in the list on the left to see all of them.
- Another tool changed the table. Click the reload icon in the second toolbar line.
- In a String Table, only the first of two keys is shown when they differ only in upper and lower case.

### A Column Is Missing

- It is hidden. Choose **Columns > Show All**, or click its name in the **Columns** menu.
- In tables of assets, Blueprints, and actors, not every property is a column at first. Choose **Columns > Choose Columns...**.
- It is split into its parts. Open **Columns > Split into Columns** and uncheck it.

### My Filters Are Gone

Search, filters, and sorting end when you open another table. To keep them, [save a view](14_Saved_Views_Favorites_And_Search.md#save-a-view).

### A Saved View Is Not There or Not Complete

- A view is offered for tables with the same row struct or asset class. Other tables need their own view.
- When a message says that columns were not applied, the table does not have these columns any more. Set up the view again and choose **Update with Current View**.
- When a view could not be saved, the file may be read-only. Check out `Config/DataTablePro/SharedViews.json` in source control and save the view again.

### My Teammates Do Not See My View

**My Views** are only for you. Choose **Views > Save as Project View...** and check in the file `Config/DataTablePro/SharedViews.json`. After your teammates have the new file, they choose **Views > Reload View Files**.

### Pinned Columns Scroll Out of View

Pinned columns stand right after the row names, but they scroll with the others. Only the row names always stay in view.

### A Column Border Moves Faster Than the Pointer

This can happen when Windows or the editor is scaled above 100 %. It comes from Unreal Engine. Drag in small steps, or choose **Fit Column to Content** in the menu of the column.

### Rows Cannot Be Moved

The table must show its real order. End the sorting, and clear the search and the filters. Assets, Blueprints, actors, and several tables in one view have no order that you could change. See [Move Rows](17_Row_Operations.md#move-rows-in-the-table-order).

### The Search in Many DataTables Is Not Complete

The **Search** page stops at 10,000 matches. Use a longer text, or choose fewer DataTables. It searches only DataTables. For other tables, use **Search rows...** in **Browse**.

## Compare, Snapshots, and References

### A Text Is Listed as Modified, but It Looks the Same

The two texts use different entries of a String Table or different translation keys. See [Text Columns](05_Diff.md#text-columns-can-show-as-modified-when-the-text-looks-the-same).

### Differences Cannot Be Applied

- A table changed after the comparison. Click **Compare** again.
- The preview shows blocked values. Turn on **Leave out the … blocked values**, or cancel and remove the check marks of these lines.
- Rows will be removed. Turn on the check box in the preview that confirms this.
- A snapshot never changes. Use **Apply n to B...** to bring its values into the table.
- The two tables use different row structs. Then only columns with the same name and type can be copied, and no rows can be added.

### A Snapshot Cannot Be Opened

- A newer version of Unreal Engine or DataTable Pro wrote it.
- It belongs to another table.
- The file is damaged.

Snapshots are files on your computer. They are not part of source control. See [Where Snapshots Are Stored](18_Snapshots_And_Three_Way_Merge.md#where-snapshots-are-stored).

### Two People Changed the Same Table

Use a [Three-Way Merge](18_Snapshots_And_Three_Way_Merge.md#three-way-merge). It needs a snapshot from before both of you made changes.

### A Reference Is Not Listed

The search looks at saved assets. It cannot find rows that C++ code or config files name, or names that are put together while the game runs. See [What the Scan Cannot Find](16_References.md#what-the-scan-cannot-find).

### Something Still Uses the Old Row Name

A renaming updates only row handles in DataTables, and only when you searched for references first. Change Blueprints, other assets, and code yourself. See [Rename Rows](17_Row_Operations.md#rename-rows).

## Export and Source Control

### A File Was Not Written

- It is open in another program, such as Excel. Close it there.
- **Batch Export** says *Differs from the file*. Turn on **Replace existing files that differ** and click **Export** again.
- **Batch Export** says *Read-only, skipped*. Check out the file in source control, and click **Check** again.
- **Batch Export** shows a new list instead of writing. A table or a file changed after the check. Look at the list and click **Export** again.
- The table is too large for an Excel worksheet. Export it as CSV or JSON.

### Calculated Columns Are Not in the File

Calculated columns are only shown. To export the results, write them into a normal column first, for example with `=Damage/Cooldown` and **Ctrl+Enter**.

### The Source Control State Is Not Known

- *not connected*: connect Unreal with your source control first.
- *state not known yet*: choose **Transfer > Refresh Status**, then open the menu again.
- **Check Out...** is off when nothing can be checked out, for example because the files are checked out already, or because your source control does not use check-outs.

## Updating the Plugin

### UPG-1: Build Errors After Updating a Copy in the Project Plugins Folder

**Applies to:** a copy of DataTable Pro in the `Plugins` folder of your project. An installation into the engine with Fab is not affected.

**Symptom:** the project does not compile or link after the update. For example, `EditorValidatorBase.h` is not found, or `FJsonValue` symbols are unresolved.

**Cause:** Unreal Engine uses old build data of the previous version. This data is in the old plugin folder and in the `Intermediate` folder of the project. Extracted files keep their dates, so the build tools do not notice the change.

**Solution:**

1. Close the Unreal Editor.
2. Delete the old `DataTablePro` folder in the `Plugins` folder of the project.
3. Copy the new version into the `Plugins` folder.
4. Delete the `Intermediate` folder of the project, beside the `.uproject` file. It contains only generated data. Do not delete `Content`, `Config`, `Source`, or `Saved`.
5. Build the project again and open it.

## General Questions

**Which engine versions and platforms are supported?**
Unreal Engine 5.6, 5.7, 5.8, and 5.9 on Win64, Mac, and Linux. There is one package for each engine version.

**Does anything of DataTable Pro go into my game?**
None of its code or assets. It is an editor-only plugin. Unreal can copy its two settings files into the package; see [Settings Files in a Packaged Game](07_Settings.md#settings-files-in-a-packaged-game).

**What happens to my data when I remove the plugin?**
Nothing. Your data is in normal Unreal assets that work without DataTable Pro.

**Is anything saved automatically?**
No. Nothing is saved until you save. One exception comes from Unreal: when you rename an asset, the assets that use it may be saved with it.

**Can I create a new DataTable with DataTable Pro?**
No. Create the DataTable in the Content Browser and open it then. Data Assets and Blueprints can be created in DataTable Pro.

**Does a table stay connected with a Google Sheets document?**
No. The document is read when you import it, and it is never changed. To import it again with one click, use an [import profile](19_Import_Profiles_Batch_Export_And_Source_Control.md#import-profiles).

**Does DataTable Pro need the internet?**
Only to import from a link.

**Does a check repair my data?**
No. It only shows what is wrong.

**What changed for users of version 1.3?**
See [Upgrading from 1.3](01_Installation.md#upgrading-from-13).

## Still Not Working?

Write to us on [Discord](https://discord.gg/vgpmnN6nCR) or by [email](mailto:Tom.Hanke.Official@web.de). Please tell us:

- the version of DataTable Pro Editor and of Unreal Engine, and your operating system
- the kind of table: DataTable, Data Assets, Blueprints, actors, or String Table
- the steps that lead to the problem
- the text of the message, or a screenshot of the panel or the preview
- for a check: the exported report, or the log and the exit code of the command line
- whether it still happens after you restarted the editor

Previous: [Changelog](08_Changelog.md) · [Documentation Index](INDEX.md)
