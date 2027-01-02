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
- each `Sub` that a [ribbon button](#ribbon-buttons) runs, `Private` ones too;
- the click of an ActiveX button, such as `CommandButton1_Click`;
- `Workbook_Open` and `Auto_Open`, which you run yourself like any other macro (`run_workbook_open`).

A `Sub` with parameters becomes an operation when no other procedure calls it, or when a button or the ribbon runs it. See [Arguments](#arguments).

Warning [T47](../error-codes.md#t47-a-macro-was-not-converted-or-cant-use-a-cell) names each one that it can't convert, with the reason.

### When only part of a macro converts

A macro with a line that Codcel can't convert is still converted. It runs up to that line and stops there:

```vba
Sub CloseMonth()
    Range("D1").Formula = "=SUM(A1:A3)*$B$1"
    Range("D2").Value = Date
    CreateObject("Outlook.Application").CreateItem(0).Send
End Sub
```

```json
{
  "changed_cells": [["Data", "D1", "formula", "=SUM(A1:A3)*$B$1"], ["Data", "D1", "number", "36"], ["Data", "D2", "date", "2026-03-01"]],
  "error_number": 1004,
  "error_text": "Line 4 of Module1.CloseMonth wasn't converted to Rust: CreateObject (Outlook.Application)"
}
```

- The response has everything the macro did before the line, and your outputs calculated from it. Check `error_number` before you use them, because the rest of the macro didn't run.
- `On Error` doesn't catch this error, so a macro can't go on as if the line had worked.
- A macro that doesn't reach the line, because it is in an `If` that isn't true, runs to its end.
- T47 names each of these lines, and what can reach it.

A macro that would do nothing before it stops isn't converted. Functions called from cells are converted whole or not at all, so a cell never shows half a result.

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
| `files` | The [text files](#text-files) the macro reads. |
| `workbook_folder` | The [folder the workbook is in](#where-the-workbook-is), for a macro that uses `ThisWorkbook.Path` or `FullName`. |
| `environment` | What [`Environ`](#environ) gives the macro: the name and value of each variable. |
| The macro's own arguments | One field for each parameter. See [Arguments](#arguments). |

You get back:

| Field | What it holds |
|---|---|
| Your project's outputs | Every output, calculated after the macro. |
| `changed_cells` | The sheet, address, type and value of each cell the macro changed, all as text. The type is `number`, `text`, `boolean`, `date`, `time`, `currency`, `error` or `empty`. A cell with a [formula the macro wrote](#writing-formulas) comes twice: first with the type `formula` and its text, then with its value. One with a [dynamic array formula](#dynamic-array-formulas) has the type `formula2`, and all the cells it fills as its address. A [name or a table whose cells changed](#deleting-and-inserting-rows-columns-and-cells) has the type `name` or `table`: its address is where it is now, and its value is what it is called. A name the macro deleted has no sheet and no address, and neither does a table it removed; one it [renamed](#making-naming-resizing-and-removing-tables) also comes with its old name, no sheet, and its new name as the address. After a macro [adds, renames, moves or deletes a sheet](#adding-copying-renaming-moving-and-deleting-sheets), every sheet comes once with the type `sheet`, in order: its value is the name it was saved with, empty for a new one. |
| `messages` | The text of each `MsgBox`, and of each box that asks something, in order. |
| `files` | The [text files](#text-files) the macro wrote, changed or deleted. |
| `links` | The addresses the macro followed with [`FollowHyperlink`](#links). None was opened. |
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
| `Worksheet` | The sheet's name, such as `Data` |

Only an `Optional` argument can be left out. Without one it needs, the macro stops before it starts, with error 449. If there is no sheet of the name you give, it stops with error 9. A macro with an array, a `ParamArray`, a user-defined type or another object as a parameter isn't converted, except for the control of a [ribbon button](#ribbon-buttons).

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

### Text files

A macro that reads and writes text files gets them from the request and gives them back in the response. It never opens a file of the computer it runs on, whatever path it names, so it works the same on every system and a request can't reach your server's files.

```vba
Sub ImportPrices()
    Dim s As String, r As Long
    Open ThisWorkbook.Path & "\prices.txt" For Input As #1
    Open ThisWorkbook.Path & "\log.txt" For Output As #2
    Do Until EOF(1)
        Line Input #1, s
        r = r + 1
        Cells(r, 1).Value = CDbl(s)
        Print #2, "Read " & s
    Loop
    Close
End Sub
```

```bash
curl -X POST http://localhost:3030/run_import_prices \
  -H "Content-Type: application/json" \
  -d '{"files": [["prices.txt", "text", "10\r\n20\r\n"]]}'
```

```json
{
  "changed_cells": [["Data", "A1", "number", "10"], ["Data", "A2", "number", "20"]],
  "files": [["log.txt", "text", "Read 10\r\nRead 20\r\n"]],
  "error_number": 0
}
```

Each row of `files` has a path, a type and the text. In the request the type is `text`. In the response it is `text` for a file the macro wrote or changed, and `deleted` for one it deleted.

- **Paths.** A file next to the workbook has only its name (`prices.txt`), one in a folder there `data\prices.txt`, and one elsewhere its full path (`C:\Data\prices.txt`). `/` and `\`, and upper and lower case, are the same.
- **To go on from one macro to the next**, send the files you sent before, followed by those of the response.
- **Statements and functions:** `Open` for `Input`, `Output` and `Append`, `Line Input #`, `Print #`, `Write #`, `Close`, `Reset`, `Name … As`, `EOF`, `LOF`, `FreeFile`, `Input`, `Dir`, `Kill`, `FileCopy`, `FileLen` and `MkDir`.
- **`FileSystemObject`:** `CreateTextFile`, `OpenTextFile`, `FileExists`, `FolderExists`, `CreateFolder`, `DeleteFile`, `CopyFile` and `MoveFile`, and the members of `TextStream`, besides the [functions for paths](./objects.md#filesystemobject).
- **A file that isn't in the request** is not there: opening it is error 53, and `Dir` doesn't list it. The workbook itself is there, as in Excel: `Dir` lists it and `FileExists` is True.
- **Folders.** One is there when a file is in it or the macro made it. Writing to another doesn't fail, where Excel gives error 76.
- **Characters** that the Windows code page (1252) lacks become the nearest it has or `?`, and error 5 in a `TextStream`, as in Excel on an English system. Text with other characters in a file you send is read as it is.
- **`ThisWorkbook.Path`** can be part of the name of a file, also through a variable that is used for nothing else. Anywhere else, such as in a cell or a message, the request needs [the folder](#where-the-workbook-is). `Environ` and `CurDir` in the name of a file aren't converted.
- **Size.** The generated Rust server takes requests of up to 2 MB.

A macro stops at a file opened `For Binary` or `For Random`, and at `Input #`, `Get`, `Put`, `Seek`, `Lock` and `Width`. Functions called from cells can't use files.

### Where the workbook is

The generated code isn't a file in a folder, so a macro that uses `ThisWorkbook.Path` or `ThisWorkbook.FullName` gets the folder from the request:

```vba
Sub StampPath()
    Range("A1").Value = "Saved in " & ThisWorkbook.Path
End Sub
```

```bash
curl -X POST http://localhost:3030/run_stamp_path \
  -H "Content-Type: application/json" \
  -d '{"workbook_folder": "C:\\Reports"}'
```

- **Without `workbook_folder`** the macro stops at such a line with error 1004, which its `On Error` doesn't catch. Codcel doesn't make a folder up.
- **You don't need it** where the path only names a file the macro opens, saves or exports next to the workbook.
- **It is a whole path**, such as `C:\Reports` or `\\server\share\Reports`. Nothing is read, written or looked for there, and it needn't exist.
- **Files in that folder** are the same as their names alone: `C:\Reports\in.csv` is `in.csv` in `files`, in the request and in the response.
- **Functions called from cells** have no request, so those that use the path aren't converted.

### Environ

`Environ` reads settings of the computer, such as the user's name. A macro gets them from the request:

```vba
Sub StampUser()
    Range("A1").Value = "Run by " & Environ("USERNAME")
End Sub
```

```bash
curl -X POST http://localhost:3030/run_stamp_user \
  -H "Content-Type: application/json" \
  -d '{"environment": [["USERNAME", "someone"]]}'
```

- **The environment of the server is never read.** It can hold passwords and keys, which a macro could write to a cell.
- **Without a value for a name** the macro stops where it uses it, with error 1004, which its `On Error` doesn't catch. The error says which name. The description of `environment` in the API lists the names in the macro's code.
- **An empty value** is a variable that isn't set: `Environ` gives an empty text, as in Excel.
- **Upper and lower case** are the same.
- **By position**, `Environ(1)`, it isn't converted.
- **Functions called from cells** have no request, so those that use `Environ` aren't converted.

`Application.OperatingSystem` is always `Windows (64-bit) NT 10.00`, wherever the code runs, in functions too.

### Links

```vba
Sub OpenHelp()
    ThisWorkbook.FollowHyperlink "https://example.com/help"
End Sub
```

`FollowHyperlink` opens nothing. The address is in `links` in the response, in the order the macro followed them, for your application to open. A macro can build an address from any text in the workbook or the request, so check it first. Codcel doesn't check that the page or file is there, where Excel gives an error when it can't open it.

A place in the workbook (`"#Summary!B2"` or `"#Rates"`) is selected, as in Excel, and isn't in `links`. A call with `ExtraInfo` or `HeaderInfo` stops the macro.

### Where you can run them

| Target | Macros |
|---|---|
| Calculation libraries in every language, servers, web clients, OpenAPI, MCP server, command line | Yes |
| Dioxus web interface | Yes, each macro has a page |
| WebAssembly library | No. A macro needs a thread of its own |
| Excel add-ins (xlwings) | No. Excel can run the workbook's own macros |

### Time limit

A macro stops with error 1004 when it has run for 60 seconds, so that one that never ends can't keep your server busy. `On Error` doesn't catch this error. The changes the macro made before it stopped are returned, as for any other error.

To change the limit, set the environment variable `CODCEL_MACRO_TIME_LIMIT` to a number of seconds where the macros run. `0` is no limit. The limit counts from the moment the macro starts. It is checked at each turn of a loop and each call of a procedure, so a single long step, such as sorting many rows, is finished first. The functions a macro calculates have no limit of their own, and the Rust interface below has none unless you give it one.

### Macros at the same time

Macros can run at the same time, each on its own copy of the workbook. Those that use module-level or `Static` variables, or `End`, wait for each other, because Excel has one set of those variables. If a function or an event procedure of the workbook uses such variables, all its macros wait for each other. The time a macro waits doesn't count towards its time limit.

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
| `files` | The [text files](#text-files) the macro reads. |
| `workbook_folder` | The [folder the workbook is in](#where-the-workbook-is), for a macro that uses `ThisWorkbook.Path` or `FullName`. |
| `environment` | What [`Environ`](#environ) gives the macro: a `Vec` of names and values. |
| `arguments` | The macro's arguments, in order, `None` for one left out. |
| `value_format` | The regional settings, if not the workbook's. |
| `time_limit` | How long the macro may run. `None`, the default here, is no limit. |

The response has:

| Field | What it holds |
|---|---|
| `outputs` | Every output, calculated after the macro. |
| `changed_cells` | The sheet, address, type and value of each cell the macro changed. The type is `number`, `text`, `boolean`, `date`, `time`, `currency`, `error` or `empty`. A cell with a [formula the macro wrote](#writing-formulas) comes twice: first with the type `formula` and its text, then with its value. One with a [dynamic array formula](#dynamic-array-formulas) has the type `formula2`, and all the cells it fills as its address. A [name or a table whose cells changed](#deleting-and-inserting-rows-columns-and-cells) has the type `name` or `table`: its address is where it is now, and its value is what it is called. A name the macro deleted has no sheet and no address, and neither does a table it removed; one it [renamed](#making-naming-resizing-and-removing-tables) also comes with its old name, no sheet, and its new name as the address. After a macro [adds, renames, moves or deletes a sheet](#adding-copying-renaming-moving-and-deleting-sheets), every sheet comes once with the type `sheet`, in order: its value is the name it was saved with, empty for a new one. |
| `messages` | The text of each `MsgBox`, and of each box that asks something, in order. |
| `files` | The [text files](#text-files) the macro wrote, changed or deleted. |
| `links` | The addresses the macro followed with [`FollowHyperlink`](#links). None was opened. |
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


## Ribbon buttons

A workbook can add its own buttons to Excel's ribbon. Each `Sub` that such a control runs becomes an operation, a `Private` one too. You run it by the name of the `Sub`, not by the name of the button.

```vba
Sub OnReport(control As IRibbonControl)
    Select Case control.ID
        Case "btnNorth": Range("B1").Value = "North"
        Case "btnSouth": Range("B1").Value = "South"
    End Select
End Sub
```

```bash
curl -X POST http://localhost:3030/run_on_report \
  -H "Content-Type: application/json" \
  -d '{"control_id": "btnNorth"}'
```

- **`control_id` and `control_tag`** are the control's `ID` and `Tag`. A macro has each field only if its code, or a procedure it calls, reads it. Without the value the macro stops where it reads it, with error 1004, which `On Error` doesn't catch.
- **The other arguments** are ordinary [arguments](#arguments): whether a box is ticked (`pressed`), the text that was typed, or the ID and the index of the item picked.
- **The ribbon isn't drawn.** `Invalidate`, `InvalidateControl` and `ActivateTab` do nothing. A module-level variable `As IRibbonUI` has the ribbon from the start, as it has in Excel once the workbook is open.
- **Left out:** the `Sub`s Excel runs to draw the ribbon or to load it, such as those for `getLabel`, `getEnabled` and `onLoad`. Warning T47 lists the `Public` ones. Codcel tells them by their last argument, which they give a value. `control.Context` isn't converted.

Codcel doesn't read the ribbon's own definition, so it doesn't know which buttons there are. Their IDs are in the `customUI` folder of the workbook's file.

## What a macro can do

- Write values with `.Value`, `.Value2` or the default property, to a cell or a range, from one value or an array. Text becomes a number, a date or a logical where Excel makes it one.
- Clear cells with `Clear` and `ClearContents`.
- Reach cells by `Range`, `Cells`, `Offset`, computed addresses, named ranges and other sheets.
- Use `Select`, `Activate`, `Selection`, `ActiveCell` and `Application.Goto`, as recorded macros do. Each sheet starts with the cells that were selected when the workbook was saved.
- Copy cells with `Copy`, `Paste` and `PasteSpecial`, including `Transpose`, `SkipBlanks` and `Operation`.
- Fill cells with `FillDown`, `FillRight`, `FillUp`, `FillLeft` and `AutoFill`, and go on from a number or a date with `DataSeries` (not with `Trend` or `xlAutoFill`).
- Add rows with totals of groups with `Subtotal`, and take them out with `RemoveSubtotal`. The macro stops with error 1004 for a `Subtotal` of the column it groups by, where that column has blank cells, of whole columns, in a table, while a filter hides rows, and with `Replace:=False` where there are totals. A `Subtotal` without `SummaryBelowData` puts them below, unless the sheet has its groups' totals above their rows. The outline that Excel shows beside the rows isn't kept.
- Put together tables from several areas and sheets with [`Consolidate`](#putting-tables-together).
- Sort with `Range.Sort` or the `Sort` object of a sheet, a [table or a filter](#sorting-tables-and-filtered-rows), and call `RemoveDuplicates`.
- Part texts into columns, or make texts numbers and dates, with [`TextToColumns`](#parting-texts-into-columns).
- Move cells with `Cut` and `Paste`, or `Cut Destination:=`. Formulas that refer to them [follow](#deleting-and-inserting-rows-columns-and-cells).
- [Delete and insert](#deleting-and-inserting-rows-columns-and-cells) rows, columns and cells.
- Search with `Find`, `FindNext` and `FindPrevious`, and change text with `Replace`. As in Excel, a search starts from the settings of the one before it.
- Reach the blank cells, constants, formulas, visible cells, last cell or cells with data validation of a range with `SpecialCells`, and the cells that differ from one in their row or column with `RowDifferences` and `ColumnDifferences`.
- Ask whether a cell has what its data validation allows with `Validation.Value`. The macro stops with error 1004 for a custom rule, and for a rule with another formula than cells or a name.
- Filter with `AutoFilter`, and hide and show rows and columns, also in [groups](#groups-of-rows-and-columns).
- Merge and unmerge cells, also with `Merge True`, and read `MergeCells` and `MergeArea`. As in Excel, merging keeps the first value and `Offset` from merged cells goes past them. The macro stops with error 1004 where merged cells would be sorted, filled or partly deleted.
- Read a formula cell after a write. It is calculated from the cells as they are at that moment.
- Overwrite a formula with a value.
- [Add, copy, rename, move and delete sheets](#adding-copying-renaming-moving-and-deleting-sheets).
- [Add, change, list and delete names](#names).
- [Protect and unprotect](#protected-sheets) sheets and the workbook.
- [Write a formula](#writing-formulas) whose text is in the macro's code, also with row numbers, values and sheet names added while it runs.
- [Evaluate a formula](#evaluate) with `Evaluate("SUM(B2:B" & n & ")")` or `[SUM(B2:B9)]`.
- Find the input that gives a formula the result you want with [`GoalSeek`](#goal-seek).
- [Run another macro by its name](#running-a-macro-by-its-name) with `Application.Run`, also when the name is worked out.
- Turn automatic calculation off with `Application.Calculation = xlCalculationManual`. Formulas then keep their old values until `Calculate`, `Application.CalculateFull`, a sheet's or a range's `Calculate`, or automatic calculation again.
- Set off the workbook's [event procedures](#events).
- Read and write [text files](#text-files) that come with the request and go back with the response.
- Find, count, name and delete [charts and shapes](#charts-and-shapes), and read a shape's place and text.

All the [VBA that works in functions](./language.md) works in macros too.

### Events

What a macro does runs the workbook's event procedures, in Excel's order:

| Event | Behind a sheet | Behind the workbook |
|---|---|---|
| Cells change | `Worksheet_Change` | `Workbook_SheetChange` |
| Other cells are selected | `Worksheet_SelectionChange` | `Workbook_SheetSelectionChange` |
| A sheet becomes active | `Worksheet_Activate` | `Workbook_SheetActivate` |
| A sheet is no longer active | `Worksheet_Deactivate` | `Workbook_SheetDeactivate` |
| A sheet is added | | `Workbook_NewSheet` |
| A sheet is about to be deleted | `Worksheet_BeforeDelete` | `Workbook_SheetBeforeDelete` |

`Application.EnableEvents = False` turns them off, as in Excel. Every run starts with events on and automatic calculation. The inputs you give don't raise events, and neither do the `changed_cells` of an earlier run.

- **A handler that can't be converted.** Warning [T47](../error-codes.md#t47-a-macro-was-not-converted-or-cant-use-a-cell) names it. A macro that sets it off stops there with error 1004, because its result could be wrong without it.
- **An error in a handler.** If the handler doesn't deal with the error itself, the macro stops with it, whatever the macro's own `On Error` says. Excel shows the error at that point.
- **`Application.Undo`** raises error 1004, as it does in Excel when a macro made the change. Excel can only undo what a user typed.
- **A handler that sets itself off.** A `Worksheet_Change` that writes to its own sheet without turning events off runs again for its own change. After 200 levels the macro stops with error 28. Excel can crash.

Other events, such as `Worksheet_Calculate`, `BeforeDoubleClick` and `Workbook_BeforeSave`, are not raised. Warning [T33](../error-codes.md#t33-vba-that-codcel-does-not-run) lists their procedures.

### Writing formulas

A macro can write a formula to any cell when the text of the formula is in its code. The cells it goes to can be worked out while the macro runs, and so can these parts of the text:

- row numbers, the letters of a column, and with `FormulaR1C1` column numbers;
- numbers and logical values (`"=B2*" & rate`, `"=IF(B2>0," & flag & ",0)"`);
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

Set units = Range("B2", Cells(last, 2))
Range("D1").Formula = "=SUM(" & units.Address & ")"

ReDim parts(2 To last)
For i = 2 To last
    parts(i) = "B" & i & "*C" & i
Next i
Range("H3").Formula = "=" & Join(parts, "+")
```

Codcel follows the variable through assignments, `If`, `Select Case`, loops, `IIf`, `Left`, `Right`, `Mid`, `Trim`, `Replace`, `Chr`, `Split`, `Join` and `Array`, and prepares each formula the macro may write:

- When the code says how often a loop runs (`For i = 1 To 12`), the formula gets all of its parts, up to 1,000 rounds. When it doesn't (`For i = 2 To last`, `Do While`, `For Each ws In Worksheets`), Codcel prepares a formula for each number of rounds up to 20. A macro that goes round more often stops with error 1004 when it writes the formula. For long columns, write a range (`"=SUM(B2:B" & last & ")"`) instead of a list of cells.
- An array can be filled item by item, grown with `ReDim Preserve`, joined, and read in another loop. It can have two or three dimensions (`"=" & parts(i, 1) & "*" & parts(i, 2)`), or hold other arrays: `rows(i) = Array("B" & i, "C" & i)`, then `rows(i)(0)`. `Static` arrays and arrays of any type work too.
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

- The address of cells can be part of the text: `rng.Address`, with or without its `$` signs, of a variable, `Selection`, `ActiveCell`, a cell of `For Each`, or what `Offset`, `Resize`, `End`, `CurrentRegion` or `Find` gives. So can the letters of a column that the macro works out, such as `Split(Cells(1, c).Address, "$")(1)`, `Chr(64 + c)` or a letter read from a cell.
- Where the parts differ from one round to the next (`+` in one, `-` in another), there can be very many formulas. Codcel prepares about 200 for each place in the code.

`Formula`, `FormulaR1C1`, `Formula2`, `Value` and the default property all work, and so does a text put together from constants (`"=B2*" & TAX`). The macro can read the formula and its value, copy it, fill it down, sort it, clear it or replace it with its value. The cell takes the number format Excel gives it, so `=E2+30` is a date when E2 is one.

With strict type conversion, which is on by default, text in a range that `SUM` or a similar function reads is an error, as it is in the workbook's own formulas. `=SUM(D:D)` over a column with a heading gives `#VALUE!`. Leave the heading out of the range, or turn strict type conversion off.

As in Excel, an array declared `As String`, or made by `Split`, is written to cells as text, so `"=A2*2"` in it doesn't become a formula. Use a `Variant` array for formulas.

`changed_cells` has the formula as well as its value. Give them to the next macro, and the cell has its formula there too.

Codcel makes the calculation for each formula when it generates the code, so these stop the macro with error 1004:

- a text that gets anything else while the macro runs: an operator, a function, or a date that isn't in quotes. For a date, use `CLng(d)` or `DATE(…)`;
- a number written with a decimal comma. `Formula` needs a point in Excel too;
- a text whose parts come from elsewhere: a method of a class module, or a procedure that calls itself;
- formulas written with `Formula` or `Value` that give several values, such as `FILTER`, or that have a range where Excel would take one of its cells, such as `=B2:B9*2`. Write them with [`Formula2`](#dynamic-array-formulas) or [`FormulaArray`](#array-formulas), which some formulas still can't have;
- `SUBTOTAL` and `AGGREGATE` as a part of a longer formula;
- `OFFSET`, `INDIRECT`, `CELL`, `LET`, `LAMBDA` and the workbook's own VBA functions;
- a name that belongs to one sheet, or that refers to a formula, and names or tables that the macro makes itself;
- a range that grows with the row (`$B$2:B2`), or whose last row the macro works out, in a function that can't have one. These can: `SUM`, `COUNT`, `COUNTA`, `COUNTBLANK`, `AVERAGE`, `MIN`, `MAX`, `PRODUCT`, `SUMPRODUCT`, `SUMSQ`, the `…IF` and `…IFS` functions of these, `VLOOKUP`, `HLOOKUP`, `LOOKUP`, `XLOOKUP`, `MATCH`, `XMATCH`, `INDEX`, `RANK`, `LARGE`, `SMALL`, `MEDIAN`, `MODE`, `STDEV`, `VAR`, `PERCENTILE`, `QUARTILE`, `AND`, `OR`, `CONCAT`, `TEXTJOIN`, `NPV` and `IRR`.

Warning [T47](../error-codes.md#t47-a-macro-was-not-converted-or-cant-use-a-cell) names each formula in the code that can't be written, and why. It has `…` where something is added. A text that gets anything not in the list above isn't named, and neither is one of several that a macro may build up when another of them can be written. A formula that refers to itself, or that counts the blank cells of a whole column, stops the macro when it is calculated, whatever its `On Error` says.

#### Array formulas

`FormulaArray` puts an array formula in one cell or in several, so conditions on whole ranges work:

```vba
Range("E1").FormulaArray = "=INDEX(C2:C" & n & ",MATCH(1,(A2:A" & n & "=""Fig"")*(B2:B" & n & "=30),0))"
Range("F2:F" & n).FormulaArray = "=B2:B" & n & "*C2:C" & n
```

As in Excel, one cell shows the first value of a formula that gives several, and several cells share them out: one row or column is repeated, and cells beyond the last value show `#N/A`. The text can have addresses in either form (`B2` or `R2C2`), and the cells get no number format from the formula. The formula goes along when its cells are copied, filled, cut or moved, and one in a single cell also when that is sorted. A text of more than 255 characters, and a merged cell, are error 1004. In `changed_cells` the formula is in braces, once for all its cells: `{=SUM(B2:B10*C2:C10)}`.

The cells of an array formula can only be changed together, also when the workbook was saved with it. As in Excel, writing a value to some of them does nothing, and `ClearContents`, `Sort`, `Insert` or `Delete` on some of them is error 1004, "You can't change part of an array." `CurrentArray` gives all the cells.

The macro stops with error 1004 for an array formula in a table or beside one, on a sheet where it has merged cells, and in a cell with the format Text, and when `Replace` finds text in one. The functions that take a range where they expect a value are those of `Evaluate`, below.

#### Dynamic array formulas

`Formula2` and `Formula2R1C1` write a formula whose values fill the cells they need:

```vba
Range("H2").Formula2 = "=SORT(FILTER(A2:C" & n & ",B2:B" & n & ">10),2,-1)"
Range("K2").Formula2 = "=SUM((A2:A" & n & "=""Fig"")*C2:C" & n & ")"
For Each cell In Range("H2").SpillingToRange.Columns(1).Cells
```

- **The cells filled** follow the data: when a value changes, or rows are inserted, the formula fills more or fewer cells. This works for formulas the workbook was saved with too. `HasSpill`, `SpillParent`, `SpillingToRange` and `SavedAsArray` work, and so does `H2#` in another formula the macro writes.
- **Something in the way** makes the formula `#SPILL!`, until it is cleared.
- **Functions that give several values:** `FILTER`, `SORT`, `SORTBY`, `UNIQUE`, `SEQUENCE`, `TRANSPOSE`, `TAKE`, `DROP`, `CHOOSECOLS`, `CHOOSEROWS`, `HSTACK`, `VSTACK`, `TOCOL` and `TOROW`, besides those that `FormulaArray` takes.
- **In `changed_cells`** the formula has the type `formula2` and all the cells it fills as its address: `H2:J5`. Their values follow, one by one. A formula that is the same to Excel with `Formula` and `Formula2`, such as `=SUM(B2:B9)`, has the type `formula`.

The macro stops with error 1004 when it inserts, deletes or cuts cells with manual calculation while a formula fills several, when Codcel can't tell whether a formula's values are a row or a column, and when it reads the `Formula2` of a plain formula that may have an `@`.

### Evaluate

`Evaluate(text)`, `Application.Evaluate`, `ws.Evaluate` and `[text]` calculate a formula without putting it in a cell. The text can be put together while the macro runs, as when [writing formulas](#writing-formulas):

```vba
total = Evaluate("SUM((A2:A" & n & "=""North"")*(B2:B" & n & "))")
price = Evaluate("INDEX(C2:C" & n & ",MATCH(1,(A2:A" & n & "=""" & who & """)*(B2:B" & n & "=7),0))")
Range("A2:A" & n).Value = Evaluate("UPPER(A2:A" & n & ")")
```

- **Array formulas:** as in Excel, the text is calculated as an array formula, so conditions on whole ranges work, and it can give an array. `IF`, `IFERROR`, `NOT`, `COUNTIF`, `MATCH`, the `IS…` functions and the common functions of text, dates and rounding take a range where they expect a value.
- **Cells:** a text that is an address or a name gives the cells themselves, and so does `INDEX(cells, row, column)`.
- **Errors:** an error value, such as `#N/A` when `MATCH` finds nothing, is returned. Test it with `IsError`. A text of more than 255 characters gives `#VALUE!`, as in Excel.

The macro stops with error 1004, which `On Error` can't hide, for:

- a text Codcel doesn't find by reading the code, or with a function it can't calculate for a formula a macro writes. Warning [T47](../error-codes.md#t47-a-macro-was-not-converted-or-cant-use-a-cell) names those it can tell;
- another function than those above with a range where it expects a value, such as `DATEVALUE(A2:A9)`, and a calculation cell by cell with whole columns, such as `(A:A="x")*1`;
- `IF`, `CHOOSE`, `XLOOKUP` and the like when the whole text is one of them and it gives cells (`IF(A1>1,B1,C1)`): Excel returns the cells, not their values;
- two ranges of different sizes that are calculated with cell by cell, when the macro works out their size.

### Goal Seek

```vba
If Range("B4").GoalSeek(Goal:=1200, ChangingCell:=Range("B1")) Then Range("C4").Value = "found"
```

Codcel searches as Excel does, with the same steps, so it finds the same value to the last digit, and leaves the same value when it finds none. `Application.MaxChange` and `Application.MaxIterations` count. Codcel starts with Excel's defaults, 0.001 and 100, whatever the workbook was saved with.

As in Excel, it is error 1004 when the first cell has no formula, or the cell to change has a formula or a text. The macro also stops, whatever its `On Error`, when the formula jumps from below the goal to above it, as with `ROUND` or a lookup: Excel's steps there aren't known.

### Running a macro by its name

```vba
For i = 1 To 5
    Application.Run "Step" & i
Next i
total = Application.Run(Range("B1").Value, 5)
```

The name can be that of any procedure in a standard module, alone, after its module (`Reports.Step1`) or after the name of this workbook. A name that isn't there is error 1004 with Excel's message.

- Codcel converts every procedure the name can be. In `"Step" & i` those are the ones that start with `Step`, and for a name in a cell all of them. If one of them can't be converted, neither can the macro that runs it.
- The macro stops, whatever its `On Error`, for a procedure behind a sheet, one that takes other arguments, and a name that several modules have when the module isn't given.

### Formulas that are copied, filled or sorted

A macro can copy a formula the workbook was saved with to any other cell, fill it further down, sort it, or give its text to another cell (`Range("D9").FormulaR1C1 = Range("D2").FormulaR1C1`). Its relative references move with it, as in Excel. So a macro that copies the last row to the next one and changes its inputs works.

These stop the macro with error 1004:

- a copy of a formula that Codcel can't calculate for any cell: the list under [Writing formulas](#writing-formulas) says which. It can still go back in the cells that had it when the workbook was saved, comparing relative references: `=A2*2` in B2 is the same as `=A3*2` in B3;
- a copy whose references would be outside the sheet. Excel writes `#REF!` in the formula there;
- a formula that isn't among the 500 different ones Codcel prepares, when the workbook has more. Those of the most cells come first.

`PasteSpecial Paste:=xlPasteValues` always works.

Macros that move cells need an `.xlsx` or `.xlsm` workbook, because Codcel doesn't read this from the other formats.

### Deleting and inserting rows, columns and cells

`Delete` and `Insert` work on rows, columns and ranges of cells, with `Shift` and `CopyOrigin`:

```vba
For i = Cells(Rows.Count, 1).End(xlUp).Row To 2 Step -1
    If Cells(i, 4).Value = "done" Then Rows(i).Delete
Next i

Range("A2:A" & last).SpecialCells(xlCellTypeBlanks).EntireRow.Delete
Rows(4).Copy
Rows(5).Insert Shift:=xlDown
```

As in Excel, the cells after them move with their formats, and every formula of the workbook that refers to them changes: `=SUM(D2:D9)` becomes `=SUM(D2:D8)`. `Range` variables move with their cells, and one whose cells are deleted gives error 424 when it is used. Every formula with a new text is in `changed_cells`.

An output of the project keeps its address. When a macro deletes row 3, the output for D5 has what is in D5 afterwards, which was in D6.

Codcel first checks that everything can follow. If not, the macro stops with error 1004 and no cell is changed:

- a formula would get `#REF!`, because all the cells it refers to are deleted. Clear them instead (`ClearContents`), or delete the formula first;
- an array formula in several cells, or a merged cell, would be divided;
- a name would change that belongs to one sheet, that another name or an array formula uses, or that a VBA function called from a cell reads;
- a formula refers to cells that Codcel can't tell before it runs, such as `INDIRECT`;
- a formula would get a text that Codcel can't calculate: the list under [Writing formulas](#writing-formulas) says which.

Names of the workbook follow: after `Rows(4).Delete`, `Units` is `Data!B2:B7` instead of `Data!B2:B8`, in formulas and in the macro. `changed_cells` has each name with new cells, so the next macro finds them there.

`Cut` works the same way. Formulas and names that refer to all of the cells that were cut follow them to the new place, also on another sheet. Whole rows or columns that were cut can be inserted elsewhere on their sheet:

```vba
Rows(8).Cut
Rows(3).Insert
```

This stops the macro when the rows are in a table, or when a formula refers to a range that starts or ends among them.

### Names

A macro can give a name to cells, move a name to other cells and delete one:

```vba
ThisWorkbook.Names.Add Name:="Items", RefersTo:="=Data!$A$2:$A$" & lastRow
Range("A2:B5").Name = "Stock"
ThisWorkbook.Names("Items").RefersTo = "=Data!$A$2:$A$20"
ThisWorkbook.Names("Items").Delete
```

- **`RefersTo`** is a `Range`, or a text with an absolute address (`=Data!$A$2:$A$20`). `RefersToR1C1` works too.
- **`Range("A2:B5").Name`** is the name whose cells are exactly these, so `Range("A2:B5").Name.Name` is its text. As in Excel, it is error 1004 when there is none, and the first in the alphabet when there are several.
- **A name that formulas use** can get other cells. The formulas are calculated again with them, so an output that uses the name changes.
- **`changed_cells`** has each name that is new, changed or deleted, so the next macro finds them as they are.
- **Lists:** `ThisWorkbook.Names` and `ws.Names` work in `For Each`, with `Count` and by number, in Excel's order. As in Excel, they include the names of print areas and filters. A macro can so delete the names whose `RefersTo` has `#REF!`. Reading the list stops the macro with error 1004 after it changed a print area or a filter, or renamed or deleted a sheet that names refer to, or copied one in a workbook with a print area, print titles or a filter.

The macro stops with error 1004 when:

- the name gets a constant, a formula, several areas or an address without `$`, or belongs to one sheet (`Data!Items`);
- it changes or deletes a name that another name, a table or an array formula uses, or that a VBA function called from a cell reads;
- it deletes a name that a formula of a cell uses, which would be `#NAME?` in Excel.

A formula the macro writes can't use a name the macro has added. Use the address instead.

**Names whose cells a formula gives** work in `Range("Rolling")`, which is the cells they have at that moment:

- `=OFFSET(Data!$A$1,0,0,COUNTA(Data!$A:$A),1)`
- `=Data!$A$1:INDEX(Data!$A:$A,COUNTA(Data!$A:$A))`

The first argument of `OFFSET` or `INDEX` has to be cells with their sheet and `$` signs, and the name has to belong to the whole workbook. `changed_cells` doesn't list these names. In a function called from a cell they can't be read.

### Texts that name a range

A range can come from a text that is worked out when the macro runs, such as an address in a cell or one put together from a sheet's name:

```vba
Range("'" & ws.Name & "'!A1:C1").Copy Range(Range("Settings!B2").Value)
```

- **`Range(text)`** takes the sheet in the text: `Stock!B2:C9`, `'My Lists'!A1`, `=Data!$B$2`, `Data!B2,Data!C3`, or a name. Without a sheet it is the active sheet.
- **`ws.Range(text)`** takes only cells and names of that sheet. For another sheet it raises error 1004, as in Excel.
- Such a macro gets every sheet of the workbook, which makes its library larger. A text that starts with a plain address, such as `"A" & lastRow`, doesn't do this.

### Adding, copying, renaming, moving and deleting sheets

A macro can make a sheet, fill it and take it away again:

```vba
Application.DisplayAlerts = False
On Error Resume Next
Worksheets("Report").Delete
On Error GoTo 0
Set ws = Worksheets.Add(After:=Worksheets(Worksheets.Count))
ws.Name = "Report"
ws.Range("A1").Value = "Total"
ws.Range("B1").Formula = "=SUM(Data!B2:B50)"
```

- **What works:** `Add` with `Before`, `After` and `Count`, `Name`, `Move` in the workbook, `Delete`, and `Visible`, with Excel's events. New sheets are called `Sheet1`, `Sheet2` and so on, as in a workbook just opened. A macro can add 100 sheets.
- **In the result:** `changed_cells` has every sheet with the type `sheet`, in order, and then the cells. A sheet that isn't in the list was deleted. Give the list back as it is and the next macro finds the sheets there; `active_sheet` can be a new one.
- **`Copy`** makes a copy in the workbook (`Worksheets("Template").Copy After:=Worksheets(Worksheets.Count)`), which is then the active sheet. It has the values, formulas, formats, hidden rows, filter and protection of the sheet. A formula that refers to its own sheet by name (`=Template!B2`) refers to the copy there. The copy is called `Template (2)`, or the next number that is free.
- **Names of a copy.** As in Excel, the copy gets names of its own for its cells, next to those of the workbook. `ActiveSheet.Range("Rate")` and `Range("Rate")` on the copy are the copy's cells, `ThisWorkbook.Names("Rate")` is still the one of the workbook, and the copy's formulas use its own. In `changed_cells` it is `'Template (2)'!Rate`.
- **Tables of a copy.** The copy gets tables of its own, with the names Excel gives them: a copy of `Sales` can be `Sales5`. `ActiveSheet.ListObjects(1)` is the safe way to find it. The copy's formulas use its own tables.
- **`Delete`** doesn't ask. Excel asks whether to delete a sheet with cells in it unless `Application.DisplayAlerts` is `False`.
- **Outputs** on a sheet that was deleted are `#REF!`.
- **`Tab.Color` and `Tab.ColorIndex`** can be read and set. The colours aren't part of the result.
- Which sheets are hidden isn't part of the result.

The macro stops with error 1004 in these cases:

- it renames or deletes a sheet that a formula, a name or a table refers to or is on. Formulas that the macro itself wrote or copied, names it added, and the names and tables of a copy follow, so a sheet it added or copied can always be renamed;
- a formula in the workbook uses `SHEET`, `SHEETS`, `INDIRECT` or `CELL`, or refers to several sheets at once (`Jan:Mar!A1`), because its value may depend on the sheets;
- it copies a sheet with event procedures, or one with cells that a name refers to together with cells of other places (`=Jan!A1:B2,Feb!A1`);
- it copies a sheet with a formula that Codcel can't calculate for another cell: the list under [Writing formulas](#writing-formulas) says which;
- it copies a sheet to a new workbook (`Copy` without `Before` or `After`), or adds a chart sheet;
- it asks for the shapes or the `CodeName` of a copied sheet.

#### Names from labels

`Range("A1:D9").CreateNames Top:=True, Left:=True` makes the same names as Excel's *Create from Selection*: `Net price` gives `Net_price`, `Q1` gives `Q1_`, and numbers aren't labels. An argument that is left out is guessed as Excel does, from the second cell of that edge, so a macro should give all four. A name that is already there gets the new cells without a question. The macro stops with error 1004 for a label with a character that Codcel doesn't know Excel's treatment of, such as `€` or `\`, and for a name the workbook has for cells of another sheet.

#### Several sheets at once

`Sheets(Array("North", "South")).Select`, `ws.Select False`, `Worksheets.Select` and `ActiveWindow.SelectedSheets` work as in Excel. While several sheets are selected:

- what the macro does to `Selection` or `ActiveCell` itself is done on each of them (`Selection.ClearContents`, `ActiveCell.Value = 5`, `Selection.Delete`);
- everything else only changes the active sheet, also `Range("A1").Value` and `Selection.Offset(1, 0)`.

`Sheets(Array(…))` and `SelectedSheets` have `Copy`, `Move`, `Delete`, `Visible`, `Select`, `Count` and `PrintOut`, and work in `For Each`. The macro stops with error 1004 when it changes the cells of several selected sheets in a workbook with event procedures, copies sheets together whose formulas refer to each other, or uses `Replace`, `AutoFill`, a filter or `Worksheets.Add` while several are selected.

Several sheets can be hidden at once, but not shown, as in Excel: `Worksheets.Visible = True` and `Sheets(Array(…)).Visible = True` are error 1004. Show them one by one: `For Each ws In Worksheets: ws.Visible = True: Next`.

`Worksheets(Array("Jan", "Feb", "Mar")).FillAcrossSheets Worksheets("Jan").Range("A1:F1")` copies cells to the same place on each of the sheets, with `xlFillWithAll`, `xlFillWithContents` or `xlFillWithFormats`.

### Protected sheets

A sheet that was saved protected is protected when a macro runs, as in Excel. Writing to a locked cell gives error 1004, and `Unprotect` and `Protect` work as usual:

```vba
With Worksheets("Form")
    .Unprotect "secret"
    .Range("B2").Value = total
    .Protect "secret", UserInterfaceOnly:=True
End With
```

- **`Protect` and `Unprotect`** take a password, `UserInterfaceOnly` and the `Allow...` arguments. A wrong password is error 1004. `ProtectContents`, `ProtectDrawingObjects`, `ProtectScenarios` and `ProtectionMode` can be read.
- **`Locked`** can be read and changed, and it goes along with cells that are copied, filled, cut or inserted.
- **Events:** as in Excel, writing a value or formula to a locked cell sets off `Worksheet_Change`, although the cell doesn't change.
- **`Replace`** changes nothing on a protected sheet and gives no error, as in Excel, even with `UserInterfaceOnly`.
- **The workbook:** `ThisWorkbook.Protect` and `Unprotect` with `Structure`, and `ProtectStructure`. Adding, naming, moving, hiding and deleting sheets is error 1004 while it is on.
- **Each run starts** with the protection that was saved. What a macro changes about it isn't part of the result.
- **`UserInterfaceOnly`** isn't saved in a workbook, so many workbooks set it in `Workbook_Open`. When `Workbook_Open` or `Auto_Open`, or a procedure that one of them calls, names this argument, all sheets that were saved protected start with it, and you needn't run that macro first. What else those macros do needs a run, as always.
- **Without a password:** when a macro leaves out a password that is needed, Excel asks the user for it. Here the macro stops with an error, whatever its `On Error` says.
- **Inputs** can be given for locked cells too.

Codcel doesn't know the protection of an `.xlsb` or `.xls` workbook, so nothing is protected there. Save it as `.xlsm`. A macro also stops when it writes to a locked cell on a protected sheet that has ranges some users may edit (**Allow Edit Ranges**).

### The workbook in a variable

```vba
Dim wb As Workbook
Set wb = ThisWorkbook
wb.Worksheets("Data").Range("A1").Value = 1
```

A `Workbook` variable works in a procedure, at module level and as a parameter, and holds `ThisWorkbook`, `ActiveWorkbook` or the `Parent` of a sheet. An `Object` or a `Variant` works too when it is only ever given the workbook. There is one workbook, so `ActiveWorkbook` is always `ThisWorkbook`.

- **While it is `Nothing`**, using it is error 91, as in Excel. In a procedure with `On Error`, the macro stops with that error instead of going on.
- **As a value**, it can be given to a parameter `As Workbook`, compared with `Is`, and tested with `TypeOf` and `TypeName`. A workbook in an array, a `Collection` or a `Dictionary`, and a function that returns one, are not converted.
- **`Save`** does nothing but make `Saved` True: what the macro changed is in the response. A macro that saves isn't converted when the workbook has a `Workbook_BeforeSave` or `Workbook_AfterSave` procedure.
- **`Saved`** is False once the macro has tried to change the workbook, as in Excel: also by writing the value a cell already has, or by setting `Application.Calculation`. It starts as True, or False when the request has `changed_cells`. In Excel it can also be False from the start, when the workbook has functions such as `NOW()`.
- **`ReadOnly`** is False, and `IsAddin` is True for an `.xlam` or `.xla` file.
- **`Path` and `FullName`** need [the folder](#where-the-workbook-is), except in the name of a file.
- **`SaveCopyAs`** does nothing. `ThisWorkbook.Path`, `ThisWorkbook.FullName` and `Environ` can be used in the file name of `SaveCopyAs` and `ExportAsFixedFormat`, also through a variable that is used for nothing else.
- **A loop over all workbooks** (`For Each wb In Workbooks`) has one turn, with this workbook, and `Workbooks.Count` is 1. What the loop does with other workbooks, after `If wb.Name <> ThisWorkbook.Name Then`, is left out.
- **`Close SaveChanges:=True`** ends the macro, because Excel stops the code of a workbook that closes. `Close` without `SaveChanges:=True` isn't converted, and neither is one in a workbook with a procedure for closing, saving or deactivating it.

`Application.Wait` doesn't wait.

### Adding rows to a table

A macro can add rows to a table and delete them:

```vba
With Worksheets("Sales").ListObjects("Sales").ListRows.Add
    .Range(1, 1).Value = "Kiwi"
    .Range(1, 2).Value = 10
End With
```

As in Excel, a table also gets longer when a macro writes, pastes or fills just below it. The new rows get the formulas of its calculated columns, `Sales[Units]` in other formulas has the new rows, and so has a range of all of its rows, such as `Sales!C4:C7` or a name for it. `ListRows(2).Delete`, `DataBodyRange.Delete`, `RemoveDuplicates`, and rows of the sheet deleted or inserted in the table work too. `changed_cells` has each table with new cells.

The macro stops with error 1004 where Excel would do something Codcel can't do:

- a formula alone written just below the table. Write the row's values first;
- new rows for a table without headings;
- filling cells of a table down into its totals row;
- cutting cells of a table, and `RemoveDuplicates` in one with a row of totals or hidden rows;
- copying all of a table with its headings and pasting more than its values, which makes a new table in Excel. Copy its `DataBodyRange`, or use `PasteSpecial xlPasteValues`;
- `ListRows.Add` and `Delete` where a name of the kinds above, or an array formula, would change.

### Adding, naming and deleting table columns

A macro can add columns to a table, give them names and formulas, and delete them:

```vba
With Worksheets("Sales").ListObjects("Sales").ListColumns.Add
    .Name = "Tax"
    .DataBodyRange.Formula = "=[@Total]*0.2"
End With
```

This works as in Excel:

- **`ListColumns.Add`** moves the cells to the right of the table's rows. With a position, `ListColumns.Add(2)`, the columns after it move too. Columns and cells inserted in the table with `Insert` do the same.
- **Writing just right of a table** makes it wider and moves nothing. A value, a heading, a formula, or cells pasted or filled there become new columns, when the rest of those columns is blank beside the table. One formula fills its column.
- **New columns get a heading.** It goes on from the one before it (`Q2` after `Q1`, `Feb` after `Jan`), or is `Column1`.
- **Headings are always different texts.** When a macro writes one that is taken, the later column of the two gets a number, such as `Units2`. A number becomes text, also in a totals row, and a heading that is cleared becomes `Column1`.
- **A new name goes into the formulas.** After `ListColumns("Units").Name = "Pieces"`, or a value written over the heading, `=[@Units]*2` is `=[@Pieces]*2`. The macro can use the new name from then on.
- **`ListColumns("Tax").Delete`** moves the cells to the right of the table back.
- **Variables follow.** A `ListColumn` in a variable is still the same column after others are added or deleted.

The macro stops with error 1004 for:

- deleting a column that a formula needs, such as `=SUM(Sales[Units])` or `=Sales!C4`, as Excel would put `#REF!` there, and deleting all columns;
- a new name for, or deleting, a column that a name of the workbook refers to, such as `=Sales[Units]`;
- a changed column in a table that a function of the workbook's VBA, an array formula or a name in use refers to;
- a heading written as a formula, a date, a number with its own format or a number of more than 10 characters;
- new columns or names in a table without headings;
- inserting columns apart from each other in a table with one `Insert`.

### Making, naming, resizing and removing tables

A macro can turn cells into a table, name it and work with it:

```vba
Set t = ws.ListObjects.Add(xlSrcRange, ws.Range("A1").CurrentRegion, , xlYes)
t.Name = "Orders"
t.ListColumns.Add.Name = "Tax"
t.ListColumns("Tax").DataBodyRange.Formula = "=[@Total]*0.2"
```

This works as in Excel:

- **`ListObjects.Add`** makes a table of the cells it gets, or of the current region of the active cell. With `xlNo`, a row of headings (`Column1`, `Column2`) goes above the cells and they move down. Blank headings and those that are there twice get other texts.
- **A new table is called** `Table1`, `Table2` and so on, with the first number that is free, until it gets a `Name`. Formulas that have the old name get the new one, and the macro can use the new one from then on.
- **`Resize`** gives a table other rows and columns. The headings must stay in the same row. New rows get the formulas of calculated columns.
- **`Unlist`** turns a table back into cells. Formulas get addresses instead of its name, such as `=SUM(Sales!$E$4:$E$7)`.
- **`ListObject.Delete`** clears the cells of the table and moves nothing.
- **`ShowTotals`** adds a row below the table and moves the cells there down, or deletes that row. The first time, it has `Total` in the first column and the total of the last one: a sum of numbers, or a count of anything else. **`TotalsCalculation`** of a column sets its total, and can be read. A row that is hidden and shown again in the same run has the totals it had.
- **`TableStyle`** and the other settings for how a table looks are accepted and have no effect.
- **In the result:** a table that was made or resized is in `changed_cells` with the type `table`. One that was renamed or removed also has an entry without a sheet, with its old name as the value and its new name, if it has one, as the address. A new row of totals is `Orders[#Totals]`, with its cells, and without a sheet when the table lost it. Give the list back as it is and the next macro finds the tables there.

The macro stops with error 1004 for:

- a name that is taken or that Excel wouldn't allow. Excel makes up another one;
- removing a table, or columns of it with `Resize`, that a formula needs, as Excel would put `#REF!` there;
- a changed table that a function of the workbook's VBA, an array formula or a name such as `=Sales[Units]` refers to;
- a table made of merged cells, of whole columns or rows, or on a sheet with a filter that is on;
- `Resize` of the rows of a table with totals;
- hiding a row of totals that a formula refers to, and showing one again that had a formula of its own;
- showing totals that were hidden when the workbook was saved or by an earlier run, as Codcel doesn't know what they were;
- `ShowHeaders = False`, and tables from other sources than cells.

### Putting tables together

```vba
Worksheets("Total").Range("A1").Consolidate _
    Sources:=Array("North!R1C1:R20C4", "South!R1C1:R25C4"), _
    Function:=xlSum, TopRow:=True, LeftColumn:=True
```

`Consolidate` adds up the numbers of several areas, by their place or by the labels in their top row and left column, in the order Excel puts them in. Every `Function` works. As in Excel, `Function`, `TopRow` and `LeftColumn` keep the values of the sheet's last `Consolidate` when they are left out.

The macro stops with error 1004 for `CreateLinks:=True`, a source in another workbook, a label that is blank, an error or has a `*` or `?`, merged cells, and a result that would cover a source.

### Parting texts into columns

```vb
' "Pear,12,0.5" in A2 becomes three cells
Range("A2:A" & last).TextToColumns Destination:=Range("A2"), DataType:=xlDelimited, Comma:=True

' Texts such as "20260301" become dates, and "12" a number
Columns("G").TextToColumns DataType:=xlDelimited, FieldInfo:=Array(1, xlYMDFormat)
Columns("F").TextToColumns
```

All arguments work: the delimiters, `TextQualifier`, `ConsecutiveDelimiter`, `FieldInfo`, `DecimalSeparator`, `ThousandsSeparator`, `TrailingMinusNumbers`, and `xlFixedWidth` with a `FieldInfo` that starts at 0. As in Excel:

- **The delimiters stay as they were the last time**, also from another macro of the same run: a macro that gave `Comma:=True` once parts at commas until one gives `Comma:=False`. A run starts with tabs only, as Excel does when it is opened. Excel also remembers what a person chose, so give all of them.
- **The first type of `FieldInfo` is that of the first column**, whatever number it has.
- **`Destination` on another sheet** is taken as the same cells of the sheet with the texts.
- **There is no `Change` event.**

The macro stops with error 1004 for a fixed width without `FieldInfo`, where Excel guesses the places, for merged cells, for texts that a filter hides, for cells in the headings or totals of a table or beside it, and for a few dates that Excel reads in a way of its own, such as `12526`.

### Filters and hidden rows

A macro can filter a range, work with the rows that show, and turn the filter off:

```vba
Range("A1").AutoFilter Field:=2, Criteria1:="South"
Range("A2:E" & last).SpecialCells(xlCellTypeVisible).Copy Worksheets("South").Range("A2")
ActiveSheet.AutoFilterMode = False
```

- **Criteria:** a text or a number with or without `=`, `<>`, `>`, `>=`, `<` or `<=`, the wildcards `*`, `?` and `~`, two criteria with `xlAnd` or `xlOr`, an array with `xlFilterValues`, `xlTop10Items`, `xlBottom10Items`, `xlTop10Percent`, `xlBottom10Percent`, above or below average with `xlFilterDynamic`, and the colours of cells and fonts with `xlFilterCellColor`, `xlFilterFontColor`, `xlFilterNoFill` and `xlFilterAutomaticFontColor`. As in Excel, `=` and `<>` compare the text a cell shows, so `"=5"` doesn't find a 5 shown as `5.00`.
- **The sheet:** `AutoFilterMode`, `FilterMode`, `ShowAllData`, and `AutoFilter` with its `Range`, `ApplyFilter` and `Filters(i).On`.
- **Tables:** `ListObject.Range.AutoFilter`, `ListObject.AutoFilter` with the same members and `ShowAllData`, and `ShowAutoFilter`. As in Excel, a table has a filter of its own, which leaves its row of totals alone and isn't the sheet's: `ws.AutoFilterMode` is `False` and `ws.ShowAllData` works only when the active cell is in the table. Rows can't be inserted in a filtered table, and `EntireRow.Delete` works for one run of rows only: delete `DataBodyRange.SpecialCells(xlCellTypeVisible)` itself.
- **While rows are filtered out**, Excel applies most statements to the rows that show: writing values and formulas, `ClearContents`, `Copy`, `FillDown`, `Replace` and `Delete`. So does the generated code. A `Delete` without `Shift` deletes the whole rows.
- **`Sort`** leaves hidden rows where they are, and sorts the others. `Range.Sort` of any cells of a table sorts the whole table. Give `Header:=xlYes`: without it Excel sorts the headings into the rows, so the macro stops with an error.
- **`End`** passes over hidden rows and columns, so `Cells(Rows.Count, 1).End(xlUp)` gives the last row that shows. It stops at the first and last row of a table even when they are hidden or blank, as in Excel.
- **`SUBTOTAL` and `AGGREGATE`** are calculated again with the rows that are hidden at that point. This works for a formula that is one of these and nothing else, such as `=SUBTOTAL(109,C2:C50)`. If it is a part of a longer formula, the macro stops with an error. Put it in a cell of its own.

The macro stops with error 1004 for a filter by icon, a date given as text (`Criteria1:=">=" & CLng(d)` works), and removing duplicates in cells with hidden rows. The criteria of a filter that the workbook was saved with aren't known: the macro can read the visible rows and clear the filter, but not add to it. On a sheet with its own filter and a filtered table, `ws.FilterMode` and `ws.ShowAllData` stop the macro too: use the `AutoFilter` of the `ListObject`.

#### Sorting tables and filtered rows

```vba
With ActiveSheet.ListObjects("Sales").Sort
    .SortFields.Clear
    .SortFields.Add Key:=Range("Sales[Units]"), Order:=xlDescending
    .Apply
End With
```

`ListObject.Sort` sorts the rows of the table and leaves its row of totals where it is. `ws.AutoFilter.Sort` sorts the rows of the sheet's filter. As in Excel, `Header` can only be `xlYes`, `SetRange` is an error, and `ListObject.AutoFilter.Sort` can't be applied: use the table's `Sort`.

To sort by the colour of cells or fonts, give the colour with `SortOnValue`:

```vba
ws.Sort.SortFields.Add(Range("B2:B50"), xlSortOnCellColor, xlAscending).SortOnValue.Color = vbYellow
```

The cells with that colour come first with `xlAscending` and last with `xlDescending`. A sort by icon stops the macro with error 1004.

#### Groups of rows and columns

```vba
Rows("2:9").Group
ActiveSheet.Outline.ShowLevels RowLevels:=1
Range("E1").Value = Application.WorksheetFunction.Subtotal(109, Range("B2:B9"))
```

- **`Group`, `Ungroup` and `ClearOutline`** work on ranges, and `OutlineLevel` can be read and set. `Range("A2:B4").Group` groups the columns, as in Excel: use `Range("A2:B4").EntireRow.Group` for the rows.
- **`Outline.ShowLevels`** hides and shows the rows and columns of the groups, including those that the workbook was saved with and those that `Subtotal` makes. `Outline.SummaryRow` and `SummaryColumn` can be read and set.
- **`ShowDetail`** works for one row or column next to its group. Showing a group that has others inside stops the macro with error 1004: use `ShowLevels`.
- `AutoOutline` isn't supported. `ClearOutline` stops the macro when it would show rows again on a sheet with a `SUBTOTAL(109, …)` or `AGGREGATE` that leaves hidden rows out, because Excel keeps the old total there.

#### Advanced filters

```vb
' Each name once, in K1 and down
Range("A1:A" & last).AdvancedFilter Action:=xlFilterCopy, CopyToRange:=Range("K1"), Unique:=True

' The rows that pass the criteria in F1:G3, with the columns named in K1:L1
Range("A1:C500").AdvancedFilter xlFilterCopy, Range("F1:G3"), Range("K1:L1")
```

`AdvancedFilter` works with `xlFilterCopy` and `xlFilterInPlace`, criteria in cells, and `Unique`. As in Excel:

- **Criteria:** cells in one row must all pass, and one row of them is enough. `Pear` finds every text that starts with it, `=Pear` only that text, `=` blank cells and `<>` the others. `>`, `>=`, `<`, `<=`, `<>` and the wildcards work too. A row of blank criteria lets every row pass.
- **Copying** writes values and number formats, not formulas, and clears all cells below in the same columns. Rows that are hidden are copied too. There is no `Change` event.
- **An `AutoFilter`** of the sheet is turned off. After `xlFilterInPlace`, `FilterMode` is `True` and `AutoFilterMode` is `False`, and `ShowAllData` shows the rows again.

The macro stops with error 1004 for a criterion that is a formula, a list with columns that have no heading or the same one, `xlFilterCopy` without `CopyToRange`, filtering a table in place, and copying to columns with a table below. Excel also makes the names `Criteria` and `Extract`; Codcel doesn't.

With `Unique`, a number that a formula gives and the same number typed in count as different, except in the first column. Excel does this too.

Which rows are hidden isn't part of the result.

### Charts and shapes

```vba
Dim co As ChartObject
For Each co In ActiveSheet.ChartObjects
    If co.Name Like "Old*" Then co.Delete
Next co
```

Charts and shapes aren't part of the result. A macro can work with them as follows:

- **Which there are:** `ChartObjects` and `Shapes` in `For Each` and with `Count`, by name, and `ChartObjects(1)` and `Shapes(1)` by number. A chart or shape has its `Name`, `Type`, `HasChart`, `TopLeftCell` and `BottomRightCell`, which are those of the saved workbook. A button can so write beside itself: `ActiveSheet.Shapes("Go").TopLeftCell.Offset(0, 1).Value = "Done"`.
- **Changes:** it can add, name, select and delete them. That includes buttons that a macro adds, with `Buttons.Add` or `Shapes.AddFormControl(xlButtonControl, …)`. Other form controls can't be added.
- **Form controls:** a macro can read and change the check boxes, option buttons, drop-downs, list boxes, spinners and scroll bars on a sheet.
    - It reaches them with `CheckBoxes("Paid").Value`, `DropDowns("Region").ListIndex` or `Shapes("Region").ControlFormat`.
    - A control and its linked cell go together: a change of one changes the other. As in Excel, a change of the control doesn't run `Worksheet_Change`.
    - The items come from the cells of `ListFillRange`, or from `AddItem`, `RemoveItem`, `RemoveAllItems` and `List`.
    - Reading a control stops the macro with an error if its linked cell has a text, because Excel then keeps the state the control had. So does an option button on a sheet with more than one group of them, a list box that lets the user choose several items, and any control in an `.xlsb` workbook.
- **How they look** is passed over: the kind of chart, `SetSourceData`, titles, axes, series, fills, sizes and `OnAction`. Reading any of it stops the macro with error 1004.
- **`ActiveChart`** is `Nothing` until the macro selects a chart. While a shape is selected, `Selection` can change and delete it, as in recorded macros (`Selection.OnAction = "Refresh"`, `Selection.ShapeRange.Fill…`). Reading `Selection` then, and any use of it while a chart is selected, stops the macro, and so does `ActiveSheet.Paste`.

Give a new chart or shape a name before the macro asks for its name or finds it by name: Codcel doesn't know the one that Excel gives it. `Shapes` can't be counted or looped over on a sheet with comments, which Excel has among them, or on one where the macro adds one. Chart sheets, copying charts, `Export` and `Location` aren't supported.

### Comments

```vba
For Each c In Range("B2:B50")
    If c.Value > 100 Then
        If c.Comment Is Nothing Then c.AddComment
        c.Comment.Text "Over 100 on " & Range("D1").Value
    End If
Next c
```

Comments aren't part of the result, but a macro can add, read, change and delete them: `AddComment`, `Comment`, `Comments`, `Comment.Text` with its `Start` and `Overwrite`, `Comment.Delete`, `NoteText`, `ClearComments`, `ClearNotes` and `SpecialCells(xlCellTypeComments)`. They go with their cells as in Excel when cells are copied, cut, sorted, inserted, deleted, merged or cleared. How the comment's box looks (`Comment.Shape`, `Visible`) is passed over.

The macro stops with error 1004 when it:

- uses a `Comment` variable after that comment was deleted, sorted or moved to another sheet: ask the cell for its `Comment` again;
- asks for the `Author` of a comment that a macro added;
- clears comments on a protected sheet.

Threaded comments aren't supported.

### Hyperlinks

`Hyperlinks.Add` writes the link's text to its first cell, as Excel does: `TextToDisplay`, or without it the address, if the cell is blank. The links aren't part of the result, but a macro can count, read, loop over and delete them, also after it has added some. As in Excel, a cell loses its link when it is emptied or cleared, and keeps it when it gets another value. A macro that adds a link to a shape stops with error 1004.

### The letters of a cell

`Characters.Count`, `Characters.Text` and `Characters(start, length).Text` read the text of a cell that has a constant text or nothing in it. For a number, a formula or several cells they raise error 1004, as in Excel. `Characters(start, length).Count` stops with an error, because Excel's own answer there isn't the number of letters: use `Len` of the `Text`. What a macro sets of the letters (`Characters(1, 3).Font.Bold = True`) is ignored, as other formatting is.

### Data validation

```vba
If Not Intersect(Target, Cells.SpecialCells(xlCellTypeAllValidation)) Is Nothing Then
    If Target.Validation.Type = xlValidateList Then …
End If
```

A macro can read the data validation that the workbook was saved with: `Type`, `Formula1`, `Formula2`, `Operator`, `AlertStyle`, `IgnoreBlank`, `InCellDropdown`, and the titles and messages. As in Excel, cells without validation, or with different kinds, give error 1004. Validation isn't checked when a macro writes to the cells, which is what Excel does too.

Changes to it are passed over. Once a macro has changed the validation of cells, or has copied, filled or inserted cells there, reading it stops the macro with error 1004. So does reading `Formula1` that is a date or a time, and one with relative references from any cell but the first one with that validation.

### Formatting

Colours and fonts aren't part of the result, but a macro can read those it has set: fills, patterns, font colours, bold, italic, underline, size, name, alignment and `WrapText`. They move with their cells when these are copied, sorted, cut, inserted or deleted. The macro stops with error 1004 when it reads a look Codcel can't know, such as after a cell style other than `Normal`, or a theme colour that the macro set.

Other statements that only change how cells look are accepted and have no effect on the result: `Interior`, `Font`, `Borders`, `Style`, alignment, column widths, conditional formats, data validation, also through a variable (`Dim fc As FormatCondition`), `PageSetup`, page breaks, sparklines, scrolling, `ScrollArea`, the arrows of `ShowPrecedents` and `ShowDependents`, circles around invalid data, and the text, colour, size and visibility of a shape. A width or height can be copied from another row or column, or limited (`If Columns(1).ColumnWidth > 40 Then Columns(1).ColumnWidth = 40`). Warning [T48](../error-codes.md#t48-a-macro-changes-how-cells-look) names the macros that have them. A number format counts, because it decides what a cell makes of text and which numbers are dates.

Nothing is printed or exported: `PrintOut`, `PrintPreview` and `ExportAsFixedFormat` are passed over, so no PDF is written, and so are settings of Excel's window, such as `DisplayFormulaBar`, `PrintCommunication`, `Windows(1)` and `Application.OnKey`. `ThisWorkbook.Activate` and `Application.Speech.Speak` do nothing. `RefreshAll` does nothing in a workbook without PivotTables, queries and connections, and with them the macro isn't converted. A macro that prints or exports in a workbook with a `Workbook_BeforePrint` procedure isn't converted.

## What is not supported

A macro [stops when it gets to one of these](#when-only-part-of-a-macro-converts), or isn't converted:

- writing a formula whose text Codcel can't find in the code, or that Codcel can't calculate (see [above](#writing-formulas));
- copying or filling some formulas of the workbook to a cell that didn't have them (see [above](#formulas-that-are-copied-filled-or-sorted));
- copying some sheets, renaming or deleting one that formulas refer to (see [above](#adding-copying-renaming-moving-and-deleting-sheets)), and deleting, inserting or cutting cells where a name, a table or a formula can't follow (see [above](#deleting-and-inserting-rows-columns-and-cells));
- some changes of tables and their columns (see [above](#making-naming-resizing-and-removing-tables));
- `Replace` that changes a formula into one that isn't in the code;
- some filters (see [above](#filters-and-hidden-rows)), and some uses of `TextToColumns` (see [above](#parting-texts-into-columns));
- `Evaluate` of some formulas (see [above](#evaluate)), and `SpecialCells` for conditional formats, or for the same validation as another cell;
- reading borders, page settings, conditional formats, `DisplayFormat`, and the widths and heights of columns and rows;
- `Precedents`, `Dependents`, `DirectPrecedents` and `DirectDependents`;
- `Application.InputBox` that asks for a formula or an array, or gets a number with a currency sign or a date;
- the values of ActiveX controls (`CheckBox1.Value`), and reading how [charts and shapes](#charts-and-shapes) look;
- other workbooks, files that aren't [text](#text-files), pivot tables and UserForms.

A macro can't read or change the cells of a [table's](../tables.md) sheet (`T_…`); formulas that look things up there work. It also stops with error 1004 when it reads or writes a cell that is:

- part of a circular reference;
- filled by an array formula in another cell, in an `.xlsb` workbook;
- in a database table, or has a formula that uses one.

When a formula of the workbook reads whole columns (`SUM(A:A)`), or a macro writes a lookup in them (`VLOOKUP(A2,Prices!A:B,2,FALSE)`), a macro can add up to 1,000 rows below the last one in use. It stops with error 1004 at a cell further down that the formula would miss.

## Differences from Excel

- **Shapes that move.** Sorting the cells a shape is on moves the shape in Excel. Codcel doesn't follow it, so a macro that then asks for the shape's cells stops with error 1004. So does one that reads a shape's text after changing it.
- **Outputs are always calculated.** When a macro ends with manual calculation still on, Excel leaves the formulas with their old values. The response's outputs are calculated from the changed cells.
- **Settings last for one run.** `Calculation`, `EnableEvents`, `ScreenUpdating`, `DisplayAlerts`, `StatusBar` and `Cursor` go back to Excel's defaults for the next run.
- **Formats** such as colours, fonts and column widths are not in the response. A number format counts: after `NumberFormat = "@"`, `"007"` stays text, and `Text` gives what the cell shows with the format it has now.
- **Headings.** When `Sort` or `RemoveDuplicates` is told to guess whether a table has headings (`xlGuess`) and every value in its first two rows is text, Excel looks at the formats. Codcel can't, so the macro stops with error 1004. Give `Header:=xlYes` or `xlNo`.
