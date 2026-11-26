# `codercraft-core` (L1 Code Studio & Fleet Core)

Pure-Rust, UI-agnostic core engine for **CoderCraft**: multi-buffer workspace management, AST symbol extraction (`symbols`), instruction discovery (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`), deterministic edit/diff primitives, and Fleet Craft Depot live TCP port probing.

Compiles under strict workspace denies for `unwrap_used`, `expect_used`, and `panic`.
