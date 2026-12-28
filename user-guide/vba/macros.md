---
description: "Convert a workbook's VBA macros to operations you can call from every target language and server, with the changed cells and recalculated outputs as the result."
---

<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

# Macros

Codcel can convert macros as well as [functions](../vba-functions.md). Each one becomes an operation of your project, which you call like any other calculation, from any language or over HTTP. A converted macro starts from the workbook as it was saved, with the inputs you give it. It returns the cells it changed and your outputs, calculated from the changed cells. The workbook's file is not changed, and nothing is kept between calls.

## Turn it on

Macros are off by default. In the desktop app, tick **Convert VBA macros to Rust too** in the settings. On the command line, add `--vba-macros`. Or put this in `codcel.toml`:

```toml
[formatting]
vba_macros = true
```

It needs credits, as converting functions does. The macros go in a Rust library of their own, `<project>-macros`, and [most targets](#where-you-can-run-them) can run them. Your calculations stay the same.

Codcel converts these `Sub`s:

- each `Public Sub` in a standard module, behind a sheet or behind the workbook;
- each `Sub` assigned to a [button](#buttons) or another shape, `Private` ones too;
- the click of an ActiveX button, such as `CommandButton1_Click`;
- `Workbook_Open` and `Auto_Open`, which you run yourself like any other macro (`run_workbook_open`).

A `Sub` with parameters becomes an operation when no other procedure calls it, or when a button runs it. See [Arguments](#arguments).

Warning [T47](../error-codes.md#t47-a-macro-was-not-converted-or-cant-use-a-cell) names each one that it can't convert, with the reason.

## Run a macro

A macro is an operation called `run_` and its name: `UpdateRates` is `run_update_rates`. This runs it on a generated server:

```bash
curl -X POST http://localhost:3030/run_update_rates \
  -H "Content-Type: application/json" \
  -d '{"rate": 0.05}'
```

```json
{
  "changed_cells": [["Rates", "B2", "number", "0.05"], ["Rates", "B3", "date", "2025-01-31"]],
  "messages": ["Rates updated"],
  "error_number": 0,
  "error_text": "",
  "output_errors": [],
  "total": 1050
}
```

The other languages call it as they call your outputs. The README of each generated library shows how to make a call.

You can send:

| Field | What it holds |
|---|---|
| Your project's inputs | An input left out, or `null`, has the value saved in the workbook. |
| `changed_cells` | The `changed_cells` an earlier macro returned, to go on from there. |
| `active_sheet` | The active sheet, if not the one the workbook was saved with. |
| `answers` | What the macro's [message and input boxes](#message-and-input-boxes) are answered with, in order. |
| The macro's own arguments | One field for each parameter. See [Arguments](#arguments). |

You get back:

| Field | What it holds |
|---|---|
| Your project's outputs | Every output, calculated after the macro. |
| `changed_cells` | The sheet, address, type and value of each cell the macro changed, all as text. The type is `number`, `text`, `boolean`, `date`, `time`, `currency`, `error` or `empty`. A cell with a [formula the macro wrote](#writing-formulas) comes twice: first with the type `formula` and its text, then with its value. |
| `messages` | The text of each `MsgBox`, and of each box that asks something, in order. |
| `error_number`, `error_text` | The VBA error that stopped the macro, or `0`. |
| `output_errors` | Why an output is `null`, one line for each: a macro can leave text where an output has always been a number, or make its formula fail. |

When an error stops a macro, the changes it made before are returned, as they stay in Excel. That is not a failed request: check `error_number`.

If one of your inputs or outputs has the name of one of these fields, its own name gets `_input` or `_output` at the end, such as `messages_output`. A macro's argument gets `_argument`.

### Arguments

`Sub AddRow(Amount As Double, Optional Note As String)` takes its arguments as the fields `amount` and `note`:

```bash
curl -X POST http://localhost:3030/run_add_row \
  -H "Content-Type: application/json" \
  -d '{"amount": 12.5, "note": "Paid"}'
```

| Parameter | Field |
|---|---|
| A number type, `String`, `Boolean`, `Date` | A value of that type |
| `Variant`, or no type | A text, read as the number, `true` or `false`, or date (`2025-01-31`) it stands for |
| `Range` | The address of the cells, such as `Data!B2:C3`, or a name |

Only an `Optional` argument can be left out. Without one it needs, the macro stops before it starts, with error 449. A macro with an array, a `ParamArray`, a user-defined type or another object as a parameter isn't converted.

### Message and input boxes

A macro that asks something takes the answers from `answers`, in the order it asks:

```bash
curl -X POST http://localhost:3030/run_close_month \
  -H "Content-Type: application/json" \
  -d '{"answers": ["yes", "2025-01"]}'
```

- **`MsgBox` whose answer is used:** `ok`, `cancel`, `yes`, `no`, `abort`, `retry` or `ignore`, if the box has that button. A `MsgBox` that only shows something takes no answer.
- **`InputBox`:** the text. An empty text cancels it.
- **`Application.InputBox`:** a text, a number, a logical value, or cells such as `Data!B2:C3`, as its `Type` says. An empty text cancels it.

When an answer is missing or doesn't fit, the macro stops there, whatever its `On Error` says. `error_text` has what was asked, so you can add the answer and run it again.

### Where you can run them

| Target | Macros |
|---|---|
| Calculation libraries in every language, servers, web clients, OpenAPI, MCP server, command line | Yes |
| Dioxus web interface | Yes, each macro has a page |
| WebAssembly library | No. A macro needs a thread of its own |
| Excel add-ins (xlwings) | No. Excel can run the workbook's own macros |

### From Rust

The `<project>-macros` library also has a Rust interface that gives you the values as they are, without a type for each output:

```rust
use my_project_macros::macros::{run_update_rates, Request};

let mut request = Request::default();
request.inputs.rate = Some(0.05); // an input left out has the value saved in the workbook
let response = run_update_rates(&request)?;
for output in &response.outputs {
    println!("{}: {:?}", output.name, output.value);
}
```

A request has:

| Field | What it holds |
|---|---|
| `inputs` | Your project's inputs. |
| `changed_cells` | The cells an earlier macro changed, to go on from there. |
| `active_sheet` | The active sheet, if not the one the workbook was saved with. |
| `answers` | What the macro's boxes are answered with, in order. |
| `arguments` | The macro's arguments, in order, `None` for one left out. |
| `value_format` | The regional settings, if not the workbook's. |

The response has:

| Field | What it holds |
|---|---|
| `outputs` | Every output, calculated after the macro. |
| `changed_cells` | The sheet, address, type and value of each cell the macro changed. The type is `number`, `text`, `boolean`, `date`, `time`, `currency`, `error` or `empty`. A cell with a [formula the macro wrote](#writing-formulas) comes twice: first with the type `formula` and its text, then with its value. |
| `messages` | The text of each `MsgBox`, and of each box that asks something, in order. |
| `error_number`, `error_text` | The VBA error that stopped the macro, or `0`. |

When an error stops a macro, the changes it made before are returned, as they stay in Excel.

A call blocks until the macro ends. From async code, use your runtime's `spawn_blocking`.

## Buttons

Many workbooks run their macros from buttons. The operation `click_button` does what clicking the button does in Excel. It takes the button's `sheet` and `button` name, and the fields every macro takes:

```bash
curl -X POST http://localhost:3030/click_button \
  -H "Content-Type: application/json" \
  -d '{"sheet": "Orders", "button": "Button 3"}'
```

In Rust, `click` does the same:

```rust
use my_project_macros::macros::{click, Request, BUTTONS};

for button in BUTTONS {
    println!("{} on {} runs {}", button.name, button.sheet, button.macro_name);
}
let response = click("Orders", "Button 3", &Request::default())?;
```

- The button's sheet is the active one, whatever `active_sheet` says.
- `Application.Caller` is the button's name, so one macro can serve many buttons: `ActiveSheet.Shapes(Application.Caller).TopLeftCell.Row` is the row the button is on. For an ActiveX button it is an error value, as in Excel.
- `BUTTONS` in the Rust library has every button, picture or other shape with a macro: `sheet`, `name`, `text` and `macro_name`. Two buttons on a sheet can have the same name. `click` takes the first; to click another, call `click` on its entry in `BUTTONS`.
- A check box, a list or a spinner changes its linked cell before its macro runs. `click` doesn't, so give that cell as an input.

Each macro also has a `run_…` operation. A macro that isn't in Excel's own list of macros starts on its button's sheet, if all its buttons are on one sheet.

Warning [T47](../error-codes.md#t47-a-macro-was-not-converted-or-cant-use-a-cell) names a button whose macro is in another workbook or isn't there. A button can give its macro numbers, texts and logical values (`'AddRow 5, "Paid"'`), but nothing that has to be calculated.

Codcel reads buttons from `.xlsx`, `.xlsm` and `.xlsb` workbooks, and ActiveX buttons from `.xlsx` and `.xlsm`. From the other formats, `Public Sub`s and `…_Click` procedures are converted without `BUTTONS`, `click` and `click_button`.

## What a macro can do

- Write values with `.Value`, `.Value2` or the default property, to a cell or a range, from one value or an array. Text becomes a number, a date or a logical where Excel makes it one.
- Clear cells with `Clear` and `ClearContents`.
- Reach cells by `Range`, `Cells`, `Offset`, computed addresses, named ranges and other sheets.
- Use `Select`, `Activate`, `Selection`, `ActiveCell` and `Application.Goto`, as recorded macros do. Each sheet starts with the cells that were selected when the workbook was saved.
- Copy cells with `Copy`, `Paste` and `PasteSpecial`, including `Transpose`, `SkipBlanks` and `Operation`.
- Fill cells with `FillDown`, `FillRight`, `FillUp`, `FillLeft` and `AutoFill`.
- Sort with `Range.Sort` or a sheet's `Sort` object, and call `RemoveDuplicates`.
- Move cells with `Cut` and `Paste`, or `Cut Destination:=`, if no formula refers to them or to the cells they go to.
- Search with `Find`, `FindNext` and `FindPrevious`, and change text with `Replace`. As in Excel, a search starts from the settings of the one before it.
- Reach the blank cells, constants, formulas or last cell of a range with `SpecialCells`.
- Merge and unmerge cells.
- Read a formula cell after a write. It is calculated from the cells as they are at that moment.
- Overwrite a formula with a value.
- [Write a formula](#writing-formulas) whose text is in the macro's code, also with row numbers, values and sheet names added while it runs.
- Turn automatic calculation off with `Application.Calculation = xlCalculationManual`. Formulas then keep their old values until `Calculate`, `Application.CalculateFull`, a sheet's or a range's `Calculate`, or automatic calculation again.
- Set off the workbook's [event procedures](#events).
- Read a shape's `Name`, `TopLeftCell`, `BottomRightCell` and text: `Shapes("Button 1")`, `Buttons("Button 1").Caption`.

All the [VBA that works in functions](./language.md) works in macros too.

### Events

What a macro does runs the workbook's event procedures, in Excel's order:

| Event | Behind a sheet | Behind the workbook |
|---|---|---|
| Cells change | `Worksheet_Change` | `Workbook_SheetChange` |
| Other cells are selected | `Worksheet_SelectionChange` | `Workbook_SheetSelectionChange` |
| A sheet becomes active | `Worksheet_Activate` | `Workbook_SheetActivate` |
| A sheet is no longer active | `Worksheet_Deactivate` | `Workbook_SheetDeactivate` |

`Application.EnableEvents = False` turns them off, as in Excel. Every run starts with events on and automatic calculation. The inputs you give don't raise events, and neither do the `changed_cells` of an earlier run.

- **A handler that can't be converted.** Warning [T47](../error-codes.md#t47-a-macro-was-not-converted-or-cant-use-a-cell) names it. A macro that sets it off stops there with error 1004, because its result could be wrong without it.
- **An error in a handler.** If the handler doesn't deal with the error itself, the macro stops with it, whatever the macro's own `On Error` says. Excel shows the error at that point.
- **A handler that sets itself off.** A `Worksheet_Change` that writes to its own sheet without turning events off runs again for its own change. After 200 levels the macro stops with error 28. Excel can crash.

Other events, such as `Worksheet_Calculate`, `BeforeDoubleClick` and `Workbook_BeforeSave`, are not raised. Warning [T33](../error-codes.md#t33-vba-that-codcel-does-not-run) lists their procedures.

### Writing formulas

A macro can write a formula to any cell when the text of the formula is in its code. The cells it goes to can be worked out while the macro runs, and so can these parts of the text:

- row numbers, and with `FormulaR1C1` column numbers too;
- numbers (`"=B2*" & rate`);
- texts in quotes (`"=COUNTIF(D:D,""" & region & """)"`);
- sheet names (`"='" & ws.Name & "'!B2"`).

```vba
last = Cells(Rows.Count, 1).End(xlUp).Row
Range("D2:D" & last).Formula = "=B2*C2"
Range("E2:E" & last).Formula = "=VLOOKUP(A2,Prices!A:B,2,FALSE)"
Range("F2:F" & last).Formula = "=SUM($D$2:D2)"
Range("D" & last + 1).Formula = "=SUM(D2:D" & last & ")"
Cells(last + 1, 5).FormulaR1C1 = "=SUM(R2C:R[-1]C)"
For i = 2 To last
    Cells(i, 7).Formula = "=IF(B" & i & ">C" & i & ",""over"",""ok"")"
Next i
Range("H2:H" & last).Formula = "=ROUND(B2*" & rate & ",2)"
```

The text can also be built up over several statements:

```vba
f = "=SUM("
For i = 2 To last
    If Cells(i, 4).Value = "North" Then f = f & "B" & i & ","
Next i
Range("H2").Formula = Left(f, Len(f) - 1) & ")"

For Each col In Array("B", "C", "F")
    Cells(last + 1, col).Formula = "=SUM(" & col & "2:" & col & last & ")"
Next col

ReDim parts(2 To last)
For i = 2 To last
    parts(i) = "B" & i & "*C" & i
Next i
Range("H3").Formula = "=" & Join(parts, "+")
```

Codcel follows the variable through assignments, `If`, `Select Case`, loops, `IIf`, `Left`, `Right`, `Mid`, `Trim`, `Replace`, `Chr`, `Split`, `Join` and `Array`, and prepares each formula the macro may write:

- When the code says how often a loop runs (`For i = 1 To 12`), the formula gets all of its parts, up to 1,000 rounds. When it doesn't (`For i = 2 To last`, `Do While`, `For Each ws In Worksheets`), Codcel prepares a formula for each number of rounds up to 20. A macro that goes round more often stops with error 1004 when it writes the formula. For long columns, write a range (`"=SUM(B2:B" & last & ")"`) instead of a list of cells.
- An array can be filled item by item, grown with `ReDim Preserve`, joined, and read in another loop. It can have two or three dimensions: `"=" & parts(i, 1) & "*" & parts(i, 2)`.
- A `Collection` or `Dictionary` can hold the parts, also by a key from a cell, such as one formula for each region:

    ```vba
    For r = 2 To last
        region = Cells(r, 4).Value
        d(region) = d(region) & "+B" & r
    Next r
    For Each k In d.Keys
        Cells(i, 8).Formula = "=0" & d(k)
        i = i + 1
    Next k
    ```

- Another procedure can do part of the work: fill or change an array or a text it is given, return one from a function, or fill one declared at the top of a module. It can also write the formula itself:

    ```vba
    Sub FillParts(parts() As String, last As Long)
        Dim i As Long
        ReDim parts(2 To last)
        For i = 2 To last
            parts(i) = "B" & i
        Next i
    End Sub

    Sub Totals()
        Dim parts() As String
        FillParts parts, Cells(Rows.Count, 1).End(xlUp).Row
        Range("H4").Formula = "=" & Join(parts, "+")
    End Sub
    ```

- Where the parts differ from one round to the next (`+` in one, `-` in another), there can be very many formulas. Codcel prepares about 200 for each place in the code.

`Formula`, `FormulaR1C1`, `Formula2`, `Value` and the default property all work, and so does a text put together from constants (`"=B2*" & TAX`). The macro can read the formula and its value, copy it, fill it down, sort it, clear it or replace it with its value. The cell takes the number format Excel gives it, so `=E2+30` is a date when E2 is one.

With strict type conversion, which is on by default, text in a range that `SUM` or a similar function reads is an error, as it is in the workbook's own formulas. `=SUM(D:D)` over a column with a heading gives `#VALUE!`. Leave the heading out of the range, or turn strict type conversion off.

As in Excel, an array declared `As String`, or made by `Split`, is written to cells as text, so `"=A2*2"` in it doesn't become a formula. Use a `Variant` array for formulas.

`changed_cells` has the formula as well as its value. Give them to the next macro, and the cell has its formula there too.

Codcel makes the calculation for each formula when it generates the code, so these stop the macro with error 1004:

- a text that gets anything else while the macro runs: a column letter that isn't in the code, an operator, a function, a logical value, a date that isn't in quotes, or `Range.Address`. For a column, write the formula with `FormulaR1C1`. For a date, use `CLng(d)` or `DATE(…)`;
- a number written with a decimal comma. `Formula` needs a point in Excel too;
- a text whose parts come from elsewhere: an array of arrays, a `Static` array, a method of a class module, or a procedure that calls itself;
- `FormulaArray`, and formulas that give several values or spill, such as `FILTER` and `UNIQUE`;
- a range where Excel would take one of its cells, such as `=B2:B9*2`;
- `OFFSET`, `INDIRECT`, `SUBTOTAL`, `AGGREGATE`, `CELL`, `LET`, `LAMBDA` and the workbook's own VBA functions;
- a name that belongs to one sheet, or that refers to a formula, and names or tables that the macro makes itself;
- a range that grows with the row (`$B$2:B2`), or whose last row the macro works out, in a function that can't have one. These can: `SUM`, `COUNT`, `COUNTA`, `COUNTBLANK`, `AVERAGE`, `MIN`, `MAX`, `PRODUCT`, `SUMPRODUCT`, `SUMSQ`, the `…IF` and `…IFS` functions of these, `VLOOKUP`, `HLOOKUP`, `LOOKUP`, `XLOOKUP`, `MATCH`, `XMATCH`, `INDEX`, `RANK`, `LARGE`, `SMALL`, `MEDIAN`, `MODE`, `STDEV`, `VAR`, `PERCENTILE`, `QUARTILE`, `AND`, `OR`, `CONCAT`, `TEXTJOIN`, `NPV` and `IRR`.

Warning [T47](../error-codes.md#t47-a-macro-was-not-converted-or-cant-use-a-cell) names each formula in the code that can't be written, and why. It has `…` where something is added. A text that gets anything not in the list above isn't named, and neither is one of several that a macro may build up when another of them can be written. A formula that refers to itself, or that counts the blank cells of a whole column, stops the macro when it is calculated, whatever its `On Error` says.

### Formulas that are copied, filled or sorted

A formula the workbook was saved with can only go in a cell that had the same one then, comparing relative references: `=A2*2` in B2 is the same as `=A3*2` in B3. So a macro that clears a column and fills its formulas down again works. One that fills them further down stops with error 1004, unless the formula's text is also [in the macro's code](#writing-formulas). `PasteSpecial Paste:=xlPasteValues` always works.

Macros that move cells need an `.xlsx` or `.xlsm` workbook, because Codcel doesn't read this from the other formats.

### Formatting

Statements that only change how cells look are accepted and have no effect on the result: `Interior`, `Font`, `Borders`, `Style`, alignment, column widths, conditional formats, data validation, `PageSetup`, scrolling, and the text, colour, size and visibility of a shape. Warning [T48](../error-codes.md#t48-a-macro-changes-how-cells-look) names the macros that have them. A number format counts, because it decides what a cell makes of text and which numbers are dates.

## What is not supported

These macros are not converted, or stop with an error when they get there:

- writing a formula whose text Codcel can't find in the code, or that Codcel can't calculate (see [above](#writing-formulas));
- copying or filling a formula of the workbook to a cell that didn't have it (see [above](#formulas-that-are-copied-filled-or-sorted));
- inserting or deleting rows, columns or sheets, and copying a sheet;
- `Cut` of cells that a formula refers to, or to such cells: Excel changes the formula, which generated code can't;
- `Replace` that changes a formula into one that isn't in the code;
- `AutoFilter` and `TextToColumns`;
- `Evaluate` of a formula, and `SpecialCells` for visible cells, comments, validation or conditional formats;
- reading formats that the macro may have changed, such as borders or page settings;
- `Application.InputBox` that asks for a formula or an array, or gets a number with a currency sign or a date;
- the values of controls (`CheckBox1.Value`, `ControlFormat.Value`), and adding, deleting, selecting or counting shapes;
- other workbooks, files, printing, charts, pivot tables and UserForms.

A macro can't read or change the cells of a [table's](../tables.md) sheet (`T_…`); formulas that look things up there work. It also stops with error 1004 when it reads or writes a cell that is:

- part of a circular reference;
- filled by an array formula in another cell;
- in a database table, or has a formula that uses one.

When a formula of the workbook reads whole columns (`SUM(A:A)`), or a macro writes a lookup in them (`VLOOKUP(A2,Prices!A:B,2,FALSE)`), a macro can add up to 1,000 rows below the last one in use. It stops with error 1004 at a cell further down that the formula would miss.

## Differences from Excel

- **Shapes that move.** Sorting the cells a shape is on moves the shape in Excel. Codcel doesn't follow it, so a macro that then asks for the shape's cells stops with error 1004. So does one that reads a shape's text after changing it.
- **Outputs are always calculated.** When a macro ends with manual calculation still on, Excel leaves the formulas with their old values. The response's outputs are calculated from the changed cells.
- **Settings last for one run.** `Calculation`, `EnableEvents`, `ScreenUpdating`, `DisplayAlerts`, `StatusBar` and `Cursor` go back to Excel's defaults for the next run.
- **Formats** such as colours, fonts and column widths are not in the response. A number format counts: after `NumberFormat = "@"`, `"007"` stays text.
- **Headings.** When `Sort` or `RemoveDuplicates` is told to guess whether a table has headings (`xlGuess`) and every value in its first two rows is text, Excel looks at the formats. Codcel can't, so the macro stops with error 1004. Give `Header:=xlYes` or `xlNo`.
