---
description: "What Codcel does when a VBA function can't be converted to Rust, and how to write, test and keep your own version."
---

<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

# When a VBA Function Can't Be Converted

Codcel still generates your project. The function it can't convert becomes a **stub**: an empty Rust function, with the original VBA beside it, for you to write.

## What happens

1. **The rest is not affected.** Other VBA functions are converted, and every formula is generated.
2. **Codcel warns you.** Warning [T31](../error-codes.md#t31-a-vba-function-was-not-converted) names the function, the reason and the line.
3. **Codcel writes a stub** in `src/vba_manual.rs`, with the VBA, the same reason, and some of the results Excel saved.
4. **The cells that call it return an error** until you write it. The error names the function, so a stub never gives a wrong number:

    ```text
    The VBA function Pricing.IsPostcode has not been converted to Rust yet: write its body in src/vba_manual.rs
    ```

5. **Its tests fail** with the same message. `cargo test vba` shows what is left to do.

Codcel converts a whole function or none of it. If the problem is in a procedure the function calls, every function that calls that procedure becomes a stub.

## Example

`IsPostcode` uses a Windows component for regular expressions, which generated code doesn't have:

```vbnet
Public Function IsPostcode(ByVal s As String) As Boolean
    Dim re As Object
    Set re = CreateObject("VBScript.RegExp")
    re.Pattern = "^[A-Z]{1,2}[0-9]"
    IsPostcode = re.Test(s)
End Function
```

Codcel reports:

```text
T31: The VBA function Pricing.IsPostcode was not converted to Rust
     (CreateObject (VBScript.RegExp) at L6): its Rust is `is_postcode` in src/vba_manual.rs
```

You have two ways to fix it.

### Option 1: change the VBA

Often the best choice, because the workbook and the generated code stay the same. [What Is Not Supported](./not-supported.md) has a replacement for most things. Here, `Like` does the job:

```vbnet
Public Function IsPostcode(ByVal s As String) As Boolean
    IsPostcode = s Like "[A-Z]#*" Or s Like "[A-Z][A-Z]#*"
End Function
```

Recalculate and save the workbook, then generate again. The function is now converted, and its tests check it against Excel.

### Option 2: write the Rust

Open `src/vba_manual.rs` and replace the body of the stub. See [Writing a function](#writing-a-function).

## Stubs

Each stub in `vba_manual.rs` looks like this:

```rust
/// `Pricing.IsPostcode`, the VBA function the formulas call as `IsPostcode`.
///
/// Called from Quote!B7.
///
/// VBA returns: `Boolean`
///
/// VBA arguments:
/// - `s`: `ByVal s As String`
//
// TODO(codcel-vba): convert Pricing.IsPostcode to Rust.
// Not converted automatically: CreateObject (VBScript.RegExp) at L6.
//
// Original VBA (Pricing, lines 4-9):
//   4 | Public Function IsPostcode(ByVal s As String) As Boolean
//   5 |     Dim re As Object
//  ...
//
// Excel's results, which `cargo test vba` checks:
//   Quote!B7: IsPostcode(B2) -> TRUE
pub fn is_postcode(s: Value) -> Result<Value, Box<dyn Error + Send + Sync>> {
    let _ = &s;
    Err(crate::vba::not_converted("Pricing.IsPostcode"))
}
```

If the function calls other VBA procedures, their source is listed too.

To find every function still to write, search for `TODO(codcel-vba)`.

## Writing a function

Replace the stub's body with Rust that does what the VBA does, and remove the `not_converted` line:

```rust
pub fn is_postcode(s: Value) -> Result<Value, Box<dyn Error + Send + Sync>> {
    let Value::String(text) = &s else {
        return Ok(Value::Bool(false));
    };
    let letters = text.chars().take_while(|c| c.is_ascii_uppercase()).count();
    let digit = text.chars().nth(letters).is_some_and(|c| c.is_ascii_digit());
    Ok(Value::Bool((1..=2).contains(&letters) && digit))
}
```

**Arguments.** Each argument is a `Value`:

| The formula passes | The function receives |
|---|---|
| A number | `Value::F64` |
| Text | `Value::String` |
| TRUE or FALSE | `Value::Bool` |
| A blank cell, or an optional argument left out | `Value::None` |
| A range | `Value::AreaValue`: a `Vec` of rows, each a `Vec` of cells |
| A `ParamArray` | One `Vec<Value>` |

**Result.** Return the value the cell should show, for example `Ok(Value::F64(rate))`. For an error the VBA would give, return `Ok(Value::Error(ExcelError::Value))`, which shows as `#VALUE!`.

**Check your work** against the results Excel saved:

```bash
cd <project>-calculation
cargo test vba
```

Codcel can't tell that your Rust is finished, so T31 appears on every generation while the VBA still can't be converted.

## Replacing a converted function

You can also write your own version of a function that Codcel *can* convert, for example a faster one. Write it in `vba_manual.rs` under the Rust name listed in `vba/mod.rs`, with the signature a stub has. Every argument is a `Value`. Generating with `--vba-conversion stub` writes the stubs for you.

Codcel uses yours on the next generation, as long as it doesn't contain `not_converted(`. The converted version stays in `vba/converted.rs` for reference.

## When the VBA changes

Generate again as usual. Your `vba_manual.rs` is kept, even with `--clean`.

If the formulas now need a stub that your file doesn't have, Codcel writes it to `vba_manual.rs.new` and tells you. Copy the stub into `vba_manual.rs`. Once every function is there, Codcel removes the `.new` file on the next generation.

If you change the VBA of a function you wrote by hand, update your Rust too. Its tests fail when the results no longer match.

## DLL functions

Generated code can't call the Windows API or other DLLs (`Declare Function … Lib "kernel32"`). What happens depends on where the call is:

| The `Declare`d function is called | Result |
|---|---|
| In the function the formula calls | The function becomes a stub |
| In a procedure that function calls | The function **is converted**. If the call is reached, it raises VBA error 453, which `On Error` can handle; otherwise the cell shows `#VALUE!`. Codcel reports warning [T38](../error-codes.md#t38-a-converted-vba-function-reaches-a-dll-function) |

This lets large libraries convert when only a rare path needs a DLL. For example, [VBA-JSON](https://github.com/VBA-tools/VBA-JSON)'s `ParseJson` and `ConvertToJson` convert. Only writing a Date as JSON reaches the Windows time-zone functions.

## If the VBA can't be read at all

Warning [L36](../error-codes.md#l36-vba-project-could-not-be-read) means Codcel couldn't read the VBA in the workbook, so it can't convert formulas that call it. Open the workbook in Excel, choose **Debug > Compile VBAProject** in the VBA editor, and save it again.
