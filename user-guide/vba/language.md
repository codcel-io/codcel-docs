---
description: "The VBA types, statements, operators, error handling and constants Codcel converts to Rust, and how each one behaves."
---

<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

# VBA Language Support

This page lists the parts of the VBA language that Codcel converts. Anything not listed here is on [What Is Not Supported](./not-supported.md).

## Types

| Type | Converts | Notes |
|---|:---:|---|
| `Boolean` | Yes | True is -1 in arithmetic, as in VBA |
| `Byte` | Yes | 0 to 255 |
| `Integer` | Yes | 16 bits: going past 32,767 is error 6 |
| `Long` | Yes | 32 bits: going past 2,147,483,647 is error 6 |
| `Single`, `Double` | Yes | |
| `Currency` | Yes | Four decimals |
| `Date` | Yes | Days since 30 December 1899 |
| `String` | Yes | UTF-16, as in VBA |
| `String * 10`, `String * SIZE` | Yes | Padded with spaces or cut to its length. `SIZE` is a constant |
| `Variant` | Yes | Keeps VBA's types, and Empty, Null, error values and missing arguments. Overflow widens Integer to Long to Double |
| `Object`, `Range`, `Worksheet` | Yes | See [Ranges and Objects](./objects.md) |
| `Collection`, `Dictionary`, `Scripting.Dictionary` | Yes | Also with `As New` |
| `Type … End Type` | Yes | With array, nested and object fields, and fields named like keywords (`Type As Long`). Assigning one copies it |
| `Enum … End Enum` | Yes | A `Long`. Both `High` and `Level.High` work |
| `LongLong`, `LongPtr` | Yes | 64 bits, as in 64-bit Excel |
| Your own class modules | Yes | See [Classes](#classes) |
| `RegExp`, `MatchCollection`, `Match`, `SubMatches` | Yes | See [RegExp](./objects.md#regexp) |
| `Decimal` | Yes | What [`CDec`](./functions.md#cdec) gives, held in a `Variant` as in VBA |

Type suffixes (`x%`, `x&`, `x^`, `x!`, `x#`, `x@`, `x$`) work in names and numbers. So do `&H` and `&O` numbers and `#1/15/2024#` dates.

## Declarations

| VBA | Notes |
|---|---|
| `Dim`, `Const` | In procedures and modules |
| `Private`, `Public` and `Dim` at the top of a module | Module-level variables keep their values [between calls](./differences.md#values-kept-between-calls) |
| `Static x`, `Static Function` | The same |
| Undeclared variables | Work as in VBA when the module has no `Option Explicit`. [Use `Option Explicit` anyway](./not-supported.md#names-codcel-doesnt-know) |
| `DefInt`, `DefLng`, `DefStr` and the like | |
| `Option Explicit`, `Option Base 0` or `1`, `Option Compare Binary` or `Text` | `Option Private Module` hides a module's functions from cells, as in Excel |
| `#If`, `#ElseIf`, `#Else`, `#Const` | Read as 64-bit Excel on Windows, with the constants in the VBA project's properties |

## Arrays

- **Fixed and dynamic arrays**, of several dimensions and with any lower bound: `Dim a(1 To 3, 0 To 5) As Double`.
- **Arrays of any type**, including objects, classes and fixed-length strings: `Dim parts(3) As Range`.
- **`ReDim` and `ReDim Preserve`.** With `Preserve`, only the last dimension's upper bound can change; anything else is error 9.
- **An array inside a user-defined type** can be used the same way: `ReDim p.Values(1 To n)`, `Erase p.Values`.
- **`Erase`** resets a fixed array and empties a dynamic one.
- **Assigning an array copies it.**
- **An index out of bounds** is error 9. A fractional index rounds halves to even.
- **Returning an array** from a function spills in the sheet: a one-dimensional array fills a row.

## Operators

| Operators | Notes |
|---|---|
| `+` `-` `*` `/` `^` | `+` joins two Strings, and adds when one side is a number: `"1" + "2"` is `"12"` and `"1" + 2` is 3. `/` by zero is error 11 |
| `\` `Mod` | Round both sides to whole numbers first, halves to even. `-7 Mod 3` is -1 |
| `&` | Joins text |
| `=` `<>` `<` `<=` `>` `>=` | Follow `Option Compare` for text |
| `And` `Or` `Not` `Xor` `Eqv` `Imp` | Work on bits for numbers: `5 And 3` is 1. Both sides are always evaluated |
| `Like` | `?`, `*`, `#`, `[a-c]` and `[!a-c]` |
| `Is`, `TypeOf … Is` | `TypeOf` knows `Object`, `Range`, `Worksheet`, `Workbook`, `Application`, `WorksheetFunction`, `Dictionary`, `Collection` and your own classes |
| `d!key` | The same as `d("key")` |

**Decimals.** VBA works out an expression of `Single`, `Double` and `Date` variables with more digits than it stores, and Codcel does the same. `Int(120 * 0.825)` is 98: the product is just below 99, though a variable would hold 99. It is rounded when it is stored, compared, or given to a `Variant`. In `Variant` variables every step is rounded. To avoid surprises with money, use `Currency`, or `Round` before `Int`.

**Numbers next to text.** A number in a `Variant`, which a cell's value is too, is compared with a `String` or with text in quotes as text. With 10 in A1, `Range("A1").Value < "9"` is therefore True, and `Range("A1").Value = "10.0"` is False. A declared number is compared as a number: with `Dim n As Long` and `n = 10`, `n > "9"` is True. Codcel follows VBA in both. Compare with `9`, without quotes, to be sure.

A `Single` next to a `Double` is compared as a `Single`: with `Dim rate As Single` and `rate = 0.1`, the test `If rate = 0.1` is True.

A sum of two whole-number literals or typed variables keeps their type. `32767 + 1` is therefore error 6, as in VBA; write `32767& + 1`.

## Statements

| Statement | Notes |
|---|---|
| `If … ElseIf … Else`, on one line or several | Null counts as False |
| `Select Case` | With lists, `1 To 5` and `Is > 5` |
| `For … To … Step … Next` | The end and the step are evaluated once, as in VBA |
| `For Each … In` | Over arrays, ranges, collections, a dictionary's keys and some of the sheets (`Worksheets(Array("A", "B"))`). When the loop has gone through all of them, its variable is Nothing, or Empty for a Variant |
| `Do While`, `Do Until`, `Loop While`, `Loop Until`, `While … Wend` | |
| `With` | On ranges, sheets, objects and user-defined types |
| `Exit For`, `Exit Do`, `Exit Function`, `Exit Sub` | |
| `GoTo`, `GoSub … Return`, line labels and numbers | Also `On x GoTo a, b` and `On x GoSub a, b` |
| `Let`, `Set`, `Call` | |
| `Debug.Print`, `Debug.Assert` | Show nothing and never stop the code. Their arguments are evaluated, so a function they call runs and an error in them is raised, as in VBA |
| `DoEvents`, `Application.Volatile` | Accepted, and do nothing |

### Text statements

| Statement | What it does |
|---|---|
| `Mid(s, 1, 3) = "XYZ"` | Replaces characters in place. The length of `s` doesn't change |
| `LSet s = "ab"`, `RSet s = "ab"` | Aligns text left or right within the length of `s`. `LSet a = b` copies a variable of a user-defined type to another of the same type |

## Procedures

- **`ByRef` and `ByVal`.** `ByRef` is the default, as in VBA, and changes reach the caller's variable, also through a variable declared `As Object`. There, as in VBA, the variable you pass must have the parameter's own type: a `Variant` or `Integer` given to a `ByRef … As Long` is error 13.
- **`Optional` arguments**, with or without a default, and `IsMissing`.
- **`ParamArray`.**
- **`Property Get`, `Let` and `Set`**, in standard and class modules.
- **Named arguments** when calling your own procedures and VBA's built-in functions: `Rate(Age:=40, Term:=10)`, `Replace(s, Find:="a", Replace:="b")`.
- **Calls** to other `Function`s and `Sub`s in any standard module, and recursion.
- **Procedures behind a sheet or the workbook**, called by code name: `Sheet1.Rate(2)`, `ThisWorkbook.Twice(4)`. There, `Range` and `Cells` with nothing before them, and `Me`, are that sheet's.
- **`End`** stops the function, whose cell shows `#VALUE!`, and clears every module-level and `Static` variable.

**Arguments from cells.** Excel converts a cell's value to the type of the parameter before the call, and so does Codcel. Text passed to `ByVal Age As Integer` shows `#VALUE!`, and 40000 shows `#NUM!`. A `Variant` or `Range` parameter receives the cell itself.

**Results in cells:**

| The function returns | The cell shows |
|---|---|
| A number, text or Boolean | That value |
| A Date | Its serial number |
| Empty or Null | 0 |
| `CVErr(xlErrNA)` | `#N/A` |
| An array | The array, spilled |
| Nothing, because an error was not handled | `#VALUE!` |

## Classes

A function can create and use objects of the workbook's own class modules:

```vbnet
' In the class module Account
Private balance As Double

Public Sub Pay(ByVal amount As Double)
    balance = balance + amount
End Sub

Public Property Get Total() As Double
    Total = balance
End Property
```

```vbnet
' In a standard module
Public Function PaidTwice(ByVal amount As Double) As Double
    Dim a As New Account
    a.Pay amount
    a.Pay amount
    PaidTwice = a.Total
End Function
```

These work as in VBA:

- `Private` and `Public` variables, `Sub`, `Function`, `Property Get`, `Let` and `Set`, and `Me`;
- `New`, `As New`, and `Class_Initialize`;
- objects in arrays, collections, dictionaries, user-defined types and other objects;
- a default member (`Attribute Value.VB_UserMemId = 0`), and `For Each` over a class that returns a `Collection`'s enumerator;
- variables declared `As Object` or `As Variant`, whose members are found when the code runs;
- `Is`, `TypeOf` and `TypeName`;
- `Implements`, with variables declared as the interface;
- events between your own classes: `Event`, `RaiseEvent` and `WithEvents`;
- `Static` variables in methods, one for each object;
- a class with an instance of its own name (`Attribute VB_PredeclaredId = True`).

An event's handlers run in the order the objects were connected. As in VBA, `RaiseEvent` ignores an error a handler doesn't handle, and carries on.

`Class_Terminate` is [not supported](./not-supported.md#language).

!!! warning "Objects that refer to each other"
    Two objects that each hold the other are never freed, as in VBA. In Excel the memory comes back when Excel closes. In a server that runs for weeks it adds up, so set one of the references to `Nothing` before the function ends.

## Error handling

| VBA | Notes |
|---|---|
| `On Error GoTo label`, `On Error GoTo 0`, `On Error GoTo -1` | |
| `On Error Resume Next` | |
| `Resume`, `Resume Next`, `Resume label` | |
| `Err.Number`, `Err.Description`, `Err.Source`, `Err.Clear`, `Err` on its own, `Erl` | `Err` alone is its number |
| `Err.Raise number, source, description` | `vbObjectError + 513` works |
| `Error 5`, `Error(5)` | The old statement, and the text of an error |

Run-time errors have VBA's numbers, so `If Err.Number = 11 Then` works as before. These are the common ones:

| Number | Meaning |
|---|---|
| 5 | Invalid procedure call or argument |
| 6 | Overflow |
| 9 | Subscript out of range |
| 11 | Division by zero |
| 13 | Type mismatch |
| 28 | Out of stack space: also a [regular expression](./objects.md#regexp) that takes too long |
| 91 | Object variable not set |
| 94 | Invalid use of Null |
| 438 | Object doesn't support this property or method |
| 453 | A DLL function was called; see [DLL calls](./when-not-converted.md#dll-functions) |
| 457 | The key already exists |
| 1004 | A worksheet function failed, or a cell can't be read |

## Constants

Your own `Const`s and `Enum`s convert. So does **every named constant of VBA and Excel**: `vbCrLf`, `vbYes`, `vbUpperCase`, `vbKeyA`, `xlUp`, `xlErrNA`, `xlCalculationManual`, `rgbTomato` and the rest. `BinaryCompare` and `TextCompare`, which belong to the Scripting library, work too.

For a constant of any other library, declare it yourself: `Const ForReading = 1`.
