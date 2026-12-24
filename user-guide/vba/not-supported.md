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

The **Reason reported** column is the text you will see, followed by the line: `CreateObject (Scripting.FileSystemObject) at L6`. If the problem is in a procedure that the function calls, its name is added: `the function CDec (in Total) at L12`.

## Can't run outside Excel

These need Excel, Windows, files or a user. Generated code has none of them.

| VBA | Reason reported | What to do instead |
|---|---|---|
| Writing to a cell: `Range("A1").Value = 1` | `writing to a cell or a property` | Return the value from the function. Excel doesn't let a cell's function write to cells either |
| `r.ClearContents`, formatting, colours | `the property or method ClearContents` | Remove it from the function |
| `ActiveCell`, `Selection` | `ActiveCell` | Pass the cell as an argument, or use `Application.Caller` |
| `Evaluate("…")`, `Application.Evaluate` | `Evaluate` | Call the function through `WorksheetFunction`, or write it in VBA |
| `[A1]` | `[A1] (Evaluate shorthand)` | `Range("A1")` |
| `CreateObject`, `GetObject`, except `Scripting.Dictionary` and `VBScript.RegExp` | `CreateObject (Scripting.FileSystemObject)` | Write the logic in VBA |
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
| A class with code in `Class_Terminate` | Names `Class_Terminate` | Call an ordinary method when you have finished with the object. An empty `Class_Terminate` is fine |
| `Implements`, `Event`, `RaiseEvent`, `WithEvents` in a class the function uses | Names the statement | Ordinary methods |
| A `Static` variable in a class's method | `the Static variable n in a class module` | A `Private` variable of the class |
| Calling a method on an `As Object` variable, when the method changes a `ByRef` argument | `C1.go changes its argument …` | Declare the variable as its class: `Dim c As Counter` |
| `Counter.Total` without an object (a predeclared instance) | `the class module Counter` | `Dim c As New Counter` |
| UserForms | The form's name | Make the values inputs |
| `Decimal` | `the type Decimal` | `Double` or `Currency` |
| `Me` outside a class, `AddressOf` | `Me` | |
| Passing a module-level array's element, or another object's field, `ByRef` to a procedure that changes it and also uses that array or field by name | `items passed ByRef to a procedure that changes it and also uses items by name` | Copy it to a local variable, pass that, and copy it back |
| `Application` or `WorksheetFunction` used as a value: `wf Is Nothing`, or passed to a procedure | Names what was used | Call its functions directly. `Set wf = WorksheetFunction` and `With WorksheetFunction` are fine |
| `LSet` of a user-defined type | `LSet of a user-defined type …` | Copy the fields |
| `Err.HelpFile`, `Err.HelpContext`, `Err.LastDllError` | `Err.HelpFile` | `Err.Number`, `Err.Description` and `Err.Source` |

### Built-in functions

The [121 supported functions](./functions.md) are the complete list. These are **not** on it. The reason reported is `the function` and its name, for example `the function CDec`.

| Function | What to write instead |
|---|---|
| `CDec(x)` | `CDbl(x)` or `CCur(x)` |
| `CallByName`, `VarPtr`, `StrPtr`, `ObjPtr` | No replacement |

### Worksheet functions

`WorksheetFunction` has nine members Codcel can't calculate, newer Excel functions such as `XLookup` can't be called from VBA, and named arguments to them (`Arg1:=`) are not converted. See [Worksheet Functions in VBA](./worksheet-functions.md#not-supported).

### Ranges, sheets and the workbook

[Ranges and Objects](./objects.md) has the complete list of what works. These are common members that don't:

| VBA | What to do instead |
|---|---|
| `r.Text`, `r.NumberFormat`, `r.Formula`, `r.HasFormula` | `r.Value`, with `Format` for text |
| `r.Find(…)` | `Application.Match(…)` |
| `Range("Table1")`, `Range("Table1[Rate]")` | Pass the table's range from the formula |
| `Range("A1,C1")` (several areas) | Read each area on its own |
| `Range("Rolling")`, when the name is a formula (`OFFSET(…)`), a constant or in another workbook | Pass the range from the formula |
| `r.SpecialCells` | Pass the range from the formula |
| `ws.ListObjects(…)` | Pass the table's range from the formula |
| `Sheet1.Range("A1")` (a sheet's code name) in a workbook whose code names can't be read | `Worksheets("Sheet1").Range("A1")` |
| `ThisWorkbook.Name`, `ThisWorkbook.Path` | Make the value an input |
| `Application.Run`, `Application.UserName`, `Application.Version`, `Application.International` | Call the function directly, or make the value an input |
| `Excel.WorksheetFunction` | `WorksheetFunction` |

## Names Codcel doesn't know

Codcel doesn't convert a function that uses a name VBA or Excel defines and Codcel doesn't support. This works with or without `Option Explicit`. The reason reported is, for example, `the name ActiveWindow (VBA's or Excel's own, not converted) at L12`.

| Name | What to do instead |
|---|---|
| `CurDir`, `ActiveWindow` and the like | Remove it, or make the value an input |

!!! tip "Use Option Explicit in every module"
    In a module **without** `Option Explicit`, VBA treats any other unknown name as a new, empty variable, and Codcel does the same. A misspelt variable, or a constant from another library, then converts without a warning. With `Option Explicit`, Codcel doesn't convert the function and reports the name: `the name Totl (not declared) at L12`.
