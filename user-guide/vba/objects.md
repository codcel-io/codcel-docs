---
description: "The Range, Worksheet, Application, Dictionary, Collection, RegExp and Err members that Codcel converts from VBA to Rust."
---

<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

# Ranges and Objects in VBA

This page lists every object member Codcel converts. A function that uses any other member is [not converted](./not-supported.md).

A function called from a cell can **read** the workbook. It can't change it, in Excel or in the generated code.

## Range

A cell or range passed to a `Range` or `Variant` parameter keeps its place on the sheet.

| Member | Result |
|---|---|
| `r.Value` | One cell's value, or a two-dimensional array starting at 1 for several cells |
| `r.Value2` | The same, with dates as numbers |
| `r.Cells(row, column)` | A cell, counted from the top left of `r`. The column can be a letter: `Cells(5, "B")` |
| `r(i)`, `r.Item(i)`, `r.Cells(i)` | The i-th cell, counted row by row. `r(i, j)` and `r.Item(i, j)` work too |
| `r.Count`, `r.Cells.Count` | The number of cells |
| `r.Rows.Count`, `r.Columns.Count` | The number of rows or columns |
| `r.Rows(i)`, `r.Columns(i)` | One row or column of `r`. `r.Columns("B")` works too |
| `r.EntireRow`, `r.EntireColumn` | The whole rows or columns `r` is in |
| `r.CurrentRegion` | The block of filled cells around `r`. In a function called from a cell, Excel gives `r` itself, and so does Codcel |
| `r.Areas.Count`, `r.Areas(1)` | Always one area |
| `r.Row`, `r.Column` | The row or column number of the first cell |
| `r.Offset(rows, columns)` | The range moved by that many rows and columns |
| `r.Resize(rows, columns)` | The range with another size |
| `r.End(xlUp)` | The cell Ctrl+Up reaches. Also `xlDown`, `xlToLeft` and `xlToRight` |
| `r.Address` | `"$A$1"`. Takes *RowAbsolute*, *ColumnAbsolute* and *ReferenceStyle* (`xlR1C1` for absolute addresses only). `External:=True` raises error 1004 |
| `r.Range("B2")` | A range counted from the first cell of `r` |
| `r.Worksheet`, `r.Parent` | The sheet the range is on |
| `For Each c In r` | Each cell, row by row. `For Each row In r.Rows` and `r.Columns` give rows and columns |
| `Intersect(a, b)` | The cells the ranges share, or Nothing |
| `Union(a, b)` | Only when the result is one rectangle; otherwise error 1004 |

Reading a range without a member gives its value: `x = r` and `r + 1` work.

## Worksheets

| VBA | Result |
|---|---|
| `Worksheets("Rates")`, `Sheets("Rates")` | A sheet by name |
| `Worksheets(2)`, `Sheets(2)` | A sheet by its position in the workbook |
| `Sheet1` | A sheet by its code name, the name shown before the brackets in the VBA editor |
| `ThisWorkbook.Worksheets(…)`, `ActiveWorkbook.Worksheets(…)`, `Application.Worksheets(…)`, and the same with `Sheets` | The same |
| `Worksheets.Count`, `ws.Index`, `For Each ws In Worksheets` | Chart sheets are not told apart from worksheets |
| `ActiveSheet` | The sheet of the cell that calls the function |
| `ws.Range("B2")`, `ws.Range("B2:C5")`, `ws.Range(first, last)` | Cells |
| `ws.Range("A:A")`, `ws.Range("2:3")` | Whole columns and rows |
| `ws.Range("Rates")` | A named range, for the workbook or for one sheet. The name must refer to one block of cells |
| `Range("Rates!B2")`, `Range("'My Rates'!B2:C5")` | Cells of the sheet named in the text |
| `ws.Cells(row, column)`, `ws.Cells(i)` | A cell |
| `ws.Rows.Count`, `ws.Columns.Count` | 1,048,576 and 16,384 |
| `ws.Name` | The sheet's name |
| `ws.UsedRange` | The used cells recorded in the workbook file when it was saved |
| `Range(…)`, `Cells(row, column)`, `Rows.Count`, `Columns.Count` with no sheet | Those of the calling cell's sheet |

The usual way to find the last row works:

```vbnet
lastRow = ws.Cells(ws.Rows.Count, "A").End(xlUp).Row
```

Whole columns are fast to look up in, because worksheet functions read them only down to the sheet's last used cell:

```vbnet
row = Application.Match(code, Worksheets("Rates").Range("A:A"), 0)
```

## Reading cells the formula doesn't pass

A function can read cells that its formula doesn't pass, for example with `r.Offset(0, 1)` or `Worksheets("Rates").Range("B2")`. What it gets depends on the cell:

| Cell | Value |
|---|---|
| A constant | The value saved in the workbook |
| An [input](../inputs-outputs.md) | The value given for this calculation |
| A formula | Its calculated value |
| Blank | Empty |
| A cell of a table, or one in a circular reference | Error 1004 |
| A formula that depends on the function reading it | Error 1004. Excel doesn't notice this circular reference, and gives the cell's previous value |
| Any formula cell, when the call is inside a `LAMBDA` (`MAP`, `BYROW` and so on) | Error 1004 |

Error 1004 shows as `#VALUE!` unless the VBA handles it.

!!! note "A function may run more than once"
    When a function reads a formula cell, the generated code calculates that cell and then runs the function again. Anything the first run changed in [module-level and `Static` variables](./differences.md#values-kept-between-calls) is put back first.

## Application

| Member | Result |
|---|---|
| `Application.Caller`, `Application.ThisCell` | The cell whose formula calls the function. Its `.Address`, `.Row`, `.Column`, `.Offset` and `.Worksheet` work. Its `.Value` is Empty |
| `Application.ActiveSheet` | The sheet of that cell |
| `Application.Volatile` | Accepted, and does nothing: every calculation calls the function |
| `Application.WorksheetFunction.X`, `Application.X` | See [Worksheet Functions in VBA](./worksheet-functions.md) |
| `With WorksheetFunction`, `With Application` | `.Sum(r)` inside it works |
| `Set wf = Application.WorksheetFunction`, `Set app = Application` | The variable can be `As WorksheetFunction`, `As Application`, `As Object` or `As Variant`. It must be local and hold nothing else |

## Dictionary

Create one with `CreateObject("Scripting.Dictionary")`, `New Scripting.Dictionary`, `New Dictionary`, or `Dim d As New Scripting.Dictionary`.

| Member | Notes |
|---|---|
| `d.Add key, item` | An existing key is error 457 |
| `d(key)`, `d.Item(key)` | Reads an item. As in VBA, **reading a missing key adds it** with an empty item; use `Exists` first |
| `d(key) = value`, `Set d(key) = object` | Adds or replaces an item |
| `d.Exists(key)` | |
| `d.Count` | |
| `d.Keys`, `d.Items` | Arrays starting at 0. For one item, write `d.Keys()(0)` |
| `d.Key(old) = new` | Renames a key |
| `d.Remove key`, `d.RemoveAll` | Removing a missing key is error 32811 |
| `d.CompareMode = vbTextCompare` | Ignores case. Set it before you add items; later is error 5 |
| `For Each k In d` | The keys, in the order they were added |

Numbers are the same key whatever their type: `1`, `1&` and `1#`. The text `"1"` is a different key.

## Collection

Create one with `New Collection` or `Dim c As New Collection`.

| Member | Notes |
|---|---|
| `c.Add item, key, before, after` | By position or by name: `c.Add x, After:=1`. An existing key is error 457 |
| `c(index)`, `c(key)`, `c.Item(…)` | Positions start at 1. Keys ignore case. A position out of range is error 9, and a missing key is error 5 |
| `c.Count` | |
| `c.Remove index` or `c.Remove key` | |
| `For Each x In c` | The items, in order |

As in VBA, `Set b = a` makes both names refer to the same dictionary or collection, and a procedure that receives one can change it.

## RegExp

VBScript's regular expressions. Create one with `CreateObject("VBScript.RegExp")`, `New RegExp`, or `Dim r As New RegExp`.

```vbnet
Public Function PolicyNumber(ByVal text As String) As String
    Dim r As Object, found As Object
    Set r = CreateObject("VBScript.RegExp")
    r.Pattern = "([A-Z]{2})-(\d{6})"
    Set found = r.Execute(text)
    If found.Count > 0 Then PolicyNumber = found(0).SubMatches(1)
End Function
```

| Member | Notes |
|---|---|
| `r.Pattern`, `r.Global`, `r.IgnoreCase`, `r.MultiLine` | |
| `r.Test(text)` | Whether the pattern matches |
| `r.Replace(text, replacement)` | The replacement can use `$1` to `$99`, `$&`, `` $` ``, `$'` and `$$` |
| `r.Execute(text)` | The matches: `.Count`, `.Item(i)` or `(i)` from 0, and `For Each` |
| `m.Value`, `m.FirstIndex`, `m.Length` | A match. `FirstIndex` counts from 0 |
| `m.SubMatches(i)`, `m.SubMatches.Count` | The groups in brackets, from 0. A group that took no part is Empty |

Patterns follow VBScript's rules, checked against Excel, not those of JavaScript or of Excel's `REGEXTEST`:

- Lookahead (`(?=…)`, `(?!…)`), lazy repeats (`*?`) and back-references (`\1`) work. Lookbehind, named groups and inline options such as `(?i)` are error 5017, as in Excel.
- `\w`, `\d`, `\s` and `\b` know only unaccented letters, digits and spaces: `\w` doesn't match `é`.
- `.` matches everything except a line feed.

!!! warning "Patterns that take too long"
    A pattern such as `(a+)+$` can take a practically endless time on some texts. Excel stops responding. The generated code stops the search after 50 million steps with error 28, which shows as `#VALUE!`. On a server that can still take a noticeable time, so don't let callers supply their own patterns.

## Err and Debug

See [Error handling](./language.md#error-handling) for `Err`. `Debug.Print` and `Debug.Assert` are accepted and do nothing.
