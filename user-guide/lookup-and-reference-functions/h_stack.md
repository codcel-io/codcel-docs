<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

# HSTACK Function

The `HSTACK` function in Excel is used to **horizontally stack values into a single array**. It takes one or more arguments and places each one side-by-side (in columns) to form a new horizontal array. This is particularly useful for combining values from different ranges or constants into a single row-oriented structure.

## Key Features of `HSTACK`:

- Combines values from multiple sources into a single horizontal array.
- Works with both scalar values and arrays.
- Supports dynamic arrays and spills results into adjacent columns.

## Syntax:

```plaintext
HSTACK(array1, [array2], …)
```

- **array1, array2, …**: One or more arrays or values to be stacked horizontally. Scalars are treated as 1×1 arrays.

## How `HSTACK` Works:

1. Each input is evaluated and converted into an array if necessary.
2. Arrays are aligned **row-wise** and concatenated **column-wise**.
3. The final result is a single horizontal array where each input is placed to the right of the previous one.
4. An input with fewer rows than the tallest is filled with `#N/A`: `=HSTACK(1, A1:A3)` returns `1`, `#N/A`, `#N/A` in the first column.

## Examples:

### 1. Combine Scalar Strings:

```excel
=HSTACK("Apple", "Banana", "Cherry")
```

**Result:**
```
Apple   Banana   Cherry
```

### 2. Combine Ranges Horizontally:

Assume:
- A1:A2 contains `1`, `2`
- B1:B2 contains `3`, `4`

```excel
=HSTACK(A1:A2, B1:B2)
```

**Result:**
```
1   3
2   4
```

### 3. Stack Arrays of Differing Widths:

```excel
=HSTACK({"A";"B"}, {"C","D";"E","F"})
```

**Result:**
```
A   C   D
B   E   F
```

The arrays may have different numbers of columns. One with fewer rows than the others is filled with `#N/A`.

## Notes:

- `HSTACK` is available in Excel 365 and Excel 2021.
- It automatically resizes the result (spills) to fit the array.
- Use `IFERROR` or `IFNA` to replace the `#N/A` that fills shorter inputs: `=IFNA(HSTACK(…), "")`.

## Applications:

- **Dynamic Table Creation**: Combine multiple columns of data into a single structured array.
- **Data Reshaping**: Rearrange vertical or mixed arrays into horizontal format.
- **Report Generation**: Build formatted output ranges by joining different data sources.

> **Tip:** Use `VSTACK` if you want to stack values **vertically** instead of horizontally.