# Validation and Data Quality Center

DataTable Pro finds problems in your data: broken references, numbers out of range, missing values, duplicate keys, and more. It checks DataTables, Data Assets, Blueprints, String Tables, and the actors of a level.

You can check in three places:

- on the **Quality** page of DataTable Pro
- in Unreal's own Data Validation
- on the command line, for example on a build server

All three use the same rules. A check only reads. It never changes or repairs data.

## Check a Table

1. Open the table in **Browse** and click **Validate**. The **Quality** page opens and checks the table.
2. Double-click a finding, or select it and press **Enter**. **Browse** opens the table and goes to the cell.
3. Correct the value.
4. Go back to the **Quality** page and click **Recheck**.

## Marks in the Table

After the first check, the table itself shows what is wrong:

- A cell with a problem has a colored mark: red for an error, yellow for a warning, blue for an info.
- Its tooltip says what is wrong. When you click the cell, the line below the table says it too.
- A problem with the name of a row marks the name.
- The marks follow your changes. When the value is right, the mark goes away. When you enter a wrong one, a mark appears.
- Every table that you open after the check is marked too.

**Mark in table** on the **Quality** page turns the marks off and on. After you closed and opened DataTable Pro again, the marks come back with the next check.

Tables with more than 10,000 rows and the values of a running game are not marked. For large tables, use the list on the **Quality** page.

## What Is Checked

### Built-in Checks

These checks need no setup:

| Check | Finds | Severity |
|---|---|---|
| **Finite numbers** | Numbers that are infinite or not a number (NaN) | Error |
| **Valid enum values** | Values that do not exist in the enum | Error |
| **Asset references** | Soft references to assets that do not exist | Warning |
| **Row references** | Row handles whose row does not exist, or that name a row but no DataTable | Warning |
| **Gameplay tags** | Gameplay Tags that the project does not have | Warning |

You can change the severity of the last three with **Broken Reference Severity** in the settings.

The built-in checks look into structs and lists. They do not look into maps, sets, Instanced Structs, the components of Blueprints and actors, and objects inside assets. An empty reference is not a finding. When a value must be set, add a rule of the kind **Required (not empty)**.

### Your Own Rules

You define your own rules in the project settings, for example "Damage is between 0 and 100" or "every item has a name". See [Project Settings: DataTable Pro Validation](#project-settings-datatable-pro-validation).

## The Quality Page

### Choose What to Check

| Entry in **Check:** | What is checked |
|---|---|
| **Selected table** | The table that **Browse** shows |
| **Everything in the list** | All entries that the list on the left shows now. The search field of the list narrows it. The actors of a level are not included: open their table and use **Selected table** |
| **All DataTables in the project** | Every DataTable |
| **All Data Assets in the project** | Every Data Asset, and the assets and Blueprints that a validation profile is for |
| **All String Tables in the project** | Every String Table |
| **All DataTables, Data Assets and String Tables** | All of the above |

**Built-in checks** turns the built-in checks off and on for the next check.

Click **Validate** to start. When 500 or more assets have to be loaded for the check, DataTable Pro asks first. **Cancel** stops the check. The results so far stay in the list and are marked as incomplete.

### Read the Results

| Column | Content |
|---|---|
| **Severity** | **Error**, **Warning**, **Info**, or **Not validated** |
| **Table** | The table, or the class of the asset |
| **Row** | The row, the asset, or the key |
| **Column** | The column. For a value inside a struct or a list, the complete path, for example `Drops[2].Weight` |
| **Rule** | The check or rule that found it |
| **Message** | What is wrong |
| **Value** | The current value |

- The buttons **Errors**, **Warnings**, **Info**, and **Not validated** show and hide findings.
- The filter field finds text in all columns.
- When data or rules change after the check, the page says *Out of date*. Click **Recheck** to run the same check again.

**Not validated** means that a table or asset could not be checked. The message says why, for example because the file is damaged. It is never counted as passed.

### Save a Report

Click **Export Report** and choose **JSON (.json)**, **CSV (.csv)**, or **Markdown (.md)**. The report has all findings, not only the ones that the filter shows. See [Validation Reports](06_Export.md#validation-reports).

## Project Settings: DataTable Pro Validation

Open **Edit > Project Settings > Plugins > DataTable Pro Validation**, or click the gear icon on the **Quality** page.

The settings are stored in `Config/DefaultDataTableProValidation.ini`. Add this file to source control, and the whole team uses the same rules. Everybody needs version 2.0 for rules about assets and String Tables; see [Upgrading from 1.3](01_Installation.md#upgrading-from-13).

### General Settings

| Setting | Default | Meaning |
|---|---|---|
| **Built-in Checks** | On | Run the built-in checks |
| **Broken Reference Severity** | Warning | How serious broken references and unknown Gameplay Tags are |
| **Run in Data Validation** | On | Use the rules also in Unreal's Data Validation |
| **Include Built-in Checks in Data Validation** | Off | Run the built-in checks there too |
| **Profiles** | Empty | Your rules, grouped in profiles |

### Add a Rule

1. Add an entry to **Profiles** and give it a **Name**.
2. Say what the profile is for. Fill in at least one of these fields:

| Field | The profile is for |
|---|---|
| **Row Struct** | All DataTables with this row struct |
| **Tables** | These DataTables |
| **Asset Class** | All assets of this class and its child classes, for example a Data Asset class. For other classes also the Blueprints made from them, and their actors when you check an open table of the level |
| **String Tables** | These String Tables |
| **All String Tables** | All String Tables of the project |
| **Path Prefixes** | Limits the profile to these content folders, for example `/Game/Data`. When all other fields are empty, the profile is for all DataTables in these folders |

3. Add an entry to **Rules** and choose its **Kind**. The settings show the fields that this kind needs.
4. Enter the **Column**. Use the name of the property in the struct or class, for example `MaxHealth`, not the title with spaces or units that the table shows. The first line of a [CSV export](06_Export.md#export-the-table) has all names.
5. Go to the **Quality** page and click **Validate**.

Several profiles can be for the same table. All their rules are checked.

### Rule Kinds

| Kind | The rule is met when | Fields |
|---|---|---|
| **Required (not empty)** | The value is set. For texts, names, references, row handles, lists, sets, maps, and Gameplay Tags | **Column** |
| **Numeric Range** | The number is between **Min** and **Max**. Leave one of them empty for no limit | **Column**, **Min**, **Max** |
| **Text Length** | The number of characters is between **Min** and **Max** | **Column**, **Min**, **Max** |
| **Text Pattern** | The text fits the **Pattern** | **Column**, **Pattern**, **Regular Expression** |
| **Allowed Values** | The value is one of the list | **Column**, **Allowed Values** |
| **Unique Values** | No two rows have the same value. With **Additional Key Columns**, no two rows have the same combination. Empty values are ignored | **Column**, **Additional Key Columns** |
| **Compare Columns** | The comparison of two columns of the same row is true, for example `MinDamage <= MaxDamage` | **Column**, **Compare Op**, **Other Column** |
| **Row Reference Exists** | The row exists in the **Referenced Table**. A row handle uses its own DataTable | **Column**, **Referenced Table** |
| **Asset Reference Exists** | The asset exists | **Column** |
| **Element Count** | The number of elements of a list, set, or map is between **Min** and **Max** | **Column**, **Min**, **Max** |
| **Row Name Pattern** | The name of the row, the asset, or the key fits the **Pattern** | **Pattern**, **Regular Expression** |

**Unique Values** compares assets with each other on the **Quality** page and on the command line. Unreal's own Data Validation looks at one asset at a time and cannot compare them.

Every rule also has these fields:

| Field | Meaning |
|---|---|
| **Enabled** | Turns the rule off and on |
| **Name** | The name in the results. When it is empty, DataTable Pro makes one, for example *Numeric Range: Damage* |
| **Severity** | **Info**, **Warning**, or **Error** |
| **Case Sensitive** | Whether upper and lower case matter when texts are compared |
| **Message** | Your own message for the results |

### Numbers in Rules

Write limits with a decimal point: `0.5`, not `0,5`. A limit with a comma is reported as a rule error.

### Patterns

The pattern must fit the whole text.

- Without **Regular Expression**, `*` stands for any text and `?` for one character. `T_*` fits `T_Sword`, but not `MyT_Sword`.
- With **Regular Expression**, `Item_[0-9]+` fits `Item_12`, but not `Item_12_Old`. For text before or after, add `.*`.

### Columns Inside Structs and Lists

| Column | Meaning |
|---|---|
| `Damage` | The column `Damage` |
| `Stats.Damage` | The member `Damage` of the struct `Stats` |
| `Values[]` | Every element of the list `Values` |
| `Drops[].Weight` | The member `Weight` of every element of the list `Drops` |

`[]` cannot be used for **Unique Values**, **Compare Columns**, or conditions.

In a profile for assets, Blueprints, or actors, a column is a property of the object itself. Properties of its components cannot be checked with a rule.

The columns of a String Table are `SourceString`, `DevNotes` (Unreal Engine 5.8 and later), and the names of its metadata.

### Conditions

A rule can apply to some rows only. Choose a **Condition Op** and enter the **Condition Column** and, where it is needed, the **Condition Value**.

Example: legendary items must have at least one drop.

| Field | Value |
|---|---|
| **Kind** | **Element Count** |
| **Column** | `Drops` |
| **Min** | `1` |
| **Condition Op** | **Condition Column equals Condition Value** |
| **Condition Column** | `Rarity` |
| **Condition Value** | `Legendary` |

### Example Profile

| Field | Value |
|---|---|
| **Name** | `Items` |
| **Row Struct** | `/Script/MyGame.ItemRow` |
| Rule 1 | **Required (not empty)**, Column `DisplayName` |
| Rule 2 | **Numeric Range**, Column `Stats.Damage`, Min `0`, Max `100` |
| Rule 3 | **Compare Columns**, Column `MinDamage`, Compare Op `<=`, Other Column `MaxDamage` |
| Rule 4 | **Row Reference Exists**, Column `UpgradeTo`, Referenced Table `DT_Items` |
| Rule 5 | **Row Name Pattern**, Pattern `Item_*`, Severity **Warning** |

### Rule Configuration Errors

A rule that cannot work is never skipped in silence. It is listed as an error that starts with *Rule configuration:* and says what to correct. Common reasons:

- The column does not exist. Check the spelling and use the property name.
- The kind does not fit the column, for example **Numeric Range** for a text.
- **Required (not empty)** is used for a number, a check box, or an enum. These are never empty. Use **Numeric Range** or **Allowed Values**.
- **Min** and **Max** are both empty, are not numbers, or are in the wrong order.
- The **Asset Class** or the **Referenced Table** does not exist any more.

## Unreal Engine Data Validation

When **Run in Data Validation** is on, your rules are also checked whenever Unreal validates an asset, for example when you validate assets in the Content Browser or save them.

- An error makes the asset fail. A warning is shown as a warning. An info is not shown there.
- The messages start with *DataTable Pro:*. For one asset, up to 50 are listed. The **Quality** page has them all.
- An asset is checked when a profile is for it. DataTables are also checked when **Include Built-in Checks in Data Validation** is on.

## Command Line and CI: DTPValidate

The same check runs without the editor window, for example on a build server. It uses the rules of the project. DataTable Pro must be enabled in the project.

```text
UnrealEditor-Cmd.exe <Project.uproject> -run=DTPValidate [-Paths=/Game/Data]
    [-Types=DataTables,DataAssets,StringTables|All]
    [-Tables=/Game/A.A,/Game/B.B] [-Assets=/Game/C.C]
    [-Profile=Name] [-NoBuiltIn]
    [-Report=file.json,file.csv,file.md] [-FailOn=Error|Warning|Info|Never]
```

### Switches

| Switch | Meaning | When it is missing |
|---|---|---|
| `-Paths=` | Checks these content folders with their subfolders | `/Game`, unless you name single tables or assets |
| `-Types=` | What to check in the folders: `DataTables`, `DataAssets`, `StringTables`, or `All` | All DataTables, and the assets and String Tables that a profile is for |
| `-Tables=` | Checks these DataTables or String Tables | |
| `-Assets=` | Checks these assets | |
| `-Profile=` | Uses only the profile with this name | All profiles |
| `-NoBuiltIn` | Leaves out the built-in checks | The project setting decides |
| `-Report=` | Writes reports. The ending chooses the format: `.json`, `.csv`, or `.md`. A relative path starts at the project folder | No report |
| `-FailOn=` | The lowest severity that makes the run fail: `Error`, `Warning`, `Info`, or `Never` | `Error` |
| `-help` | Shows the switches | |

Separate several values with commas, without a space after the comma. Write the value directly after `=`. A switch that does not exist, or that is there twice, stops the check with exit code 2.

### Exit Codes

| Code | Meaning | What to do |
|---|---|---|
| 0 | Passed | |
| 1 | There are findings with the severity of `-FailOn` or higher | Correct the data. The log and the report list the findings |
| 2 | The command or a rule is wrong, so the check does not count | Read the message in the log. Common reasons are a wrong switch, a content folder that does not exist, a profile name that does not exist or that is for nothing that was checked, nothing to check, a report that could not be written, or a [rule that cannot work](#rule-configuration-errors) |
| 3 | A table or asset could not be loaded or read | Look for *Not validated* in the log. Repair or remove the file |

Codes 2 and 3 are returned whatever `-FailOn` says.

### Examples

PowerShell:

```powershell
& "C:\Program Files\Epic Games\UE_5.8\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" `
    "D:\Projects\MyGame\MyGame.uproject" `
    -run=DTPValidate `
    -Paths=/Game/Data `
    -Types=All `
    "-Report=Saved/DataCheck.json,Saved/DataCheck.md"
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
```

Command Prompt:

```bat
"C:\Program Files\Epic Games\UE_5.8\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" "D:\Projects\MyGame\MyGame.uproject" -run=DTPValidate -Paths=/Game/Data -Report=Saved/DataCheck.json -FailOn=Warning
echo Exit code: %ERRORLEVEL%
```

Use the paths of your engine and project. Git Bash changes values that start with `/`. Use another shell there, or set `MSYS_NO_PATHCONV=1` first.

The log lists up to 200 findings, everything that could not be checked, and the result. The report has all findings.

Previous: [Import Profiles, Batch Export, and Source Control](19_Import_Profiles_Batch_Export_And_Source_Control.md) · [Documentation Index](INDEX.md) · Next: [Compare Tables](05_Diff.md)
