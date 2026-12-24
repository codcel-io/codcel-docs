<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

## MATCH Function

The `MATCH` function in Excel searches for a specified value in a range and returns the relative position of that item within the range. It's commonly used to locate the position of a specific value in a row, column, or table.

### Syntax:

    MATCH(lookup_value, lookup_array, [match_type])

- **lookup_value**: The value that you want to search for.
- **lookup_array**: The range of cells containing possible matches. This range can be a row, a column, or a one-dimensional array.
- **match_type** (optional):
    - `1` or omitted: `MATCH` finds the largest value less than or equal to `lookup_value`. `lookup_array` must be sorted in ascending order.
    - `0`: `MATCH` finds the first value exactly equal to `lookup_value`. `lookup_array` does not need to be sorted. In text, `*` matches any characters and `?` any one character; put `~` before a `*`, `?` or `~` to find the character itself.
    - `-1`: `MATCH` finds the smallest value greater than or equal to `lookup_value`. `lookup_array` must be sorted in descending order.

### Examples:

1. `=MATCH(9, A1:A10, 0)` would search for the value `9` in the range `A1:A10` and return its relative position if it finds an exact match.
2. `=MATCH("Apple", B1:B5, 0)` would search for the text "Apple" in the range `B1:B5` and return the position of "Apple" within that range.
3. `=MATCH(15, C1:C10, 1)` assuming `C1:C10` is sorted in ascending order, would find the largest value less than or equal to 15.
4. `=MATCH("App*", B1:B5, 0)` finds the first text in `B1:B5` that starts with "App".

#### Examples using Excel arrays:

5. `=MATCH(3, {1,2,3,4,5}, 0)` searches for `3` in the horizontal array `{1,2,3,4,5}` and returns `3` because `3` is the third element.
6. `=MATCH("B", {"A";"B";"C"}, 0)` searches for `"B"` in the vertical array `{"A";"B";"C"}` and returns `2` because `"B"` is the second element.
7. `=MATCH(2.5, {1,2,3,4}, 1)` returns `2`, because `2` is the largest value less than or equal to `2.5` in the array.

> **Note**: When using arrays: {1,2,3,4} instead of cell ranges: C1:C10 no tables are created. 
> arrays will allow MATCH to run in WASM

### Usage Notes:
- `MATCH` is frequently used with the `INDEX` function to retrieve a value at a found position.
- The function is case-insensitive, meaning it does not distinguish between uppercase and lowercase when matching text.
- If `MATCH` does not find a value, it returns the `#N/A` error.

> **Note**: Choosing the correct `match_type` is crucial for getting the expected results.

> **Note**: A range that is not sorted gives Excel's result too. `=MATCH(1E+99, B2:B100)` finds the last number and `=LOOKUP(2, 1/(A2:A100<>""), A2:A100)` the last cell that is not empty. The exception is a [CRUD table](../crud-tables.md), where Codcel finds the nearest value, as if the rows were sorted.

> **Note**: The lookup_array can contain formulas. Codcel then calculates all of its cells and searches the results.