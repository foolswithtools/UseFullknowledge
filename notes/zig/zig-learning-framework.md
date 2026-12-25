---
title: "Zig Programming Language — Learning Framework"
type: knowledge
tags: [zig, programming-languages, systems-programming, comptime, memory-management]
author: loup
date: 2026-12-25
---

# Zig Programming Language — Learning Framework

## Summary

Comprehensive research on the Zig programming language covering all core topics: philosophy, memory management, comptime, error handling, C interop, build system, ecosystem. Zig is a modern C replacement with genuinely novel contributions: comptime (one language for runtime + compile-time), explicit allocator model (no hidden allocations), and world-class C interop via @cImport.

## Key Learnings

### 1. Language Philosophy
- Goal: replace C as the primary systems language (not competing with Rust/Go)
- No hidden control flow, no hidden allocations, no preprocessor/macros
- Comptime replaces all metaprogramming with normal Zig code at compile time
- Single binary toolchain: compiler + linker + build system + cross-compiler + C compiler

### 2. Memory Management
- Explicit, manual, no GC, no borrow checker — allocator passed as parameter to every allocating function
- Built-in allocators: GeneralPurpose, Arena, FixedBuffer, page, pool
- vs Rust: no ownership model, less safe, more explicit control, choose allocator strategy per use case

### 3. Comptime (Novel Contribution)
- Normal Zig code that runs at compile time — no separate syntax, no macros, no templates
- Call any function, manipulate types as values, generate code, do reflection
- Eliminates the two-language problem (runtime language = metaprogramming language)
- vs C++ templates: no separate mini-language; vs Rust macros: no separate programs

### 4. Error Handling
- Error sets (similar to enums) with `try` propagation and `catch` handling
- `!T` = error union type, `?T` = optional type
- No hidden control flow (no exceptions, no stack unwinding)
- vs Rust Result: less extensible but zero-allocation, fits C universe

### 5. C Interop (Killer Feature)
- @cImport parses C header files directly — no bindings needed
- `zig cc hello.c` — Zig as drop-in C compiler (embeds Clang)
- Many projects use Zig just as portable gcc/clang replacement

### 6. Build System
- `zig build` — single command builds project
- build.zig = build config (like build.rs), build.zig.zon = package manifest (like Cargo.toml)
- Cross-compilation is zero-setup: bundles LLVM + Clang + libc + sysroots
- `zig build-exe main.zig -target x86_64-windows-gnu` — no separate toolchain needed

### 7. Ecosystem
- Major projects: Bun (JS runtime), Ghostty (terminal), TigerBeetle (distributed DB)
- Package manager: Zon (since v0.11). Less mature than cargo
- Maturity: pre-1.0 (v0.17.1), async I/O still evolving (std.Io landed late2025)
- Small ecosystem, documentation gaps, no traits/interfaces
- Strong for: CLI tools, embedded, C/C++ maintenance, cross-compilation

## Learning Priority Order
1. Philosophy + syntax → 2. Memory (allocators) → 3. Comptime → 4. Error handling → 5. C interop → 6. Build system → 7. Ecosystem

## Provenance
- ziglang.org (official site)
- Nicholas Clooney blog (2026): comprehensive Zig overview
- Michi Lohr blog (2026): Rust developer's perspective after programming in Zig
