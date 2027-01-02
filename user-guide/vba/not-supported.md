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

The **Reason reported** column is the text you will see, followed by the line: `CreateObject (Excel.Application) at L6`. If the problem is in a procedure that the function calls, its name is added: `the function VarPtr (in Total) at L12`.

## Can't run outside Excel

These need Excel, Windows, files or a user. Generated code has none of them.

| VBA | Reason reported | What to do instead |
|---|---|---|
| `r.ClearContents`, and other methods that change cells: `Clear`, `Copy`, `Delete`, `Insert`, `Merge`, `Sort` | `the property or method ClearContents` | Remove it from the function. [Other writes](./differences.md#writing-to-cells) convert |
| `ActiveCell`, `Selection` | `ActiveCell` | Pass the cell as an argument, or use `Application.Caller` |
| `Evaluate` of text that isn't a constant: `Evaluate("SUM(A1:A" & n & ")")` | `Evaluate of a text put together as the code runs` | Call the function through `WorksheetFunction`. Constant text [converts](./objects.md#evaluate), and in a [macro](./macros.md#evaluate) both do |
| `GetObject`, and `CreateObject` of anything but the [objects Codcel has](./objects.md): `Dictionary`, `RegExp`, the .NET lists and `FileSystemObject` | `CreateObject (Excel.Application)` | Write the logic in VBA |
| `FileSystemObject`'s file functions: `FileExists`, `OpenTextFile` | `the property or method FileExists` | Put the data in a sheet or [table](../tables.md). In a [macro](./macros.md#text-files) they work |
| Windows API and other `Declare`d functions | `GetTickCount (a Declare'd function from kernel32)` | Remove the call. In a procedure the function calls, it [converts and raises error 453](./when-not-converted.md#dll-functions) |
| Files: `Open`, `Print #`, `Line Input #`, `Close`, `Dir`, `FreeFile`, `Kill`, `FileLen` | `Open (file access)` | Put the data in a sheet or [table](../tables.md). In a [macro](./macros.md#text-files) they work |
| `InputBox`, and `MsgBox` when its answer is used | `If MsgBox("Go on?", vbYesNo) = vbYes` | Make the value or the answer an input. A [`MsgBox` whose answer isn't used](objects.md#msgbox) is converted, and a [macro](macros.md#message-and-input-boxes) takes the answers from its request |
| `Shell`, `SendKeys`, `GetSetting` | `Shell` | Remove it, or make the value an input |
| `Environ` | `Environ` | Make the value an input. A [macro](./macros.md#environ) takes it from its request |
| Setting the clock: `Date = …`, `Time = …` | `setting the system date (Date =)` | Remove it |
| `Stop` | `Stop` | Remove it |
| Other workbooks: `Workbooks("…")` | `the function Workbooks` | Copy the data into this workbook |

## Not converted yet

### Language

| VBA | Reason reported | What to do instead |
|---|---|---|
| A class with code in `Class_Terminate` | Names `Class_Terminate` | Call an ordinary method when you have finished with the object. An empty `Class_Terminate` is fine |
| `WithEvents` or `Implements` with a class that isn't in the project: `WithEvents app As Application` | `the class Watcher: WithEvents of Application, whose events Excel raises` | Remove it from the class |
| Giving one variable twice to a method of an `As Object` variable, when the method changes it | `n given twice to a method …` | Declare the variable as its class: `Dim c As Counter` |
| `Counter.Total` without an object, unless the class is predeclared (`Attribute VB_PredeclaredId = True`) | `the class module Counter` | `Dim c As New Counter` |
| UserForms | The form's name | Make the values inputs |
| `AddressOf` | `AddressOf` | |
| Passing a module-level array's element, or another object's field, `ByRef` to a procedure that changes it and also uses that array or field by name | `items passed ByRef to a procedure that changes it and also uses items by name` | Copy it to a local variable, pass that, and copy it back |
| `LSet` between different user-defined types | `LSet between different user-defined types` | Copy the fields |

### Built-in functions

The [123 supported functions](./functions.md) are the complete list. These are **not** on it. The reason reported is `the function` and its name, for example `the function VarPtr`.

| Function | What to write instead |
|---|---|
| `CallByName` of a `Range` with a name worked out as the code runs | A `Select Case` of the names |
| `StrConv` with a locale whose code page isn't 1252, such as Polish or Japanese | `StrConv` without the locale |
| `VarPtr`, `StrPtr`, `ObjPtr` | No replacement |

### Worksheet functions

`WorksheetFunction` has five members Codcel can't calculate, such as `RTD` and `WebService`. Excel functions that VBA can't call, such as `TextSplit`, are not converted either. See [Worksheet Functions in VBA](./worksheet-functions.md#not-supported).

### Ranges, sheets and the workbook

[Ranges and Objects](./objects.md) has the complete list of what works. These are common members that don't:

| VBA | What to do instead |
|---|---|
| `r.FormulaLocal`, `r.NumberFormatLocal` | `r.Formula`, `r.NumberFormat` |
| `r.ColumnWidth`, `r.RowHeight`, `r.Borders`, `r.Style`, `r.DisplayFormat`, `r.FormatConditions` | No replacement. Make what the format stands for a value in a cell |
| Formulas, formats, hidden and grouped rows, comments, hyperlinks and, for macros, protection in an `.xlsb` or `.xls` workbook | Save the workbook as `.xlsm` |
| `Range("Table1")`, when the table is on a `T_` sheet | Pass the table's range from the formula |
| `Range("Rolling")`, when the name is a formula (`OFFSET(…)`), a constant or in another workbook | `[Rolling]` for its value, or pass the range from the formula. In a [macro](./macros.md#names) `OFFSET(…)` and `INDEX(…)` work |
| `Sheet1.Range("A1")` (a sheet's code name) in a workbook whose code names can't be read | `Worksheets("Sheet1").Range("A1")` |
| A `Workbook` in an array or a `Collection`, or returned by a function | `ThisWorkbook`, or [a variable](macros.md#the-workbook-in-a-variable) |
| `ThisWorkbook.Path`, `ThisWorkbook.FullName`, `Application.UserName` | Make the value an input. In a [macro](./macros.md#where-the-workbook-is) the first two work |
| Document properties (`BuiltinDocumentProperties`, `CustomDocumentProperties`) | Put the value in a cell |
| `Application.Run` with a name worked out as the code runs, in a function. In a [macro](./macros.md#running-a-macro-by-its-name) it works. `ThisWorkbook.Name` before it is fine: `"'" & ThisWorkbook.Name & "'!Report"` | A `Select Case` of the names |
| `Names(1)`, `Names.Count`, `For Each n In Names` in a function. In a [macro](./macros.md#names) they work | `Names("TaxRate")` |
| `Excel.WorksheetFunction` | `WorksheetFunction` |

## Names Codcel doesn't know

Codcel doesn't convert a function that uses a name VBA or Excel defines and Codcel doesn't support. This works with or without `Option Explicit`. The reason reported is, for example, `the name ActiveWindow (VBA's or Excel's own, not converted) at L12`.

| Name | What to do instead |
|---|---|
| `CurDir`, `ActiveWindow` and the like | Remove it, or make the value an input |

!!! tip "Use Option Explicit in every module"
    In a module **without** `Option Explicit`, VBA treats any other unknown name as a new, empty variable, and Codcel does the same. A misspelt variable, or a constant from another library, then converts without a warning. With `Option Explicit`, Codcel doesn't convert the function and reports the name: `the name Totl (not declared) at L12`.
