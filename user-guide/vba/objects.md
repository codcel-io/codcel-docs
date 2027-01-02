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
| `r.Value2` | The same, with dates and [currency](#cells-with-a-currency) as plain numbers |
| `r.Cells(row, column)` | A cell, counted from the top left of `r`. The column can be a letter: `Cells(5, "B")` |
| `r(i)`, `r.Item(i)`, `r.Cells(i)` | The i-th cell, counted row by row. `r(i, j)` and `r.Item(i, j)` work too |
| `r.Count`, `r.Cells.Count` | The number of cells |
| `r.Rows.Count`, `r.Columns.Count` | The number of rows or columns |
| `r.Rows(i)`, `r.Columns(i)` | One row or column of `r`. `r.Columns("B")` works too |
| `r.EntireRow`, `r.EntireColumn` | The whole rows or columns `r` is in |
| `r.CurrentRegion` | The block of filled cells around `r`. In a function called from a cell, Excel gives `r` itself, and so does Codcel |
| `r.Areas.Count`, `r.Areas(i)`, `For Each a In r.Areas` | The blocks of a range of several areas. `Rows.Count` and `Value` of such a range are those of its first area, and `Count` is that of all of them |
| `r.CountLarge` | The number of cells, also for ranges too large for `Count` |
| `r.Next`, `r.Previous` | The cell to the right or left |
| `r.Row`, `r.Column` | The row or column number of the first cell |
| `r.Offset(rows, columns)` | The range moved by that many rows and columns |
| `r.Resize(rows, columns)` | The range with another size |
| `r.End(xlUp)` | The cell Ctrl+Up reaches. Also `xlDown`, `xlToLeft` and `xlToRight`, and the short forms `End(1)` to `End(4)`: left, right, up and down. It stops at the edges of a table, as in Excel |
| `r.Address` | `"$A$1"`. Takes *RowAbsolute*, *ColumnAbsolute*, *ReferenceStyle* (`xlR1C1`), *External* and *RelativeTo* |
| `r.Find(what)` | The next cell whose value is or holds the text, or Nothing. Takes *After*, *LookAt*, *SearchOrder*, *SearchDirection* and *MatchCase*. See [Find](#find) |
| `r.Range("B2")` | A range counted from the first cell of `r` |
| `r.Worksheet`, `r.Parent` | The sheet the range is on |
| `For Each c In r` | Each cell, row by row. `For Each row In r.Rows` and `r.Columns` give rows and columns |
| `Intersect(a, b)` | The cells the ranges share, or Nothing |
| `Union(a, b)` | All their cells, as one range that can have several areas |

Reading a range without a member gives its value: `x = r` and `r + 1` work.

### Cells with a currency

In a cell whose number format has your currency symbol, such as `£#,##0.00` or Excel's *Currency* and *Accounting* formats, `r.Value` is a `Currency` and has only four decimals. `1234.56789` reads as `1234.5679`. Excel does this, and so does Codcel. `r.Value2` and `WorksheetFunction.Sum(r)` have all the digits.

The symbol is the one of the project's [locale](../runtime-formatting.md). Excel does this for the symbol of the computer's region only, and not when the format names a country (`[$£-809]#,##0.00`). A number too large for a `Currency` is error 6 (Overflow).

### Find

`Find` looks at the values of the cells, not at their formulas: write `LookIn:=xlValues`. Excel remembers *LookAt*, *SearchOrder* and *MatchCase* from the last search, also one made in the Find dialog. Codcel has no last search, so a call that leaves them out finds parts of cells (`xlPart`), row by row, ignoring case. Give them all in your VBA to get the same result everywhere.

## Worksheets

| VBA | Result |
|---|---|
| `Worksheets("Rates")`, `Sheets("Rates")` | A sheet by name |
| `Worksheets(2)`, `Sheets(2)` | A sheet by its position in the workbook |
| `Sheet1` | A sheet by its code name, the name shown before the brackets in the VBA editor. Also its own procedures and variables: `Sheet1.Rate(2)`. Its public procedures can be called through the sheet too: `Worksheets("Entry").ClearForm`, or a variable that is only ever given that sheet |
| `ThisWorkbook.Worksheets(…)`, `ActiveWorkbook.Worksheets(…)`, `Application.Worksheets(…)`, and the same with `Sheets` | The same |
| `Worksheets.Count`, `ws.Index`, `For Each ws In Worksheets` | Chart sheets are not told apart from worksheets |
| `ActiveSheet` | The sheet of the cell that calls the function |
| `ws.Range("B2")`, `ws.Range("B2:C5")`, `ws.Range(first, last)` | Cells |
| `ws.Range("A:A")`, `ws.Range("2:3")` | Whole columns and rows |
| `ws.Range("A1,C1:C5")` | Several areas |
| `ws.Range("Rates")` | A named range, for the workbook or for one sheet. The name must refer to cells of one sheet, in one or several areas |
| `Range("Rates!B2")`, `Range("'My Rates'!B2:C5")` | Cells of the sheet named in the text |
| `ws.Cells(row, column)`, `ws.Cells(i)` | A cell |
| `ws.Rows.Count`, `ws.Columns.Count` | 1,048,576 and 16,384 |
| `ws.Name`, `ws.CodeName` | The sheet's name, and its code name |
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

## Tables

Excel tables (Insert > Table) can be read by name. The rows are those the table had when the workbook was saved.

| VBA | Result |
|---|---|
| `Range("Rates")`, `Range("Rates[Price]")`, `Range("Rates[#All]")`, `Range("Rates[[#Headers],[Price]]")` | The cells of a table, a column, or a part of them |
| `ws.ListObjects("Rates")`, `ws.ListObjects(1)`, `ws.ListObjects.Count`, `For Each` | A table |
| `t.Name`, `t.DisplayName`, `t.ShowTotals`, `t.ShowHeaders` | |
| `t.Range`, `t.DataBodyRange`, `t.HeaderRowRange`, `t.TotalsRowRange` | Its cells. `DataBodyRange` is Nothing for a table with no rows |
| `t.ListColumns("Price")`, `t.ListColumns(2)`, `t.ListColumns.Count`, `For Each` | A column, with `Name`, `Index`, `Range`, `DataBodyRange` and `Total` |
| `t.ListRows(3)`, `t.ListRows.Count`, `For Each` | A row, with `Index` and `Range`. A macro can [add and delete rows](macros.md#adding-rows-to-a-table) |

A table on a [`T_` sheet](../tables.md) can't be read this way.

## The workbook and its names

| VBA | Result |
|---|---|
| `ThisWorkbook.Name`, `ActiveWorkbook.Name` | The file name of the workbook the project was generated from |
| `ThisWorkbook.ReadOnly`, `ThisWorkbook.IsAddin` | False, and True for an `.xlam` or `.xla` file |
| `ThisWorkbook.Path`, `FullName`, `Saved` and `FollowHyperlink` | In [macros](macros.md#where-the-workbook-is) only |
| `ThisWorkbook.Names("TaxRate")`, `Names("TaxRate")`, `ws.Names("TaxRate")` | A defined name, with `Name`, `RefersTo` (`"=0.2"`), `Value` (the same text) and `RefersToRange` (error 1004 when it isn't cells). A macro can also [add, change and delete names](macros.md#names) |

Use `[TaxRate]` or `Evaluate("TaxRate")` to get the value of a name that holds a constant or a formula.

## Evaluate

`Evaluate("SUM(Data!A1:A3)")`, `Application.Evaluate`, `ws.Evaluate` and the short form `[SUM(Data!A1:A3)]` work when the text is a constant: a literal, a `Const`, or several joined with `&`. Codcel converts the formula with the rest of the workbook, so it is calculated with the current values.

- The text of a cell, range, table or name gives a Range. Anything else gives a value, or an array.
- `ws.Evaluate` reads cells without a sheet from `ws`. The others read them from the calling cell's sheet.
- An error in the formula is an error value, as in Excel: test it with `IsError`.
- Text put together as the code runs, such as `Evaluate("SUM(A1:A" & n & ")")`, is [not converted](./not-supported.md#cant-run-outside-excel) in a function. A [macro](./macros.md#evaluate) can evaluate it.

## Reading cells the formula doesn't pass

A function can read cells that its formula doesn't pass, for example with `r.Offset(0, 1)` or `Worksheets("Rates").Range("B2")`. What it gets depends on the cell:

| Cell | Value |
|---|---|
| A constant | The value saved in the workbook |
| An [input](../inputs-outputs.md) | The value given for this calculation |
| A formula | Its calculated value |
| Blank | Empty |
| A cell of a `T_` sheet or a [CRUD table](../tables.md), or one in a circular reference | Error 1004 |
| A formula that depends on the function reading it | Error 1004. Excel doesn't notice this circular reference, and gives the cell's previous value |
| Any formula cell, when the call is inside a `LAMBDA` (`MAP`, `BYROW` and so on) | Error 1004 |

Error 1004 shows as `#VALUE!` unless the VBA handles it.

!!! note "A function may run more than once"
    When a function reads a formula cell, the generated code calculates that cell and then runs the function again. Anything the first run changed in [module-level and `Static` variables](./differences.md#values-kept-between-calls) is put back first.

## Formulas, formats and marks of cells

A function can read more of a cell than its value. These come from the workbook **as it was saved**, so they don't change with the inputs, and warning [T46](../error-codes.md#t46-vba-reads-formulas-formats-or-marks-of-cells) names each function that uses them. They need an `.xlsx` or `.xlsm` workbook.

| Member | Result |
|---|---|
| `r.Formula`, `r.FormulaR1C1` | The formula with its `=`. For a cell without one, its current value as text |
| `r.Formula2`, `r.Formula2R1C1` | As `Formula`. An error for a formula that Excel may show with an `@` |
| `r.HasFormula`, `r.HasArray`, `r.SavedAsArray`, `r.HasSpill`, `Application.IsFormula(r)` | |
| `r.SpillParent`, `r.SpillingToRange` | The cell with the [dynamic array formula](./macros.md#dynamic-array-formulas), and the cells it fills. Nothing where there is none |
| `r.NumberFormat` | As in the Custom list of an English Excel |
| `r.Text` | The current value in the cell's format. `General` rounds to the column's width, as in Excel |
| `r.HorizontalAlignment`, `r.VerticalAlignment`, `r.WrapText`, `r.Locked` | |
| `r.Interior` | `.Color`, `.ColorIndex`, `.ThemeColor`, `.TintAndShade` and `.Pattern` |
| `r.Font` | `.Color`, `.ColorIndex`, `.ThemeColor`, `.TintAndShade`, `.Bold`, `.Italic`, `.Underline`, `.Strikethrough`, `.Size` and `.Name` |
| `r.EntireRow.Hidden`, `r.EntireColumn.Hidden`, `ws.Rows(5).Hidden` | Of several rows or columns, the first one's |
| `r.MergeCells`, `r.MergeArea` | |
| `r.Comment`, `r.NoteText`, `ws.Comments` | A comment has `.Text`, `.Author` and `.Parent`. A cell without one gives Nothing. Threaded comments are not included |
| `r.Hyperlinks`, `ws.Hyperlinks` | A hyperlink has `.Address`, `.SubAddress`, `.TextToDisplay`, `.ScreenTip`, `.Name` and `.Range`. Those of the `HYPERLINK` function are not included |
| `ws.Visible` | |
| `r.SpecialCells(…)`, `r.CurrentArray`, `r.Precedents` | The range itself, which is what Excel gives a function called from a cell |

When the cells of a range differ, most of these are `Null`, as in Excel.

- **Conditional formatting** doesn't count: `r.Interior.Color` is the cell's own colour, as in Excel.
- **`r.Text` of a number too wide for its column** is the whole text, where Excel gives `####`.
- **`r.Text` in a macro** follows the number formats and column widths the macro gave the cells. It stops the macro with error 1004 where the format's look depends on the computer's region: a time as Excel writes it (`h:mm`), a format with `$`, or a currency the macro wrote.
- **Colours don't recalculate in Excel either.** If a colour was changed after the last calculation, the value Excel saved can differ from the one Codcel calculates.

## Application

| Member | Result |
|---|---|
| `Application.Caller`, `Application.ThisCell` | The cell whose formula calls the function. Its `.Address`, `.Row`, `.Column`, `.Offset` and `.Worksheet` work. Its `.Value` is Empty |
| `Application.ActiveSheet` | The sheet of that cell |
| `Application.Volatile` | Accepted, and does nothing: every calculation calls the function |
| `Application.WorksheetFunction.X`, `Application.X` | See [Worksheet Functions in VBA](./worksheet-functions.md) |
| `Application.Run "Twice", x` | Calls the procedure. Its name must be a literal text, such as `"Twice"` or `"Module1.Twice"`. As in Excel, changes to the arguments don't come back, and an error in it is error 440 |
| `Application.Name`, `Application.Version` | `"Microsoft Excel"` and `"16.0"` |
| `Application.PathSeparator`, `Application.Calculation` | `"\"` and `xlCalculationAutomatic` |
| `Application.DecimalSeparator`, `Application.ThousandsSeparator` | Those of the locale the project was generated with |
| `Application.International(x)` | For `xlDecimalSeparator`, `xlThousandsSeparator`, `xlListSeparator`, `xlDateSeparator`, `xlTimeSeparator`, `xlDateOrder`, `xlRowSeparator`, `xlLeftBrace`, `xlRightBrace`, `xlCurrencyCode` and `xlCurrencyBefore` |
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

## .NET lists

Create one with `CreateObject("System.Collections.ArrayList")`, and in the same way `SortedList`, `Hashtable`, `Queue` and `Stack`.

| Object | Members |
|---|---|
| `ArrayList` | `Add`, `AddRange`, `Insert`, `InsertRange`, `Remove`, `RemoveAt`, `RemoveRange`, `Item`, `Count`, `Contains`, `IndexOf`, `LastIndexOf`, `GetRange`, `Sort`, `Reverse`, `ToArray`, `Clone`, `Clear` |
| `SortedList` | `Add`, `Item`, `Count`, `ContainsKey`, `ContainsValue`, `GetKey`, `GetByIndex`, `SetByIndex`, `GetKeyList`, `GetValueList`, `IndexOfKey`, `IndexOfValue`, `Remove`, `RemoveAt`, `Clear` |
| `Hashtable` | `Add`, `Item`, `Count`, `Contains`, `ContainsKey`, `ContainsValue`, `Keys`, `Values`, `Remove`, `Clear` |
| `Queue`, `Stack` | `Enqueue`, `Dequeue`, `Push`, `Pop`, `Peek`, `Count`, `Contains`, `ToArray`, `Clear` |

They follow .NET's rules: values of different types are never equal (`1` and `1#`), text is sorted by .NET's word order, and a list of mixed types can't be sorted.

## FileSystemObject

Only the functions that work on the text of a path are converted: `GetFileName`, `GetBaseName`, `GetExtensionName`, `GetParentFolderName`, `GetDriveName` and `BuildPath`. Those that use files, such as `FileExists` and `OpenTextFile`, are converted only in a [macro](./macros.md#text-files).

## MsgBox

There is nobody to show a message to, so a `MsgBox` whose answer isn't used gives its text with the results. An output that can show one has one more field, `messages`: a list with the text of each message, in the order shown.

```vb
Public Function Limited(ByVal amount As Double, ByVal most As Double) As Double
    If amount > most Then MsgBox "Amount is over " & most
    Limited = WorksheetFunction.Min(amount, most)
End Function
```

```json
{ "limited": 100.0, "messages": ["Amount is over 100"] }
```

- The list is empty when no message is shown. Outputs that can't show one have no such field.
- The field is called `vba_messages` when an output is called `messages` already.
- When the calculation fails, the error has the messages shown before it. A server's error response has `messages` next to `error`, only when there are any. The exceptions of the C#, Java, Kotlin, Python and Visual Basic libraries and Go's `CalculationError` have them too.
- In a Rust project, `excel_error::error_messages` gives the messages of an error.
- In Swift, the WebAssembly libraries and the command line, an error doesn't have the messages.
- The buttons and the title are not given.

Good to know:

- Messages follow the order in which Codcel calculates the cells, which can differ from Excel's.
- A cell that several others use is calculated once for each call, so its messages appear once.
- Excel cuts a message at about 1,024 characters. Codcel gives all of it.
- The generated tests don't check messages, because Excel doesn't save them.

## Err and Debug

See [Error handling](./language.md#error-handling) for `Err`. `Debug.Print` and `Debug.Assert` show nothing, but their arguments are evaluated.
