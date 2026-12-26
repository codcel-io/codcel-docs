<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

### Syntax:

    ENCODEURL(text)

- **text**: The text to encode.

### Description:

The `ENCODEURL` function returns a text in the form a web address needs, so that it can be used as part of one. Letters,
digits, `-`, `_` and `.` stay as they are. Every other character becomes the bytes of its UTF-8 form, each written as `%`
and two hexadecimal digits.

### Examples:

1. `=ENCODEURL("a b")`  
   Result: Returns `"a%20b"`.

2. `=ENCODEURL("x=1&y=2")`  
   Result: Returns `"x%3D1%26y%3D2"`.

3. `="https://example.com/search?q=" & ENCODEURL(A1)`  
   Result: Returns an address that searches for the text in cell `A1`.

### Notes:

- Encode each value on its own, not a whole address: `ENCODEURL` also encodes `:`, `/`, `?` and `&`.
- For a range or an array, it gives a result for each cell.
