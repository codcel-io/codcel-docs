---
description: "Every built-in VBA function Codcel converts to Rust: syntax, behaviour, errors and examples."
---

<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

# VBA Built-in Functions

Codcel converts calls to these 123 built-in VBA functions. Each one follows VBA's rules, not the rules of the Excel function with the same name.

- **Not in this list?** Codcel doesn't convert it. See [what to use instead](./not-supported.md#built-in-functions).
- **Excel's own functions**, such as `WorksheetFunction.VLookup`, are on [Worksheet Functions in VBA](./worksheet-functions.md).
- **Named arguments** work: `Replace(Expression:=s, Find:="a", Replace:="b")`. The names are VBA's own, as the editor shows them.
- **Errors** are VBA run-time errors. `On Error` can handle them; if nothing does, the cell shows `#VALUE!`. Every function raises error 13 (type mismatch) for a value it can't read.
- The `VBA.` prefix works: `VBA.Left(s, 3)`.

## All functions

| | |
|---|---|
| **A** | [`Abs`](#abs) · [`Array`](#array) · [`Asc`](#asc) · [`AscB`](#ascb-chrb-instrb-leftb-lenb-midb-rightb) · [`AscW`](#ascw) · [`Atn`](#atn) |
| **C** | [`CallByName`](#callbyname) · [`CBool`](#cbool) · [`CByte`](#cbyte) · [`CCur`](#ccur) · [`CDate`](#cdate) · [`CDbl`](#cdbl) · [`CDec`](#cdec) · [`Choose`](#choose) · [`Chr`](#chr) · [`ChrB`](#ascb-chrb-instrb-leftb-lenb-midb-rightb) · [`ChrW`](#chrw) · [`CInt`](#cint) · [`CLng`](#clng) · [`CLngLng`](#clnglng-clngptr) · [`CLngPtr`](#clnglng-clngptr) · [`Cos`](#cos) · [`CSng`](#csng) · [`CStr`](#cstr) · [`CVar`](#cvar) · [`CVDate`](#cvdate) · [`CVErr`](#cverr) |
| **D** | [`Date`](#date) · [`DateAdd`](#dateadd) · [`DateDiff`](#datediff) · [`DatePart`](#datepart) · [`DateSerial`](#dateserial) · [`DateValue`](#datevalue) · [`Day`](#day) · [`DDB`](#ddb) |
| **E** | [`Error`](#error) · [`Exp`](#exp) |
| **F** | [`Filter`](#filter) · [`Fix`](#fix) · [`Format`](#format) · [`FormatCurrency`](#formatcurrency) · [`FormatDateTime`](#formatdatetime) · [`FormatNumber`](#formatnumber) · [`FormatPercent`](#formatpercent) · [`FV`](#fv) |
| **H** | [`Hex`](#hex) · [`Hour`](#hour) |
| **I** | [`IIf`](#iif) · [`InStr`](#instr) · [`InStrB`](#ascb-chrb-instrb-leftb-lenb-midb-rightb) · [`InStrRev`](#instrrev) · [`Int`](#int) · [`IPmt`](#ipmt) · [`IRR`](#irr) · [`IsArray`](#isarray) · [`IsDate`](#isdate) · [`IsEmpty`](#isempty) · [`IsError`](#iserror) · [`IsMissing`](#ismissing) · [`IsNull`](#isnull) · [`IsNumeric`](#isnumeric) · [`IsObject`](#isobject) |
| **J** | [`Join`](#join) |
| **L** | [`LBound`](#lbound) · [`LCase`](#lcase) · [`Left`](#left) · [`LeftB`](#ascb-chrb-instrb-leftb-lenb-midb-rightb) · [`Len`](#len) · [`LenB`](#ascb-chrb-instrb-leftb-lenb-midb-rightb) · [`Log`](#log) · [`LTrim`](#ltrim) |
| **M** | [`Mid`](#mid) · [`MidB`](#ascb-chrb-instrb-leftb-lenb-midb-rightb) · [`Minute`](#minute) · [`MIRR`](#mirr) · [`Month`](#month) · [`MonthName`](#monthname) |
| **N** | [`Now`](#now) · [`NPer`](#nper) · [`NPV`](#npv) |
| **O** | [`Oct`](#oct) |
| **P** | [`Partition`](#partition) · [`Pmt`](#pmt) · [`PPmt`](#ppmt) · [`PV`](#pv) |
| **Q** | [`QBColor`](#qbcolor) |
| **R** | [`Randomize`](#randomize) · [`Rate`](#rate) · [`Replace`](#replace) · [`RGB`](#rgb) · [`Right`](#right) · [`RightB`](#ascb-chrb-instrb-leftb-lenb-midb-rightb) · [`Rnd`](#rnd) · [`Round`](#round) · [`RTrim`](#rtrim) |
| **S** | [`Second`](#second) · [`Sgn`](#sgn) · [`Sin`](#sin) · [`SLN`](#sln) · [`Space`](#space) · [`Split`](#split) · [`Sqr`](#sqr) · [`Str`](#str) · [`StrComp`](#strcomp) · [`StrConv`](#strconv) · [`String`](#string) · [`StrReverse`](#strreverse) · [`Switch`](#switch) · [`SYD`](#syd) |
| **T** | [`Tan`](#tan) · [`Time`](#time) · [`Timer`](#timer) · [`TimeSerial`](#timeserial) · [`TimeValue`](#timevalue) · [`Trim`](#trim) · [`TypeName`](#typename) |
| **U** | [`UBound`](#ubound) · [`UCase`](#ucase) |
| **V** | [`Val`](#val) · [`VarType`](#vartype) |
| **W** | [`Weekday`](#weekday) · [`WeekdayName`](#weekdayname) |
| **Y** | [`Year`](#year) |

---

## Text functions

Positions count from 1. VBA text is UTF-16, so an emoji counts as two characters, as it does in Excel. Functions marked **$** also have a String form (`Left$`, `Mid$`). The plain form returns Null for Null; the String form raises error 94.

Where a function takes *compare*, use `vbBinaryCompare` (case matters) or `vbTextCompare` (case ignored). If you leave it out, the module's `Option Compare` decides.

### Asc

```vbnet
Asc(text)
```

The Windows-1252 code of the first character. A character that code page doesn't have gives the code of the nearest one it has, or 63 (`?`). Empty text is error 5.

- `Asc("A")` is `65`
- `Asc("€")` is `128`
- `Asc("")` raises error 5

### AscB, ChrB, InStrB, LeftB, LenB, MidB, RightB

```vbnet
AscB(text)
ChrB(code)
InStrB([start,] text, find [, compare])
LeftB(text, bytes)
LenB(value)
MidB(text, start [, bytes])
RightB(text, bytes)
```

The functions without `B`, counted in bytes. A character is two bytes.

- `LenB("abcd")` is `8`
- `InStrB(1, "abAB", "b", vbBinaryCompare)` is `3`

### AscW

```vbnet
AscW(text)
```

The Unicode (UTF-16) code of the first character, as an Integer. Codes above 32767 are negative.

- `AscW("€")` is `8364`

### Chr

```vbnet
Chr(code)
```

**$** The character with this Windows-1252 code, 0 to 255. Any other code is error 5.

- `Chr(65)` is `"A"`
- `Chr(128)` is `"€"`
- `Chr(256)` raises error 5

### ChrW

```vbnet
ChrW(code)
```

**$** The character with this Unicode (UTF-16) code, -32768 to 65535.

- `ChrW(8364)` is `"€"`

### Filter

```vbnet
Filter(array, match [, include [, compare]])
```

The items of an array of text that contain *match*, in a new array from 0. With *include* False, the items that don't. No items gives an empty array, whose `UBound` is -1.

- `Filter(Array("ab", "b", "Bc", "d"), "b")` holds `"ab"` and `"b"`
- `Filter(Array("ab", "b", "Bc", "d"), "b", False)` holds `"Bc"` and `"d"`

### InStr

```vbnet
InStr([start,] text, find [, compare])
```

The position of the first *find* in *text* at or after *start*; 0 when there is none. To give *compare* you must also give *start*.

- `InStr("Codcel", "c")` is `4`
- `InStr(1, "Codcel", "C", vbTextCompare)` is `1`
- `InStr("Codcel", "x")` is `0`

### InStrRev

```vbnet
InStrRev(text, find [, start [, compare]])
```

The position of the last *find* in *text*; 0 when there is none. The position is still counted from the left.

- `InStrRev("a/b/c", "/")` is `4`

### Join

```vbnet
Join(array [, delimiter])
```

The items of a one-dimensional array as one text. The delimiter is a space unless given.

- `Join(Array("a", "b", "c"), "-")` is `"a-b-c"`
- `Join(Array("a", "b"))` is `"a b"`

### LCase

```vbnet
LCase(text)
```

**$** The text in lower case.

- `LCase("Codcel")` is `"codcel"`

### Left

```vbnet
Left(text, length)
```

**$** The first *length* characters. A negative length is error 5.

- `Left("Codcel", 3)` is `"Cod"`
- `Left("Codcel", -1)` raises error 5

### Len

```vbnet
Len(value)
```

The number of characters of the value as text; 0 for Empty.

- `Len("Codcel")` is `6`
- `Len(Empty)` is `0`

### LTrim

```vbnet
LTrim(text)
```

**$** The text without spaces at the start.

- `"[" & LTrim("  a ") & "]"` is `"[a ]"`

### Mid

```vbnet
Mid(text, start [, length])
```

**$** The characters from *start*, to the end unless *length* is given. A start below 1 is error 5; a start past the end gives "". For `Mid(s, 1, 3) = "XYZ"`, see the [Mid statement](./language.md#text-statements).

- `Mid("Codcel", 2, 3)` is `"odc"`
- `Mid("Codcel", 4)` is `"cel"`
- `Mid("Codcel", 0)` raises error 5

### Replace

```vbnet
Replace(text, find, replacement [, start [, count [, compare]]])
```

**$** The text with *find* replaced. With *start*, the result begins there: the text before it is dropped, as in VBA. *count* limits the number of replacements; -1 means all.

- `Replace("a-b-c", "-", "+")` is `"a+b+c"`
- `Replace("a-b-c", "-", "+", 1, 1)` is `"a+b-c"`
- `Replace("a-b-c", "-", "+", 3)` is `"b+c"`

### Right

```vbnet
Right(text, length)
```

**$** The last *length* characters. A negative length is error 5.

- `Right("Codcel", 3)` is `"cel"`

### RTrim

```vbnet
RTrim(text)
```

**$** The text without spaces at the end.

- `"[" & RTrim(" a  ") & "]"` is `"[ a]"`

### Space

```vbnet
Space(count)
```

**$** That many spaces.

- `"[" & Space(3) & "]"` is `"[   ]"`

### Split

```vbnet
Split(text [, delimiter [, limit [, compare]]])
```

An array of Strings, starting at index 0, with the parts between delimiters. The delimiter is a space unless given, and *limit* is the most parts to return. Empty text gives an empty array, whose `UBound` is -1.

- `Split("a,b,c", ",")(1)` is `"b"`
- `UBound(Split("a,b,c", ",", 2))` is `1`
- `UBound(Split("", ","))` is `-1`

### StrComp

```vbnet
StrComp(text1, text2 [, compare])
```

-1 when *text1* sorts first, 0 when they are equal, 1 when it sorts last.

- `StrComp("a", "B", vbTextCompare)` is `-1`
- `StrComp("a", "B", vbBinaryCompare)` is `1`

### StrConv

```vbnet
StrConv(text, conversion[, locale])
```

Text in another form: `vbUpperCase`, `vbLowerCase`, `vbProperCase`, or `vbUnicode` and `vbFromUnicode` between text and bytes. The conversions for East Asian text, and two at once, are error 5, as in Excel on a western PC. *locale* can be the number of any locale that uses the same characters (code page 1252), such as 1033 or 2057, and changes nothing.

- `StrConv("hello world", vbProperCase)` is `"Hello World"`

### String

```vbnet
String(count, character)
```

**$** One character repeated: the first character of a text, or a Windows-1252 code.

- `String(3, "ab")` is `"aaa"`
- `String(3, 65)` is `"AAA"`

### StrReverse

```vbnet
StrReverse(text)
```

The characters in reverse order. Null is error 94.

- `StrReverse("abc")` is `"cba"`

### Trim

```vbnet
Trim(text)
```

**$** The text without spaces at both ends. Spaces inside are kept, unlike Excel's `TRIM`. Tabs and non-breaking spaces are not removed.

- `Trim("  a  b  ")` is `"a  b"`

### UCase

```vbnet
UCase(text)
```

**$** The text in upper case.

- `UCase("Codcel")` is `"CODCEL"`

---

## Formatting functions

These follow the project's [locale](./differences.md#numbers-and-dates-in-text). The examples use English (United States).

### Format

```vbnet
Format(value [, format [, firstDayOfWeek [, firstWeekOfYear]]])
```

**$** The value as text in a VBA format. This is VBA's own format language, not the one of Excel's `TEXT`. Halves round away from zero, unlike `Round`. See [Format patterns](#format-patterns) below.

- `Format(1234.5, "#,##0.00")` is `"1,234.50"`
- `Format(2.5, "0")` is `"3"`
- `Format(-5, "0;(0)")` is `"(5)"`
- `Format(#1/15/2024#, "yyyy-mm-dd")` is `"2024-01-15"`

### FormatCurrency

```vbnet
FormatCurrency(value [, digits [, leadingDigit [, parentheses [, group]]]])
```

The number with the currency symbol of the project's settings. The arguments are those of `FormatNumber`.

- `FormatCurrency(1234.5)` is `"$1,234.50"`
- `FormatCurrency(-1234.5)` is `"-$1,234.50"`

### FormatDateTime

```vbnet
FormatDateTime(date [, format])
```

The date in a format of the locale: `vbGeneralDate` (the default), `vbLongDate`, `vbShortDate`, `vbLongTime` or `vbShortTime`.

- `FormatDateTime(#1/15/2024#, vbShortDate)` is `"1/15/2024"`
- `FormatDateTime(#1/15/2024#, vbLongDate)` is `"Monday, January 15, 2024"`
- `FormatDateTime(#1/15/2024 2:30:00 PM#, vbShortTime)` is `"14:30"`

### FormatNumber

```vbnet
FormatNumber(value [, digits [, leadingDigit [, parentheses [, group]]]])
```

The number with *digits* decimals (2 unless given). The last three arguments are `vbTrue`, `vbFalse` or `vbUseDefault`: a zero before the decimal point, negatives in parentheses, and thousands separators. Null and Empty give "".

- `FormatNumber(1234.567)` is `"1,234.57"`
- `FormatNumber(-1234.5, 1, vbTrue, vbTrue, vbFalse)` is `"(1234.5)"`

### FormatPercent

```vbnet
FormatPercent(value [, digits [, leadingDigit [, parentheses [, group]]]])
```

The number times 100, followed by `%`. The arguments are those of `FormatNumber`.

- `FormatPercent(0.256, 1)` is `"25.6%"`

### Format patterns

**Named formats:**

| Name | `Format(1234.5, …)` or a date |
|---|---|
| `"General Number"` | `1234.5` |
| `"Currency"` | `$1,234.50` |
| `"Fixed"` | `1234.50` |
| `"Standard"` | `1,234.50` |
| `"Percent"` | `123450.00%` |
| `"Scientific"` | `1.23E+03` |
| `"Yes/No"`, `"True/False"`, `"On/Off"` | `Yes`, `True`, `On` (`No`, `False`, `Off` for zero) |
| `"General Date"`, `"Long Date"`, `"Medium Date"`, `"Short Date"` | The date in the locale's format |
| `"Long Time"`, `"Medium Time"`, `"Short Time"` | The time |

**Your own patterns:**

| For | Characters |
|---|---|
| Numbers | `0` a digit or zero, `#` a digit or nothing, `.` the decimal point, `,` thousands (after the last digit it divides by 1,000: `"#,##0,"`), `%` times 100, `E+` `E-` exponent. Up to four sections separated by `;`: positive; negative; zero; Null |
| Dates | `yyyy` `yy`, `mmmm` `mmm` `mm` `m`, `dddd` `ddd` `dd` `d`, `q` quarter, `y` day of the year, `w` weekday, `ww` week, `c` the general date |
| Times | `hh` `h`, `nn` `n` (minutes), `ss` `s`, `AM/PM`, `am/pm`, `A/P`, `a/p` |
| Text | `@` a character or a space, `&` a character or nothing, `<` lower case, `>` upper case, `!` fill from the left |
| Literal text | `"in quotes"` or `\x` for one character |

Text between digits stays where the pattern has it: `Format(2079460001, "00000 000000")` is `"02079 460001"`. The digits fill the pattern from the right.

`.` and `,` in a pattern always mean the decimal point and the thousands separator. The result has the locale's.

---

## Conversion functions

Text is read with the project's [locale](./differences.md#numbers-and-dates-in-text). Text that can't be read is error 13, and a number that doesn't fit the type is error 6. Conversions to whole numbers round halves to the even number, as VBA does: `CInt(2.5)` is 2 and `CInt(3.5)` is 4.

### CBool

```vbnet
CBool(value)
```

False for zero, True for any other number. Reads "True" and "False" in any case.

- `CBool(0)` is `False`
- `CBool(5)` is `True`
- `CBool("True")` is `True`

### CByte

```vbnet
CByte(value)
```

A Byte, 0 to 255.

- `CByte(255)` is `255`
- `CByte(256)` raises error 6

### CCur

```vbnet
CCur(value)
```

A Currency: four decimals.

- `CCur(1.23456)` is `1.2346`

### CDate

```vbnet
CDate(value)
```

A Date from a number (its serial) or from text, in the locale's order or as `yyyy-mm-dd`.

- `Format(CDate("2024-01-15"), "d mmm yyyy")` is `"15 Jan 2024"`
- `CDate("abc")` raises error 13

### CDbl

```vbnet
CDbl(value)
```

A Double. Reads thousands separators, exponents, `&H` and `&O` numbers, and parentheses for negatives.

- `CDbl("1.5")` is `1.5`
- `CDbl("(5)")` is `-5`
- `CDbl("abc")` raises error 13

### CDec

```vbnet
CDec(value)
```

A Decimal: up to 29 digits, 28 of them after the point. `+ - * /` with a Decimal give a Decimal, also when the other operand is a Double or a Date. A Double is read as its 15 significant digits. A cell gets the result as a Double, as every number in a cell is.

- `CDec("0.1") + CDec("0.2")` is exactly `0.3`
- `CDec(1) / 3` is `0.3333333333333333333333333333`
- `CDec("1E+29")` raises error 6

### CInt

```vbnet
CInt(value)
```

An Integer, -32,768 to 32,767, halves rounded to even.

- `CInt(2.5)` is `2`
- `CInt(3.5)` is `4`
- `CInt(40000)` raises error 6

### CLng

```vbnet
CLng(value)
```

A Long, -2,147,483,648 to 2,147,483,647, halves rounded to even.

- `CLng(2.5)` is `2`
- `CLng("&HFF")` is `255`

### CLngLng, CLngPtr

```vbnet
CLngLng(value)
CLngPtr(value)
```

A `LongLong`: a whole number of 64 bits. Halves round to even, as in [`CLng`](#clng).

- `CLngLng("3000000000")` is `3000000000`

### CSng

```vbnet
CSng(value)
```

A Single: about 7 significant digits.

- `CStr(CSng(0.1))` is `"0.1"`

### CStr

```vbnet
CStr(value)
```

The value as a String. Empty gives "", and an error value gives text such as "Error 2042". Null is error 94.

- `CStr(1.5)` is `"1.5"`
- `CStr(True)` is `"True"`
- `CStr(Null)` raises error 94

### CVar

```vbnet
CVar(value)
```

The value as a Variant, keeping its type.

- `TypeName(CVar(1))` is `"Integer"`

### CVDate

```vbnet
CVDate(value)
```

The same as `CDate`.

- `TypeName(CVDate(45306))` is `"Date"`

### CVErr

```vbnet
CVErr(number)
```

An error value for a cell: `CVErr(xlErrNA)` shows `#N/A`. A number that isn't one of the [`xlErr…` constants](./language.md#constants) shows `#VALUE!`.

- `IsError(CVErr(xlErrNA))` is `True`

### Hex

```vbnet
Hex(number)
```

**$** The number in hexadecimal. Negative numbers are written at the width of their type: 16 bits for an Integer, 32 for a Long, 64 for any other type.

- `Hex(255)` is `"FF"`
- `Hex(-1)` is `"FFFF"`

### Oct

```vbnet
Oct(number)
```

**$** The number in octal, with the same widths as `Hex`.

- `Oct(8)` is `"10"`

### Str

```vbnet
Str(number)
```

The number as text with a leading space for a positive number. The decimal point is always `.`.

- `Str(12)` is `" 12"`
- `Str(-12)` is `"-12"`

### Val

```vbnet
Val(text)
```

The number at the start of the text, 0 when there is none. The decimal point is always `.`, whatever the locale.

- `Val("12.5 kg")` is `12.5`
- `Val("&HFF")` is `255`
- `Val("abc")` is `0`

---

## Math functions

VBA's `Round` and `Log` are not Excel's `ROUND` and `LOG`. To get Excel's, call `WorksheetFunction.Round` and `WorksheetFunction.Log`.

### Abs

```vbnet
Abs(number)
```

The number without its sign. It keeps the number's type.

- `Abs(-2.5)` is `2.5`

### Atn

```vbnet
Atn(number)
```

The arctangent, in radians.

- `Atn(1) * 4` is about `3.14159265`

### Cos

```vbnet
Cos(radians)
```

The cosine.

- `Cos(0)` is `1`

### Exp

```vbnet
Exp(number)
```

*e* to the power of the number. A result too large for a Double is error 6.

- `Exp(1)` is about `2.71828183`
- `Exp(1000)` raises error 6

### Fix

```vbnet
Fix(number)
```

The number without its decimals: it rounds towards zero.

- `Fix(-2.5)` is `-2`

### Int

```vbnet
Int(number)
```

The number rounded down to a whole number.

- `Int(-2.5)` is `-3`

### Log

```vbnet
Log(number)
```

The **natural** logarithm. Zero or a negative number is error 5.

- `Log(10)` is about `2.30258509`
- `Log(0)` raises error 5

### Partition

```vbnet
Partition(number, start, stop, interval)
```

The range of numbers that *number* falls in, as text. Both sides are as wide as the widest can be.

- `Partition(5, 0, 100, 10)` is `"  0:  9"`
- `Partition(101, 0, 100, 10)` is `"101:   "`

### QBColor

```vbnet
QBColor(number)
```

One of 16 colours, 0 to 15, as a Long. Any other number is error 5.

- `QBColor(12)` is `255`

### Randomize

```vbnet
Randomize [number]
```

Starts a new sequence for `Rnd`, from *number* or the time. Converted functions that use it are [volatile](./differences.md#functions-that-change-every-time).

### RGB

```vbnet
RGB(red, green, blue)
```

A colour as a Long. A part above 255 counts as 255; a negative one is error 5.

- `RGB(1, 2, 3)` is `197121`

### Rnd

```vbnet
Rnd [(number)]
```

A random Single from 0 up to, but not including, 1. This is VBA's own generator, so it gives VBA's sequence. `Rnd(0)` repeats the last number, and a negative number always gives the same one. Functions that use it are [volatile](./differences.md#functions-that-change-every-time).

- `Rnd(-1)` is about `0.224007`

### Round

```vbnet
Round(number [, digits])
```

Rounds halves to the **even** digit ("banker's rounding"), unlike Excel's `ROUND`. *digits* is 0 to 22; anything else is error 5.

- `Round(2.5)` is `2`
- `Round(3.5)` is `4`
- `Round(1234, -2)` raises error 5
- `WorksheetFunction.Round(2.5, 0)` is `3`

### Sgn

```vbnet
Sgn(number)
```

-1, 0 or 1, by the number's sign.

- `Sgn(-12)` is `-1`

### Sin

```vbnet
Sin(radians)
```

The sine.

- `Sin(1)` is about `0.84147098`

### Sqr

```vbnet
Sqr(number)
```

The square root. A negative number is error 5.

- `Sqr(16)` is `4`
- `Sqr(-1)` raises error 5

### Tan

```vbnet
Tan(radians)
```

The tangent.

- `Tan(1)` is about `1.55740772`

---

## Date and time functions

A VBA date is a number: whole days since 30 December 1899, with the time as the fraction. Unlike Excel, VBA has no 29 February 1900. Where a function takes *firstDayOfWeek*, it is Sunday unless you give `vbMonday` or another day.

The intervals of `DateAdd`, `DateDiff` and `DatePart` are `"yyyy"` year, `"q"` quarter, `"m"` month, `"y"` day of the year, `"d"` day, `"w"` weekday, `"ww"` week, `"h"` hour, `"n"` minute and `"s"` second. Any other interval is error 5.

### Date

```vbnet
Date
```

Today's date, in the timezone of the calculation. [Volatile](./differences.md#functions-that-change-every-time).

- `TypeName(Date)` is `"Date"`

### DateAdd

```vbnet
DateAdd(interval, number, date)
```

The date *number* intervals later, or earlier when negative. Months, quarters and years keep the day, or take the month's last day. A fraction in *number* is dropped. `"w"` adds days, not working days.

- `Format(DateAdd("m", 1, #1/31/2024#), "yyyy-mm-dd")` is `"2024-02-29"`
- `Format(DateAdd("d", 1.5, #1/31/2024#), "yyyy-mm-dd")` is `"2024-02-01"`

### DateDiff

```vbnet
DateDiff(interval, date1, date2 [, firstDayOfWeek [, firstWeekOfYear]])
```

How many interval **boundaries** lie between the dates, not how many whole periods have passed. Negative when *date2* is earlier.

- `DateDiff("yyyy", #12/31/2023#, #1/1/2024#)` is `1`
- `DateDiff("d", #1/1/2024#, #2/1/2024#)` is `31`

### DatePart

```vbnet
DatePart(interval, date [, firstDayOfWeek [, firstWeekOfYear]])
```

One part of a date. For ISO week numbers, use `vbMonday, vbFirstFourDays`.

- `DatePart("q", #5/15/2024#)` is `2`
- `DatePart("ww", #1/15/2024#, vbMonday, vbFirstFourDays)` is `3`

### DateSerial

```vbnet
DateSerial(year, month, day)
```

A Date. Months and days outside their range carry over, so day 0 is the last day of the month before. A year of 0 to 49 is 2000 to 2049, and 50 to 99 is 1950 to 1999, as current Windows does.

- `Format(DateSerial(2024, 13, 1), "yyyy-mm-dd")` is `"2025-01-01"`
- `Format(DateSerial(2024, 3, 0), "yyyy-mm-dd")` is `"2024-02-29"`
- `Year(DateSerial(30, 1, 1))` is `2030`

### DateValue

```vbnet
DateValue(date)
```

The date in a text or a Date, without its time. A number is error 13.

- `DateValue("31/01/2020 18:00")` is 31 January 2020 in a project generated for the UK

### Day

```vbnet
Day(date)
```

The day of the month, 1 to 31.

- `Day(#1/15/2024#)` is `15`

### Hour

```vbnet
Hour(date)
```

The hour, 0 to 23.

- `Hour(#2:30:45 PM#)` is `14`

### Minute

```vbnet
Minute(date)
```

The minute, 0 to 59.

- `Minute(#2:30:45 PM#)` is `30`

### Month

```vbnet
Month(date)
```

The month, 1 to 12.

- `Month(#1/15/2024#)` is `1`

### MonthName

```vbnet
MonthName(month [, abbreviate])
```

The name of a month, 1 to 12, in the language of the locale.

- `MonthName(9)` is `"September"`
- `MonthName(9, True)` is `"Sep"`
- `MonthName(13)` raises error 5

### Now

```vbnet
Now
```

The current date and time, in the timezone of the calculation. [Volatile](./differences.md#functions-that-change-every-time).

- `TypeName(Now)` is `"Date"`

### Second

```vbnet
Second(date)
```

The second, 0 to 59.

- `Second(#2:30:45 PM#)` is `45`

### Time

```vbnet
Time
```

The current time of day. [Volatile](./differences.md#functions-that-change-every-time).

- `TypeName(Time)` is `"Date"`

### Timer

```vbnet
Timer
```

Seconds since midnight, as a Single. [Volatile](./differences.md#functions-that-change-every-time).

- `TypeName(Timer)` is `"Single"`

### TimeSerial

```vbnet
TimeSerial(hour, minute, second)
```

A time. Values outside their range carry over.

- `Format(TimeSerial(14, 90, 0), "hh:nn")` is `"15:30"`

### TimeValue

```vbnet
TimeValue(time)
```

The time in a text or a Date, without its date. A number is error 13.

- `TimeValue("6:15 PM")` is 18:15

### Weekday

```vbnet
Weekday(date [, firstDayOfWeek])
```

The day of the week, 1 for the first day.

- `Weekday(#1/15/2024#)` is `2`
- `Weekday(#1/15/2024#, vbMonday)` is `1`

### WeekdayName

```vbnet
WeekdayName(weekday [, abbreviate [, firstdayofweek]])
```

The name of the day that comes *weekday*th in the week. Unlike in [`Weekday`](#weekday), a first day you leave out is the locale's: Monday in the UK, Sunday in the US.

- `WeekdayName(1, False, vbSunday)` is `"Sunday"`
- `WeekdayName(1)` is `"Monday"` in the UK

### Year

```vbnet
Year(date)
```

The year.

- `Year(#1/15/2024#)` is `2024`

---

## Information functions

### Error

```vbnet
Error([number])
```

The text of a VBA error; without *number*, of the last one.

- `Error(11)` is `"Division by zero"`

### IsArray

```vbnet
IsArray(value)
```

True for an array.

- `IsArray(Array(1, 2))` is `True`

### IsDate

```vbnet
IsDate(value)
```

True for a Date, and for text that `CDate` reads as a date or time. A number isn't a date.

- `IsDate("31 January 2020")` is `True`
- `IsDate("32/01/2020")` is `False`
- `IsDate(45306)` is `False`

### IsEmpty

```vbnet
IsEmpty(value)
```

True for a Variant with no value yet, or a blank cell. False for "" and 0.

- `IsEmpty(Empty)` is `True`
- `IsEmpty("")` is `False`

### IsError

```vbnet
IsError(value)
```

True for an error value, such as `CVErr(xlErrNA)` or a cell showing `#N/A`.

- `IsError(CVErr(xlErrNA))` is `True`

### IsMissing

```vbnet
IsMissing(argument)
```

True for an `Optional` Variant argument that was left out. A blank cell is not missing.

### IsNull

```vbnet
IsNull(value)
```

True for Null.

- `IsNull(Null)` is `True`

### IsNumeric

```vbnet
IsNumeric(value)
```

True for numbers, Booleans, Empty and text that reads as a number. False for a Date.

- `IsNumeric("12.5")` is `True`
- `IsNumeric("abc")` is `False`
- `IsNumeric(Empty)` is `True`

### IsObject

```vbnet
IsObject(value)
```

True for an object, including a Range or `Nothing`.

- `IsObject(Nothing)` is `True`

### TypeName

```vbnet
TypeName(value)
```

The name of the value's type. A cell passed to a Variant parameter is "Range".

- `TypeName(1)` is `"Integer"`
- `TypeName(40000)` is `"Long"`
- `TypeName(Array(1, 2))` is `"Variant()"`

### VarType

```vbnet
VarType(value)
```

The number of the value's type: one of the [`vb…` type constants](./language.md#constants), plus 8192 for an array. A Range gives the type of its value.

- `VarType(1.5)` is `5`
- `VarType("a")` is `8`
- `VarType(Array(1, 2))` is `8204`

---

## Array functions

### Array

```vbnet
Array(value, ...)
```

A Variant array of the values. It starts at 0, or at the module's `Option Base`.

- `Array(10, 20, 30)(1)` is `20`

### LBound

```vbnet
LBound(array [, dimension])
```

The lowest index. An array with no bounds yet is error 9.

- `LBound(Array(1, 2, 3))` is `0`

### UBound

```vbnet
UBound(array [, dimension])
```

The highest index. An array with no bounds yet is error 9.

- `UBound(Array(1, 2, 3))` is `2`

---

## Choosing functions

As in VBA, **every argument is evaluated**, including the ones not chosen. `IIf(x = 0, 0, 1 / x)` still divides by zero; use `If` instead.

### CallByName

```vbnet
CallByName(object, name, kind[, arguments…])
```

Calls a method (`vbMethod`), reads a property (`vbGet`) or gives it a value (`vbLet`, `vbSet`), by its name as text. *object* can be of one of your own classes, a `Dictionary`, a `Collection` or a `RegExp`; for a `Range`, write the name in the code.

- `CallByName(account, "Balance", vbGet)` is `account.Balance`
- A name the object doesn't have raises error 438

### Choose

```vbnet
Choose(index, value1, value2, ...)
```

The value at *index*, from 1. A fraction in the index is dropped. An index out of range gives Null.

- `Choose(2, "a", "b", "c")` is `"b"`
- `Choose(1.6, "a", "b")` is `"a"`
- `IsNull(Choose(5, "a", "b"))` is `True`

### IIf

```vbnet
IIf(condition, valueIfTrue, valueIfFalse)
```

One of two values.

- `IIf(2 > 1, "yes", "no")` is `"yes"`
- `IIf(True, 1, 1 / 0)` raises error 11

### Switch

```vbnet
Switch(test1, value1, test2, value2, ...)
```

The value after the first test that is True, or Null when none is.

- `Switch(1 > 2, "a", 2 > 1, "b")` is `"b"`
- `IsNull(Switch(False, "a"))` is `True`

---

## Financial functions

These are VBA's own functions, not the worksheet functions of the same name (call those as `WorksheetFunction.Pmt`). Money you pay out is negative. *due* is 0 for payments at the end of each period (the default) and 1 for the beginning. Arguments a function can't work with raise error 5.

`IRR`, `MIRR` and `NPV` take an array of Doubles: `Dim flows(0 To 3) As Double`. The examples use `flows` holding -1000, 300, 400 and 500.

### DDB

```vbnet
DDB(cost, salvage, life, period [, factor])
```

Declining-balance depreciation for one period. The factor is 2 unless given.

- `DDB(10000, 1000, 5, 1)` is `4000`

### FV

```vbnet
FV(rate, nper, pmt [, pv [, due]])
```

The future value.

- `FV(0.05 / 12, 120, -100)` is about `15528.2279`

### IPmt

```vbnet
IPmt(rate, per, nper, pv [, fv [, due]])
```

The interest part of one payment.

- `IPmt(0.05 / 12, 1, 360, 200000)` is about `-833.3333`

### IRR

```vbnet
IRR(values() [, guess])
```

The internal rate of return. As in VBA, it tries 20 times from the guess (0.1 unless given), then raises error 5. Results match VBA's to about 9 digits.

- `IRR(flows())` is about `0.0889634`

### MIRR

```vbnet
MIRR(values(), financeRate, reinvestRate)
```

The modified internal rate of return.

- `MIRR(flows(), 0.1, 0.12)` is about `0.0981567`

### NPer

```vbnet
NPer(rate, pmt, pv [, fv [, due]])
```

The number of periods.

- `NPer(0.05 / 12, -200, 10000)` is about `56.184291`

### NPV

```vbnet
NPV(rate, values())
```

The net present value. The first cash flow is one period from now.

- `NPV(0.08, flows())` is about `16.323543`

### Pmt

```vbnet
Pmt(rate, nper, pv [, fv [, due]])
```

The payment per period.

- `Pmt(0.05 / 12, 360, 200000)` is about `-1073.643246`

### PPmt

```vbnet
PPmt(rate, per, nper, pv [, fv [, due]])
```

The principal part of one payment.

- `PPmt(0.05 / 12, 1, 360, 200000)` is about `-240.309913`

### PV

```vbnet
PV(rate, nper, pmt [, fv [, due]])
```

The present value.

- `PV(0.05 / 12, 360, -1073.64)` is about `199999.3953`

### Rate

```vbnet
Rate(nper, pmt, pv [, fv [, due [, guess]]])
```

The interest rate per period. Error 5 when it doesn't find one, including when the answer is 0. Results match VBA's to about 9 digits.

- `Rate(60, -200, 10000)` is about `0.00618341`

### SLN

```vbnet
SLN(cost, salvage, life)
```

Straight-line depreciation per period.

- `SLN(10000, 1000, 5)` is `1800`

### SYD

```vbnet
SYD(cost, salvage, life, period)
```

Sum-of-years' digits depreciation for one period.

- `SYD(10000, 1000, 5, 1)` is `3000`
