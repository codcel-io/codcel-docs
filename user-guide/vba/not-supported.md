---
description: "The VBA that Codcel does not convert to Rust, the reason it reports for each, and what to write instead."
---

<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

# VBA That Is Not Supported

A function that uses anything on this page is not converted, unless the entry says otherwise. Codcel writes a stub in its place and reports why in warning [T31](../error-codes.md#t31-a-vba-function-was-not-converted). The rest of your project is generated as usual. See [When a Function Can't Be Converted](./when-not-converted.md) for what to do next.

The **Reason reported** column is the text you will see, followed by the line: `CreateObject (VBScript.RegExp) at L6`. If the problem is in a procedure that the function calls, its name is added: `the function StrReverse (in Initials) at L12`.

## Can't run outside Excel

These need Excel, Windows, files or a user. Generated code has none of them.

| VBA | Reason reported | What to do instead |
|---|---|---|
| Writing to a cell: `Range("A1").Value = 1` | `writing to a cell or a property` | Return the value from the function. Excel doesn't let a cell's function write to cells either |
| `r.ClearContents`, formatting, colours | `the property or method ClearContents` | Remove it from the function |
| `ActiveCell`, `Selection` | `ActiveCell` | Pass the cell as an argument, or use `Application.Caller` |
| `Evaluate("…")`, `Application.Evaluate` | `Evaluate` | Call the function through `WorksheetFunction`, or write it in VBA |
| `[A1]` | `[A1] (Evaluate shorthand)` | `Range("A1")` |
| `CreateObject`, `GetObject`, except `Scripting.Dictionary` | `CreateObject (VBScript.RegExp)` | For regular expressions, use `Like`, or Excel's `REGEXTEST` in a cell |
| Windows API and other `Declare`d functions | `GetTickCount (a Declare'd function from kernel32)` | Remove the call. In a procedure the function calls, it [converts and raises error 453](./when-not-converted.md#dll-functions) |
| Files: `Open`, `Print #`, `Line Input #`, `Close`, `Dir`, `FreeFile`, `Kill`, `FileLen` | `the 'Open' statement (file input/output)` | Put the data in a sheet or [table](../tables.md) |
| `MsgBox`, `InputBox` | `MsgBox` | Return a message, or make the value an input |
| `Shell`, `Environ`, `SendKeys`, `Beep`, `GetSetting` | `Shell` | Remove it, or make the value an input |
| Setting the clock: `Date = …`, `Time = …` | `setting the system date (Date =)` | Remove it |
| `Stop`, `End` | `End (it stops all VBA)` | `Exit Function` |
| Other workbooks: `Workbooks("…")` | `the function Workbooks` | Copy the data into this workbook |

## Not converted yet

### Language

| VBA | Reason reported | What to do instead |
|---|---|---|
| Your own class modules, `New Counter` | `the class module Counter`, `New Counter` | A `Type` and ordinary functions |
| `LongLong`, `LongPtr`, `Decimal` | `the type LongLong` | `Long`, `Double` or `Currency` |
| `Property Get`, `Let` and `Set` in a standard module | `the Sub Foo used as a value` | A `Function` |
| Arrays of objects: `Dim a(3) As Range` | `an array of Range` | A `Collection`, or an array of `Variant` |
| Arrays of fixed-length strings: `Dim a(3) As String * 5` | `an array of fixed-length Strings` | An array of `String` |
| `String * SIZE`, with a constant | `a fixed-length String whose length isn't a number` | `String * 10` |
| `DefLng`, `DefInt` and the like | `the declaration 'DefLng' (in the module's declarations)` | Declare the types. This stops every function in the module that uses them |
| `On x GoTo a, b` and `On x GoSub a, b` | `On ... GoTo/GoSub (computed jump)` | `Select Case` |
| `sheet!name`, `d!key` | `the ! operator` | `d("key")` |
| `Me`, `AddressOf`, `RaiseEvent` | `Me` | |
| A module-level or `Static` variable as a `For` counter, or changed with the `Mid` statement | `a module-level or Static variable as a loop variable` | A variable declared with `Dim` in the function |
| `For Each` over an array of a user-defined type | `a For Each element of a user-defined type` | `For i = LBound(a) To UBound(a)` |
| `LSet` of a user-defined type | `LSet of a user-defined type …` | Copy the fields |
| A condition that changes an array element through `ByRef`: `If Update(a(1)) Then` | `a condition or loop header that changes a variable ByRef …` | Call it on the line before, and test the result |
| `Err.Source`, `Err.HelpFile`, `Err.LastDllError`, `Erl` | `Err.Source` | `Err.Number` and `Err.Description` |
| The old `Error 5` statement | `the function Error` | `Err.Raise 5` |

### Built-in functions

The [100 supported functions](./functions.md) are the complete list. These are the ones people most often use that are **not** on it. The reason reported is `the function` and its name, for example `the function IsDate`.

| Function | What to write instead |
|---|---|
| `IsDate(x)` | `VarType(x) = vbDate` for a date cell. For text, use `CDate` with `On Error` |
| `DateValue(s)`, `TimeValue(s)` | `CDate(s)`. For the date alone, `Int(CDate(s))` |
| `MonthName(m)` | `Format(DateSerial(2000, m, 1), "mmmm")` |
| `WeekdayName(d)` | `Format(date, "dddd")` |
| `StrReverse(s)` | A loop with `Mid` |
| `StrConv(s, vbProperCase)` | `WorksheetFunction.Proper(s)`. For upper and lower case, use `UCase` and `LCase` |
| `Filter(array, match)` | A loop with `InStr` |
| `CDec(x)` | `CDbl(x)` or `CCur(x)` |
| `CLngLng(x)`, `CLngPtr(x)` | `CLng(x)` or `CDbl(x)` |
| `LenB`, `LeftB`, `RightB`, `MidB`, `InStrB`, `AscB`, `ChrB` | The versions without `B` |
| `Error(n)` | `Err.Description` |
| `RGB`, `QBColor` | `r + g * 256& + b * 65536` |
| `Partition` | `Int` and arithmetic |
| `CallByName`, `VarPtr`, `StrPtr`, `ObjPtr` | No replacement |

**Named arguments to built-in and worksheet functions** are not converted: `Replace(Expression:=s, Find:="a", Replace:="b")` reports `a named argument to Replace`. Write `Replace(s, "a", "b")`. Named arguments to your own procedures work.

### Worksheet functions

`WorksheetFunction` has nine members Codcel can't calculate, and newer Excel functions such as `XLookup` can't be called from VBA. See [Worksheet Functions in VBA](./worksheet-functions.md#not-supported).

### Ranges, sheets and the workbook

[Ranges and Objects](./objects.md) has the complete list of what works. These are common members that don't:

| VBA | What to do instead |
|---|---|
| `r.Text`, `r.NumberFormat`, `r.Formula`, `r.HasFormula` | `r.Value`, with `Format` for text |
| `ws.UsedRange`, `r.CurrentRegion` | `End(xlUp)` and `Resize` |
| `r.Rows(1)`, `r.Columns(1)` | `r.Resize(1)`, or `r.Resize(r.Rows.Count, 1)` |
| `r.EntireRow`, `r.EntireColumn` | `ws.Range("A:A")` |
| `r.Find(…)` | `Application.Match(…)` |
| `r.SpecialCells`, `r.Areas`, `Union`, `Intersect` | Pass the ranges as separate arguments |
| `ws.ListObjects(…)` | Pass the table's range from the formula |
| `Worksheets.Count`, `ws.Index`, `For Each ws In Worksheets` | Name the sheets |
| `Sheet1.Range("A1")` (a sheet's code name) | `Worksheets("Sheet1").Range("A1")` |
| `Cells(i)` with one number and no range | `Cells(row, column)` |
| `ThisWorkbook.Name`, `ThisWorkbook.Path` | Make the value an input |
| `Application.ThisCell` | `Application.Caller` |
| `Application.Run`, `Application.UserName`, `Application.Version`, `Application.International` | Call the function directly, or make the value an input |
| `Excel.WorksheetFunction` | `WorksheetFunction` |

## Names Codcel doesn't know

Codcel doesn't convert a function that uses a name VBA or Excel defines and Codcel doesn't support. This works with or without `Option Explicit`. The reason reported is, for example, `the name vbYes (VBA's or Excel's own, not converted) at L12`.

| Name | What to do instead |
|---|---|
| A built-in constant that is not in [the list](./language.md#constants), such as `vbYes` or `xlCalculationManual` | Declare it: `Const vbYes = 6` |
| `TextCompare`, `BinaryCompare` | `vbTextCompare`, `vbBinaryCompare` |
| `Err` on its own: `If Err <> 0 Then` | `If Err.Number <> 0 Then` |
| `CurDir`, `Erl`, `ActiveWindow` and the like | Remove it, or make the value an input |

!!! tip "Use Option Explicit in every module"
    In a module **without** `Option Explicit`, VBA treats any other unknown name as a new, empty variable, and Codcel does the same. A misspelt variable, or a constant from another library, then converts without a warning. With `Option Explicit`, Codcel doesn't convert the function and reports the name: `the name Totl (not declared) at L12`.
