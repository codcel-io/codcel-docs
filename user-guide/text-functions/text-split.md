<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

### Syntax:

    TEXTSPLIT(text, [col_delimiter], [row_delimiter], [ignore_empty], [match_mode], [pad_with])

- **text**: The text string to split into multiple cells.
- **col_delimiter**: The delimiter used to determine where to split the text into columns. Leave it out to split into
  rows only. An array of delimiters splits at any of them.
- **row_delimiter**: *(Optional)* The delimiter used to determine where to split the text into rows, or an array of them.
  At least one of the two delimiters is needed.
- **ignore_empty**: *(Optional)* Boolean value indicating whether to ignore empty values. Defaults to `FALSE`.
- **match_mode**: *(Optional)* Can be set to `0` (default) for case-sensitive matching or `1` for case-insensitive
  matching.
- **pad_with**: *(Optional)* Value used to fill shorter rows. Defaults to `#N/A`.

### Description:

The `TEXTSPLIT` function in Excel is used to split a text string into multiple cells based on a specified column
delimiter, row delimiter, or both. It is useful for breaking down text data into structured parts, such as separating
values in a CSV or parsing delimited strings from other data sources.

This function simplifies text manipulation and enables easy analysis of structured data in Excel.

### Examples:

1. `=TEXTSPLIT("A,B,C", ",")`  
   Result: Spreads `"A"`, `"B"`, and `"C"` into separate cells horizontally across three columns.

2. `=TEXTSPLIT("A||C", "|", , FALSE)`  
   Result: Splits into columns while keeping empty values: `"A"`, an empty text and `"C"`.

3. `=TEXTSPLIT("A,B;C,D", ",", ";")`  
   Result: Two rows of two columns: `"A"` and `"B"`, then `"C"` and `"D"`.

4. `=TEXTSPLIT("Row1,Row2,Row3", , ",")`  
   Result: Splits `"Row1", "Row2", "Row3"` into rows across cells vertically.

### Notes:

- The `TEXTSPLIT` function can be combined with functions like `TRIM`, `SUBSTITUTE`, or `TEXTJOIN` for advanced text
  cleaning/manipulation workflows.
- Using `TEXTSPLIT` is especially powerful for handling data imports, as it can parse and convert large text strings in
  bulk.
- Use the `ignore_empty` argument to control whether multiple delimiters or trailing delimiters will create blank cells.
- Case sensitivity can be specified using the `match_mode` parameter for scenarios like parsing names or case-dependent
  text.