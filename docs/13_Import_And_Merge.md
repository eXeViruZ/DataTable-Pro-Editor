# Import and Merge

An import brings rows from an Excel workbook, a text file, the clipboard, or a link into the table that is open in **Browse**. Rows are matched by name and columns by name. Values are updated and new rows can be added. An import never removes or renames a row.

You always see a preview first. The import is one Undo step.

## What You Can Import

| Source | Details |
|---|---|
| Excel workbook | `.xlsx`, `.xlsm` |
| CSV | `.csv`, with commas between the columns, saved as UTF-8 |
| Text with tabs | `.tsv`, `.txt`, saved as UTF-8 |
| JSON | `.json`, the format that Unreal writes when it exports a DataTable |
| Clipboard | Cells copied from a spreadsheet together with their headings, or CSV or JSON text |
| Link | A shared Google Sheets document, or one of the files above on the web |

## Import a File

1. Open the table in **Browse**.
2. Click **Import...** and choose the file. Or drop one file from your file explorer onto the table.
3. Choose the [options](#options) and click **Preview...**.
4. Check the preview and click **Import (n)**.
5. Press **Ctrl+S** to save.

The file can stay open in Excel. Save it there first, because DataTable Pro reads what is on the disk.

## What the File Must Look Like

The first line has the names of the columns. One column has the names of the rows:

| RowName | Damage | Stats.Speed | DisplayName |
|---|---|---|---|
| Sword | 25 | 1.2 | Iron Sword |
| Axe | 40 | 0.8 | Battle Axe |

The easiest way to get such a file is to [export the table](06_Export.md#export-the-table), change it, and import it again.

### Row Names

The column with the row names is called `RowName`, `Row Name`, `Name`, or `---`. Its place does not matter. If no column has one of these names, the first column is used when it holds names of rows that the table has.

| Table | A row name is |
|---|---|
| DataTable | The name of the row |
| Data Assets, other assets, Blueprints | The name or the path of the asset. A name that several assets have does not work; use the path then |
| Level | The path of the actor. Export the table first; the file has the paths |
| String Table | The key |

### Columns

- A heading can be the name of the column (`Damage`), a member of a struct (`Stats.Damage`), or the title that the table shows, with or without the unit.
- Upper and lower case, spaces, `_`, and `-` do not matter. Neither does the order.
- Columns that the table does not have are listed in the preview and left out.
- Columns that the file does not have keep their values.

### Numbers and Other Values

Numbers in the format of another region, for example `0,9` or `2.600,50`, are understood, and so are words such as `WAHR` and `FALSCH`. The preview shows how each one was read. See [Numbers From Another Region](11_Spreadsheet_Editing.md#numbers-from-another-region).

Excel files are the safest choice: they keep every number exactly, whatever region is set on your computer.

## Options

| Option | What it does |
|---|---|
| **Worksheet** | Which worksheet of the workbook to import. Shown when there are several. One that is named like the table is chosen first |
| **Update existing rows (rows matched by name)** | Rows that the table has already get the new values |
| **Add rows that do not exist yet** | New names become new rows. They start with the default values |
| **Skip empty cells (keep the current values)** | An empty cell of the file leaves the value as it is. When this is off, an empty cell empties a text, and is refused for a number |
| **Create an asset for every row without one** | Only for assets and Blueprints. See [Create Data Assets From Rows](#create-data-assets-from-rows) |

Some tables cannot get new rows by an import: the actors of a level, several tables in one view, and assets that need a source file, such as meshes. Rows of the file that they do not have are listed and left out.

## The Preview

The preview shows every value with its current value, its new value, and a status, as in [The Typed Preview](11_Spreadsheet_Editing.md#the-typed-preview). New rows have the status **Will add row**.

- **Not imported** lists what is in the file but will not be written, for example a column that the table does not have. Check the box below to say that this is fine.
- **Blocked** values do not fit, for example a text in a number column. Turn on **Leave out the … blocked values** to import everything else, or cancel and correct the file.

If the table changes while the preview is open, nothing is written. Start the import again.

## Import From the Clipboard

1. Copy the cells in Excel or Google Sheets, together with the line of headings.
2. Choose **Transfer > Import from Clipboard...**.
3. Continue as with a file.

**Ctrl+V** is faster and does nearly the same: a copied table with row names opens the preview at once, with empty cells skipped. See [Paste From a Spreadsheet](11_Spreadsheet_Editing.md#paste-from-a-spreadsheet).

## Import From a Link

To import a Google Sheets document:

1. In Google Sheets, choose **Share** and set **General access** to **Anyone with the link**.
2. Copy the address from the browser, or choose **Share > Copy link**.
3. In DataTable Pro, choose **Transfer > Import from Link...**. A copied link is filled in already.
4. Confirm, and continue as with a file.

When the link points to a certain worksheet, this one is imported. Otherwise you choose the worksheet in the options.

You can also use the address of an Excel, CSV, TSV, or JSON file on the web. The address must start with `https://` and must open without a sign-in. The file can have up to 64 MB.

- Data only goes in one direction: DataTable Pro reads the document and never changes it.
- The document is read when you import it. Later changes do not arrive by themselves; import it again.
- To import the same link again with one click, save it in an [import profile](19_Import_Profiles_Batch_Export_And_Source_Control.md#import-profiles).

## Create Data Assets From Rows

DataTable Pro can create one Data Asset for every row, either of a file or of a table that you have already.

**From a file, the clipboard, or a link:**

1. Open the Data Asset class in **Browse**. It needs at least one asset to be in the list.
2. Start the import.
3. Turn on **Create an asset for every row without one**.
4. Choose where and what to create:

| Field | Meaning |
|---|---|
| **Class** | The class of the new assets |
| **Folder** | The content folder, for example `/Game/Items`. It is created if it does not exist. A row whose name is a complete path goes there instead |
| **Prefix** | Text in front of the row name. With `DA_`, the row `Sword` becomes the asset `DA_Sword`. The same prefix also finds this asset when you import again |

5. Click **Preview...**, check the values, and click **Import (n)**.

**From the rows of a table:**

1. Select the rows.
2. Choose **Rows > Create Data Assets from Rows** and choose the class. It does not need to have assets yet.
3. The table of this class opens with the options. Continue with step 4 above.

Values are matched by the names of the columns, so a column `Damage` fills the property `Damage`. You can do this again later: assets that exist are updated.

The new assets are created before the preview opens, and **Cancel** there removes them again. After the import, **Ctrl+Z** brings back values, but it does not delete the new assets. They are not saved until you save them.

For a table of Blueprints, the same option creates Blueprints.

## When a File Is Refused

DataTable Pro says what is wrong: in a message with the title **Import not possible**, in red at the top of the options, or in the preview after **Apply is disabled**. Nothing is imported. For the messages and what to do, see [A File or Link Cannot Be Imported](09_Troubleshooting_And_FAQ.md#a-file-or-link-cannot-be-imported).

## Good to Know

- To import the same file again and again with the same settings, use an [import profile](19_Import_Profiles_Batch_Export_And_Source_Control.md#import-profiles). A profile can also rename and ignore columns.
- A row name or a column that is in the file twice stops the import, because it is not clear which one counts.
- Whole numbers are imported with all their digits.
- A text that shows an entry of a String Table is not overwritten. See [Localized Text Is Protected](03_RowEditor.md#localized-text-is-protected).
- A composite DataTable cannot be imported into. Import into its parent tables.
- An import adds rows to a table that exists. It does not create a new DataTable or String Table.

Previous: [Saved Views, Saved Sheets, Favorites, and Search](14_Saved_Views_Favorites_And_Search.md) · [Documentation Index](INDEX.md) · Next: [Exports, Reports, and Clipboard Data](06_Export.md)
