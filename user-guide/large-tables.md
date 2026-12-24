<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

# Large Tables

If you need large tables with up to 1,048,576 rows, then Codcel enforces some limitations.

The limitations in Codcel are:

- One whole sheet must represent only one table.
- The sheet name must start with **T_**, and only table sheets should use this prefix. For example, if the table contained a list of addresses, a suitable sheet name would be **T_Addresses**.
- If the sheet contains functions and calculations, these will be ignored. The values as calculated in Excel will be used. For example, **=SUM(10;20)** will be stored internally as 30 and will never be recalculated. A function in a large table cannot contain an input value, as the input value will change on each call, making it impossible to calculate at import time.
- The first row (**row 1**) must contain the headers of the table. The data rows must follow immediately after.
- The table must start at the first column (**column A**).

An example table for addresses would be called **T_Addresses** and structured as follows:

|       | A        | B                   | C            | D        |
|-------|----------|---------------------|--------------|----------|
| **1** | Postcode | Street              | Town         | District |
| **2** | 1000-100 | Rua Cidade de Horta | Lisbon       | Lisbon   |
| **3** | 2000-100 | Rua Mulagre         | Santarem     | Santarem |
| **4** | 2860-102 | Rua Flamingos       | Alhos Vedras | Setubal  |
| ...   | ...      | ...                 | ...          | ...      |

The following [VLOOKUP](./table-functions/vlookup.md):

    =VLOOKUP("1000-100"; A1:D4; 3; FALSE)

will return the value "Lisbon".

> **Note:** A range that has every row of the sheet, such as **A1:D4** here, means the whole table, however many rows the table gets from a file. A range with only some of the rows, such as **A2:D3**, means just those rows, as in Excel.

A range that goes on after the last row, such as **A2:A100** for a table with 60 rows, has the blank cells there too, as in Excel: `=COUNTBLANK(T_Addresses!A2:A100)` counts them. If the table gets more rows from a file, they take the place of the blank ones. `COUNTIF`, `COUNTIFS` and `COUNTBLANK` also count the blank cells of a whole column, but other functions read a whole column only up to its last row.

A whole-column range such as `T_Addresses!A:D` is a convenient way to write the lookup: Excel then also sees every row, however long the table grows.

The headings count as cells of a range that starts at row 1 or has whole columns, as in Excel: `=COUNTA(T_Addresses!A:A)` includes the heading, and `SUM` skips it because it is text. `FILTER` tests the headings too, and Excel treats text as greater than any number, so `=FILTER(T_Sales!A:B; T_Sales!B:B>10)` also returns the headings when column B has a text heading. Start the range at row 2 to leave them out.

A whole-row range such as `T_Addresses!1:1` works too, for example to find a column by its heading: `=MATCH("Town"; T_Addresses!1:1; 0)` returns 3. Whole rows also work on ordinary sheets, where they are read as far as the last used column.

Each column keeps its Excel type. A column of text cells stays text even when the values look like numbers (for example product codes such as `25510100`), so, as in Excel, looking it up with a number does not match; look it up with text.