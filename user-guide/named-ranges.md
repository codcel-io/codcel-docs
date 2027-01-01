<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

# Named Ranges

Excel's Name Manager allows you to assign names to cells or ranges of cells. Codcel reads these defined names from your workbook and uses them during transpilation.

---

## How Codcel Handles Named Ranges

When you import an Excel workbook, Codcel extracts all defined names and resolves them to their cell references. If a formula uses a named range, Codcel replaces it with the actual cell reference during transpilation.

For example, if you define a name `TaxRate` pointing to cell `B2`, a formula like `=Price * TaxRate` is resolved to `=Price * B2` before code generation.

---

## Supported Named Range Types

| Type | Supported | Notes |
|------|-----------|-------|
| Single cell reference | Yes | e.g., `TaxRate` → `Sheet1!$B$2` |
| Cell range reference | Yes | e.g., `Prices` → `Sheet1!$A$1:$A$100` |
| Cross-sheet references | Yes | e.g., `Config.Rate` → `Config!$B$2` |
| Growing range | Yes | e.g., `Orders` → `Sheet1!$A$2:INDEX(Sheet1!$A:$A,COUNTA(Sheet1!$A:$A))`. See [Ranges That Start or End with INDEX](#ranges-that-start-or-end-with-index) |
| Named constants | Yes | e.g., `Pi` → `3.14159` |
| Named LAMBDAs | Yes | Including recursive LAMBDAs. See [LAMBDA Support](./differences/lambda-support.md) |

---

## Ranges That Start or End with INDEX

A range can start or end with the cell that `INDEX` finds, in a formula or in a name. The generated code works out its cells each time it runs, from the inputs it is given:

| Formula | Adds up |
|---|---|
| `=SUM(A2:INDEX(A2:A40,B1))` | The first `B1` cells |
| `=SUM(B5:INDEX(B5:M5,MATCH(B1,B4:M4,0)))` | The months up to the one in `B1` |
| `=SUM(INDEX(A2:A40,B1):INDEX(A2:A40,B2))` | The cells from one place to another |
| `=SUM(XLOOKUP(B1,A2:A40,C2:C40):XLOOKUP(B2,A2:A40,C2:C40))` | Column C from the row of `B1` to the row of `B2` |
| `=SUM(A2:INDEX(A:A,ROW()-1))` | Everything above the formula, from row 2 |

- The other end can be a cell, a named range or another `INDEX`.
- `XLOOKUP` can be an end too, without its `if_not_found`, when it looks along one column or row of cells and returns from as many.
- `INDEX` must be of a range, a named range, a table's column or a `LET` name for one of these. For `INDEX` of what another function returns, Codcel stops with error `T4`.
- It works on a `T_` table sheet too. With a whole column, such as `INDEX(T_Rates!B:B,B1)`, the code reads all of that column's rows first, so a range with a last row is faster on a large table.
- A row or column outside the range is `#REF!`, and one of 0 is the whole column or row, as in Excel.
- A range can also end in `OFFSET` of the cell it starts with: `=SUM(A2:OFFSET(A2,B1,0))`. It can't end in another function, such as `INDIRECT`.

---

## References to Tables

Formulas in an `.xlsx` or `.xlsm` workbook can refer to an Excel table by its name and columns, as in `=SUM(Sales[Total])`. Codcel replaces such a reference with the cells the table has in the workbook:

| Reference | Cells |
|---|---|
| `Sales`, `Sales[#Data]` | All rows, without the headings and totals |
| `Sales[Units]`, `Sales[[Units]:[Price]]` | One or several columns |
| `[@Units]`, `Sales[@Units]` | The column's cell in the same row, for a formula beside or in the table |
| `Sales[#All]`, `Sales[#Headers]`, `Sales[#Totals]` | The whole table, its headings or its totals row |
| `Sales[[#Headers],[Units]]` | A part of these |

This is about tables made with **Insert > Table**. The [tables](./tables.md) that Codcel reads from `T_` sheets, CSV or Parquet files are something else.

---

## Best Practices

- **Use descriptive names** -- named ranges make your Excel workbook more readable and Codcel's generated code more maintainable
- **Avoid special characters** -- stick to letters, numbers, and underscores in names for cleanest code generation
- **Keep scope simple** -- workbook-scoped names are preferred over sheet-scoped names

---

## See Also

- [LAMBDA Support](./differences/lambda-support.md) -- named LAMBDA support details
- [Excel Guidelines](./codcel-excel-guidelines.md) -- preparing your workbook for Codcel