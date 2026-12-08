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
| `String * 10` | Yes | Padded with spaces or cut to its length. The length must be a number, not a constant |
| `Variant` | Yes | Keeps VBA's types, and Empty, Null, error values and missing arguments. Overflow widens Integer to Long to Double |
| `Object`, `Range`, `Worksheet` | Yes | See [Ranges and Objects](./objects.md) |
| `Collection`, `Dictionary`, `Scripting.Dictionary` | Yes | Also with `As New` |
| `Type … End Type` | Yes | With array, nested and object fields. Assigning one copies it |
| `Enum … End Enum` | Yes | A `Long`. Both `High` and `Level.High` work |
| `LongLong`, `LongPtr`, `Decimal` | **No** | Use `Long`, `Double` or `Currency` |
| Your own class modules | **No** | See [What Is Not Supported](./not-supported.md#language) |

Type suffixes (`x%`, `x&`, `x!`, `x#`, `x@`, `x$`) work in names and numbers. So do `&H` and `&O` numbers and `#1/15/2024#` dates.

## Declarations

| VBA | Notes |
|---|---|
| `Dim`, `Const` | In procedures and modules |
| `Private`, `Public` and `Dim` at the top of a module | Module-level variables keep their values [between calls](./differences.md#values-kept-between-calls) |
| `Static x`, `Static Function` | The same |
| Undeclared variables | Work as in VBA when the module has no `Option Explicit`. [Use `Option Explicit` anyway](./not-supported.md#names-codcel-doesnt-know) |
| `Option Explicit`, `Option Base 0` or `1`, `Option Compare Binary` or `Text` | `Option Private Module` hides a module's functions from cells, as in Excel |
| `#If`, `#ElseIf`, `#Else`, `#Const` | Read as 64-bit Excel on Windows |

## Arrays

- **Fixed and dynamic arrays**, of several dimensions and with any lower bound: `Dim a(1 To 3, 0 To 5) As Double`.
- **`ReDim` and `ReDim Preserve`.** With `Preserve`, only the last dimension's upper bound can change; anything else is error 9.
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
| `Is`, `TypeOf … Is` | `TypeOf` knows `Object`, `Range`, `Worksheet`, `Dictionary` and `Collection` |

A sum of two whole-number literals or typed variables keeps their type. `32767 + 1` is therefore error 6, as in VBA; write `32767& + 1`.

## Statements

| Statement | Notes |
|---|---|
| `If … ElseIf … Else`, on one line or several | Null counts as False |
| `Select Case` | With lists, `1 To 5` and `Is > 5` |
| `For … To … Step … Next` | The end and the step are evaluated once, as in VBA |
| `For Each … In` | Over arrays, ranges, collections and a dictionary's keys |
| `Do While`, `Do Until`, `Loop While`, `Loop Until`, `While … Wend` | |
| `With` | On ranges, sheets, objects and user-defined types |
| `Exit For`, `Exit Do`, `Exit Function`, `Exit Sub` | |
| `GoTo`, `GoSub … Return`, line labels and numbers | |
| `Let`, `Set`, `Call` | |
| `Debug.Print`, `Debug.Assert`, `DoEvents`, `Application.Volatile` | Accepted, and do nothing |

### Text statements

| Statement | What it does |
|---|---|
| `Mid(s, 1, 3) = "XYZ"` | Replaces characters in place. The length of `s` doesn't change |
| `LSet s = "ab"`, `RSet s = "ab"` | Aligns text left or right within the length of `s` |

## Procedures

- **`ByRef` and `ByVal`.** `ByRef` is the default, as in VBA, and changes reach the caller's variable.
- **`Optional` arguments**, with or without a default, and `IsMissing`.
- **`ParamArray`.**
- **Named arguments** when calling your own procedures: `Rate(Age:=40, Term:=10)`.
- **Calls** to other `Function`s and `Sub`s in any standard module, and recursion.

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

## Error handling

| VBA | Notes |
|---|---|
| `On Error GoTo label`, `On Error GoTo 0`, `On Error GoTo -1` | |
| `On Error Resume Next` | |
| `Resume`, `Resume Next`, `Resume label` | |
| `Err.Number`, `Err.Description`, `Err.Clear` | `Err.Source` and the other members are not converted |
| `Err.Raise number, source, description` | The number and description are kept; the source is ignored. `vbObjectError + 513` works |

Run-time errors have VBA's numbers, so `If Err.Number = 11 Then` works as before. These are the common ones:

| Number | Meaning |
|---|---|
| 5 | Invalid procedure call or argument |
| 6 | Overflow |
| 9 | Subscript out of range |
| 11 | Division by zero |
| 13 | Type mismatch |
| 91 | Object variable not set |
| 94 | Invalid use of Null |
| 438 | Object doesn't support this property or method |
| 453 | A DLL function was called; see [DLL calls](./when-not-converted.md#dll-functions) |
| 457 | The key already exists |
| 1004 | A worksheet function failed, or a cell can't be read |

## Constants

Your own `Const`s and `Enum`s convert. So do these built-in constants:

| Group | Constants |
|---|---|
| Text | `vbCrLf` `vbNewLine` `vbCr` `vbLf` `vbTab` `vbNullString` `vbNullChar` `vbBack` `vbFormFeed` `vbVerticalTab` |
| Comparing | `vbBinaryCompare` `vbTextCompare` `vbDatabaseCompare` |
| Days | `vbSunday` `vbMonday` `vbTuesday` `vbWednesday` `vbThursday` `vbFriday` `vbSaturday` `vbUseSystemDayOfWeek` |
| First week of the year | `vbFirstJan1` `vbFirstFourDays` `vbFirstFullWeek` `vbUseSystem` |
| Formatting | `vbTrue` `vbFalse` `vbUseDefault` `vbGeneralDate` `vbLongDate` `vbShortDate` `vbLongTime` `vbShortTime` |
| Types (`VarType`) | `vbEmpty` `vbNull` `vbInteger` `vbLong` `vbSingle` `vbDouble` `vbCurrency` `vbDate` `vbString` `vbObject` `vbError` `vbBoolean` `vbVariant` `vbDataObject` `vbDecimal` `vbByte` `vbLongLong` `vbUserDefinedType` `vbArray` |
| Errors | `vbObjectError` |
| Cell errors (`CVErr`) | `xlErrNull` `xlErrDiv0` `xlErrValue` `xlErrRef` `xlErrName` `xlErrNum` `xlErrNA` |
| Ranges | `xlUp` `xlDown` `xlToLeft` `xlToRight` `xlA1` `xlR1C1` |

For any other built-in constant, such as `vbYes` or `vbUpperCase`, declare it yourself: `Const vbYes = 6`.
