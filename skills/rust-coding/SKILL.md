---
name: rust-coding
description: Organize Rust types, traits, and impl blocks across files and manage visibility and re-exports. Use with coding-guidelines for all Rust work (.rs files).
---

# Rust style

Keep the public API stable as you split the project's Rust code into files.
Load `coding-guidelines` too. These Rust rules take precedence over the
general guide, and the project's `CLAUDE.md` or memory takes precedence
over both.

## How to split a module

- Keep a type and its inherent methods together. Give each trait, group
  of related impls, macro, or free function its own file too. Name the
  file after what it defines, as in `book_id.rs`, `machine_column.rs`,
  or `entity_macro.rs`. `book/book.rs` is fine.
- A trait and its impls live apart. The trait has its own file, and the
  impls are grouped by what they map, one group per file: `column.rs` (the
  trait), `machine_column.rs` (`i64`, `i32`, `bool`, `String`),
  `nullable_column.rs` (`Option`), `gc_column.rs` (`GcRef`). A new case is
  a new file.
- A type with several concerns spreads its methods over files by concern,
  one `impl` block each: `db.rs` (the struct and its construction),
  `identity_map.rs`, `tables.rs`, `load.rs`, `upsert.rs`. The parent's
  module doc says where each part lives.

## Modules

- `mod.rs` holds the module doc, the `mod` declarations and the re-exports,
  nothing else. The module doc lists each submodule with one line on what
  it holds.
- Submodules are private, and their public items are re-exported flat from
  `mod.rs` with `pub use`, so splitting a file changes no caller's path.

## Visibility

- The internals of a public type are `pub(super)`, Rust's form of
  package-private.
- Items inside a private submodule are plain `pub`: the private module
  already bounds them, and it saves writing `pub(in crate::x)` on every
  field.
