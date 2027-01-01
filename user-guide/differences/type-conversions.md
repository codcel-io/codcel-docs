<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

## Type Conversions

## Excel Formulas

Excel's formula language does not enforce data types for cell values, which means it's not strongly typed. Types are
inferred based on context.

For instance, the formula below doesn't require cell types to be declared:

    =A1 + A2

Excel attempts to interpret `A1` and `A2` as numbers automatically.

Excel formulas are "loosely typed", with the application interpreting cell data types on-the-fly.

In Excel it is possible to write:

    ="10" + 20

and it will give you the answer 30.

In most programming languages this would not be possible.

It can be inferred that Excel is not "strongly typed" and can be referred to as "loosely typed".

## Codcel Generated Calculations

Codcel generated calculations are "strongly typed" which goes against the paradigm of Excel's "loosely typed" system.

However, to overcome the differences, Codcel will try to find the correct type for the Excel type at code generation
time. If this is not possible, Codcel will perform a conversion on-the-fly at runtime. This may have an impact on
performance, so
it is important to know how Codcel performs the conversions compared to Excel and by doing so you may be able to improve
your Excel formulas to avoid these situations.

The way Codcel performs these type conversions may lead to different results for a calculation. To avoid differences it
is important to understand this part of the documentation.

Before, we go into the ways Codcel performs type conversions it is important for you to understand why Codcel produces
code that is "strongly typed".

### The advantages of "Strongly Typed" code

- **Early Error Detection:**
  Compile-time error checking prevents type mismatches, such as using an integer where a string is required, unless
  explicitly converted.

    ```
    // Strongly typed languages would prevent this error at compile time
    int number = "string"; // Error: Type mismatch
  ```

- **Self-documenting Code:**
  Declared types within the code clarify the intended use of data, enhancing readability and maintenance.

  ```
  // In TypeScript
  let userID: number; // Clearly an integer
  let userName: string; // Clearly a string
  ```

- **Consistency:**
  Types are enforced consistently, leading to more predictable and stable code behavior.

  ```
  // In Swift
  var userScore: Int = 100 // userScore will always be an integer
  ```

- **Reliability:**
  Early detection of type issues leads to fewer runtime bugs and more robust programs.

  ```
  // In Java
  String count = "25";
  // In a strongly typed language, this would not compile
  int total = count + 5; // Error: Cannot add `int` to `String`
  ```

- **Optimization:**
  Compilers can perform more effective optimizations knowing the specific types being used.

  ```
  // In Rust
  // Rust uses strong typing to perform various compile-time optimizations
  let is_active: bool = true;
  ```

- **Tooling Support:**
  Strong types improve tool capabilities like autocompletion, refactoring, and error detection.

  ```
  // In C#
  // Tools can provide relevant autocompletions and checks based on the type
  DateTime startDate;
  ```

- **Interoperability:**
  Clear data type contracts aid in the reliable exchange of data with external systems.

  ```
  // In Go
  // A strongly typed function signature
  func AddNumbers(a int, b int) int {
      return a + b
   }
   ```

- **Safety:**
  Strong typing can prevent bugs, especially in system-level programming, and support security measures.

  ```
  -- In Haskell
  -- Uses strong type systems to ensure safety
  safeDivide :: Int -> Int -> Maybe Int
  safeDivide _ 0 = Nothing
  safeDivide x y = Just (x `div` y)
  ```

## Codcel Supported Data Types

Codcel can work with several data types:

- **Integer**: This is a 32-bit whole number. For instance, `1`. An output that is always a whole number, such as `=ROUND(A1,0)` or `=INT(A1)`, has 64 bits: `i64` in Rust, `long` in C#, `Long` in Java, Kotlin and Visual Basic, so it can go past 2,147,483,647 when the code runs.
- **Float**: A 64-bit floating-point number with double precision, like `3.14`.
- **String**: A UTF-8 encoded sequence of characters. Example: `"Hello World!"`.
- **Boolean**: Represents a true or false value. For example: `true`.

## Codcel Type Conversions

Codcel automatically determines the correct data type during the compile time. If it's not possible, it attempts to do so at runtime.

**Note**: If the correct type is not identified at runtime, this might cause an error in your calculations.

### Best Practices for Type Conversions

To minimize errors, it's best to reduce the number of type conversions in your Excel formulas. For example, use `=2 + 2` instead of `=2 + "2"`, as the latter forces a conversion from a String to a number.

Ensure there are no cells in your Excel formula showing the "#VALUE!" error. These errors need correction before using Codcel code generation.

### Rules for Type Conversions

#### To Float

- String to Float
  - `"2.2"` converts to `2.2`
  - `"2"` converts to `2.0`
  - `"2,2"` converts to `2.2` (if `,` is set as the decimal separator)
- Integer to Float
  - `2` converts to `2.0`
- Boolean to Float
  - `FALSE` converts to `0.0`
  - `TRUE` converts to `1.0`

#### To String

- Float to String
  - `2.2` converts to `"2.2"`
  - `2.2` converts to `"2,2"` (if `,` is the decimal separator)
- Integer to String
  - `2` converts to `"2"`
- Boolean to String
  - `TRUE` converts to `"TRUE"`
  - `FALSE` converts to `"FALSE"`

#### To Integer

- Float to Integer
  - `2.7` converts to `2` (truncated towards zero)
- String to Integer
  - `"2"` converts to `2`
- Boolean to Integer
  - `TRUE` converts to `1`
  - `FALSE` converts to `0`

#### To Boolean

- Float to Boolean
  - `0.0` converts to `FALSE`
  - Any non-zero value converts to `TRUE`
- String to Boolean
  - `"TRUE"` converts to `TRUE`
  - `"FALSE"` converts to `FALSE`
- Integer to Boolean
  - `0` converts to `FALSE`
  - Any non-zero value converts to `TRUE`

## Differences Between Codcel and Excel in Type Conversions

Understanding how Codcel differs from Excel in handling type conversions requires exploring how Excel operates. Let's look at some examples:


Example 1:

A simple plus example:

|     | A        | B   | C   |
|-----|----------|-----|-----|
| 1   |          |     |     |
| 2   | =2 + "2" |     |     |
| 3   |          |     |     |

The calculation at A2, will give the answer 4 in Excel and Codcel.

Example 2:

In the next simple plus example:

|     | A       | B   | C   |
|-----|---------|-----|-----|
| 1   |         |     |     |
| 2   | =2 + B1 | "2" |     |
| 3   |         |     |     |

Excel converts the text "2" in B1 to a number, so the formula at A2 gives 4, in Excel and in Codcel.

Example 3:

In this simple plus example:

|     | A            | B   | C   |
|-----|--------------|-----|-----|
| 1   |              |     |     |
| 2   | =2 + "Hello" |     |     |
| 3   |              |     |     |

As expected in Excel the formula at A2 will give the error: #VALUE!.

In Codcel this will be caught at compile time, and an error will be given.

However, if the formula contains a user input or external call then at runtime an error message will be shown and the
calculation will not be performed:

    #VALUE! Cannot convert "Hello" to a number

Example 3 makes sense, but Excel works differently if it is expecting a range of cells.

## Cell ranges

When a function reads a range of cells, Excel applies different rules from when it is given a
value directly. Text, TRUE and FALSE passed directly are converted; in a range they are silently
skipped. An example of such a function is SUM:

SUM(number1, [number2], ...)

Example 4:

|     | A                | B   | C   |
|-----|------------------|-----|-----|
| 1   |                  |     |     |
| 2   | =SUM(2; "Hello") |     |     |
| 3   |                  |     |     |

At A2, Excel gives the error #VALUE!, because "Hello" is passed directly and is not a number.

Example 5:

|     | A              | B       | C   |
|-----|----------------|---------|-----|
| 1   |                | "Hello" |     |
| 2   | =SUM(2; B1; 2) |         |     |
| 3   |                |         |     |

Here Excel gives 4: the text "Hello" in cell B1 is a reference, so it is skipped.

Example 6:

|     | A                     | B   | C   |
|-----|-----------------------|-----|-----|
| 1   |                       |     |     |
| 2   | =SUM(2; TRUE; "6"; 1) |     |     |
| 3   |                       |     |     |

Excel gives 10: 2 + (TRUE is 1) + 6 + 1. Values passed directly are converted.

Example 7:

|     | A                  | B   | C    |
|-----|--------------------|-----|------|
| 1   |                    |     | "6"  |
| 2   | =SUM(2; C2; C1; 1) |     | TRUE |
| 3   |                    |     |      |

Excel gives 3: the text "6" and TRUE are in cells, so both are skipped.

Skipping is convenient in a spreadsheet, but in a production calculation it hides bad data. A
premium cell that holds the text "120" instead of the number 120 drops out of the total, and
the result is silently wrong. Codcel's strict-type-conversion option turns these silent skips
into errors.

## strict-type-conversion

**Note:** The default setting for strict-type-conversion is true.

Strict type conversion changes one thing only: **text in a range that Excel would silently
skip becomes a `#VALUE!` error**. Everything else follows Excel in both modes.

| Value                                                        | strict off (Excel)     | strict on (default)            |
|--------------------------------------------------------------|------------------------|--------------------------------|
| Value passed directly: `SUM(2;"12")`, `SUM(2;"Hello")`, `SUM(2;TRUE)` | 14, #VALUE!, 3 | 14, #VALUE!, 3                |
| Blank cell, or `""` returned by a formula, in a range        | skipped                | skipped                        |
| Text in a range, including numbers stored as text (`"12"`)   | skipped                | **#VALUE!**                    |
| TRUE or FALSE in a range                                     | skipped                | skipped                        |
| Error in a range (`#N/A`, `#DIV/0!`, ...)                    | the result is the error | the result is the error       |
| Text in SUMPRODUCT's arrays                                  | counted as 0           | **#VALUE!**                    |
| Text in the sum/average range of SUMIF(S), AVERAGEIF(S), MAXIFS, MINIFS | skipped     | **#VALUE!** if the cell's row matches the criteria |

The strict error names the function, the argument, the position in the range and the text, for
example:

    #VALUE! SUM: argument 1, cell 2 is the text "12" (strict type conversion reads no text in a range; correct the data, or turn strict type conversion off to skip it as Excel does)

The rules apply to the functions that skip text in ranges: SUM, PRODUCT, AVERAGE, MAX, MIN,
SUMSQ, DEVSQ, AVEDEV, MEDIAN, MODE, GEOMEAN, HARMEAN, KURT, SKEW, STDEV, VAR (and their `.S`/`.P`
forms), LARGE, SMALL, PERCENTILE, QUARTILE, RANK, PERCENTRANK, TRIMMEAN, SUBTOTAL, AGGREGATE,
NPV, IRR, MIRR, SUMPRODUCT, SUMIF, SUMIFS, AVERAGEIF, AVERAGEIFS, MAXIFS, MINIFS, AND, OR and XOR.
A range can be a cell reference, an area, a named range, an array constant such as `{1;"2"}`, or
a reference returned by INDEX, OFFSET or INDIRECT.

IF, IFS, CHOOSE and SWITCH return whichever branch is taken, as it is: a reference when the
branch is a reference, a value when it is a value. With A1 holding the text "12",
`=SUM(IF(TRUE; A1; 5))` reads A1 as a range (0 in Excel, #VALUE! with strict), while
`=SUM(IF(FALSE; A1; "12"))` is 12 in both modes. IFERROR and IFNA return a value:
`=SUM(IFERROR(A1; 0))` is 12.

A LET name bound to a reference is a reference wherever it is used: `=LET(x; A1; SUM(x))` and
`=SUM(LET(x; A1; x))` read A1 as a range, while `=LET(x; A1; SUM(x+0))` computes a value, 12.

MAP, REDUCE and SCAN over a range pass each cell to their LAMBDA as a reference, as Excel does:
`=SUM(MAP(A1:A2; LAMBDA(x; SUM(x))))` skips the text in A1:A2 (with strict, #VALUE!). Over an
array constant or a computed array (`A1:A2*1`) they pass values. BYROW and BYCOL pass each row
or column as a range.

NPV's values follow the same rules, one period per value: a value passed directly converts
(`=NPV(0.1; "12")` counts 12, `=NPV(0.1; "abc")` is #VALUE!), an empty argument is a period of 0,
and text or TRUE in a referenced cell is skipped without using a period. NPV with no numbers is 0.

Functions that read text on purpose follow Excel in both modes: the A-functions (AVERAGEA, MAXA,
MINA, STDEVA, STDEVPA, VARA, VARPA) count text in a range as 0, and COUNT, COUNTA and COUNTIF(S)
count as Excel does.

When strict type conversion is on and Codcel finds constant text inside a range one of these
functions reads, such as a header row included in `SUM(B1:B10)`, it warns when the code is
generated ([T34](../error-codes.md#t34-text-in-a-range-that-an-aggregate-reads)), so you can fix
the range before the formula runs.

### The examples with strict-type-conversion set to true

- Example 4, `=SUM(2; "Hello")`: #VALUE!, as in Excel.
- Example 5, `=SUM(2; B1; 2)` with "Hello" in B1: #VALUE!, because B1 holds text.
- Example 6, `=SUM(2; TRUE; "6"; 1)`: 10, as in Excel.
- Example 7, `=SUM(2; C2; C1; 1)` with "6" and TRUE in cells: #VALUE!, because C1 holds the
  text "6". TRUE in C2 alone would be skipped, giving 3.

### The examples with strict-type-conversion set to false

All four examples give Excel's results: #VALUE!, 4, 10 and 3.

## Performance

Strict type conversion has no measurable cost: SUM, AVERAGE, MAX and MEDIAN take the same time
with it on or off, over 10 to 10,000 cells. Whether an argument is a value or a range is decided
when the code is generated, and the strict check is a single comparison on values that are
already being examined. The error message is only built when a calculation fails.
