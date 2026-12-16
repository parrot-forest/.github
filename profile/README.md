<p align="center">
  <img src="./assets/banner.jpg" alt="Parrot Forest Banner" width="100%" />
</p>

<h1 align="center">Parrot Forest</h1>

<p align="center">
  <strong>Actor Runtime · Agent Task Graph · Finite State Machine · Polyglot R6RS Scheme</strong><br/>
  Actor 运行时 · Agent 任务图 · 有限状态机 · 跨平台 R6RS Scheme
</p>

<p align="center">
  <a href="https://github.com/parrot-forest/parrot"><img src="https://img.shields.io/badge/Actor-Rust-orange?style=flat-square" alt="Parrot Actor" /></a>
  <a href="https://github.com/parrot-forest/merak"><img src="https://img.shields.io/badge/Agent_Graph-Java_17+-blue?style=flat-square" alt="Merak" /></a>
  <a href="https://github.com/parrot-forest/merak-fsm"><img src="https://img.shields.io/badge/FSM-Java_17+-007396?style=flat-square" alt="Merak FSM" /></a>
  <a href="https://github.com/parrot-forest/parrot-scheme-jvm"><img src="https://img.shields.io/badge/Scheme-JVM_%2F_Rust-2ea44f?style=flat-square" alt="Parrot Scheme" /></a>
  <img src="https://img.shields.io/badge/License-Apache--2.0_%2F_AGPL--3.0-lightgrey?style=flat-square" alt="License" />
</p>

<p align="center">
  <a href="#english"><strong>English</strong></a> · <a href="#简体中文"><strong>简体中文</strong></a>
</p>

---

## English

### Overview

**Parrot Forest** is an open-source ecosystem built around **Actor concurrency**, **task-graph & Agent orchestration**, **deterministic finite state machines**, and **embeddable R6RS Scheme runtimes**.

We focus on connecting **Rust**, the **JVM**, and polyglot runtimes (Python, Erlang, TypeScript) with explicit, verifiable engineering boundaries. Each project works as a standalone library or runtime, and together they compose into a durable, observable, and hot-configurable foundation for distributed agents and workflow systems.

### Ecosystem Architecture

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

### Core Repositories

| Repository | Language | License | Scope & Highlights |
| :--- | :---: | :---: | :--- |
| [**parrot**](https://github.com/parrot-forest/parrot) | Rust | `AGPL-3.0` | **Rust Actor framework & polyglot federation base.** Unified API with Actix and Thread engines (typed actors, non-`Send` local actors, supervision & Root Cohort recovery), TCP/QUIC/mTLS wire protocol, CloudProxy durable delivery, and interop gateways for JVM/Scala, Erlang, Python/Ray, C ABI, and TypeScript. |
| [**merak**](https://github.com/parrot-forest/merak) | Java 17+ | `Apache-2.0` | **Actor-based task graph & Agent execution engine (`MerakEngine`).** Supports code, JSON, and Scheme DSL graph authoring, branching/joins, bounded `FanOut` & `Loop`, runtime dynamic graph evolution (`GraphDocument` / `GraphPatch`), JDBC crash recovery, governed multi-Agent teams with tool approval & budgets, and pluggable Parrot / Akka cluster modes. |
| [**merak-fsm**](https://github.com/parrot-forest/merak-fsm) | Java 17+ | `Apache-2.0` | **In-process, strongly typed synchronous FSM library.** Enum-based flat state graphs, condition/event routing, bounded `AUTO` transitions, idempotent event deduplication, versioned snapshots, optional Spring Boot integration, plus Scheme guards/actions and a Parrot Wire 1.0 component (`/user/merak-fsm`). |
| [**parrot-scheme-jvm**](https://github.com/parrot-forest/parrot-scheme-jvm) | Java 11+ | `Apache-2.0` | **Standalone JVM R6RS Scheme interpreter & bidirectional Akka/Parrot Actor runtime.** Supports JDK 21 virtual-thread Scheme Actors, Java↔Scheme bidirectional interop, bytecode-allowlist security sandboxing (`EngineSecurityPolicy`), `+datum` protocol, and zero-Java `parrot-scheme-actor` CLI. |
| [**parrot-scheme-rust**](https://github.com/parrot-forest/parrot-scheme-rust) | Rust | `Apache-2.0` | **Native & embedded Rust R6RS Scheme bytecode VM.** Continuously differential-tested against `parrot-scheme-jvm`, featuring a `no_std + alloc` core, tracing GC, cooperative instruction slicing (`run_slice`), cancellation & resource limits, Fibers / async suspension, and a Parrot Actor adapter. |

### Design Principles

- **Dual-Host Interop with Share-Nothing Isolation**: Both Java and Scheme can serve as either the host control plane or embedded execution logic. Embedded Scheme code runs in isolated sub-VMs under bytecode allowlists and instruction budgets, keeping host credentials inside host closures.
- **Explicit Contracts & Resource Boundaries**: Timeouts, retries, admission limits, memory/instruction quotas, cancellation, and durable checkpoints are governed by explicit contracts and verified with real crash/differential tests rather than implicit assumptions.
- **Homoiconic Configuration & Governed Evolution**: One unified runtime handles typed code, strict JSON Schema, and L0 `.sexp` / L1 `.ss` computable Scheme DSLs, alongside approval-gated, auditable runtime graph evolution.
- **Polyglot Federation Across Environments**: Parrot Wire (`JSON` / `+datum`) bridges Rust, JVM, Python, Erlang, and TypeScript, while Parrot Scheme spans cloud-scale JVM virtual threads down to native and `no_std` Rust targets.

### Where to Start

| Goal | Recommended Project |
| :--- | :--- |
| Build Rust Actor systems or a cross-language (Rust / JVM / Python / Erlang / TS) Actor mesh | [**parrot**](https://github.com/parrot-forest/parrot) |
| Orchestrate reliable DAGs, dynamic graphs, or durable multi-Agent teams on Java 17+ | [**merak**](https://github.com/parrot-forest/merak) |
| Embed strongly typed, auditable, idempotent business state machines in JVM / Spring apps | [**merak-fsm**](https://github.com/parrot-forest/merak-fsm) |
| Embed sandboxed R6RS Scheme rules, computable config DSLs, or Scheme Actors on the JVM | [**parrot-scheme-jvm**](https://github.com/parrot-forest/parrot-scheme-jvm) |
| Embed a sliceable, resource-bounded R6RS Scheme VM in native or embedded Rust | [**parrot-scheme-rust**](https://github.com/parrot-forest/parrot-scheme-rust) |

### Licensing & Contributing

- **Licenses**: `merak`, `merak-fsm`, `parrot-scheme-jvm`, and `parrot-scheme-rust` are licensed under **Apache-2.0**; `parrot` is licensed under **AGPL-3.0-only**. Please refer to each repository's `LICENSE` file for full terms.
- **Contributing**: Issues and Pull Requests are welcome in each repository. For bug reports and fixes, please include a minimal reproducible case and observable validation results.
- **Contact**: Open an issue in the relevant repository or reach us at `zshuo336@gmail.com`.

---

## 简体中文

### 组织简介

**Parrot Forest** 是一个围绕 **Actor 并发模型**、**任务图与 Agent 编排**、**确定性有限状态机** 以及 **可嵌入 R6RS Scheme 语言运行时** 构建的开源技术生态。

我们致力于用清晰、可验证的工程边界连接 **Rust**、**JVM** 以及多语言异构运行时（Python / Erlang / TypeScript）：每个仓库既可作为独立库或运行时单独使用，也可以组合成可持久化、可观测、可热更新的分布式智能体与业务编排底座。

### 生态全景架构

```mermaid
flowchart TB
    subgraph Lang["同像性语言与可计算 DSL 层"]
        SJ["parrot-scheme-jvm<br/>JVM R6RS Scheme · 虚拟线程 Actor · 安全沙箱"]
        SR["parrot-scheme-rust<br/>Rust R6RS Scheme · no_std + alloc · 分片 VM"]
    end

    subgraph Orch["任务图 · Agent · 状态机编排层"]
        MK["merak<br/>ActorAgentGraph · 运行期动态图 · 持久多 Agent 团队 · 集群 SPI"]
        FSM["merak-fsm<br/>强类型同步有限状态机 · 幂等去重 · Spring / Scheme / Parrot 集成"]
    end

    subgraph Base["Actor 运行时与多语言联邦底座"]
        PR["parrot<br/>Rust 双引擎 Actor (Actix / Thread) · Wire 协议 · CloudProxy · 多语言网关"]
    end

    SJ <--> MK
    SJ <--> FSM
    SJ <--> PR
    SR <--> PR
    MK <--> FSM
    MK <--> PR
    FSM <--> PR
```

### 核心仓库

| 仓库 | 语言 | 许可证 | 定位与核心能力 |
| :--- | :---: | :---: | :--- |
| [**parrot**](https://github.com/parrot-forest/parrot) | Rust | `AGPL-3.0` | **Rust Actor 框架与多语言联邦底座**。提供统一 API、Actix / Thread 双引擎（静态类型 Actor、Local 非 `Send` Actor、监督与 Root Cohort 恢复）、TCP/QUIC/mTLS 远程协议、CloudProxy 持久投递，以及面向 JVM/Scala、Erlang、Python/Ray、C ABI、TypeScript 的互操作网关。 |
| [**merak**](https://github.com/parrot-forest/merak) | Java 17+ | `Apache-2.0` | **基于 Actor 的任务图与 Agent 执行引擎（`MerakEngine`）**。支持代码 / JSON / Scheme DSL 构图、分支汇合、`FanOut` / `Loop`、运行期动态图演进（`GraphDocument` / `GraphPatch`）、JDBC 崩溃恢复、受控多 Agent 团队与工具审批，以及 Parrot / Akka 可插拔集群模式。 |
| [**merak-fsm**](https://github.com/parrot-forest/merak-fsm) | Java 17+ | `Apache-2.0` | **应用内强类型同步有限状态机库**。支持枚举状态图、条件/事件路由、有界 `AUTO` 推进、事件幂等去重、乐观锁快照与可选 Spring Boot 集成，并内置 Scheme 守卫/动作与 Parrot Wire 1.0 联邦组件（`/user/merak-fsm`）。 |
| [**parrot-scheme-jvm**](https://github.com/parrot-forest/parrot-scheme-jvm) | Java 11+ | `Apache-2.0` | **JVM 端独立 R6RS Scheme 解释器与双向 Akka/Parrot Actor 运行时**。支持 JDK 21 虚拟线程高并发 Scheme Actor、Java↔Scheme 双向互调、字节码白名单安全沙箱（`EngineSecurityPolicy`）、`+datum` 协议与零 Java 启动的 `parrot-scheme-actor` CLI。 |
| [**parrot-scheme-rust**](https://github.com/parrot-forest/parrot-scheme-rust) | Rust | `Apache-2.0` | **面向原生与嵌入式设备的 Rust R6RS Scheme 字节码 VM**。与 `parrot-scheme-jvm` 持续差分对齐，支持 `no_std + alloc` 核心、追踪式 GC、协作式指令分片（`run_slice`）、取消与资源限额、Fiber 异步挂起及 Parrot Actor 适配。 |

### 设计原则

- **双宿主协同，Share-Nothing 隔离**：Java 与 Scheme 均可同时充当控制面宿主或内部执行逻辑；所有内嵌 Scheme 逻辑运行在独立子 VM、字节码白名单与指令预算之内，业务凭证始终留在宿主闭包中。
- **显式契约与资源边界**：超时、重试、并发准入、内存/指令配额、取消与持久化检查点均以显式合同约束，并以真实强杀与差分验证留证，不隐式吞错。
- **同像性配置与受控动态演进**：同一运行时统一支持强类型代码、严格 JSON Schema 与 L0 `.sexp` / L1 `.ss` 可计算 Scheme DSL，并支持带授权审批与审计快照的运行期图演进。
- **跨运行时统一互操作**：借助 Parrot Wire 协议（`JSON` / `+datum`）打通 Rust、JVM、Python、Erlang 与 TypeScript；Scheme 运行时覆盖从云端高并发 JVM 虚拟线程到原生与 `no_std` Rust 目标。

### 快速选型

| 你的目标 | 推荐起点 |
| :--- | :--- |
| 构建 Rust Actor 系统或跨语言（Rust / JVM / Python / Erlang / TS）Actor 联邦 | [**parrot**](https://github.com/parrot-forest/parrot) |
| 在 Java 17+ 中编排高可靠 DAG 工作流、动态图或可持久化的多 Agent 团队 | [**merak**](https://github.com/parrot-forest/merak) |
| 在 JVM / Spring 应用中落地强类型、可审计、幂等的业务有限状态机 | [**merak-fsm**](https://github.com/parrot-forest/merak-fsm) |
| 在 JVM 中嵌入安全的 R6RS Scheme 规则引擎、可计算配置 DSL 或 Scheme Actor | [**parrot-scheme-jvm**](https://github.com/parrot-forest/parrot-scheme-jvm) |
| 在 Rust 原生程序或受限嵌入式环境中嵌入可分片调度的 R6RS Scheme VM | [**parrot-scheme-rust**](https://github.com/parrot-forest/parrot-scheme-rust) |

### 许可证与参与贡献

- **许可证**：`merak`、`merak-fsm`、`parrot-scheme-jvm`、`parrot-scheme-rust` 采用 **Apache-2.0** 许可；`parrot` 采用 **AGPL-3.0-only** 许可，具体条款以各仓库根目录的 `LICENSE` 文件为准。
- **参与贡献**：欢迎在对应仓库提交 Issue 与 Pull Request。提交缺陷报告或修复时，建议附带最小可复现用例与可观测的验证结果。
- **联系我们**：欢迎通过各仓库 Issue 或邮箱 `zshuo336@gmail.com` 与我们交流。
