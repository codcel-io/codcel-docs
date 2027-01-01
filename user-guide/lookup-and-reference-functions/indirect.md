<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

# INDIRECT Function

The `INDIRECT` function in Excel returns the reference that a text stands for. Codcel turns it into an ordinary reference when it generates the code, so it has to know the column, and the sheets to choose from, at that point.

## Syntax:

```plaintext
INDIRECT(ref_text, [a1])
```

- **ref_text**: The reference as text: a cell, a range or a named range, with or without a sheet.
- **a1** (optional): TRUE, or left out, for references such as `A1`. References such as `R1C1` are not supported.

## What Codcel Supports:

| Text | Example | In the generated code |
|---|---|---|
| Written out | `=SUM(INDIRECT("Data!B2:B20"))` | `Data!B2:B20` |
| A calculated row | `=INDIRECT("B" & H2)` | The cell of column B in that row |
| A calculated first or last row | `=SUM(INDIRECT("B2:B" & H2))` | The cells from `B2` to that row |
| `ADDRESS` with a fixed column | `=INDIRECT(ADDRESS(H2, 2))` | The cell of column B in that row |
| A calculated sheet | `=SUM(INDIRECT("'" & H2 & "'!B2:B20"))` | The cells of the sheet with that name |
| Several sheets | `=SUMPRODUCT(SUMIF(INDIRECT("'" & {"Jan","Feb"} & "'!A2:A20"), "x", INDIRECT("'" & {"Jan","Feb"} & "'!B2:B20")))` | The total of each sheet |
| A list of numbers | `=ROW(INDIRECT("1:" & LEN(A2)))` | The numbers from 1 to the length of `A2` |

The text can also be in a cell, when that cell is not an input and has no formula: its text is then read when the code is generated.

## Notes:

- A row that is not a whole number from 1 to 1,048,576, and a sheet that the workbook does not have, is `#REF!`, as in Excel.
- With a calculated sheet, the code has the formula once for each sheet whose name fits the fixed part of the text: `"'Sales " & H2 & "'!B2"` uses only the sheets that start with `Sales`. A table sheet (`T_`) can't be chosen this way: write its name out.
- Codcel stops with an error when it can't tell the column (`INDIRECT(H2)` with `H2` an input, or `INDIRECT(CHAR(64 + H2) & "5")`), and when the text has a reference to an Excel table, such as `Sales[Total]`. Use `INDEX`, `CHOOSE` or `XLOOKUP` there.

## Related Functions:

- **ADDRESS**: Returns the address of a cell as text.
- **INDEX**: Returns a cell of a range by its row and column.
- **OFFSET**: Returns a range at a distance from a cell.
