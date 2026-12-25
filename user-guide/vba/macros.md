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

Codcel converts these `Sub`s, when they have no parameters:

- each `Public Sub` in a standard module, behind a sheet or behind the workbook;
- each `Sub` assigned to a [button](#buttons) or another shape, `Private` ones too;
- the click of an ActiveX button, such as `CommandButton1_Click`;
- `Workbook_Open` and `Auto_Open`, which you run yourself like any other macro (`run_workbook_open`).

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

You get back:

| Field | What it holds |
|---|---|
| Your project's outputs | Every output, calculated after the macro. |
| `changed_cells` | The sheet, address, type and value of each cell the macro changed, all as text. The type is `number`, `text`, `boolean`, `date`, `time`, `currency`, `error` or `empty`. |
| `messages` | The text of each `MsgBox`, in order. |
| `error_number`, `error_text` | The VBA error that stopped the macro, or `0`. |
| `output_errors` | Why an output is `null`, one line for each: a macro can leave text where an output has always been a number, or make its formula fail. |

When an error stops a macro, the changes it made before are returned, as they stay in Excel. That is not a failed request: check `error_number`.

If one of your inputs or outputs has the name of one of these fields, its own name gets `_input` or `_output` at the end, such as `messages_output`.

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
| `value_format` | The regional settings, if not the workbook's. |

The response has:

| Field | What it holds |
|---|---|
| `outputs` | Every output, calculated after the macro. |
| `changed_cells` | The sheet, address, type and value of each cell the macro changed. The type is `number`, `text`, `boolean`, `date`, `time`, `currency`, `error` or `empty`. |
| `messages` | The text of each `MsgBox`, in order. |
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

Warning [T47](../error-codes.md#t47-a-macro-was-not-converted-or-cant-use-a-cell) names a button whose macro is in another workbook, isn't there or is given arguments (`'AddRow 5'`).

Codcel reads buttons from `.xlsx`, `.xlsm` and `.xlsb` workbooks, and ActiveX buttons from `.xlsx` and `.xlsm`. From the other formats, `Public Sub`s and `…_Click` procedures are converted without `BUTTONS`, `click` and `click_button`.

## What a macro can do

- Write values with `.Value`, `.Value2` or the default property, to a cell or a range, from one value or an array. Text becomes a number, a date or a logical where Excel makes it one.
- Clear cells with `Clear` and `ClearContents`.
- Reach cells by `Range`, `Cells`, `Offset`, computed addresses, named ranges and other sheets.
- Use `Select`, `Activate`, `Selection`, `ActiveCell` and `Application.Goto`, as recorded macros do. Each sheet starts with the cells that were selected when the workbook was saved.
- Copy cells with `Copy`, `Paste` and `PasteSpecial`, including `Transpose`, `SkipBlanks` and `Operation`.
- Fill cells with `FillDown`, `FillRight`, `FillUp`, `FillLeft` and `AutoFill`.
- Sort with `Range.Sort` or a sheet's `Sort` object, and call `RemoveDuplicates`.
- Merge and unmerge cells.
- Read a formula cell after a write. It is calculated from the cells as they are at that moment.
- Overwrite a formula with a value.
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

### Formulas that are copied, filled or sorted

The formulas are built into the generated code, so a macro can't make new ones. It can put a formula in a cell that had the same formula when the workbook was saved, comparing relative references: `=A2*2` in B2 is the same as `=A3*2` in B3. So a macro that clears a column and fills its formulas down again works, and one that fills them further down stops with error 1004. `PasteSpecial Paste:=xlPasteValues` always works.

Macros that move cells need an `.xlsx` or `.xlsm` workbook, because Codcel doesn't read this from the other formats.

### Formatting

Statements that only change how cells look are accepted and have no effect on the result: `Interior`, `Font`, `Borders`, `Style`, alignment, column widths, conditional formats, data validation, `PageSetup`, scrolling, and the text, colour, size and visibility of a shape. Warning [T48](../error-codes.md#t48-a-macro-changes-how-cells-look) names the macros that have them. A number format counts, because it decides what a cell makes of text and which numbers are dates.

## What is not supported

These macros are not converted, or stop with an error when they get there:

- writing a formula to a cell that didn't have it (see [above](#formulas-that-are-copied-filled-or-sorted));
- inserting or deleting rows, columns or sheets, and copying a sheet;
- `Cut`, `Replace`, `AutoFilter` and `TextToColumns`;
- `Evaluate` of a formula, and `SpecialCells` other than `xlLastCell`;
- reading formats that the macro may have changed, such as borders or page settings;
- `InputBox`, and `MsgBox` when its answer is used;
- the values of controls (`CheckBox1.Value`, `ControlFormat.Value`), and adding, deleting, selecting or counting shapes;
- other workbooks, files, printing, charts, pivot tables and UserForms.

A macro can't read or change the cells of a [table's](../tables.md) sheet (`T_…`); formulas that look things up there work. It also stops with error 1004 when it reads or writes a cell that is:

- part of a circular reference;
- filled by an array formula in another cell;
- in a database table, or has a formula that uses one.

When a formula reads whole columns (`SUM(A:A)`), a macro can add up to 1,000 rows below the last one in use. It stops with error 1004 at a cell further down that the formula would miss.

## Differences from Excel

- **Shapes that move.** Sorting the cells a shape is on moves the shape in Excel. Codcel doesn't follow it, so a macro that then asks for the shape's cells stops with error 1004. So does one that reads a shape's text after changing it.
- **Outputs are always calculated.** When a macro ends with manual calculation still on, Excel leaves the formulas with their old values. The response's outputs are calculated from the changed cells.
- **Settings last for one run.** `Calculation`, `EnableEvents`, `ScreenUpdating`, `DisplayAlerts`, `StatusBar` and `Cursor` go back to Excel's defaults for the next run.
- **Formats** such as colours, fonts and column widths are not in the response. A number format counts: after `NumberFormat = "@"`, `"007"` stays text.
- **Headings.** When `Sort` or `RemoveDuplicates` is told to guess whether a table has headings (`xlGuess`) and every value in its first two rows is text, Excel looks at the formats. Codcel can't, so the macro stops with error 1004. Give `Header:=xlYes` or `xlNo`.
