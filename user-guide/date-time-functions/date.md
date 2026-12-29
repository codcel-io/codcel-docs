<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

# DATE Function

The `DATE` function in Excel is utilized to create a date value by specifying the year, month, and day. It is
particularly useful for constructing dates from individual year, month, and day inputs or when manipulating date values
through dynamic calculations.

## Syntax

    DATE(year, month, day)

- `year`: The year, up to 9999. As in Excel, 1900 is added to a year before 1900: `DATE(24, 1, 1)` is 1 January 1924.
- `month`: An integer denoting the month (1 to 12). Values outside this range adjust the year and month accordingly.
- `day`: An integer representing the day of the month. Similar to the month parameter, values beyond the month range
  impact the resulting month and year dynamically.

## Returns

The `DATE` function returns a date value formatted according to the spreadsheet's date settings. It is compatible with
date comparisons, calculations, or further analytical functions.

## Key Features

- **Dynamic Date Construction**: Allows for the explicit creation of date values from separate year, month, and day
  inputs.
- **Flexible Input Handling**: Accepts logical month and day values that automatically accommodate typical overflows
  such as leap years and month-end variations.
- **Error-free Date Calculations**: Ensures date integrity by correctly rolling months and years, thus preventing common
  date errors.

## Example

Suppose you want to create a date for December 25th, 2023.

    =DATE(2023, 12, 25)

This formula constructs the date value for December 25, 2023.

If you supply `month` or `day` values that exceed their typical range:

    =DATE(2023, 15, 32)

This formula gives April 1, 2024: month 15 of 2023 is March 2024, and its day 32 is the first of April.

## Notes

- The `DATE` function is invaluable when dates are broken into components or derived from computations.
- It automatically adjusts leap year scenarios, ensuring date validity within calculations.
- A date before 1900 or after 9999 is a `#NUM!` error.
- Use this function when needing precision in date creation from separate numerical inputs.

## Dynamic Adjustments

- Month Overflow: Adding months over 12 automatically rolls over to the subsequent year with correct month adjustments.
- Day Adjustments: Additional days that extend beyond the month's last day are appropriately added to form an accurate
  date.

The `DATE` function in Excel facilitates precise date handling, essential for accurate data analysis and calculations
involving timeline events or schedules.