---
description: "Convert the VBA functions in your Excel workbook to Rust automatically: how it works, what you get and how it is checked against Excel."
---

<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

# VBA to Rust

**Codcel converts the VBA functions your formulas call into Rust.** If a cell contains `=PremiumRate(B2, B3)` and `PremiumRate` is written in the workbook's VBA, the generated code calculates it too. You don't need Excel, or VBA, at run time.

- **It follows VBA's own rules** for numbers, text, dates, errors and arrays, including banker's rounding, `Integer` overflow and `On Error`.
- **It works in every target language.** The other languages call the Rust calculation library, so Python, Java, C#, Go and the rest get your VBA functions as well.
- **It is checked against Excel.** Codcel writes tests that compare the Rust with the results Excel saved in your workbook.
- **You can read it.** Each Rust statement follows a comment with the VBA line it came from. It calls the open-source [Codcel VBA Engine](./architecture.md#codcel-vba-engine), published on [crates.io](https://crates.io/crates/codcel-vba-engine) with its source on [GitHub](https://github.com/codcel-io/codcel-vba-engine).
- **You are told what wasn't converted.** A function Codcel can't convert becomes a stub that holds the original VBA and the reason, ready for you to write in Rust.

!!! info "Functions, not macros"
    Codcel converts **functions that formulas call**. By default it does not run macros, button code or events such as `Worksheet_Change`. See [Macros and events](#vba-that-does-not-compute-a-cell).

## Find what you need

| Page | What it answers |
|---|---|
| [Language Support](./vba/language.md) | Which types, statements, classes, operators and constants convert |
| [Built-in Functions](./vba/functions.md) | Each of the 123 built-in functions, with syntax and examples |
| [Worksheet Functions in VBA](./vba/worksheet-functions.md) | `WorksheetFunction.X` and `Application.X`: the 398 that work, and the 5 that don't |
| [Ranges and Objects](./vba/objects.md) | `Range`, `Worksheets`, `Application`, `Dictionary`, `Collection`, `RegExp` and `Err` |
| [What Is Not Supported](./vba/not-supported.md) | What doesn't convert, why, and what to do instead |
| [When a Function Can't Be Converted](./vba/when-not-converted.md) | What Codcel does, and how to write the function yourself |
| [Differences and Accuracy](./vba/differences.md) | Locales, values kept between calls, and known differences from Excel |

## Example

This function is in a module called `Pricing`, and a cell contains `=PremiumRate(B2, B3)`:

```vbnet
Private Const BASE_RATE As Double = 0.0025

' The yearly premium rate.
Public Function PremiumRate(ByVal Age As Integer, ByVal Term As Integer) As Double
    Dim rate As Double, year As Integer
    If Age < 18 Or Term <= 0 Then
        PremiumRate = 0
        Exit Function
    End If
    rate = BASE_RATE
    For year = 1 To Term
        If Age + year > 60 Then rate = rate * 1.08
    Next year
    PremiumRate = Round(rate, 6)
End Function
```

Codcel writes this Rust (part of it is shown):

```rust
    // L13: rate = BASE_RATE
    rate = VbaType::Double.assign(&VbaType::Double.assign(&Variant::Double(0.0025))?)?;
    // L14: For year = 1 To Term
    let for1 = control::ForLoop::start(VbaType::Integer, &Variant::Integer(1), &term, None)?;
    year = for1.first();
    'for1: while for1.more(&year)? {
        // L15: If Age + year > 60 Then rate = rate * 1.08
        if control::condition(&compare(Comparison::Gt, &ops::add(&age, &year, Promote::No)?, Declared::Typed, &Variant::Integer(60), Declared::Typed, CompareMode::Binary)?)? {
            rate = VbaType::Double.assign(&ops::mul(&rate, &Variant::Double(1.08), Promote::No)?)?;
        }
        year = for1.next(&year)?;
    }
    // L17: PremiumRate = Round(rate, 6)
    premium_rate = VbaType::Double.assign(&math::round(&rate, Some(&Variant::Integer(6)))?)?;
```

The Rust calls the engine for each operation because VBA's rules differ from Rust's. `Age + year` is an `Integer` sum that raises error 6 above 32,767, and `Round` rounds halves to the even digit.

## Convert your workbook

1. **Save the workbook with its VBA**, as `.xlsm`, `.xlsb` or `.xls`. Saving as `.xlsx` removes the VBA. Let Excel calculate it first, because the tests use the saved results.
2. **Put `Option Explicit` at the top of each module.** Without it, a misspelt name is [a new, empty variable](./vba/not-supported.md#names-codcel-doesnt-know), as in VBA.
3. **Generate with credits**: log on in the desktop app, or [sign in with the CLI](./cli.md#authentication-and-licensing).
4. **Read the warnings.** [T31](./error-codes.md#t31-a-vba-function-was-not-converted) names each function that was not converted, with the reason and the line.
5. **Run the tests** in the generated calculation library:

```bash
cd <project>-calculation
cargo test vba
```

## Conversion to Rust

Converting VBA is part of the **Codcel Rust Calculation Library** in a paid run, at the credits it already costs.

| Run | What happens to VBA functions |
|---|---|
| With credits | Converted to Rust. Any that can't be become stubs. In the desktop app the target shows as *Codcel Rust Calculation Library (with VBA)*. |
| Free (Non-Commercial) | Every function becomes a stub to write yourself, with warning [T36](./error-codes.md#t36-vba-conversion-needs-credits). The target shows as *(without VBA)*. |

**To get stubs in a paid run too**, use `--vba-conversion stub`, set `vba_conversion = "stub"` in [`codcel.toml`](./settings.md#convert-vba-functions), or untick *Convert VBA functions to Rust* in the desktop app's settings.

**Your own Rust wins.** If you have written a function in `vba_manual.rs`, Codcel keeps calling yours.

## The generated files

These are in the Rust calculation library, under `<project>-calculation/src`:

| File | Owner | What it holds |
|---|---|---|
| `vba/converted.rs` | Codcel | The functions converted to Rust. Replaced on every generation. |
| `vba_manual.rs` | **You** | The functions that were not converted, for you to write. Codcel writes this file once and **never overwrites it**, even with `--clean`. |
| `vba/mod.rs` | Codcel | A list of every VBA function, its Rust function, whether it was converted (or why not) and the cells that call it. Replaced on every generation. |
| `vba/tests.rs` | Codcel | The tests against the results Excel saved. Replaced on every generation. |

## What a cell can call

Excel lets a cell call only some VBA procedures, and Codcel follows the same rules.

- **Allowed:** a `Public Function` (or one without `Public` or `Private`) in a standard module of the workbook.
- **Not allowed:**
    - `Sub`s and `Property` procedures;
    - `Private` functions;
    - functions in sheet, `ThisWorkbook`, class or form modules;
    - functions in a module with `Option Private Module`.
- **Same name in two modules:** write the module in the formula, for example `=Pricing.Rate(A1)`.

A formula that breaks these rules is error [T32](./error-codes.md#t32-vba-procedure-cannot-be-called-from-a-cell). The functions a cell calls can themselves call `Private` functions and `Sub`s in standard modules, and use the workbook's class modules; Codcel converts those too.

Codcel reads only the VBA in the workbook itself, not in other workbooks or in add-ins you have installed. Copy the functions you need into the workbook.

Conditional compilation (`#If ... Then`) is read as 64-bit Excel on Windows, with the constants in the VBA project's properties (**Conditional Compilation Arguments**).

## VBA that does not compute a cell

Some VBA changes the workbook instead of computing a cell:

- event procedures such as `Workbook_Open` and `Worksheet_Change`;
- macros run from a button or the macro list.

By default the generated code does not run this VBA. It works from the values the workbook was saved with, and Codcel lists such procedures in warning [T33](./error-codes.md#t33-vba-that-codcel-does-not-run). When you [convert macros](./vba/macros.md), a macro also runs the event procedures it sets off, `Workbook_Open` can be run as a macro, and buttons can be clicked.

If a macro changes cells that an output depends on, do one of these:

- [convert the macro](./vba/macros.md), if it is a `Sub` without parameters that Excel lists, a button runs, or opening the workbook runs;
- move that logic into formulas, or into a function that a formula calls;
- make those cells inputs.

## What Codcel reports

| Code | When |
|---|---|
| [T31](./error-codes.md#t31-a-vba-function-was-not-converted) | A function was not converted, and why. Its Rust is in `vba_manual.rs`. |
| [T32](./error-codes.md#t32-vba-procedure-cannot-be-called-from-a-cell) | A formula calls a procedure that a cell can't call, or a name that two modules define. |
| [T33](./error-codes.md#t33-vba-that-codcel-does-not-run) | The workbook has macros or event procedures, which Codcel does not run. |
| [T47](./error-codes.md#t47-a-macro-was-not-converted-or-cant-use-a-cell) | A macro was not converted, or can't use some of the cells. |
| [T48](./error-codes.md#t48-a-macro-changes-how-cells-look) | A converted macro changes how cells look, which its result doesn't have. |
| [T36](./error-codes.md#t36-vba-conversion-needs-credits) | A free run wrote every VBA function as a stub. |
| [T37](./error-codes.md#t37-a-converted-vba-function-keeps-values-between-calls) | A converted function keeps values between calls. |
| [T38](./error-codes.md#t38-a-converted-vba-function-reaches-a-statement-that-raises-an-error) | A converted function can reach a DLL call or a write to a cell, which raises a VBA error. |
| [T46](./error-codes.md#t46-vba-reads-formulas-formats-or-marks-of-cells) | A converted function reads formulas, formats, colours, hidden rows, comments or hyperlinks, which stay as the workbook was saved. |
| [L36](./error-codes.md#l36-vba-project-could-not-be-read) | The workbook's VBA could not be read. |
