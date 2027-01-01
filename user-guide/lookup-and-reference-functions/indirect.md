<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

# INDIRECT Function

The `INDIRECT` function in Excel returns the reference that a text stands for. Codcel turns it into an ordinary reference when it generates the code, or reads the address when the code runs.

## Syntax:

```plaintext
INDIRECT(ref_text, [a1])
```

- **ref_text**: The reference as text: a cell, a range, a named range or a part of a table, with or without a sheet.
- **a1** (optional): TRUE, or left out, for references such as `A1`, and FALSE for references such as `R1C1`. It has to be written in the formula.

## What Codcel Supports:

| Text | Example | In the generated code |
|---|---|---|
| Written out | `=SUM(INDIRECT("Data!B2:B20"))` | `Data!B2:B20` |
| A calculated row | `=INDIRECT("B" & H2)` | The cell of column B in that row |
| A calculated column | `=INDIRECT(H3 & "5")`, `=INDIRECT(CHAR(64 + H2) & "5")` | The cell of that column in row 5 |
| Calculated corners | `=SUM(INDIRECT(H3 & "2:" & H3 & H2))` | The cells between the two |
| `ADDRESS` | `=INDIRECT(ADDRESS(H2, H3))`, `=SUM(INDIRECT(ADDRESS(1, 1) & ":" & ADDRESS(H2, 3)))` | The cell, or the cells between the two |
| Whole rows or columns | `=SUM(INDIRECT(H3 & ":" & H3))` | The cells of that column |
| `R1C1` style | `=INDIRECT("R" & H2 & "C" & H3, FALSE)`, `=INDIRECT("RC[-1]", FALSE)` | The cell with that row and column |
| An address in a cell | `=INDIRECT(H2)`, `=SUM(INDIRECT("Data!" & H2))` | The cells at the address that `H2` has when the code runs |
| A name in a cell | `=SUM(INDIRECT(H2))`, `=INDIRECT("Rate_" & H2)` | The cells of the name that the text is |
| A table | `=SUM(INDIRECT("Sales[Total]"))`, `=SUM(INDIRECT("Sales[" & H2 & "]"))` | The cells of that column |
| A calculated sheet | `=SUM(INDIRECT("'" & H2 & "'!B2:B20"))` | The cells of the sheet with that name |
| Several sheets | `=SUMPRODUCT(SUMIF(INDIRECT("'" & {"Jan","Feb"} & "'!A2:A20"), "x", INDIRECT("'" & {"Jan","Feb"} & "'!B2:B20")))` | The total of each sheet |
| A list of numbers | `=ROW(INDIRECT("1:" & LEN(A2)))` | The numbers from 1 to the length of `A2` |

The text can also be in a cell that is not an input and has no formula: its text is then read when the code is generated.

## Notes:

- A text that is no address, a row that is not a whole number from 1 to 1,048,576, and a sheet that the workbook does not have, is `#REF!`, as in Excel.
- **The text that the workbook was saved with matters** when all of it is in one cell. If `H2` has `B5`, `INDIRECT(H2)` reads any cell of the formula's sheet when the code runs. If it has `Jan!B5`, it reads any cell of any sheet. If it has the name of a range or a table, it reads only names and tables. Save the workbook with an input of the kind you want. A range, such as `B2:B9`, is read where the saved text is one, and in functions of ranges such as `SUM`.
- With a calculated sheet, name or table, the code has the formula once for each one that fits the fixed part of the text: `"'Sales " & H2 & "'!B2"` uses only the sheets that start with `Sales`. As in Excel, a name of `OFFSET`, a number or another formula is `#REF!`. A table sheet (`T_`) can't be chosen this way: write its name out. Its column has to be written out too.
- **Use `INDEX` or `CHOOSE` for a large sheet.** With a calculated column the code can read any cell of the sheet, so it calculates all of them, which takes longer. `INDEX(B2:F20, H2, H3)` only has the cells of its range.
- A calculated address can reach a cell that uses the formula itself. Excel reports a circular reference, and the generated code gives `#REF!`.
- A calculated cell after the last row in use is blank, as in Excel. `=SUM(INDIRECT("B" & H2))`, a single cell with a fixed column as a function's argument, is `#REF!` there instead.

## Related Functions:

- **ADDRESS**: Returns the address of a cell as text.
- **INDEX**: Returns a cell of a range by its row and column.
- **OFFSET**: Returns a range at a distance from a cell.
