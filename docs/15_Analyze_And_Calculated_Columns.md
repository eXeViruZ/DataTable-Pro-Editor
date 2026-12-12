# Balance Analyzer, Calculated Columns, and Conditional Formatting

The **Analyze** tab (Balance Analyzer) shows statistics, a histogram, outliers, and a column comparison for one numeric column of the DataTable shown in **Browse**. Calculated columns add read-only formula columns to the table, and conditional formatting tints cells that meet a condition. None of these features write to the DataTable.

## Values Inside Nested Structs

The Balance Analyzer, calculated columns, and conditional formatting can read numbers inside nested structs. Such a value is addressed by a path of member names separated by dots, for example `Stats.Attack`.

- A path goes through nested structs only. It never enters an array, set, map, or fixed-size array, so a path always names exactly one value per row.
- Integer, `Float`, `Double`, and `Boolean` values can be read. Booleans are read as `1` and `0`. Enum values are not numbers.
- The column lists in the Balance Analyzer and in the calculated column editor show nested members up to four levels deep.

Nested members are read-only in these features. They are not shown as separate editable table columns; edit them as before through the struct column and **Edit...** (see [Property Editing and Row Workflows](03_RowEditor.md)). To see a nested value as its own column, add a calculated column whose formula is the path, for example `Stats.Attack`.

## Balance Analyzer

1. Load a DataTable in **Browse**.
2. Open the **Analyze** tab. The header shows **Balance Analyzer -** and the table name.
3. Choose the **Column**: a numeric column, a nested struct member such as `Stats.Attack`, or a calculated column (shown as `= Name`).
4. Choose the **Rows**:
   - **All**: every row of the table
   - **Search / filter result**: the rows Browse currently shows
   - **Selected**: the rows selected in Browse
5. Optionally change **Bins** (5, 10, 15, 20, 30, or 50; default 10) and **Outliers**.
6. Optionally choose a second column under **Compare with**.

The column, the comparison column, the bins, the outlier rule, and the row scope are remembered for you per row struct.

### Results

- A summary line states the scope, the number of rows and values, how many were left out, and the time of the calculation.
- The statistics: **Min** and **Max** (the exact stored value and the first row that holds it), **Mean**, **Median**, **Std dev**, **Sum**, **P10**, **P90**, **P25 (Q1)**, **P75 (Q3)**, **Left out**, and **Outlier fences**. Hover **Mean**, **Median**, **Sum**, or a percentile to see the full value, and **Std dev** to see the population and the sample standard deviation. The tooltip of **Left out** lists the reasons as error codes, such as `#VALUE` (see [Error Values](#error-values)).
- A histogram with equal-width bins from the minimum to the maximum. The last bin includes the maximum. Click a bar to list its rows.
- Three row lists: **Outliers (n)** (most extreme first), **Bin n (count)** (the rows of the bar you clicked), and **Largest differences (n)** (with a comparison column). Double-click a row to show it in **Browse**.
- **Copy Summary** copies all statistics, the histogram, the outliers, and the comparison as plain text.
- **Refresh** recalculates from the current DataTable values. When the table changes after a calculation, the tab shows *The table changed since this calculation.*

### Definitions

| Value | Definition |
|---|---|
| Mean | Compensated sum divided by the number of values |
| Std dev | Population standard deviation. The sample standard deviation is shown in the tooltip and in the copied summary |
| Median and percentiles | Linear interpolation between ranks, the same definition as the spreadsheet function `PERCENTILE.INC` |
| Histogram | Equal-width bins from the minimum to the maximum; the last bin includes the maximum |
| Outliers | **IQR x 1.5 (outliers)** (default): below Q1 - 1.5 IQR or above Q3 + 1.5 IQR. **IQR x 3 (far outliers)**: the same with factor 3. **\|z\| > 2** and **\|z\| > 3**: more than 2 or 3 population standard deviations from the mean. **None**: no outlier detection |

Values are read from the DataTable, not from text. Rows without a valid number are left out and counted. Integers beyond 2^53 are included but rounded, and they are counted.

### Compare Two Columns

**Compare with** analyzes a second numeric column or calculated column of the same table over the same rows. Only rows with a valid number in both columns are paired. The comparison shows the number of paired rows, the mean of each column, the mean difference (delta = compared column minus column), how often each column is greater or both are equal, and the Pearson correlation. When one of the columns is constant, the correlation is shown as not defined. **Largest differences** lists up to 50 rows with the largest difference.

To compare two DataTables, use the **Compare** tab (see [DataTable Diff and Selective Diff Apply](05_Diff.md)).

## Calculated Columns

A calculated column is a read-only column whose value is computed from a formula over the row's numbers, for example `Damage / Cooldown`.

### Add or Edit Calculated Columns

1. Load a DataTable in **Browse**.
2. Open **Columns** > **Calculated Columns...**.
3. Select **Add**. A new column with a name such as `Calc1` is added.
4. Enter the **Name**.
5. Enter the **Formula**. Use **Insert column** to insert a column reference at the cursor.
6. Choose **Decimals**: **Auto** shows the shortest text that reads back as the same number; a fixed count from 0 to 10 rounds for display only. The tooltip and the Balance Analyzer keep the full value.
7. Check the status line (*The formula is valid.* or the error) and the preview of up to five rows (the selected rows, otherwise the first rows shown).
8. Select **Apply**.

**Apply** is disabled while any calculated column has an error. Use **Remove** to delete a calculated column, and the arrow buttons to change the column order in the table. The **Formula reference** section in the dialog summarizes the formula language.

Calculated columns appear after the data columns. Their header is `= Name`. Click the header to sort; rows with an error are sorted last in both directions. Hover a cell to see the formula.

### Formula Language

The formula language is closed: it knows numbers, column references, a fixed set of operators, and a fixed set of functions. No scripts or code are run.

| Element | Syntax |
|---|---|
| Numbers and Booleans | `12`, `1.5`, `2e3`, `true`, `false` |
| Columns | `Damage`, `Stats.Attack` (nested struct member), `[Max HP]` (any name in square brackets), another calculated column by its name |
| Operators, high to low | `^`, unary `-`, `*` `/` `%`, `+` `-`, `<` `<=` `>` `>=` `==` `!=`, `not`, `and`, `or` (`!`, `&&`, and `||` also work) |
| Functions | `abs(x)`, `min(a, b, ...)`, `max(a, b, ...)`, `clamp(x, lo, hi)`, `round(x)`, `round(x, digits)`, `floor(x)`, `ceil(x)`, `sqrt(x)`, `pow(x, y)`, `sign(x)`, `exp(x)`, `ln(x)`, `log10(x)`, `if(condition, then, else)`, `iferror(value, fallback)` |

- Booleans are read as `1` and `0`; comparisons give `1` or `0`.
- Calculation uses double precision.
- `if()` evaluates only the branch it selects, so `if(Cooldown == 0, 0, Damage / Cooldown)` never divides by zero.
- `iferror(value, fallback)` replaces an error with the fallback.
- Use `==` to compare. A single `=` is an error.
- Comparisons cannot be chained: write `a < b and b < c` instead of `a < b < c`.

### Error Values

An error is shown in the cell instead of a number. It never becomes a silent number.

| Cell | Meaning |
|---|---|
| `#DIV/0` | Division by zero |
| `#VALUE` | A referenced value is missing or not a number |
| `#OVERFLOW` | The result is too large to be a finite number |
| `#DOMAIN` | A function argument is outside its valid range, for example `sqrt(-1)` |
| `#PRECISION` | An integer value is beyond +-2^53 and cannot be calculated exactly |
| `#DEPENDENCY` | A calculated column this one uses has an error in this row |
| `#CYCLE` | The column takes part in a circular reference |
| `#INVALID` | The formula is invalid |

### Names and Limits

- Up to 32 calculated columns per table.
- A formula can have up to 2,000 characters. Formulas that are too long or nested too deeply are refused with a message.
- Names have 1 to 64 characters, start with a letter or `_`, and contain only letters, digits, `_`, `-`, and spaces. They cannot start or end with a space, cannot be `and`, `or`, `not`, `true`, or `false`, and cannot be the name of a row struct column. Use square brackets to reference a name with spaces in a formula, for example `[Damage Per Second]`.
- When you rename a calculated column, its formatting rules and its sort follow the new name.

### What Calculated Columns Do Not Do

- They are never written into the DataTable and never change its row struct.
- They are not part of copy, paste, Fill Down, Fill Right, Clear Cells, Find and Replace, typed column filters, or CSV export.
- They are stored with the table's layout for you, and in Saved Views. To share calculated columns with the team, save a Project View (see [Saved Views, Column Order, Favorites, and Search](14_Saved_Views_Favorites_And_Search.md)).
- **Reset Layout** keeps them.
- If the calculated columns stored for a table cannot be read (for example because they come from a newer version), they are kept unchanged until you apply new ones, and the dialog shows a note. Applying formatting rules in that state replaces the stored set, including its calculated columns; a message asks first.

## Conditional Formatting

Conditional formatting tints cells that meet a condition. It is display only: the DataTable is never changed.

1. Open **Columns** > **Conditional Formatting...**.
2. Select **Add Rule**.
3. Choose the column. The menu lists **Numbers and calculated columns** and **Other columns (text conditions)**.
4. Choose the condition and enter the value or values.
5. Choose the color.
6. Use the check box to enable or disable the rule, the arrow buttons to change the order, and the delete icon to remove it.
7. Check the line under each rule: it shows how many rows match (`n of m row(s)`) or what is wrong.
8. Select **Apply**.

**Apply** is disabled while an enabled rule has an error.

| Condition | Values |
|---|---|
| **is less than**, **is at most**, **is greater than**, **is at least**, **equals**, **does not equal** | One number |
| **is between**, **is outside** | Two numbers |
| **is in the top %**, **is in the bottom %** | A percentage greater than 0 and at most 100 |
| **is an outlier (IQR 1.5)** | None |
| **has no valid number** | None |
| **text contains**, **text equals** | A text (not case-sensitive) |

Colors: **Red**, **Amber**, **Green**, **Blue**, and **Violet**. Formatted cells also get a solid marker on their left edge.

### Rules

- Thresholds such as top %, bottom %, and outliers are computed over the whole table, so a rule means the same on every row, whatever the current search or filter shows.
- When several rules match a cell, the first one wins. Move a rule up to give it priority.
- A rule on a nested struct member, such as `Stats.Attack`, tints its struct column.
- For `Float` columns, thresholds are compared at single precision, as the value is displayed.
- Up to 32 rules per table.
- Rules are stored with the table's layout and in Saved Views. **Reset Layout** keeps them.

Previous: [Saved Views, Column Order, Favorites, and Search](14_Saved_Views_Favorites_And_Search.md) · [Documentation Index](INDEX.md) · Next: [References](16_References.md)
