# Validation and Data Quality Center

Version 1.3.0 checks DataTables for data problems: missing values, numbers out of range, duplicate keys, broken row and asset references, and more. You describe the rules once in Project Settings, and DataTable Pro applies them in three places:

- the **Quality** tab of the DataTable Pro panel (the **Data Quality Center**)
- Unreal Engine's own Data Validation, for example when assets are validated in the editor
- the `DTPValidate` commandlet for build scripts and continuous integration (CI)

All three use the same rules and produce the same findings for the same data.

## Validation Never Changes Data

- Validation only reads DataTables. It never edits, transacts, marks dirty, or saves a table.
- There is no automatic repair. Every finding is a hint for you to fix the data yourself, for example by jumping to the cell from the Quality tab.
- Rules are declarative settings. They cannot contain scripts or code.
- Tables that are not loaded yet are loaded for reading only.
- For the same data and the same settings, the results and reports are identical from run to run.

## What Is Checked

| Source | Setup | Checks |
|---|---|---|
| Built-in checks | None (can be turned off) | Broken row handles and asset references, non-finite numbers, invalid enum values, unknown gameplay tags |
| Validation profiles | Project Settings | Your own rules per row struct, per table, or per content folder |

### Built-in Checks

| Check (shown as rule name) | Finds | Severity |
|---|---|---|
| **Finite numbers** | Float or Double values that are NaN or infinity | Error |
| **Valid enum values** | Enum values that are not a value of the enum | Error |
| **Row references** | DataTableRowHandle values that name a row which does not exist in their DataTable, or that name a row but no DataTable | **Broken Reference Severity** (default Warning) |
| **Asset references** | Soft object, soft class, and soft path references to assets that do not exist | **Broken Reference Severity** (default Warning) |
| **Gameplay tags** | Gameplay tags that are not registered in the project | **Broken Reference Severity** (default Warning) |

Built-in checks also look inside struct columns and arrays. Empty references are not reported by the built-in checks; use a **Required (not empty)** rule for values that must be set.

## Project Settings: DataTable Pro Validation

Open **Edit > Project Settings > Plugins > DataTable Pro Validation**, or select the settings icon in the **Quality** tab.

The settings are saved in `Config/DefaultDataTableProValidation.ini`, so the whole team shares them through source control.

### General Settings

| Setting | Default | Description |
|---|---|---|
| **Built-in Checks** | On | Run the built-in checks that need no configuration |
| **Broken Reference Severity** | Warning | Severity of broken row handles, missing assets, and unregistered gameplay tags (Info, Warning, or Error) |
| **Run in Data Validation** | On | Run the profile rules when Unreal Engine validates a DataTable. Errors fail the asset. See [Unreal Engine Data Validation](#unreal-engine-data-validation) |
| **Include Built-in Checks in Data Validation** | Off | Also report the built-in checks to Unreal Engine's Data Validation |
| **Profiles** | Empty | Your validation profiles |

### Validation Profiles

A profile is a named set of rules. Add a profile to **Profiles** and fill in:

| Field | Description |
|---|---|
| **Name** | Shown in results and reports as the source of a finding, and used by the `-Profile` switch of the commandlet |
| **Enabled** | Disabled profiles are skipped |
| **Row Struct** | The profile applies to every DataTable that uses this row struct. Choose it from the list, which offers C++ row structs and user-defined struct assets, for example `/Script/MyGame.ItemRow`. The short struct name is accepted as well |
| **Tables** | The profile also applies to these DataTables, whatever their row struct |
| **Path Prefixes** | Optional content folders, for example `/Game/Data`. When set, the profile applies only to DataTables under one of these folders. A profile with only path prefixes (no row struct and no tables) applies to every DataTable under them |
| **Rules** | The rules of this profile |

Several profiles can apply to the same DataTable. Their findings are listed together, each with its profile name.

### Rule Fields

Every rule has these fields. The editor shows only the fields that the selected **Kind** uses.

| Field | Description |
|---|---|
| **Enabled** | Disabled rules are skipped |
| **Name** | Shown in results and reports. Leave it empty for a generated name such as `Numeric Range: Damage` |
| **Kind** | What the rule checks. See [Rule Kinds](#rule-kinds) |
| **Severity** | **Info**, **Warning**, or **Error** (default **Error**) |
| **Column** | The column path to check. See [Column Paths](#column-paths). Not used by **Row Name Pattern** |
| **Case Sensitive** | Text Pattern, Row Name Pattern, Allowed Values, Unique Values, Compare Columns (text values), and conditions compare text case-sensitively when set (default on) |
| **Message** | Optional message shown instead of the generated one |
| **Condition Op**, **Condition Column**, **Condition Value** | Optional row condition. See [Conditions](#conditions) |

Kind-specific fields: **Additional Key Columns**, **Min**, **Max**, **Pattern**, **Regular Expression**, **Allowed Values**, **Compare Op**, **Other Column**, and **Referenced Table**, as listed below.

### Rule Kinds

| Kind | Checks | Fields | Columns |
|---|---|---|---|
| **Required (not empty)** | The value is set: String, Name, and Text are not empty; object, soft object, class, and soft class references are set; DataTableRowHandle values name a table and a row; arrays, sets, maps, and Gameplay Tag Containers have at least one element; Gameplay Tags are valid | Column | String, Name, Text, references, soft paths, DataTableRowHandle, arrays, sets, maps, Gameplay Tag, Gameplay Tag Container |
| **Numeric Range** | The number is between **Min** and **Max** (inclusive). Leave **Min** or **Max** empty for no limit | Column, Min, Max | Integer, Float, and Double columns |
| **Text Length** | The number of characters of the displayed text is between **Min** and **Max** (inclusive) | Column, Min, Max (whole numbers of zero or more) | Any column (its displayed text) |
| **Text Pattern** | The displayed text matches **Pattern**: wildcards `*` and `?`, or a regular expression when **Regular Expression** is set | Column, Pattern, Regular Expression, Case Sensitive | Any column |
| **Allowed Values** | The displayed text is one of **Allowed Values**. Enum columns accept the internal name or the display name | Column, Allowed Values, Case Sensitive | Any column |
| **Unique Values** | No two rows have the same value in **Column**, or the same combination of **Column** and **Additional Key Columns** (composite key). Empty values are ignored. Each repeated value is reported with the row that used it first | Column, Additional Key Columns, Case Sensitive | Any column |
| **Compare Columns** | **Column** compared with **Other Column** of the same row using **Compare Op** (`=`, `!=`, `<`, `<=`, `>`, `>=`), for example `MinDamage <= MaxDamage`. Numbers are compared as numbers, everything else as text | Column, Compare Op, Other Column, Case Sensitive | Any column |
| **Row Reference Exists** | The row named in a Name or String column, or by a DataTableRowHandle, exists in **Referenced Table**. A row handle uses its own DataTable; **Referenced Table** is optional for row handle columns. Empty names are not reported; use **Required (not empty)** for that | Column, Referenced Table | Name, String, DataTableRowHandle |
| **Asset Reference Exists** | A set soft reference points to an asset that exists. Empty references are not reported | Column | Object, soft object, class, and soft class references, Soft Object Path, Soft Class Path |
| **Element Count** | The number of elements is between **Min** and **Max** (inclusive) | Column, Min, Max (whole numbers of zero or more) | Arrays, sets, maps |
| **Row Name Pattern** | The row name matches **Pattern** (wildcards or regular expression). **Column** is not used | Pattern, Regular Expression, Case Sensitive | Row name |

The displayed text is the value as DataTable Pro shows it in Browse.

### Conditions

A condition limits a rule to the rows where it holds. Set **Condition Op**:

| Condition Op | The rule is checked only for rows where |
|---|---|
| **Always (no condition)** | Every row (default) |
| **Condition Column equals Condition Value** | The displayed text of **Condition Column** equals **Condition Value** |
| **Condition Column does not equal Condition Value** | The displayed text of **Condition Column** differs from **Condition Value** |
| **Condition Column is empty** | **Condition Column** is empty |
| **Condition Column is not empty** | **Condition Column** is not empty |

Enum columns match the internal name or the display name. **is empty** and **is not empty** use the same meaning of "empty" as **Required (not empty)** and need a column that can be empty, such as text, a reference, or a container. Numeric, Boolean, enum, and other struct columns are never empty; use **equals** or **does not equal** for them.

Example: **Element Count** on `Drops` with **Min** `1`, **Condition Op** *Condition Column equals Condition Value*, **Condition Column** `Rarity`, **Condition Value** `Legendary` requires at least one drop for legendary rows only.

### Column Paths

**Column**, **Other Column**, **Additional Key Columns**, and **Condition Column** name a column of the row struct, as DataTable Pro shows it. Paths can reach into structs and arrays:

| Path | Meaning |
|---|---|
| `Damage` | The top-level column `Damage` |
| `Stats.Damage` | The member `Damage` of the struct column `Stats` |
| `Values[]` | Every element of the array column `Values` |
| `Drops[].Weight` | The member `Weight` of every element of the array of structs `Drops` |

Findings name the exact element, for example `Drops[2].Weight`, and double-clicking them opens the top-level column (`Drops`) in Browse.

`[]` (every element) is not supported for **Unique Values**, **Compare Columns**, **Additional Key Columns**, or conditions.

### Numbers

- Integer values, including `int64` and `uint64`, are compared exactly. **Min** and **Max** can be whole numbers or decimal numbers (dot as decimal separator).
- A Float column stores single-precision values. Its values are compared at single precision, so a bound of `0.2` equals a stored `0.2`, even though the stored value is not exactly 0.2 in double precision. Double columns are compared at double precision.

### Patterns and Regular Expressions

- Without **Regular Expression**, **Pattern** uses wildcards: `*` matches any text and `?` matches one character. The pattern must match the whole text: `T_*` matches `T_Sword` but not `MyT_Sword`.
- With **Regular Expression**, the expression must also match the **whole** text, not just a part of it. `Item_[0-9]+` matches `Item_12` but not `Item_12_Old`. To allow text before or after, add `.*`, for example `.*Sword.*`.
- An invalid regular expression is reported as a rule configuration error.

### Rule Configuration Errors

A rule that does not fit a table is reported, never skipped silently. Examples: the column does not exist in the row struct, the column type does not suit the rule kind (for example **Numeric Range** on a text column, or **Required (not empty)** on a number), **Min** and **Max** are both empty or not numbers, **Min** is greater than **Max**, the regular expression is invalid, or **Referenced Table** is missing or cannot be loaded.

Such a rule is listed as an **Error** finding without a row: *Rule configuration: ... The rule was not evaluated.* Fix the rule in Project Settings. In the commandlet, a configuration error always ends with exit code 2.

### Example Profile

| Field | Value |
|---|---|
| Name | `Items` |
| Row Struct | `/Script/MyGame.ItemRow` |
| Path Prefixes | `/Game/Data` |
| Rule 1 | **Required (not empty)**, Column `DisplayName`, Severity Error |
| Rule 2 | **Numeric Range**, Column `Stats.Damage`, Min `0`, Max `100` |
| Rule 3 | **Unique Values**, Column `ItemId` |
| Rule 4 | **Compare Columns**, Column `MinDamage`, Compare Op `<=`, Other Column `MaxDamage` |
| Rule 5 | **Row Reference Exists**, Column `UpgradeTo`, Referenced Table `DT_Items` |
| Rule 6 | **Row Name Pattern**, Pattern `Item_[A-Za-z0-9_]+`, Regular Expression on, Severity Warning |

## Data Quality Center (Quality Tab)

The Data Quality Center is the **Quality** tab of the DataTable Pro panel. It runs the built-in checks and the profiles and lists every finding.

### Validate the Current DataTable

Select **Validate** in the Browse toolbar. The **Quality** tab opens and validates the DataTable that Browse shows.

### Choose the Scope

In the **Quality** tab, choose what to check in **Check:**

| Scope | DataTables checked |
|---|---|
| **Selected DataTable (name)** | The DataTable shown in Browse |
| **DataTables in the list (n)** | The DataTables currently listed in the project browser, after the **Search DataTables...** filter |
| **All DataTables in the project** | Every DataTable under `/Game` (the project's `Content` folder), including tables that the browser search hides |

**Built-in checks** turns the built-in checks on or off for this run. It starts with the value of **Built-in Checks** in Project Settings.

Select **Validate** to start.

### Progress and Cancel

While validation runs, a progress bar shows the current table, for example `3 of 16: DT_Items`. The editor stays usable between tables.

Select **Cancel** to stop after the current table. The results so far are kept and marked as incomplete. Tables that were not checked are listed as **Not validated**.

### Read the Results

The summary line shows how many DataTables were validated, how many rows were checked, the time, and the number of errors, warnings, and infos, or **No findings.**

| Column | Content |
|---|---|
| **Severity** | **Error**, **Warning**, **Info**, or **Not validated**, with an icon |
| **DataTable** | The table name (hover for the full path) |
| **Row** | The row name, empty for table-level findings |
| **Column** | The column path, for example `Drops[2].Weight` |
| **Rule** | The source and the rule, for example `Built-in: Asset references` or `Items: Numeric Range: Damage` |
| **Message** | What is wrong |
| **Value** | The current value (shortened) |

### Filter the Results

- Toggle **Errors (n)**, **Warnings (n)**, **Info (n)**, and **Not validated (n)** to show or hide findings by severity.
- Type into the filter field (**Filter by table, row, column, rule, message or value**) to narrow the list.

Filters change only the list. **Export Report** always saves all findings.

### Jump to the Cell

Double-click a finding, or select it and press **Enter**. Browse opens the DataTable, selects the row, and moves to the column. This also works when the table is hidden by the project browser search.

### Out-of-Date Results and Recheck

The results describe the data at the time of the check. When a checked DataTable changes, an Undo or Redo is made, or the validation settings change, the tab shows a banner such as *Out of date: 'DT_Items' changed after the check. Recheck to update the results.*

Select **Recheck** to run the last check again with the same scope.

### Tables That Could Not Be Validated

A DataTable that cannot be loaded, has no row struct, or was not checked because the run was cancelled is listed as **Not validated** with the reason. Such a table is never reported as passed. The summary states how many DataTables were **NOT validated**.

### Asset Registry Still Scanning

Right after the editor starts, Unreal Engine may still be discovering assets. While it does, validation does not start and a notification asks you to validate again later, so that every DataTable and every reference is known. Wait until the asset discovery has finished, then select **Validate** again.

### Export a Report

Open **Export Report** and choose **JSON (.json)**, **CSV (.csv)**, or **Markdown (.md)**. The default file is `DataTableProValidation.<extension>` in the project's `Saved` folder. A report contains all findings of the last run, not only the filtered ones. See [Exports, Reports, and Clipboard Data](06_Export.md#validation-reports) for the formats.

## Unreal Engine Data Validation

With **Run in Data Validation** on (default), DataTable Pro adds its findings when Unreal Engine's Data Validation checks a DataTable, for example when you validate assets in the editor, when assets are validated on save (if your project does that), or in the engine's `DataValidation` commandlet.

- A DataTable is checked this way when at least one enabled profile applies to it, or when both **Built-in Checks** and **Include Built-in Checks in Data Validation** are on.
- **Error** findings fail the asset. **Warning** findings are reported as warnings. **Info** findings are not reported to Data Validation.
- Messages start with `DataTable Pro:`. Up to 50 findings are listed per asset, followed by a line with the number of further findings.
- A DataTable that cannot be validated fails the asset.

Use the **Quality** tab for the full list with filters and navigation.

## Command Line and CI: DTPValidate

The `DTPValidate` commandlet runs the same validation without opening the editor UI, for example in a build script or on a CI server. It uses the project's validation settings.

### Syntax

```text
UnrealEditor-Cmd.exe <Project.uproject> -run=DTPValidate [-Paths=/Game/Data] [-Tables=/Game/A.A,/Game/B.B] [-Profile=Name] [-NoBuiltIn] [-Report=file.json,file.csv,file.md] [-FailOn=Error|Warning|Info|Never]
```

DataTable Pro Editor must be enabled in the project.

### Switches

| Switch | Meaning | Default |
|---|---|---|
| `-Paths=` | Validate every DataTable under these content folders, including subfolders, for example `-Paths=/Game/Data` | `/Game` when neither `-Paths` nor `-Tables` is given |
| `-Tables=` | Validate these DataTables, for example `-Tables=/Game/Data/DT_Items`. The object name after the dot can be left out | None |
| `-Profile=` | Use only the profile with this name (not case-sensitive) | Every applicable profile |
| `-NoBuiltIn` | Skip the built-in checks | **Built-in Checks** setting |
| `-Report=` | Write one or more reports. The format follows the extension: `.json`, `.csv`, or `.md`. Relative paths are relative to the project folder | No report file |
| `-FailOn=` | The lowest severity that fails the run: `Error`, `Warning`, `Info`, or `Never` | `Error` |
| `-help` | Print the usage and exit with 0 | |

Separate several values with commas or `+`. `-Paths` and `-Tables` can be combined.

### Exit Codes

| Code | Result | Meaning |
|---|---|---|
| 0 | `PASSED` | Every table was validated and no finding reached the `-FailOn` severity |
| 1 | `FAILED` | At least one finding reached the `-FailOn` severity |
| 2 | Usage or rule configuration error | A switch is wrong (unknown `-FailOn` value, report file without `.json`, `.csv`, or `.md`, unknown or disabled `-Profile`, no DataTable matched `-Paths`/`-Tables`, a report could not be written), **or** a rule is configured wrongly and could not be evaluated |
| 3 | `NOT VALIDATED` | At least one DataTable could not be validated |

A wrongly configured rule checked nothing, so exit code 2 wins over every other result, whatever `-FailOn` says. A table that could not be validated (exit code 3) is never a pass either, also with `-FailOn=Never`.

### Example: PowerShell

```powershell
& "C:\Program Files\Epic Games\UE_5.8\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" `
    "D:\Projects\MyGame\MyGame.uproject" `
    -run=DTPValidate `
    -Paths=/Game/Data `
    "-Report=Saved/DataTableProValidation.json,Saved/DataTableProValidation.md" `
    -FailOn=Error
$Code = $LASTEXITCODE
Write-Host "DTPValidate exit code: $Code"
if ($Code -ne 0) { exit $Code }
```

### Example: Command Prompt (cmd)

```bat
"C:\Program Files\Epic Games\UE_5.8\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" "D:\Projects\MyGame\MyGame.uproject" -run=DTPValidate -Paths=/Game/Data -Report=Saved/DataTableProValidation.json -FailOn=Warning
echo DTPValidate exit code: %ERRORLEVEL%
```

Replace the engine and project paths with your own. For Unreal Engine 5.7 or 5.9, use the `UnrealEditor-Cmd.exe` of your 5.7 or 5.9 installation. With the examples above, the reports are written to the `Saved` folder of the project, because relative report paths are relative to the project folder. Add the usual Unreal command line options of your build setup (for example `-unattended`) as needed.

In Git Bash, paths that start with `/`, such as `/Game/Data`, can be rewritten by the shell. Use PowerShell or cmd, or set `MSYS_NO_PATHCONV=1` before the command.

### Output

The log lists each finding (up to 200, then a line with the number of further findings in the report), the tables that could not be validated, a summary line such as `DataTable Pro validation: 3 table(s) validated, 0 not validated, 120 row(s), 1 error(s), 0 warning(s), 0 info(s).`, and a final result line such as `Result: FAILED (exit 1).`

## Limitations

- Validation profiles are edited in Project Settings. There is no separate rule editor window.
- Built-in checks look into structs and arrays, but not into the elements of sets and maps.
- Column paths can reach struct members and array elements, but not set or map elements.
- The **Quality** tab checks DataTables under `/Game`, like the project browser. To validate DataTables in other content folders, such as plugin content, use the commandlet's `-Paths` or `-Tables`.
- Validation reports problems; it does not repair them.

Previous: [Spreadsheet Editing](11_Spreadsheet_Editing.md) · [Documentation Index](INDEX.md) · Next: [Import and Merge](13_Import_And_Merge.md)
