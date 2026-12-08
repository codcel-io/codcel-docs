---
description: "Official Codcel documentation: convert Excel spreadsheets and their VBA functions into production-ready Rust, Python, Java, C#, Go, Swift and Kotlin code, APIs and apps."
---

<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io).
See LICENSE in the project root.
-->

# Codcel Documentation

Welcome to the official documentation for **Codcel** -- a platform that transforms Excel spreadsheets into **real, production-ready software**.

!!! tip "New in 0.2.0: VBA to Rust"
    Codcel now converts the **VBA functions your formulas call** into Rust, and tests them against the results Excel saved. They work in every target language, with no Excel at run time.

    **[See how VBA conversion works](./vba-functions.md)**, or check [what is supported](./vba/language.md) and [what is not](./vba/not-supported.md).

Codcel reads your annotated Excel workbooks and generates:

- **Source code** in languages such as **Rust, Python, Java, C#, Go, Swift, Kotlin, JavaScript/TypeScript**, and more
- **Calculation engines** (Codcel Calculation Engine -- open source Rust, MIT OR Apache-2.0)
- **Your VBA functions, converted to Rust** (Codcel VBA Engine -- open source Rust, MIT OR Apache-2.0)
- **Table engines** with CRUD functionality and high-performance columnar storage (Codcel Table Engine -- open source Rust, MIT OR Apache-2.0)
- **REST APIs**, **UI components**, and **MCP servers**
- Fully-structured, human-readable code your team owns

Codcel allows businesses and developers to move instantly from prototype spreadsheets to maintainable software -- while keeping complete control of source code.

---

## Official Website

Visit the main website for product details, downloads, pricing, and examples:

**https://codcel.io**

---

## Download Codcel

The Codcel Desktop app (Windows, macOS, Linux) can be downloaded from the Codcel website.
The desktop app runs entirely locally and is used to import spreadsheets, annotate them, and generate software projects.

---

## Open-Source Projects

Codcel provides several open-source components written in Rust. The five engine crates are
licensed **MIT OR Apache-2.0** -- there are no field-of-use restrictions and no commercial
carve-outs -- and are published on crates.io, so generated projects build without needing access
to a git repository.

- **[Codcel Calculation Engine](https://github.com/codcel-io/codcel-calculation-engine)**
  ([crates.io](https://crates.io/crates/codcel-calculation-engine))
  Excel-compatible formula engine supporting hundreds of functions.

- **[Codcel VBA Engine](https://github.com/codcel-io/codcel-vba-engine)**
  ([crates.io](https://crates.io/crates/codcel-vba-engine))
  VBA's own rules for numbers, text, dates, arrays and errors, used by [converted VBA functions](./vba-functions.md).

- **[Codcel Table Engine](https://github.com/codcel-io/codcel-table-engine)**
  ([crates.io](https://crates.io/crates/codcel-table-engine))
  High-performance columnar table engine used by generated code.

- **[Codcel Parquet Engine](https://github.com/codcel-io/codcel-parquet-engine)**
  ([crates.io](https://crates.io/crates/codcel-parquet-engine))
  Read and write Apache Parquet files for efficient big-data storage.

- **[Codcel PostgreSQL Engine](https://github.com/codcel-io/codcel-postgresql-engine)**
  ([crates.io](https://crates.io/crates/codcel-postgresql-engine))
  Connect generated applications directly to PostgreSQL databases.

- **[Codcel Documentation](https://github.com/codcel-io/codcel-docs)** (this site)
  All documentation is open source and community-improvable.

---

## How This Documentation Is Structured

This documentation covers:

- How to use the Codcel desktop app and CLI
- How Codcel interprets Excel spreadsheets, annotations, and settings
- How Codcel converts VBA functions to Rust, and everything it does and doesn't support
- What output targets are available — calculation libraries, REST servers, web clients, fullstack UI, and integrations (OpenAPI, CLI, MCP, JNI, FFI)
- How tables, CRUD operations, and named ranges work
- Excel concepts like dynamic arrays, functional programming, and circular references
- Reference documentation for all supported Excel functions
- How Codcel handles large datasets (Big Data + One Billion Row Challenge)
- Differences between Codcel and Excel
- Troubleshooting with error and warning codes
- Architecture overview

Use this index as a guide to every major topic.

---

## Documentation Index

### Getting Started
- [Introduction](./introduction.md)
- [Desktop Application Guide](./desktop-app.md)
- [Excel to Code](./excel-to-code.md)
- [Excel Guidelines](./codcel-excel-guidelines.md)
- [Annotations](./annotations.md)
- [Inputs & Outputs](./inputs-outputs.md)
- [Settings Reference](./settings.md)
- [Runtime Formatting](./runtime-formatting.md)
- [Command Line Interface](./cli.md)
- [Testing and Validation](./testing.md)

### VBA to Rust
- [Overview](./vba-functions.md)
- [Language Support](./vba/language.md)
- [Built-in Functions](./vba/functions.md)
- [Worksheet Functions in VBA](./vba/worksheet-functions.md)
- [Ranges and Objects](./vba/objects.md)
- [What Is Not Supported](./vba/not-supported.md)
- [When a Function Can't Be Converted](./vba/when-not-converted.md)
- [Differences and Accuracy](./vba/differences.md)

### Output Targets
- [Output Targets Overview](./output-targets.md)
- [Calculation Libraries](./output-targets/calculation-libraries.md)
- [REST Servers](./output-targets/servers.md)
- [Web Clients](./output-targets/web-clients.md)
- [Fullstack UI](./output-targets/fullstack-ui.md)
- [Integrations](./output-targets/integrations.md) (OpenAPI, CLI, MCP, JNI, FFI)
- [Excel Python Interface](./output-targets/excel-python-interface.md) (xlwings, .xlsm workbooks)
- [Excel Web Client Python Interface](./output-targets/excel-web-client-python-interface.md) (xlwings, .xlsm workbooks via REST API)

### Tables & Data
- [Tables](./tables.md)
- [Table Functions](./table-functions.md)
- [CRUD Tables](./crud-tables.md)
- [Named Ranges](./named-ranges.md)

### Excel Concepts
- [Dynamic Arrays](./dynamic-arrays.md)
- [Functional Programming](./functional-programming.md)
- [Circular References](./circular-references.md)

### Excel Function References
- [Alphabetical Function List](./alphabetical-functions.md)
- [Mathematical Functions](./mathematical-functions.md)
- [Statistical Functions](./statistical-functions.md)
- [Text Functions](./text-functions.md)
- [Conditional Functions](./conditional-functions.md)
- [Engineering Functions](./engineering-functions.md)
- [Financial Functions](./financial-functions.md)
- [Logical Functions](./logical-functions.md)
- [Compatibility Functions](./compatibility-functions.md)
- [Date & Time Functions](./date-time-functions.md)
- [Lookup & Reference Functions](./lookup-and-reference-functions.md)
- [Information Functions](./information-functions.md)

### UI & Configuration
- [Settings Reference](./settings.md)
- [UI Configuration](./ui-configuration.md)

### Differences
- [Differences Between Codcel and Excel](./differences.md)

### Performance & Large Data
- [Big Data](./big-data.md)
- [One Billion Row Challenge](./one-billion-row-challenge.md)

### Troubleshooting
- [Error and Warning Codes](./error-codes.md)

### Architecture
- [Architecture Overview](./architecture.md)