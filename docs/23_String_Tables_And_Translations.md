# String Tables and Translations

DataTable Pro opens a String Table as a table: one row per key, with the text, the notes, and the metadata as columns. It can also show the translations of your texts beside the source text.

## Open a String Table

1. Click **String Tables** above the list on the left.
2. Click a String Table.

| Column | Shows |
|---|---|
| **Key** | The key of the entry |
| **Source String** | The text |
| **Developer Notes** | The notes for translators, in Unreal Engine 5.8 and later |
| One column per metadata id | The metadata of the entries, for example a comment |

To edit several String Tables together, see [Several Tables in One View](02_Browse.md#several-tables-in-one-view).

## Edit Texts and Keys

- Edit the texts as in every other table. To edit a text with line breaks, click the pen that appears in the cell while the pointer is on the row.
- **Add Row** (**Ctrl+N**) adds a key. Type its name.
- **Ctrl+D** duplicates the selected entries, and **Ctrl** and **-** deletes them.
- **Ctrl+S** saves the String Table.

All of these are Undo steps.

### Keys That Are in Use

A text that uses a key loses its content when the key is renamed or deleted. DataTable Pro checks which saved assets use a key:

- You cannot rename a used key in its cell. Select the row, right-click, and choose **Rename Rows...**. The window lists the uses first, so you can decide. A renamed key counts as a new text: its translations have to be made again, and the window says how many there are.
- When you delete a used key, a message says how many assets use it and asks first. Their texts show *MISSING STRING TABLE ENTRY* after the deletion.

To see all uses of a key, right-click its row and choose **Find References to Row**. See [References](16_References.md).

### Keys That Differ Only in Case

Unreal tells `Start` and `start` apart, but the rows of a table do not. When a String Table has two such keys, only the first is shown. The other one is kept when you save.

## Metadata

To add a metadata column, for example a comment or a maximum length for translators:

1. Open **Metadata** in the toolbar.
2. Type a name under **Add a metadata column** and press **Enter**. The column appears at once.
3. Enter a value. The column is stored in the String Table with its first value.

To remove one, open **Metadata** and choose it under **Remove with all values**. This is one Undo step.

## Import and Export Texts

Export a String Table to Excel, CSV, TSV, or JSON, change the texts there, and import the file again. The rows are matched by key. See [Import and Merge](13_Import_And_Merge.md). The CSV file that Unreal's own String Table editor exports can be imported too.

## Show Translations

1. Open the menu of a text column with the arrow in its title and choose **Show Languages as Columns**. The source strings of a String Table have this entry, and so have the Text columns of every other table.
2. The source text moves into a column that ends in *[Source]*, and every language gets a column of its own, for example *[de]*. You can still edit the source text there.

The entry is only there when the project has compiled translations. To hide the languages again, choose **Collapse '…' into One Column** in the same menu.

The translations are read from the files that Unreal's **Localization Dashboard** compiles. They are only shown here. To change a translation, use the Localization Dashboard and compile the texts again; the columns then show the new files.

| The cell shows | Meaning |
|---|---|
| A text | The translation |
| *(same as source)* and the text | The translation is the same as the source text. Unreal also writes this when a translation is missing |
| *(outdated)* and the text | The source text was changed after it was translated. The game ignores this translation until it is updated |
| Nothing | There is no translation for this text |

To list what still has to be translated, open the filter of a language column and use *contains* with `(same as source)` or `(outdated)`. See [Column Filters](10_Filters_Bulk_Edit_And_Statistics.md#column-filters).

## Texts That Come From a String Table

A Text cell of a DataTable, a Data Asset, or a Blueprint can show an entry of a String Table. Such a cell cannot be overwritten, because the text would lose its connection to the String Table and its translations. Change the text in the String Table, or choose another entry in **Details**. See [Localized Text Is Protected](03_RowEditor.md#localized-text-is-protected).

Previous: [Level and Running Game](22_Level_And_Running_Game.md) · [Documentation Index](INDEX.md) · Next: [Editing Values and Rows](03_RowEditor.md)
