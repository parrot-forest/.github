<p align="center">
  <img src="./assets/banner.jpg" alt="Parrot Forest Banner" width="100%" />
</p>

<h1 align="center">Parrot Forest</h1>

<p align="center">
  <strong>Actor Runtime · Agent Task Graph · Finite State Machine · Polyglot R6RS Scheme</strong>
</p>

<p align="center">
  <a href="https://github.com/parrot-forest/parrot"><img src="https://img.shields.io/badge/Actor-Rust-orange?style=flat-square" alt="Parrot Actor" /></a>
  <a href="https://github.com/parrot-forest/merak"><img src="https://img.shields.io/badge/Agent_Graph-Java_17+-blue?style=flat-square" alt="Merak" /></a>
  <a href="https://github.com/parrot-forest/merak-fsm"><img src="https://img.shields.io/badge/FSM-Java_17+-007396?style=flat-square" alt="Merak FSM" /></a>
  <a href="https://github.com/parrot-forest/parrot-scheme-jvm"><img src="https://img.shields.io/badge/Scheme-JVM_%2F_Rust-2ea44f?style=flat-square" alt="Parrot Scheme" /></a>
  <img src="https://img.shields.io/badge/License-Apache--2.0_%2F_AGPL--3.0-lightgrey?style=flat-square" alt="License" />
</p>

<p align="center">
  <strong>English</strong> · <a href="https://github.com/parrot-forest/.github/blob/main/profile/README.zh-CN.md">简体中文</a>
</p>

---

## Overview

**Parrot Forest** is an open-source ecosystem built around **Actor concurrency**, **task-graph & Agent orchestration**, **deterministic finite state machines**, and **embeddable R6RS Scheme runtimes**.

We focus on connecting **Rust**, the **JVM**, and polyglot runtimes (Python, Erlang, TypeScript) with explicit, verifiable engineering boundaries. Each project works as a standalone library or runtime, and together they compose into a durable, observable, and hot-configurable foundation for distributed agents and workflow systems.

## Ecosystem Architecture

```mermaid
flowchart TB
    subgraph Lang["Homoiconic Language & Computable DSL Layer"]
        SJ["parrot-scheme-jvm<br/>JVM R6RS Scheme · Virtual-Thread Actors · Security Sandbox"]
        SR["parrot-scheme-rust<br/>Rust R6RS Scheme · no_std + alloc · Slicing VM"]
    end

    subgraph Orch["Task Graph · Agent · State Machine Layer"]
        MK["merak<br/>ActorAgentGraph · Runtime Graph Evolution · Durable Multi-Agent · Cluster SPI"]
        FSM["merak-fsm<br/>Typed Sync FSM · Event Deduplication · Spring / Scheme / Parrot Adapters"]
    end

    subgraph Base["Actor Runtime & Polyglot Federation Foundation"]
        PR["parrot<br/>Rust Dual-Engine Actors (Actix / Thread) · Wire Protocol · CloudProxy · Gateways"]
    end

    SJ <--> MK
    SJ <--> FSM
    SJ <--> PR
    SR <--> PR
    MK <--> FSM
    MK <--> PR
    FSM <--> PR
```

## Core Repositories

| Repository | Language | License | Scope & Highlights |
| :--- | :---: | :---: | :--- |
| [**parrot**](https://github.com/parrot-forest/parrot) | Rust | `AGPL-3.0` | **Rust Actor framework & polyglot federation base.** Unified API with Actix and Thread engines (typed actors, non-`Send` local actors, supervision & Root Cohort recovery), TCP/QUIC/mTLS wire protocol, CloudProxy durable delivery, and interop gateways for JVM/Scala, Erlang, Python/Ray, C ABI, and TypeScript. |
| [**merak**](https://github.com/parrot-forest/merak) | Java 17+ | `Apache-2.0` | **Actor-based task graph & Agent execution engine (`MerakEngine`).** Supports code, JSON, and Scheme DSL graph authoring, branching/joins, bounded `FanOut` & `Loop`, runtime dynamic graph evolution (`GraphDocument` / `GraphPatch`), JDBC crash recovery, governed multi-Agent teams with tool approval & budgets, and pluggable Parrot / Akka cluster modes. |
| [**merak-fsm**](https://github.com/parrot-forest/merak-fsm) | Java 17+ | `Apache-2.0` | **In-process, strongly typed synchronous FSM library.** Enum-based flat state graphs, condition/event routing, bounded `AUTO` transitions, idempotent event deduplication, versioned snapshots, optional Spring Boot integration, plus Scheme guards/actions and a Parrot Wire 1.0 component (`/user/merak-fsm`). |
| [**parrot-scheme-jvm**](https://github.com/parrot-forest/parrot-scheme-jvm) | Java 11+ | `Apache-2.0` | **Standalone JVM R6RS Scheme interpreter & bidirectional Akka/Parrot Actor runtime.** Supports JDK 21 virtual-thread Scheme Actors, Java↔Scheme bidirectional interop, bytecode-allowlist security sandboxing (`EngineSecurityPolicy`), `+datum` protocol, and zero-Java `parrot-scheme-actor` CLI. |
| [**parrot-scheme-rust**](https://github.com/parrot-forest/parrot-scheme-rust) | Rust | `Apache-2.0` | **Native & embedded Rust R6RS Scheme bytecode VM.** Continuously differential-tested against `parrot-scheme-jvm`, featuring a `no_std + alloc` core, tracing GC, cooperative instruction slicing (`run_slice`), cancellation & resource limits, Fibers / async suspension, and a Parrot Actor adapter. |

## Design Principles

- **Dual-Host Interop with Share-Nothing Isolation**: Both Java and Scheme can serve as either the host control plane or embedded execution logic. Embedded Scheme code runs in isolated sub-VMs under bytecode allowlists and instruction budgets, keeping host credentials inside host closures.
- **Explicit Contracts & Resource Boundaries**: Timeouts, retries, admission limits, memory/instruction quotas, cancellation, and durable checkpoints are governed by explicit contracts and verified with real crash/differential tests rather than implicit assumptions.
- **Homoiconic Configuration & Governed Evolution**: One unified runtime handles typed code, strict JSON Schema, and L0 `.sexp` / L1 `.ss` computable Scheme DSLs, alongside approval-gated, auditable runtime graph evolution.
- **Polyglot Federation Across Environments**: Parrot Wire (`JSON` / `+datum`) bridges Rust, JVM, Python, Erlang, and TypeScript, while Parrot Scheme spans cloud-scale JVM virtual threads down to native and `no_std` Rust targets.

## Where to Start

| Goal | Recommended Project |
| :--- | :--- |
| Build Rust Actor systems or a cross-language (Rust / JVM / Python / Erlang / TS) Actor mesh | [**parrot**](https://github.com/parrot-forest/parrot) |
| Orchestrate reliable DAGs, dynamic graphs, or durable multi-Agent teams on Java 17+ | [**merak**](https://github.com/parrot-forest/merak) |
| Embed strongly typed, auditable, idempotent business state machines in JVM / Spring apps | [**merak-fsm**](https://github.com/parrot-forest/merak-fsm) |
| Embed sandboxed R6RS Scheme rules, computable config DSLs, or Scheme Actors on the JVM | [**parrot-scheme-jvm**](https://github.com/parrot-forest/parrot-scheme-jvm) |
| Embed a sliceable, resource-bounded R6RS Scheme VM in native or embedded Rust | [**parrot-scheme-rust**](https://github.com/parrot-forest/parrot-scheme-rust) |

## Licensing & Contributing

- **Licenses**: `merak`, `merak-fsm`, `parrot-scheme-jvm`, and `parrot-scheme-rust` are licensed under **Apache-2.0**; `parrot` is licensed under **AGPL-3.0-only**. Please refer to each repository's `LICENSE` file for full terms.
- **Contributing**: Issues and Pull Requests are welcome in each repository. For bug reports and fixes, please include a minimal reproducible case and observable validation results.
- **Contact**: Open an issue in the relevant repository or reach us at `zshuo336@gmail.com`.
