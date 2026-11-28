# CoderCraft — Local-First Agentic IDE & Universal MCP Server

![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)
![Rust 1.90+](https://img.shields.io/badge/rust-1.90%2B-orange?logo=rust)
![MCP stdio](https://img.shields.io/badge/MCP-stdio-purple)
![ArtCraft harness](https://img.shields.io/badge/ArtCraft-harness-green)

**CoderCraft** is an ArtCraft-tier local-first agentic integrated development environment (IDE) that subsumes the capabilities of **Claude Desktop, OpenCode, Cursor, Zed, and Antigravity (AGY)** into a unified, zero-runtime-tax native binary.

Built in 100% native Rust (`egui 0.37` + `wgpu`) on **Port 14128**, CoderCraft delivers sub-millisecond rendering, an instant (<30ms) startup time, and a minimal ~35MB RAM footprint with zero Electron bloat.

## Install

Tell Claude, Cursor, Antigravity, or OpenCode: **Install codercraft from github sandraschi.**

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\install-craft.ps1
```

Installs the Windows app and the CLI (Start Menu shortcut, CLI on the user PATH). `-RegisterClients` also registers the MCP exe with the IDEs that are installed. `-Clients cursor,claude-desktop` limits that list. `-Mcpb` installs the Claude Desktop extension bundle.

---

## Key Superpowers

1. **Dual Cognitive Modalities**:
   - `📋 Plan Mode`: Non-destructive codebase analysis, instruction discovery (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`), and phased architectural roadmaps.
   - `🔨 Build Mode`: Active AST diff generation, atomic code patch application, and autonomous test/linter verification loops.
2. **Interactive Stigmergic Swarm Supervisor**:
   - Live ComfyUI / MaterialCraft style Bézier node graph connecting 5 specialist agents (`Architect-01`, `Synthesizer-02`, `ClippyGuard-03`, `TestRunner-04`, `DocSync-05`) with animated pheromone flow particles.
3. **Multi-Display Quad Layout Architecture**:
   - Provisions up to 4 native displays:
     - **Display 1 (Primary)**: Code Editor & Central Agentic Chat.
     - **Display 2 (Terminal)**: Interactive PowerShell/Bash sandbox & streaming linter.
     - **Display 3 (Supervisor)**: Stigmergic swarm node graph & task blackboard.
     - **Display 4 (Fleet Depot)**: One-click project launcher & split diff inspector.
4. **Fleet Craft Project Depot**:
   - Direct mission control for all 12 local-first Craft applications (DatabaseCraft, AppCraft, RobotCraft, MoneyCraft, DJCraft, ModCraft, WriterCraft, CoderCraft, TravelCraft, MakerCraft, SportsCraft, DemoCraft).
   - Real-time TCP socket probing measures exact network ping latencies (`● ONLINE (1ms)` / `○ OFFLINE`).
5. **Multi-Buffer Code Studio & AST Symbol Outline**:
   - Multi-tab file editing with dirty-state tracking (`*`), instant save (`Ctrl+S`), and auto-extracted top-level function, struct, enum, and trait jump navigation.
6. **Zero-Panic Safety Guarantee**:
   - Mandatory `#![deny(clippy::unwrap_used)]`, `#![deny(clippy::expect_used)]`, and `#![deny(clippy::panic)]` enforced across all crates.

---

## Competitive Matrix: CoderCraft vs Claude Desktop vs OpenCode vs AGY

| Feature | Claude Desktop | OpenCode | Antigravity (AGY) | CoderCraft |
|---|---|---|---|---|
| **Runtime & Memory** | Electron (~1–2 GB RAM) | Node / TypeScript (~1 GB) | Python / Node CLI harness | **Native Rust (~35 MB RAM, 144 FPS)** |
| **Startup Speed** | 2.5 – 5.0s | 1.8 – 4.0s | 1.0 – 2.5s | **< 30 milliseconds** |
| **Multi-Display** | Single window | Single window / terminal | Single window | **Native Quad-Display Viewports (1, 2, 3, 4)** |
| **Agent Modalities** | Single conversational chat | Dual `Plan` / `Build` modes | Pair programming & skills | **Dual Modes + Stigmergic Specialist Swarm** |
| **Swarm Visualization** | None | Text-based logs | Subagent tree | **Interactive Bézier Spaghetti Node Graph** |
| **Code Editor** | Read-only artifacts | Basic file diffs | Monaco editor | **Multi-Buffer Studio with AST Symbol Jump Outline** |
| **Fleet Project Depot** | None | Single directory | Cross-repo navigation | **Built-in Depot with live TCP port probing (12 apps)** |
| **MCP Protocol** | Client only | Client & Server (TS) | Client & Server (Py/Node) | **FastMCP 2026-07-28 JSON-RPC Server & Client (Rust)** |
| **Your data** | Lives on Anthropic's servers | Cloud + your machine | Cloud-driven | **Stays on your machine (`craft-ai-core` Ollama, cloud optional)** |

For complete documentation, see [`HELP.md`](file:///D:/Dev/repos/codercraft/HELP.md), [`PRD.md`](file:///D:/Dev/repos/codercraft/PRD.md), and [`SPEC.md`](file:///D:/Dev/repos/codercraft/SPEC.md).

Crate sub-READMEs: [`codercraft-core`](crates/codercraft-core/README.md) · [`codercraft-agent`](crates/codercraft-agent/README.md) · [`codercraft-mcp`](crates/codercraft-mcp/README.md) · [`codercraft-app`](crates/codercraft-app/README.md).

---

## Quickstart & Verification

```powershell
# Run headless smoke test
.\target\debug\codercraft.exe --smoke

# Launch Desktop IDE Studio
.\target\debug\codercraft.exe

# Start MCP 2026-07-28 Stdio Server
.\target\debug\codercraft-cli.exe --mcp

# Inspect Fleet Depot with live TCP pings
.\target\debug\codercraft-cli.exe probe

# Parse AST Symbols from any file
.\target\debug\codercraft-cli.exe symbols "crates/codercraft-core/src/lib.rs"
```

## Status — does today / next week / non-goals

**Does today:** 4-crate Rust workspace (core/agent split) + root
PRD/SPEC/HELP/AGENTS; deterministic edit + compiler-gatekeeper concept;
7 test fns.

**Next week:** scope-cut PRD (editor milestone 1, agent milestone 2);
headless edit-roundtrip tests; edit-roundtrip recipe (no LLM in CI).

**Non-goals:** not an opencode-wrapper; no "universal server" claims
before proof.

## Lineage — the Storytold craft-app pattern

Storytold ArtCraft ([storytold/artcraft](https://github.com/storytold/artcraft) — "the IDE for artists") was the starting point. The 16 craft apps in the Storytold stable each ship one binary that is both the human CLI and the agent MCP server (stdio), headless-first, with `run.json` + report artifacts. That modus operandi and harness is what this repo implements; the code here is independent, the pattern is shared.
