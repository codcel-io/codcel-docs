<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

## AGGREGATE Function

The `AGGREGATE` function in Excel is a versatile function used to perform various mathematical and statistical
operations, such as summing, averaging, counting, or finding the maximum/minimum, while optionally ignoring hidden rows,
errors, or other data exclusions.

### Syntax:

    AGGREGATE(function_num, options, ref1, [ref2], ...)

- **function_num**: This is a required argument that specifies the operation to be performed (e.g., 1 for AVERAGE, 2 for
  COUNT, etc.). Each function number corresponds to a specific type of aggregation.
- **options**: This argument determines how the function should handle hidden rows, errors, or nested
  subtotals/aggregations. Use numeric values (0–7) to specify the desired options.
- **ref1, ref2, ...**: These are the ranges or arrays of data on which the aggregation function operates. The `ref2` and
  subsequent arguments are optional and depend on the selected aggregation function.

### Key Options:

| Option | Hidden rows | Errors  | Nested `SUBTOTAL` and `AGGREGATE` |
|--------|-------------|---------|-----------------------------------|
| `0`    | Counted     | Counted | Ignored                           |
| `1`    | Ignored     | Counted | Ignored                           |
| `2`    | Counted     | Ignored | Ignored                           |
| `3`    | Ignored     | Ignored | Ignored                           |
| `4`    | Counted     | Counted | Counted                           |
| `5`    | Ignored     | Counted | Counted                           |
| `6`    | Counted     | Ignored | Counted                           |
| `7`    | Ignored     | Ignored | Counted                           |

Where errors are counted, an error in the range is the result. Rows hidden by a filter are hidden rows like any other, so
options 0, 2, 4 and 6 count them.

### Examples:

1. `=AGGREGATE(1, 3, A1:A10)`  
   This calculates the average (function number 1) of the range `A1:A10`, while ignoring hidden rows, errors and nested totals.

2. `=AGGREGATE(9, 1, B1:B20)`  
   This calculates the sum (function number 9) of the range `B1:B20`, while ignoring hidden rows and nested totals.

3. `=AGGREGATE(4, 2, C1:C15)`  
   This finds the maximum value of the range `C1:C15`, while ignoring errors and nested totals.

### Supported Function Numbers:

Below is a list of the supported aggregation types and their corresponding `function_num` values:

| Function Number | Aggregation      |
|------------------|------------------|
| 1                | AVERAGE          |
| 2                | COUNT            |
| 3                | COUNTA           |
| 4                | MAX              |
| 5                | MIN              |
| 6                | PRODUCT          |
| 7                | STDEV.S          |
| 8                | STDEV.P          |
| 9                | SUM              |
| 10               | VAR.S            |
| 11               | VAR.P            |
| 12–19            | Additional functions for large/small data operations. |

### Hidden Rows in Codcel

Codcel leaves out the rows that were hidden when the workbook was saved, as for
[SUBTOTAL](./sub_total.md#hidden-rows-in-codcel). As in Excel, this is only for a range of cells: a calculated array such
as `A1:A10*1` counts its hidden rows.

### Notes:

- The `AGGREGATE` function is particularly useful for datasets that might contain errors or hidden rows, making it a
  better alternative to functions like `SUM` or `AVERAGE`.
- If a specified option is incompatible with the aggregation type, Excel may return a `#VALUE!` error.

> **Tip**: Experiment with different combinations of `function_num` and `options` to handle your specific data analysis
needs effectively.