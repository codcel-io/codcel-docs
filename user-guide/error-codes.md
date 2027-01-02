<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

# Error and Warning Codes

When Codcel processes your Excel workbook, it may produce errors or warnings. Each message includes a code (e.g., `T5`, `L12`) that identifies the specific issue.

---

## Code Prefixes

The first part of each code indicates where the issue occurred:

| Prefix | Category | Description |
|--------|----------|-------------|
| **T** | Transpiler | Issues during code generation and transpilation |
| **L** | Loader | Issues loading Excel, CSV, or Parquet files |
| **P** | Parser | Issues parsing cell references and formulas |
| **V** | Validation | Validation issues in the logical model |

### Language-Specific Transpiler Codes

These codes appear when generating code for a specific output target:

| Prefix | Target |
|--------|--------|
| G | Go |
| J | Java |
| PY | Python |
| SW | Swift |
| CLI | Command Line |
| DX | Dioxus Fullstack |
| EWX | Excel Web Client Python Interface |
| FFI | FFI Library |
| JNI | JNI Library |
| MCP | MCP Server |
| OA | OpenAPI |
| SRV | Rust Server |
| SCS | C# Server |
| SGO | Go Server |
| SJA | Java Server |
| SKO | Kotlin Server |
| WCC | C# Web Client |
| WCG | Go Web Client |
| WCJ | Java Web Client |
| WCK | Kotlin Web Client |
| WCP | Python Web Client |
| WCR | Rust Web Client |
| WCT | TypeScript Web Client |
| XLW | Excel Python Interface |

---

## Common Transpiler Codes (T)

### T4 - Formula parsing failed

**Type:** Error

**Message:** Error parsing formula at {sheet}!{cell}

**Fix:** Check the formula syntax. Ensure all parentheses are balanced and function names are spelled correctly.

---

### T5 - Unknown Excel function

**Type:** Error

**Message:** Unknown Excel function '{name}' at {sheet}!{cell}

**Fix:** Check that the function name is spelled correctly. See the [Alphabetical Function List](./alphabetical-functions.md) for all supported functions. Some Excel functions are not yet supported by Codcel.

---

### T31 - A VBA function was not converted

**Type:** Warning

**Message:** The VBA function {module}.{function} was not converted to Rust ({reason}): its Rust is `{rust_name}` in src/vba_manual.rs

**Fix:** Write the function's Rust in `src/vba_manual.rs`, where Codcel left a stub with the original VBA and the reason. Or change the VBA so it no longer uses what the reason names. Until then, the cells that call it return an error. `cargo test vba` checks your Rust against Excel's saved results. See [What Is Not Supported](./vba/not-supported.md) for replacements, and [When a Function Can't Be Converted](./vba/when-not-converted.md) for writing it yourself.

---

### T32 - VBA procedure cannot be called from a cell

**Type:** Error

**Message:** The formula at {sheet}!{cell} calls the VBA procedure {module}.{name}, which a cell cannot call: {reason}. Or: the VBA function '{name}' is defined in more than one module.

**Fix:** Make the procedure a `Public Function` in a standard module. If two modules define the same name, write the module in the formula, e.g. `=Pricing.Rate(A1)`. See [What a cell can call](./vba-functions.md#what-a-cell-can-call).

---

### T33 - VBA that Codcel does not run

**Type:** Warning

**Message:** The workbook has VBA macros that Codcel does not run: {procedures}

**Fix:** The generated code works from the values the workbook was saved with. When you [convert macros](./vba/macros.md), the event procedures that a macro sets off run with it and are not listed here. If another macro or event procedure changes cells that the outputs depend on, move that logic into formulas or make those cells inputs. See [VBA that does not compute a cell](./vba-functions.md#vba-that-does-not-compute-a-cell).

---

### T34 - Text in a range that an aggregate reads

**Type:** Warning

**Message:** {FUNCTION} at {sheet}!{cell} reads the text "{text}" in a range: with strict type conversion this is an error when the formula runs (or "when the branch that returns it is taken")

**Shown when:** strict type conversion is on (the default) and a range or array constant read by SUM, AVERAGE, MAX, MIN, PRODUCT, MEDIAN, AND, OR or a similar function holds constant text, such as a header row or a number stored as text. A range returned by IF, IFS, CHOOSE or SWITCH is checked too: `SUM(IF(C1>0, B1:B10, 0))` warns that the text is an error when that branch is taken, while a constant selector checks only the branch it picks (`SUM(IF(FALSE, B1:B10, 0))` gives no warning). So is a range read through a LET name (`LET(x, B1:B10, SUM(x))`) or passed by MAP, REDUCE, SCAN, BYROW or BYCOL to their LAMBDA (`MAP(B1:B10, LAMBDA(v, SUM(v)))`).

**Fix:** Exclude the text from the range (for example `SUM(B2:B10)` rather than `SUM(B1:B10)`), store numbers as numbers, or turn strict type conversion off to skip text in ranges as Excel does. See [Type Conversions](./differences/type-conversions.md).

---

### T35 - A result Excel reduces to one cell at run time

**Type:** Warning

**Message:** {FUNCTION} returns a range whose size is known only at run time, which Excel reduces to the cell in the formula's row or column, in {sheet}!{cell}. Codcel calculates the whole result instead.

**Shown when:** a plain formula (not entered as an array formula) in an `.xlsx` or `.xlsb` file uses, where one value is expected, a function whose result Excel narrows to one cell by [implicit intersection](./dynamic-arrays.md#formulas-not-entered-as-arrays-implicit-intersection), and that result depends on values only known when the formula runs: OFFSET with a calculated height or width, TAKE or DROP with calculated counts, TRIMRANGE, or INDIRECT of calculated text. OFFSET moving by a calculated number of rows or columns is worked out and gives no warning.

**Fix:** Enter the formula as an array formula if the whole result is wanted, or say which cell to use: add `@` in Excel, or use INDEX on the result.

---

### T6 - No calculations to process

**Type:** Error

**Message:** No calculations to process in workbook

**Fix:** Ensure your workbook contains at least one output annotation (`*O*`). Codcel needs annotated outputs to know which cells to transpile. See [Annotations](./annotations.md).

---

### T1 - Combined output must point to an output field

**Type:** Warning

**Message:** The combined output {name} must point to an output field.

**Fix:** Ensure the combined output references a valid cell annotated with `*O*`.

---

### T36 - VBA conversion needs credits

**Type:** Warning

**Message:** The formulas call {n} VBA function(s), written as stubs in src/vba_manual.rs: {functions}

**Fix:** Converting VBA to Rust is part of the Codcel Rust Calculation Library in a paid run. Generate with credits (log on in the desktop app, or give the CLI a token) to have Codcel convert them, or write each stub's Rust yourself. See [VBA to Rust](./vba-functions.md#conversion-to-rust).

---

### T37 - A converted VBA function keeps values between calls

**Type:** Warning

**Message:** The VBA function {module}.{function} keeps values between calls (module-level or Static variables)

**Fix:** Usually nothing: the values are kept for the life of the program, as Excel keeps them for the session, and a cache that is filled once and then only read gives Excel's results. If a result depends on which cell was calculated first, compute it from the function's arguments instead. See [Values kept between calls](./vba/differences.md#values-kept-between-calls).

---

### T38 - A converted VBA function reaches a statement that raises an error

**Type:** Warning

**Message:** The VBA function {module}.{function} was converted, but reaches a Declare'd (DLL) function: {function} (a Declare'd function from {library}) (in {procedure}) at L{line}

**Message:** The VBA function {module}.{function} was converted, but writes to a cell, which Excel refuses: writing to a cell at L{line}

**Fix for a DLL function:** Usually nothing, when only some inputs reach that call (VBA-JSON's `ConvertToJson` reaches the Windows time-zone API only for a Date). Generated code can't call Windows API or other DLL functions, so the call raises VBA error 453 where it is reached; the procedure's `On Error` handling runs as in VBA, and a cell that reaches it returns `#VALUE!`. If your cells need that path, write the function's Rust in `src/vba_manual.rs`; a function there that doesn't return `not_converted(` is used instead of the converted one. See [DLL functions](./vba/when-not-converted.md#dll-functions).

**Fix for a write to a cell:** Nothing is needed to match Excel: a function called from a cell can't write to cells there either, and raises VBA error 1004. If the value matters, return it from the function. See [Writing to cells](./vba/differences.md#writing-to-cells).

---

### T39 - The locale is not fully supported

**Type:** Warning

**Message:** The locale '{locale}' is not fully supported

**Fix:** The warning lists the names, date pattern, separators and currency symbol that will be used instead. Compare them with Excel. If they are wrong, check the spelling of `--locale` or choose a closer one (`en-GB` instead of `en-DE` for day-first dates), and set `--decimal-separator`, `--thousands-separator` and `--currency-symbol` for the rest. See [Runtime Formatting](./runtime-formatting.md#supported-languages).

---

### T40 - Output names differ only by case or separators

**Type:** Warning

**Message:** Output '{name}' at {sheet}!{cell} differs from output '{other}' only by case or separators, so the generated files and packages would clash — renamed to '{new name}'

**Fix:** Usually nothing: the generated code works, with the later output (by sheet, row and column) given a number, such as `Varp2` next to `VarP`. Labels such as `var_p` and `varp` give names that differ only by case and underscores. Java and Kotlin package names drop both, and macOS and Windows file names ignore case, so without the number the two outputs' files would overwrite each other. To choose the names yourself, change one of the labels so the names differ by more than case or underscores. Combined outputs are renamed the same way when they clash with an output or with each other.

---

### T41 - Sheet names give the same name in generated code

**Type:** Warning

**Message:** The sheet names '{sheet}' and '{other}' give the same name in generated code, so '{sheet}' uses '{identifier}' in its function and table file names

**Fix:** Nothing: the generated code keeps the two sheets apart. Generated function and table file names are built from the sheet name, keeping only ASCII letters, digits and `_`. So `Rates 2024` and `Rates-2024` both give `rates_2024`, and sheet names with no ASCII letters or digits (`売上`, `費用`) give the same empty name. The later sheet, in workbook order, gets a number (`rates_2024_2`), or `sheet_2` when its name has no ASCII letters or digits. Its Parquet and CSV table files, and its table ids in Table Mapping, use that name. Rename one of the sheets if you want to choose the name yourself.

---

### T42 - A lookup in cells that are not in the table

**Type:** Warning

**Message:** {function} cannot use this part of a table

**Fix:** The generated function gives an error with this message. In a CRUD table, use only columns that have a value in the first row under the headings: the others are not in the table. `XLOOKUP` and `LOOKUP` along a row also cannot use the headings and the rows below them in one range, in a CRUD table or a `T_` sheet; down a column they can, and so can `VLOOKUP`, `INDEX`, `MATCH`, `XMATCH` and `HLOOKUP`.

**Message:** LOOKUP needs a result range as long as the range it searches

**Fix:** Give both ranges the same rows.

---

### T43 - Rows of a CRUD table paired with other cells

**Type:** Warning

**Message:** {function} at {cell} pairs the rows of a CRUD table with a range outside it

**Fix:** Use columns of the CRUD table for every range of the function. Excel gives `#VALUE!` once the table has another number of rows than the other range. So does the generated code for `SUMIFS`, `COUNTIFS`, `AVERAGEIFS`, `MAXIFS` and `MINIFS`; for other functions it pairs the rows in order, or gives an error. See [Formulas That Read a CRUD Table](./crud-tables.md#formulas-that-read-a-crud-table).

---

### T44 - Hidden rows left out of a total

**Type:** Warning

**Message:** {function} at {cell} leaves out the rows that were hidden when the workbook was saved. For converted VBA: The VBA function {name} at {cell} uses SUBTOTAL or AGGREGATE

**Fix:** Nothing, if the same rows are always to be left out: the result is Excel's. The generated code leaves out these rows whatever its inputs are. If the rows to count depend on an input, use `SUMIFS`, `COUNTIFS` or `AVERAGEIFS` with a cell for the condition instead of hiding rows. To count the rows, show them and save the workbook again. See [SUBTOTAL](./mathematical-functions/sub_total.md#hidden-rows-in-codcel).

---

### T45 - A total may count rows that Excel leaves out

**Type:** Warning

**Message:** {function} at {cell} may count hidden rows, or cells with a SUBTOTAL or AGGREGATE of their own, that Excel leaves out

**Fix:** Use a constant function number and options, with a range written out on an ordinary sheet, or show all rows and save the workbook again. Codcel cannot tell which cells to leave out when:

- the function number or the options are an input or are calculated
- the range is only known when the code runs, as with `OFFSET`, `INDIRECT`, `INDEX` or a parameter of a `LAMBDA`
- the range is in a `T_` sheet or a CRUD table
- such a range is passed to converted VBA that calls `Subtotal` or `Aggregate`
- the file is an `.xls` or `.ods` file that does not show whether a filter hides the rows

---

### T46 - VBA reads formulas, formats or marks of cells

**Type:** Warning

**Message:** The VBA function {module}.{function} reads {what it reads} as the workbook was saved

**Fix:** Usually nothing. The function reads cells' formulas, number formats, colours or fonts, or hidden rows and columns, merged cells, comments or hyperlinks. The generated code has these from the workbook, so they don't change with the inputs. If you change one in the workbook, generate the code again. If it should depend on the inputs, put what it stands for in a cell, such as a status next to a coloured amount. See [Formulas, formats and marks of cells](./vba/objects.md#formulas-formats-and-marks-of-cells).

---

### T47 - A macro was not converted, or can't use a cell

**Type:** Warning

**Message:** One of:

- The macro {macro} was not converted to Rust ({reason})
- Line {line} of {procedure} was not converted to Rust ({reason})
- These macros are not in the project, as they only draw or load the ribbon: {macros}
- The event procedure {procedure} was not converted to Rust ({reason})
- The button {button} on {sheet} can't be clicked: its macro is {macro}, and {reason}
- The output '{output}' ({cell}) can't be calculated after a macro, whose result has #VALUE! for it
- A macro can't read or change these cells: {cells}
- A macro can't write the formula {formula} to a cell: {reason}

**Fix:** You see this only when you [convert macros](./vba/macros.md). A macro that was not converted has no `run_…` operation; the other macros are not affected. A macro that reaches a line that was not converted stops there with error 1004, and returns the changes it made before: change the line in the VBA, or check `error_number` and do the rest yourself. See [When only part of a macro converts](./vba/macros.md#when-only-part-of-a-macro-converts). A macro that sets off an event procedure that was not converted stops there with error 1004, unless it turned events off. See [Events](./vba/macros.md#events). For a button that can't be clicked, assign it a `Sub` of the workbook, with a number, a text or a logical value for each argument it needs (`'AddRow 5, "x"'`). See [Buttons](./vba/macros.md#buttons). A macro that uses one of the cells listed stops there with error 1004. So does one that writes the formula named, except to a cell that was saved with it: write the formula another way, or write its value. See [Writing formulas](./vba/macros.md#writing-formulas) and [What is not supported](./vba/macros.md#what-is-not-supported).

---

### T48 - A macro changes how cells look

**Type:** Warning

**Message:** These macros change how cells look, which their results don't have: {macros}

**Fix:** Usually nothing. You see this only when you [convert macros](./vba/macros.md). A macro's result has the values of the cells it changed, not their colours, fonts, borders or widths, and nothing is printed. The rest of the macro runs as in Excel. If a colour or a font means something, have the macro write it in a cell too. See [Formatting](./vba/macros.md#formatting).

---

### T49 - VBA in a workbook that counts from 1904

**Type:** Warning

**Message:** The workbook counts its days from 1904, and its VBA may use a date as a number

**Fix:** Codcel moves the workbook's dates to the 1900 system. VBA's own dates are the same in both, but a date read as a number differs from Excel's, usually by 1462. Look for `Value2` and for a `WorksheetFunction` that gives a date, and check their results. Or turn off **Use 1904 date system** in Excel, put the dates right, and generate the project again. See [VBA in a 1904 workbook](./differences/date-handling.md#vba-in-a-1904-workbook).

---

## Common Loader Codes (L)

### L36 - VBA project could not be read

**Type:** Warning

**Message:** The workbook's VBA project could not be read

**Fix:** Formulas that call VBA functions will not convert. Open the workbook in Excel, check the VBA project compiles (Debug > Compile VBAProject), and save it again.

---

### L37 - Error value typed into a cell is kept as text

**Type:** Warning

**Message:** Error value {error} typed into cell {sheet}!{cell} is kept as text

**Fix:** An error typed into a cell (not calculated by a formula) is converted to that error for #NULL!, #DIV/0!, #VALUE!, #REF!, #NAME?, #NUM! and #N/A, so formulas reading the cell see the error, as in Excel. The same errors can be written in a formula, such as `IF(A1>0,1,#N/A)` or `{1,#N/A,3}`. Newer error values are kept as text. Excel itself reads a typed #SPILL! or #CALC! as text, because it only produces them as formula results, and #FIELD!, #BUSY! and the like have no Codcel equivalent. Replace the cell with a formula, or with one of the errors above (for example `#N/A`), if formulas reading it should see an error. A formula whose saved result is #SPILL! or #CALC! is read as that error in .xlsx and .xlsb files. An .xls file keeps only #VALUE! for them, because the format has no place for the newer errors.

---

### L12 - Sheet name contains invalid characters

**Type:** Warning

**Message:** Sheet name '{name}' contains characters that are not valid for code generation.

**Fix:** Rename the sheet to use only letters, numbers, and underscores. Avoid spaces and special characters.

---

### L24 - Annotation cell is empty

**Type:** Warning

**Message:** Annotation found at {sheet}!{cell} but the cell below is empty.

**Fix:** Annotations must be placed directly above or to the left of the cell they annotate. Ensure the annotated cell contains a value or formula.

---

### L25 - Invalid annotation syntax

**Type:** Warning

**Message:** Unrecognised annotation '{text}' at {sheet}!{cell}.

**Fix:** Check the annotation syntax. Valid annotations include `*I*`, `*ID*`, `*IX*`, `*O*`, `*T*`, `*U*`, and `*X*`. See [Annotations](./annotations.md).

---

### L26 - Duplicate annotation name

**Type:** Warning

**Message:** Duplicate annotation name '{name}' at {sheet}!{cell}.

**Fix:** Each annotation name must be unique within the workbook. Rename one of the duplicates.

---

### L27 - Table sheet missing T_ prefix

**Type:** Warning

**Message:** Sheet '{name}' appears to contain table data but does not use the T_ prefix.

**Fix:** Table sheets must be named with a `T_` prefix (e.g., `T_Addresses`). Rename the sheet.

---

### L28 - Cannot open Parquet input file

**Type:** Error

**Message:** Cannot open Parquet input file: {path}

**Fix:** Check that the Parquet file exists and is readable. Ensure the file is a valid Parquet file.

---

### L29 - Parquet column count mismatch

**Type:** Warning

**Message:** Parquet file '{path}' has {n} columns but Excel sheet '{sheet}' has {m} header columns.

**Fix:** Ensure the Parquet file has the same number of data columns as the Excel sheet's header row. Columns are mapped by position, not by name.

---

### L38 - CRUD table column without a usable heading

**Type:** Warning

**Message:** Column {letters} of CRUD table '{name}' has no heading that can be a name; it is named '{column}'

**Fix:** The heading is blank, a number, a formula or has no letters or digits from the English alphabet. Codcel names the column after its sheet and letter, so its data and the formulas that read it still work. Type a heading to choose the name. If the row that Codcel reads as headings has data in it, start the range in the table's mark at the row with the headings.

---

### L39 - Repeated heading in a CRUD table

**Type:** Warning

**Message:** Column {letters} of CRUD table '{name}' has the heading of another column, '{heading}'; it is named '{column}'

**Fix:** Two columns of the table have the same heading, or headings that give the same name, such as `Unit Cost` and `UnitCost`. The first keeps the name and the others have a number after it: `fee`, `fee_2`. The formulas that read them still work. Give each column its own heading to choose the names: if you add or move columns with the same heading later, the numbers can change.

---

## Common Parser Codes (P)

### P1 - Invalid cell reference

**Type:** Error

**Message:** Invalid cell reference '{ref}' in formula at {sheet}!{cell}.

**Fix:** Check that the cell reference is valid (e.g., `A1`, `$B$2`, `Sheet1!A1`).

---

### P2 - Circular reference detected

**Type:** Error (when iterative calculation is disabled)

**Message:** Circular reference detected involving cells: {cells}

**Fix:** Either remove the circular reference, or enable iterative calculation in [Settings](./settings.md#enable-iterative-calculation). See [Circular References](./circular-references.md) for guidance.

---

## Common Validation Codes (V)

### V1 - Input type mismatch

**Type:** Warning

**Message:** Input '{name}' has inconsistent types across references.

**Fix:** Ensure the annotated input cell and all cells that reference it use consistent types (number, text, or boolean).

---

## Tips for Troubleshooting

1. **Read the message carefully** -- error messages include the sheet name and cell reference where the issue was found
2. **Check your annotations** -- most loader warnings relate to annotation syntax or placement
3. **Review the function list** -- if you get a T5 error, the function may not be supported yet
4. **Enable iterative calculation** -- if you get circular reference errors and your spreadsheet intentionally uses them
5. **Simplify and test** -- if you get unexpected errors, try creating a minimal spreadsheet that reproduces the issue

---

## See Also

- [Annotations](./annotations.md) -- annotation syntax reference
- [Alphabetical Function List](./alphabetical-functions.md) -- all supported Excel functions
- [Differences from Excel](./differences.md) -- known behavioural differences
- [Settings Reference](./settings.md) -- configuration options