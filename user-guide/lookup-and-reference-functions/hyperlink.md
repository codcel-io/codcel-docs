<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

# HYPERLINK Function

The `HYPERLINK` function in Excel puts a link in a cell. The value of the cell is the friendly name that it shows, and that is what the generated code returns.

## Syntax:

```plaintext
HYPERLINK(link_location, [friendly_name])
```

- **link_location**: The address of the link: a web page, a file or a place in the workbook.
- **friendly_name** (optional): The value the cell shows. Without it, the cell shows `link_location`.

## Examples:

| Formula | Result |
|---|---|
| `=HYPERLINK("https://codcel.io", "Codcel")` | `Codcel` |
| `=HYPERLINK("https://codcel.io")` | `https://codcel.io` |
| `=HYPERLINK("#Data!A1", 5) + 1` | 6: a name that is a number stays one |

## Notes:

- The link itself is not in the generated code. To return it, make the cell with the address an output too.
- An error in `link_location` is the result, as in Excel.

## Related Functions:

- **INDIRECT**: Returns the reference that a text stands for.
- **ENCODEURL**: Encodes text for use in a web address.
