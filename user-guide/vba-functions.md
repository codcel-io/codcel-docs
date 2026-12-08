<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

# VBA Functions

A formula can call a function written in the workbook's VBA, for example `=PremiumRate(B2, B3)`. Codcel handles such a call like this:

1. Codcel reads the VBA project in the workbook (`.xlsm`, `.xlsb`, `.xls`) and finds the function the formula calls.
2. The generated code calls a Rust function in its place, one Rust function per VBA function.
3. **With credits**, Codcel converts the VBA function to Rust itself, with VBA's own rules for numbers, text, dates, errors and arrays. A function it can't convert, and every function in a free (Non-Commercial) run, becomes a stub you write once in Rust. The stub holds the original VBA.
4. Tests built from the results Excel saved check the Rust, whichever way it was written.

Every target language uses the same Rust, because the other languages call the Rust calculation library.

## The generated files

In the Rust calculation library (`<project>-calculation/src`):

| File | Owner | What it holds |
|---|---|---|
| `vba/converted.rs` | Codcel | The VBA functions converted to Rust. Each statement follows a comment with the VBA line it stands for. Replaced on every generation. |
| `vba_manual.rs` | **You** | One function per VBA function that was not converted, to write in Rust. Codcel writes this file once and **never overwrites it**, even with `--clean`. |
| `vba/mod.rs` | Codcel | Lists each VBA function, its Rust function, whether it was converted (or why not) and the cells that call it. Replaced on every generation. |
| `vba/tests.rs` | Codcel | A test for each cell whose formula is just the call. It checks the Rust against the value Excel saved. Replaced on every generation. |

## Conversion to Rust

Converting VBA is part of the **Codcel Rust Calculation Library** in a paid run, at the credits it already costs. In the desktop app it shows as *Codcel Rust Calculation Library (with VBA)*; when you are not logged on it is *(without VBA)*, and the run writes a stub for every function (warning [T36](./error-codes.md#t36-vba-conversion-needs-credits)).

Codcel converts functions written in the VBA a cell function uses:

- **Types and values:** `Variant`, `Integer`, `Long`, `Byte`, `Single`, `Double`, `Currency`, `Date`, `String`, `Boolean`; arrays (fixed, dynamic, any lower bound, several dimensions); user-defined types (`Type … End Type`), with array and nested fields and arrays of them; fixed-length strings (`String * 10`) and `LSet`/`RSet`; VBA's own overflow, conversion and rounding rules.
- **Statements:** `Dim`, `Const`, `Static`, module-level variables, `If`, `Select Case`, `For`, `For Each`, `Do`/`Loop`, `While`, `With`, `Exit`, `ReDim [Preserve]`, `Erase`, `On Error GoTo`/`Resume`/`Resume Next`, `GoTo`, `GoSub`/`Return`.
- **Procedures:** `ByRef`/`ByVal`, `Optional` with defaults and `IsMissing`, `ParamArray`, calls to other procedures in any module, recursion.
- **Built-ins:** about 80 VBA functions (`Left`, `Mid`, `InStr`, `Format`, `FormatNumber`, `FormatCurrency`, `FormatPercent`, `FormatDateTime`, `Hex`, `Switch`, `Choose`, `DateSerial`, `DateAdd`, `DateDiff`, `DatePart`, `Pmt`, `NPV`, `IRR`, `Rate`, `Round`, `Val`, `Split`, `Now`, `Rnd` and more), and `WorksheetFunction.X` / `Application.X` for 378 of Excel's worksheet functions.
- **Objects:** `Scripting.Dictionary` (through `CreateObject` or `New`) and `Collection`, with their members, `For Each`, `Is`, `TypeOf` and `TypeName`; a dictionary or collection is shared by every variable that holds it, as in VBA.
- **Ranges:** a range argument keeps its place on the sheet: `.Value`, `.Value2`, `.Cells`, `.Count`, `.Rows.Count`, `.Columns.Count`, `.Row`, `.Column`, `.Offset`, `.Resize` and `.Address` (A1 and absolute R1C1) work. A function can also read past the cells its formula passes (`r.Offset(0, 1).Value` of a one-cell `r`, `r.Cells(5, 1)`): it reads that sheet's constant cells, its input cells with the values of each calculation, and its formula cells, calculated as the generated code calculates any cell (one showing a date is a `Date`, as in Excel). The generated code calculates a formula cell when the function first reads it, then runs the function again, so a function may run more than once in a calculation (Excel may also call a function more than once); one that keeps state between calls ([T37](./error-codes.md#t37-a-converted-vba-function-keeps-values-between-calls)) sees each run. A formula cell that depends on the result of the function reading it can't be read: that is a circular reference Excel doesn't report, since the VBA's reads aren't references, and Excel gives the cell's previous value. The function raises VBA error 1004 there (the cell shows `#VALUE!` unless the VBA handles the error). The same goes for a table's cells, the cells of a circular reference, and any formula cell when the call is inside a `LAMBDA` (or `MAP`, `BYROW`, …).
- **The workbook:** `Application.Caller` is the cell whose formula calls the function (its `.Address`, `.Row`, `.Offset` and sheet work; its `.Value` is empty). `Worksheets("Rates")`, `Sheets(2)` and `ThisWorkbook.Worksheets(…)` give a sheet, with `.Range("B2")`, `.Range("B2:C5")`, `.Cells(i, j)` and `.Name`; a Range's `.Worksheet` and `.Parent` are its sheet. `ActiveSheet`, and `Range("B2")` or `Cells(i, j)` with no sheet, are the calling cell's sheet. As outside a range, these read a sheet's constant, input and formula cells. Whole columns and rows (`Range("A:A")`, `Range("2:3")`) work: their `.Address`, `.Rows.Count` and cells are Excel's, and worksheet functions (`Application.Match(x, ws.Range("A:A"), 0)`) read them only down to the sheet's last used cell, so they stay fast. Named ranges work too (`Range("Rates")`, and a name local to a sheet), when the name refers to cells; a name for a constant or formula is a VBA error. The last-row idiom works: `ws.Cells(ws.Rows.Count, "A").End(xlUp).Row` (`End` in all four directions, `Cells` with a column letter). `Application.Volatile` and `DoEvents` do nothing: every calculation calls the function.

A function is left as a stub, with the reason in the stub and in warning [T31](./error-codes.md#t31-a-vba-function-was-not-converted), when it uses something that can't run in generated code (`CreateObject`, `Declare`, file I/O, writing to cells, `ActiveCell`, `Selection`, `Evaluate`, `MsgBox`, …) or that Codcel does not convert yet (class modules, `CreateObject` of objects other than `Scripting.Dictionary`, arrays of fixed-length strings, …).

A `Declare`'d (Windows API or other DLL) function can't be called from generated code. A function that calls one itself is left as a stub. When the call is in a procedure the function calls, the function is converted and the call raises VBA error 453 where it is reached, so the VBA's own `On Error` handling runs as it would if the DLL call failed (warning [T38](./error-codes.md#t38-a-converted-vba-function-reaches-a-dll-function)). VBA-JSON's `ConvertToJson` converts this way: only a Date reaches the Windows time-zone API.

A function that keeps values in module-level or `Static` variables keeps them for the life of the program, as Excel keeps them for the session; its results can depend on the order cells are calculated in (warning [T37](./error-codes.md#t37-a-converted-vba-function-keeps-values-between-calls)).

**Settings.** `--vba-conversion stub` (desktop: untick *Convert VBA functions to Rust*) writes a stub for every function even in a paid run.

**Your own Rust wins.** If you have written a function's Rust in `vba_manual.rs` (its stub body replaced), Codcel keeps calling yours; the converted version is still written to `vba/converted.rs` for reference.

### Numbers and dates in text

VBA functions such as `CStr`, `CDbl`, `CDate` and `Format` depend on the regional settings of the PC. In converted VBA:

- **Text is read with the locale the project was generated with**, whoever runs the calculation. In a project generated with `--locale de-DE`, `CDbl("1,5")` is always 1.5.
- **Text a function returns follows the caller's locale**, as described in [Runtime Formatting](./runtime-formatting.md). `Format(1234.5, "#,##0.00")` gives `1.234,50` to a German caller and `1,234.50` to a British one.

Generate the project with the locale of the workbook (`--locale en-GB`, `--locale de-DE`). Without it, text is read with English (United States) rules.

Two cases to know about:

- If a function changes the separators itself, for example `Replace(CStr(x), ",", ".")`, its text is returned as the VBA made it.
- If one cell's text result is read as a number or date by the VBA of another cell, it can be misread when the caller's locale is not the workbook's. Pass the number or date itself between cells, and turn it into text last.

## Stubs

Each stub in `vba_manual.rs` looks like this:

```rust
/// `Pricing.PremiumRate`, the VBA function the formulas call as `PremiumRate`.
///
/// Called from Quote!B7, Quote!B8.
///
/// VBA returns: `Double`
///
/// VBA arguments:
/// - `age`: `ByVal Age As Integer`
/// - `term`: `ByVal Term As Integer`
//
// TODO(codcel-vba): convert Pricing.PremiumRate to Rust.
//
// Original VBA (Pricing, lines 8-15):
//    8 | Public Function PremiumRate(ByVal Age As Integer, ByVal Term As Integer) As Double
//    9 |     If Age < 18 Or Term <= 0 Then
//  ...
pub fn premium_rate(age: Value, term: Value) -> Result<Value, Box<dyn Error + Send + Sync>> {
    let _ = (&age, &term);
    Err(crate::vba::not_converted("Pricing.PremiumRate"))
}
```

The stub also lists the other VBA procedures the function calls, with their source, and a few of the results Excel saved.

To find every function still to write, search for `TODO(codcel-vba)`.

## Writing a function

Replace the stub's body with Rust that does what the VBA does.

- **Arguments.** Each argument is a `Value`:
    - a number is `Value::F64`;
    - text is `Value::String`;
    - TRUE or FALSE is `Value::Bool`;
    - a blank cell, or an optional argument the formula left out, is `Value::None`;
    - a range is `Value::AreaValue`, a `Vec` of rows, each a `Vec` of cells.
- **`ParamArray`.** A `ParamArray` parameter arrives as one `Vec<Value>`.
- **Return value.** Return the value the cell should show, for example `Ok(Value::F64(rate))`.
- **Errors.** For an error the VBA would give, return `Ok(Value::Error(ExcelError::Value))`, which shows as `#VALUE!`.
- **Unwritten functions.** Until a function is written, the cells that call it return an error that names the function. No wrong value is calculated.

Check your work with:

```bash
cd <project>-calculation
cargo test vba
```

## When the VBA changes

Generate again as usual. Your `vba_manual.rs` is kept.

If the formulas now call a VBA function your file does not have yet, Codcel writes its stub to `vba_manual.rs.new` and says so. Copy the stub into `vba_manual.rs`. Once every function is there, Codcel removes the `.new` file on the next generation.

## What Codcel reports

| Code | When |
|---|---|
| [T31](./error-codes.md#t31-a-vba-function-was-not-converted) | A formula calls a VBA function that was not converted, and why. Its Rust is in `vba_manual.rs`. |
| [T36](./error-codes.md#t36-vba-conversion-needs-credits) | A free (Non-Commercial) run wrote every VBA function as a stub: converting needs credits. |
| [T37](./error-codes.md#t37-a-converted-vba-function-keeps-values-between-calls) | A converted function keeps values between calls, so its results can depend on calculation order. |
| [T38](./error-codes.md#t38-a-converted-vba-function-reaches-a-dll-function) | A converted function reaches a `Declare`'d (DLL) function through a procedure it calls; that call raises VBA error 453 if reached. |
| [T32](./error-codes.md#t32-vba-procedure-cannot-be-called-from-a-cell) | A formula calls a VBA procedure that a cell cannot call, or a name two modules define. |
| [T33](./error-codes.md#t33-vba-that-codcel-does-not-run) | The workbook has macros or event procedures, which Codcel does not run. |
| [L36](./error-codes.md#l36-vba-project-could-not-be-read) | The workbook's VBA project could not be read. |

## What a cell can call

Excel lets a cell call only some VBA procedures, and Codcel follows the same rules:

- **Allowed:** a `Public` (or undeclared) `Function` in a standard module.
- **Not allowed:**
    - `Sub`s;
    - `Private` functions;
    - functions in sheet, `ThisWorkbook`, class or form modules;
    - functions in a module with `Option Private Module`.
- **Same name in two modules:** write the module in the formula, for example `=Pricing.Rate(A1)`.

Conditional compilation (`#If ... Then`) is read as 64-bit Excel on Windows.

## VBA that does not compute a cell

Some VBA changes the workbook instead of computing a cell:

- event procedures such as `Workbook_Open` and `Worksheet_Change`;
- macros run from a button.

The generated code does not run this VBA. It works from the values the workbook was saved with, and Codcel lists such procedures in warning T33.

If a macro changes cells that an output depends on, do one of these:

- move that logic into formulas;
- make those cells inputs.
