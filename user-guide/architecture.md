<!--
SPDX-FileCopyrightText: Copyright (c) 2026 Codcel
SPDX-License-Identifier: CC-BY-4.0

This file is part of the Codcel documentation (https://codcel.io/en).
See LICENSE in the project root.
-->

# Architecture

This page explains how Codcel's components work together to transform Excel spreadsheets into production-ready software.

---

## Component Overview

Codcel consists of several components that work together:

```
+-------------------+
|  Excel Workbook   |
+-------------------+
         |
         v
+-------------------+
|    Transpiler     |  Reads formulas and VBA, resolves references, generates code
+-------------------+
         |
         v
+-------------------+     +----------------------------+
|  Generated Code   |---->|  Codcel Calculation Engine  |  (open source)
|                   |     |  Excel-compatible formulas   |
|  - Calculations   |     +----------------------------+
|  - Models         |
|  - VBA functions  |     +----------------------------+
|                   |---->|  Codcel VBA Engine          |  (open source)
|                   |     |  VBA rules for converted VBA |
|                   |     +----------------------------+
|  - Servers        |
|                   |     +----------------------------+
|  - Web Clients    |---->|  Codcel Table Engine        |  (open source)
|  - CLI / MCP      |     |  Async trait for table ops   |
+-------------------+     +----------------------------+
                                    |
                          +---------+---------+
                          |                   |
                          v                   v
                  +---------------+   +-----------------+
                  | Parquet Engine|   | PostgreSQL Engine|
                  | (read-only)   |   | (CRUD)          |
                  +---------------+   +-----------------+
```

---

## Open-Source Components

Codcel provides five open-source engine crates written in Rust, plus this documentation. The
engine crates are licensed **MIT OR Apache-2.0** -- no field-of-use restrictions, no commercial
carve-outs -- and are published on crates.io, so a generated Rust project resolves them as
ordinary dependencies without needing git access:

| Crate | Role | crates.io |
|-------|------|-----------|
| `codcel-calculation-engine` | Excel-compatible formula evaluation | [link](https://crates.io/crates/codcel-calculation-engine) |
| `codcel-vba-engine` | VBA semantics for [VBA functions converted to Rust](./vba-functions.md) | [link](https://crates.io/crates/codcel-vba-engine) |
| `codcel-table-engine` | The `CodcelTable` trait -- a backend-agnostic table interface | [link](https://crates.io/crates/codcel-table-engine) |
| `codcel-parquet-engine` | Read-only `CodcelTable` implementation over Parquet | [link](https://crates.io/crates/codcel-parquet-engine) |
| `codcel-postgresql-engine` | Full CRUD `CodcelTable` implementation over PostgreSQL | [link](https://crates.io/crates/codcel-postgresql-engine) |

Generated `Cargo.toml` files pin these engines to an **exact** version, so `cargo update` cannot
move a generated calculation underneath you. See
[Engine Versions](./cli.md#engine-versions) for how to choose a different version.

### Codcel Calculation Engine

The core formula engine that implements Excel-compatible calculations. It supports hundreds of functions across mathematical, statistical, financial, text, date/time, engineering, logical, and lookup categories.

Generated code depends on this engine at runtime. The engine handles:

- Function evaluation (497 Excel functions)
- Type conversions between numbers, text, booleans, dates, and errors
- Excel-compatible rounding and precision
- Array and matrix operations
- Iterative calculation for circular references

To see where a slow calculation spends its time, set `CODCEL_PROFILE` before running it. The engines then count per-request cache lookups and hits, fill-down cell reads and, for Parquet tables, SQL queries. Read the counts with `codcel_calculation_engine::profile::take()` and `codcel_parquet_engine::profile::take()`. `CODCEL_PROFILE_KEYS` also counts lookups and misses per cell, read with `codcel_calculation_engine::profile::take_top_keys(n)`, so a cell calculated more than once stands out. With neither variable set, the counters cost a check of a cached flag.

### Codcel VBA Engine

The runtime for [VBA functions converted to Rust](./vba-functions.md). VBA has its own rules, which differ from both Rust's and Excel's, and the converted code calls this engine for each of them:

- **Values:** a `Variant` with VBA's types, including `Integer`, `Currency`, `Date`, Empty, Null and error values
- **Operators:** VBA's type promotion, overflow and text comparison
- **Built-in functions:** [100 functions](./vba/functions.md) such as `Format`, `InStr`, `DateAdd` and `Pmt`
- **Worksheet functions:** [378 members](./vba/worksheet-functions.md) of `WorksheetFunction`, calculated by the Calculation Engine
- **Objects:** `Range`, `Worksheet`, `Scripting.Dictionary` and `Collection`
- **Errors:** VBA's run-time errors, with their numbers

Only projects whose formulas call converted VBA functions depend on it. The source is on [GitHub](https://github.com/codcel-io/codcel-vba-engine).

### Codcel Table Engine

A Rust trait (`CodcelTable`) that defines a standard interface for table operations. This trait is implemented by both the Parquet Engine and the PostgreSQL Engine, allowing generated code to work with different backends through the same interface.

The trait defines:

- **Lookup functions:** VLOOKUP, HLOOKUP, XLOOKUP, LOOKUP
- **Matching functions:** MATCH, XMATCH
- **Access functions:** INDEX, FILTER, SELECT_ALL
- **CRUD functions:** ADD_ROW, READ_ROW, UPDATE_ROW, DELETE_ROW

### Codcel Parquet Engine

The read-only `CodcelTable` implementation used for [Massive Tables](./massive-tables.md). See
[Parquet Engine](#parquet-engine) below.

### Codcel PostgreSQL Engine

The full-CRUD `CodcelTable` implementation used for [CRUD Tables](./crud-tables.md). See
[PostgreSQL Engine](#postgresql-engine) below.

### Codcel Documentation

This user guide is open source and community-improvable, licensed CC BY 4.0.

Links to these repositories are available on the [Codcel website](https://codcel.io/en).

---

## Backend Engines

### Parquet Engine

Used for [Massive Tables](./massive-tables.md) (billions of rows, read-only).

- Implements the `CodcelTable` trait
- Uses Apache DataFusion to execute SQL queries against Parquet files
- Includes query caching (5-minute TTL) and request coalescing
- Keeps tables of up to 64 MB in memory (see [In-Memory Tables](./massive-tables.md#in-memory-tables))
- Supports sharded files (data split across multiple Parquet files)

!!! note
    Correct assembly of results spanning multiple Arrow record batches -- which happens with
    sharded tables and with aggregate or `DISTINCT` queries -- requires
    `codcel-parquet-engine` **0.1.9 or later**. Earlier versions could return rows with too many
    or too few columns in those cases. Regenerate an older project, or raise the engine version,
    to pick up the fix.
- Read-only -- CRUD operations are not available

### PostgreSQL Engine

Used for [CRUD Tables](./crud-tables.md) (mutable data with create/read/update/delete).

- Implements the `CodcelTable` trait
- Uses connection pooling for efficient database access
- Supports parameterised queries for SQL injection protection
- Handles type mapping between Excel types and PostgreSQL column types

---

## Code Generation Pipeline

When you generate a project, the transpiler processes your Excel workbook in this order:

1. **Load:** Read the Excel file, extract formulas, cell values, named ranges, configuration sheets and VBA
2. **Analyse:** Build a dependency graph, detect circular references, resolve cell references
3. **Transpile:** Generate the Rust Calculation Library (always), converting the [VBA functions](./vba-functions.md) the formulas call
4. **Generate targets:** For each selected output target, apply language-specific templates to produce buildable projects

Each generated project is self-contained with its own build configuration, dependencies, and tests.

---

## Runtime Architecture

At runtime, the generated code follows one of these patterns:

### Calculation Library (embedded)

```
Your Application --> Generated Calculation Library --> Codcel Calculation Engine
```

Your application calls the generated library directly. No network involved.

In every pattern on this page, a calculation that calls converted VBA functions also uses the Codcel VBA Engine.

### REST Server + Client

```
Web Client --> HTTP --> REST Server --> Generated Calculation --> Codcel Calculation Engine
                                                             --> Codcel Table Engine --> Parquet / PostgreSQL
```

The server exposes calculations as HTTP endpoints. Clients call these endpoints with JSON payloads.

### Fullstack UI

```
Browser --> Dioxus App (server + client) --> Generated Calculation --> Codcel Calculation Engine
```

A single application serves both the UI and the calculation logic.

### MCP Server

```
AI Assistant (e.g., Claude) --> MCP Protocol --> MCP Server --> Generated Calculation --> Codcel Calculation Engine
```

AI assistants call your calculations as tools.

---

## See Also

- [Output Targets](./output-targets.md) -- detailed guide to each generated target
- [Settings Reference](./settings.md) -- configuration options
- [Excel to Code](./excel-to-code.md) -- the complete workflow