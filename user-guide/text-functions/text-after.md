<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

### Syntax:

    TEXTAFTER(text, delimiter, [instance_num], [match_mode], [match_end], [if_not_found])

- **text**: The text string you want to search within.
- **delimiter**: The text or character(s) after which you want to extract the text.
- **instance_num**: *(Optional)* Specifies which occurrence of the delimiter to use. Defaults to `1`. Negative numbers
  count from the end.
- **match_mode**: *(Optional)* Can be set to `0` (default) for case-sensitive matching or `1` for case-insensitive
  matching.
- **match_end**: *(Optional)* Set to `1` to treat the end of the text as a delimiter too (its start, when `instance_num` is
  negative). Defaults to `0`.
- **if_not_found**: *(Optional)* Specifies the value to return if the delimiter is not found. Defaults to a `#N/A`
  error.

### Description:

The `TEXTAFTER` function in Excel extracts the portion of a text string that appears after a specified delimiter. It is
useful for parsing structured data, such as extracting the domain name from an email address, fetching data after a
specific character, or parsing text with repeated patterns.

This function simplifies text manipulation by automating the process of finding text patterns and extracting relevant
components.

### Examples:

1. `=TEXTAFTER("example@domain.com", "@")`  
   Result: Returns `"domain.com"` (text after the `@` symbol).

2. `=TEXTAFTER("A,B,C,D,E", ",", 3)`  
   Result: Returns `"C,D,E"`. (Starts with the third occurrence of the delimiter.)

3. `=TEXTAFTER("ONE-two-three-FOUR", "-", -1)`  
   Result: Returns `"FOUR"` (matches the last occurrence of the delimiter).

4. `=TEXTAFTER("Hello|World|Excel", "|", 2)`  
   Result: Returns `"World|Excel"` (from the second `|` onward).

5. `=TEXTAFTER("example.data", "/", , , , "Not Found")`  
   Result: Returns `"Not Found"` since the delimiter `/` was not found in the input string.

6. `=TEXTAFTER("2024-06/30", {"-","/"}, 2)`  
   Result: Returns `"30"` (any of the delimiters counts).

### Notes:

- **delimiter** can be several values, as an array constant or a range. The text is cut at any of them.
- Negative values for **instance_num** are useful for extracting text after the last, second-to-last, etc., appearance
  of the delimiter.
- Use the **if_not_found** parameter to handle cases where the specified delimiter does not exist in the string.
- Combining `TEXTAFTER` with other text functions (e.g., `TEXTBEFORE`, `TEXTSPLIT`) enables complex text parsing and
  manipulation.
- The **match_mode** parameter allows for precise control over case sensitivity in text pattern searches.