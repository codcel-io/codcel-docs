---
description: "How converted VBA handles locales, values kept between calls and volatile functions, how it is tested against Excel, and known differences."
---

<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

# VBA Differences and Accuracy

Converted VBA is meant to give the results Excel gives. This page covers how that is checked, and the cases where results can differ.

## How it is checked

**By Codcel.** The converter is tested with more than 8,600 calls to VBA functions, in 88 workbooks, and more than 1,900 macros in 112 workbooks, calculated and saved by Excel for Windows. They cover arithmetic, conversions, rounding, text, dates, arrays, ranges, errors, dictionaries, class modules, regular expressions, financial functions and the worksheet functions. The few that differ are [listed below](#known-differences).

**In your project.** Codcel writes a test for each cell whose formula is just a call to a VBA function, such as `=PremiumRate(B2, B3)`. Each test compares the Rust with the value Excel saved:

```bash
cd <project>-calculation
cargo test vba
```

There is no test for:

- a call inside a larger formula, such as `=2 * PremiumRate(B2, B3)`;
- a cell that shows an error;
- a [volatile function](#functions-that-change-every-time), or one that [keeps values between calls](#values-kept-between-calls).

The tests use the values saved in the workbook. Add your own cases for the inputs that matter to you; see [Testing and Validation](../testing.md).

## Numbers and dates in text

VBA functions such as `CStr`, `CDbl`, `CDate` and `Format` depend on the regional settings of the PC. In converted VBA:

- **Text is read with the locale the project was generated with**, whoever runs the calculation. In a project generated with `--locale de-DE`, `CDbl("1,5")` is always 1.5.
- **Text a function returns follows the caller's locale**, as described in [Runtime Formatting](../runtime-formatting.md). `Format(1234.5, "#,##0.00")` gives `1.234,50` to a German caller and `1,234.50` to a British one.

Generate the project with the locale of the workbook (`--locale en-GB`, `--locale de-DE`). Without it, text is read with English (United States) rules.

Two cases to know about:

- If a function changes the separators itself, for example `Replace(CStr(x), ",", ".")`, its text is returned as the VBA made it.
- If one cell's text result is read as a number or date by the VBA of another cell, it can be misread when the caller's locale is not the workbook's. Pass the number or date itself between cells, and turn it into text last.

Codcel's checks against Excel cover numbers and dates in text for the United Kingdom, Germany, France, Portugal, Austria, South Africa and Mexico. These differences are known:

| What | Difference |
|---|---|
| Short month and day names (`mmm`, `ddd`) | Codcel uses the first three letters: `jan` in French, where Excel gives `janv` |
| `Format(d, "Medium Time")`, and times in Mexico | Codcel writes `AM` and `PM`. Excel writes the locale's own text, such as `p. m.`, or nothing |
| `Format(d, "Medium Date")` in German, `"Long Date"` in Portuguese | Excel gives `05. Jan. 24` and `5 de janeiro de 2024`. Codcel gives `05-Jan-24`, and adds the day's name in Portuguese |

As in Excel, text is read by the rules of its locale only: `CDate("5 January 2024")` is an error in German, and `CDate("1,5")` is 1 May of the current year everywhere.

If your VBA reads or writes text in another locale, check those results.

## Values kept between calls

Module-level and `Static` variables keep their values for the life of the program, as Excel keeps them for the session. The result of a function that uses them can depend on the order the cells are calculated in, and on earlier calculations. On a server, all requests share the values.

Calls of these functions run one at a time, as in Excel, so one request can't change the values while another request's call is running. Other functions run at the same time as each other.

A cache that is filled once and then only read is fine when it is filled from constants, such as a table of rates. **Don't fill one from [inputs](../inputs-outputs.md), or from formulas that depend on them**: it keeps the values of the first calculation, so later calculations, and other users of a server, get results for someone else's inputs. In Excel the same cache is out of date until the workbook is reopened.

When a function has to [run again](./objects.md#reading-cells-the-formula-doesnt-pass) because it read a formula cell, the values it changed are first put back, so a counter goes up once per call and a cache isn't left half filled.

If a result depends on what ran before, pass the value as an argument instead. Codcel reports these functions in warning [T37](../error-codes.md#t37-a-converted-vba-function-keeps-values-between-calls).

## Functions that change every time

`Now`, `Date`, `Time`, `Timer`, `Rnd` and `Randomize` give a new result for each calculation. `Now`, `Date`, `Time` and `Timer` use the [timezone of the calculation](../runtime-formatting.md), or the machine's own.

`Application.Volatile` does nothing. The generated code calls your functions in every calculation, so they never hold an old result.

## The calling cell and the active sheet

- **`ActiveSheet`**, and `Range` or `Cells` without a sheet, mean the sheet of the calling cell. In Excel they mean the sheet that is open when Excel calculates, so there the same formula can change with the sheet you are looking at.
- **`Application.Caller.Value`** is Empty. Excel gives the value the cell had before.

## Known differences

| What | Difference |
|---|---|
| 29 February 1900 | Excel shows this day, which never existed. A cell holding it reaches VBA as a different serial number |
| `WorksheetFunction.BesselI`, `BesselJ`, `BesselK`, `BesselY` | Excel's are approximations, good to about 8 digits. Codcel's are more exact |
| `WorksheetFunction.MultiNomial`, `ImCsc`, `Xirr`, `OddFYield` | Differ in the last digits, where Excel is less exact |
| `WorksheetFunction.Forecast_ETS_STAT` | The fitted parameters can differ from Excel's. See [FORECAST.ETS Precision](../differences/forecast-ets.md) |
| `IRR` and `Rate` (VBA's own) | Match to about 9 digits |
| A regular expression that needs more than 50 million steps | Error 28, where Excel stops responding |
| `ws.UsedRange` | The used cells when the workbook was saved, not as they are now |
| A cell holding `""` as a constant | Is read as blank, so `IsEmpty` is True |
| `r.Find` without *LookAt*, *SearchOrder* or *MatchCase* | Excel uses those of the last search. Codcel always uses `xlPart`, `xlByRows` and `False` |
| `Application.Version` | Always `16.0` |
| `ThisWorkbook.Name` | The workbook's name when the project was generated |

Worksheet functions called from VBA use the same engine as your formulas, so [Differences](../differences.md) applies to them too.

## Writing to cells

A function called from a cell can't change the workbook. Excel handles each attempt in one of two ways, and converted code does the same:

| Statement | In Excel and in Codcel |
|---|---|
| `r.Value = 5`, `r.Formula = "=1"`, `Cells(1, 1) = 5`, `r.Interior.Color = vbRed`, `r.AddComment` | Error 1004. `On Error` can handle it; otherwise the cell shows `#VALUE!` |
| `r.Font.Bold = True`, `r.NumberFormat = "0.00"`, `r.ColumnWidth = 20`, borders, alignment, `AutoFit`, `Select` | No error, and the function carries on |
| `Application.ScreenUpdating = False`, `StatusBar`, `EnableEvents`, `DisplayAlerts`, `Calculation`, `Beep` | No error, and the function carries on |

Codcel reports warning [T38](../error-codes.md#t38-a-converted-vba-function-reaches-a-statement-that-raises-an-error) for the first group. Methods that can change what cells hold, such as `ClearContents`, are [not converted](./not-supported.md#cant-run-outside-excel).
