# Balance Analyzer, Calculated Columns, and Colors

These features help you to balance the numbers of a table:

- The **Balance Analyzer** shows statistics, a histogram, and outliers of a column.
- **Calculated columns** show values such as damage per second beside your data.
- **Colors** make high, low, and unusual values stand out.

All of them only show something. They never change your data.

## Balance Analyzer

1. Open a table in **Browse** and go to the **Analyze** page.
2. Choose a **Column**. The list contains the number and check box columns, numbers inside structs such as `Stats.Attack`, and your calculated columns.
3. Choose the **Rows**: **All**, **Search / filter result** for the rows that **Browse** shows, or **Selected**.

The page shows:

- **Min**, **Max**, **Mean**, **Median**, **Std dev**, **Sum**, and the percentiles **P10**, **P25 (Q1)**, **P75 (Q3)**, and **P90**. Point at a value for more, for example the row that has the lowest value.
- **Left out**: the number of rows without a valid number.
- A histogram. **Bins** sets the number of bars. Click a bar to list its rows.
- Under **Outliers**, the rows whose values are far away from the others.

Double-click a row in a list to go to it in **Browse**. **Copy Summary** copies everything as text.

When the table changes, the page says so. Click **Refresh** to calculate again.

### Find Outliers

Choose under **Outliers** what counts as unusual:

| Choice | A value is an outlier when |
|---|---|
| **IQR x 1.5 (outliers)** | It is more than 1.5 times the distance between Q1 and Q3 below Q1 or above Q3. This is the normal choice |
| **IQR x 3 (far outliers)** | The same with 3 times the distance |
| **\|z\| > 2**, **\|z\| > 3** | It is more than 2 or 3 standard deviations away from the mean |
| **None** | Outliers are not searched |

### Compare Two Columns

Choose a second column under **Compare with**. The page shows the mean difference, how often each column is higher, and the correlation. **Largest differences** lists the rows where the two columns differ most, up to 50.

### How the Numbers Are Calculated

- **Std dev** is the population standard deviation. Point at it to see the value for a sample.
- Median and percentiles are calculated like `PERCENTILE.INC` in a spreadsheet.

## Calculated Columns

A calculated column shows the result of a formula for every row, for example `Damage / Cooldown`.

1. Choose **Columns > Calculated Columns...**.
2. Click **Add**.
3. Enter a **Name** and a **Formula**. **Insert column** adds the name of a column to the formula.
4. Choose the **Decimals**. **Auto** shows up to four and no zeros at the end, for example `0.3` or `75.2941`. A fixed number always shows that many.
5. Look at the preview below the formula. It shows the results of some rows, or what is wrong.
6. Click **Apply**. It is off as long as a formula has an error.

The new column appears after the other columns, with the title *= Name*.

- **Decimals** only changes what you see. Point at a cell to see the formula, and the full value if the cell shows a rounded one. Sorting and the Balance Analyzer use the full value. A filter compares what the cell shows.
- You can sort and filter by a calculated column, use it in the Balance Analyzer and in color rules, and use it in [calculations in cells](11_Spreadsheet_Editing.md#calculate-in-a-cell).
- To change the formula later, choose **Edit Formula...** in the menu of the column.
- Calculated columns belong to the layout that DataTable Pro remembers for you. To give them to your team, save a [project view](14_Saved_Views_Favorites_And_Search.md#saved-views).
- They are not stored in the table. They are not exported and cannot be copied. To keep the results as real values, calculate in the cells of a normal column.
- A table can have up to 32 calculated columns.

### Formula Language

| Part | Examples |
|---|---|
| Numbers | `12`, `1.5`, `2e3`. Always with a decimal point |
| Columns | `Damage`, `Stats.Attack` for a value in a struct, `[Max HP]` for a name with spaces. Other calculated columns too |
| Operators, from strong to weak | `^` · `-` as a sign · `*` `/` `%` · `+` `-` · `<` `<=` `>` `>=` `==` `!=` · `not` · `and` · `or` |
| Functions | `abs(x)`, `min(a, b, ...)`, `max(a, b, ...)`, `clamp(x, lo, hi)`, `round(x)`, `round(x, digits)`, `floor(x)`, `ceil(x)`, `sqrt(x)`, `pow(x, y)`, `sign(x)`, `exp(x)`, `ln(x)`, `log10(x)` |
| Conditions | `if(condition, then, else)`, `iferror(value, fallback)` |

- A number counts as the table shows it. `Cooldown == 0.4` is true for every cell that shows `0.4`.
- A check box counts as `1` or `0`. You can also write `true` and `false`.
- Two values are compared with `==`, not with a single `=`.
- Write `a < b and b < c`, not `a < b < c`.
- To avoid a division by zero, write `if(Cooldown == 0, 0, Damage / Cooldown)`.

### Error Values

When a row cannot be calculated, its cell shows a code. Point at the cell to read the reason.

| Cell | Meaning |
|---|---|
| `#DIV/0` | Division by zero |
| `#VALUE` | A value that the formula uses is missing or is not a number |
| `#OVERFLOW` | The result is too large |
| `#DOMAIN` | A function got a value it cannot use, for example `sqrt(-1)` |
| `#PRECISION` | A whole number is too large to calculate with it exactly |
| `#DEPENDENCY` | Another calculated column that the formula uses has an error in this row |
| `#CYCLE` | Calculated columns use each other in a circle |
| `#INVALID` | The formula is wrong |

## Color Scale

A color scale tints the numbers of a column, from weak for the lowest to strong for the highest value.

1. Click the arrow in the title of a number column, or right-click the title.
2. Choose **Color Scale** and a color.

**Remove Color Scale** in the same menu removes it. **Limits and More Rules...** opens the rules, where you can enter the lowest and the highest value yourself. A fixed scale helps when a single extreme value makes all others look the same.

## Color Rows by Value

This gives every row the color of its value, for example of its rarity.

1. Open the menu of a check box column, or of a column with a choice list (an enum with up to eight values).
2. Choose **Color Rows by Value**. Choose it again to remove the colors.

To change the colors, open **Columns > Conditional Formatting...**. There is one rule for each value.

## Conditional Formatting

With your own rules, you can color cells or whole rows that meet a condition.

1. Choose **Columns > Conditional Formatting...**.
2. Click **Add Rule**.
3. Choose the column, the condition, and the value.
4. Turn on **Whole row** to color the complete row instead of the cell.
5. Choose a color.
6. Read the line below the rule. It shows how many rows meet the rule, or what is wrong.
7. Click **Apply**.

The check box in front of a rule turns it off without removing it.

| Condition | Enter |
|---|---|
| **is less than**, **is at most**, **is greater than**, **is at least**, **equals**, **does not equal** | A number |
| **is between**, **is outside** | Two numbers |
| **is in the top %**, **is in the bottom %** | A percentage |
| **is an outlier (IQR 1.5)**, **has no valid number** | Nothing |
| **text contains**, **text equals** | A text. Upper and lower case do not matter |
| **color scale** | The lowest and the highest value. Leave them empty to use the values of the table |

- When several rules fit, the first one in the list wins. A rule for a cell wins over a rule for the whole row. Change the order with the arrows.
- Percentages, outliers, and color scales always look at the whole table, not only at the rows that a search or filter shows.
- A table can have up to 32 rules.
- Rules belong to your layout and to saved views, like calculated columns.

Previous: [References](16_References.md) · [Documentation Index](INDEX.md) · Next: [Project Settings and Files](07_Settings.md)
