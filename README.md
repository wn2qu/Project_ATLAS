# Project ATLAS

> **An open-source, local-first, native agentic defensive investigation environment built to help a single defender understand and act on an evolving autonomous adversarial operation faster than it can change the environment.**

[![Status: Private Engineering Preview](https://img.shields.io/badge/status-private%20engineering%20preview-orange)](#current-status--transparency)
[![Runtime: Node.js 26.15+ & Code OSS](https://img.shields.io/badge/platform-Code%20OSS%20%2B%20Node.js%20%2B%20SQLite-blue)](#architecture)
[![License: Pending Open-Source Release](https://img.shields.io/badge/license-pending%20public%20release-lightgrey)](#open-source-commitment--licensing)

---

## Table of Contents

- [The Mission](#the-mission)
- [Why ATLAS Is Being Built](#why-atlas-is-being-built)
- [Core Philosophy & Design Principles](#core-philosophy--design-principles)
- [What ATLAS Can Currently Do](#what-atlas-can-currently-do)
- [What Is Not Yet Complete (Open Gates)](#what-is-not-yet-complete-open-gates)
- [Architecture](#architecture)
  - [High-Level Conceptual & Operational Architecture](#high-level-conceptual--operational-architecture)
  - [Detailed Technical & Component Architecture](#detailed-technical--component-architecture)
  - [Crash-Safe Single-Writer & Recovery Lifecycle](#crash-safe-single-writer--recovery-lifecycle)
- [Project Evolution: From Inception to Current State](#project-evolution-from-inception-to-current-state)
- [Security, Privacy & Operational Boundaries](#security-privacy--operational-boundaries)
- [Open-Source Commitment & Licensing](#open-source-commitment--licensing)

---

## The Mission

Project ATLAS is governed by a single, testable engineering requirement (**ATLAS-GS-01**):

> **ATLAS MUST enable a single operator (with appropriate access and visibility) on a defensive team to acquire, maintain, and act upon an accurate understanding of an evolving *autonomous* adversarial operation faster than that operation can materially change the environment.**

During a real intrusion, a defender under pressure needs fast, verifiable answers to four questions:

1. **What is happening now?**
2. **What has already happened?**
3. **How can I verify it?**
4. **What can I safely do next before the decision window closes?**

ATLAS is being built to answer those questions concisely, link every finding directly to inspectable original evidence, keep uncertainty and missing visibility explicit, and preserve human authority over every consequential action.

---

## Why ATLAS Is Being Built

### 1. Closing the Emerging Defensive Asymmetry

Traditional security operations rely on fragmented tools, separate technology silos, static detection rules, manual correlation, and sequential shift handoffs. Meanwhile, AI-assisted and autonomous offensive operations can increasingly execute in parallel, maintain persistent context, and adapt faster than manual investigation workflows can follow.

An organization can deploy strong endpoint, cloud, identity, and network telemetry and still fail to understand a coordinated incident spanning all of them simultaneously. That failure is not solely a detection-rule gap — it is a gap in **investigative capacity, cross-domain reasoning, visibility, and coordination speed**.

### 2. A Conversation Is Not an Investigation

General-purpose AI chat sessions and ad-hoc coding assistants break down during real incident response:

- Context resets lose hypotheses, rejected explanations, and why a decision was made.
- Separate analysts working on the same incident cannot share durable, auditable investigative state.
- Retrying after a timeout or crash risks duplicate queries, broken rate limits, or unintended repeat actions.
- Forwarded copies of a single alert look like independent corroboration.
- A query returning zero results during a telemetry outage can easily be mistaken for an all-clear.

### 3. Build the Machinery, Not Just Yesterday's Answers

Indicators of compromise (IOCs), static signatures, and threat reports describe what has *already* been observed. Adversarial infrastructure and tooling constantly change.

ATLAS is **not** intended to be:
- Another static IOC feed or rule pack
- Another generic cybersecurity chatbot
- Another vulnerability dashboard or rigid SOAR playbook runner
- Another vendor-locked security platform

Instead, ATLAS focuses on the enduring machinery of investigation itself: **evidence discovery, preservation, cross-domain correlation, competing-hypothesis testing, visibility-gap recognition, and evidence-backed decision support**.

### 4. Real Human Consequences

Behind compromised accounts, disrupted infrastructure, and stolen data are real people — their livelihoods, healthcare, privacy, and essential public services. ATLAS is motivated by reducing that harm through honest, rigorous, open-source defensive engineering rather than commercial hype.

---

## Core Philosophy & Design Principles

### Foundational Cognitive Doctrine & Additive Intelligence

ATLAS treats **forensic reasoning** as a first-class architectural discipline rather than an optional prompt template. Its behavioral design integrates scientific methodology, digital forensic science (Locard's Exchange Principle, timeline reconstruction, chain of custody), Analysis of Competing Hypotheses (ACH), adversarial awareness, and frameworks such as MITRE ATT&CK, MITRE ATLAS, MITRE D3FEND, and NIST guidance.

Crucially, ATLAS follows **Additive Intelligence**: defensive specialization must never strip away general-purpose engineering capability. Because ATLAS is built as a standalone **Code OSS** desktop environment, defenders keep full normal IDE editing, debugging, scripting, and tool-building capabilities alongside native investigative tools — enabling analysts to build and validate new analytical instruments mid-investigation when facing unfamiliar threats.

### Plain English Teaches Judgment; Deterministic Software Enforces Authority

Natural-language guidance guides how agents plan, challenge assumptions, and test rival explanations. Deterministic application code enforces everything that must never fail even if a model hallucinates or misbehaves:

- **Authorization & Scope Enforcement**: Permissions, case boundaries, and grants are revalidated in code immediately before every disclosure or effect.
- **Untrusted Evidence Handling**: Externally acquired logs, files, emails, and embedded instructions are strictly treated as untrusted data — never executable directives.
- **Separation of Three Distinct Facts**: ATLAS tracks **job completion**, **evidence coverage**, and **decision readiness** independently. A finished search covering only 8 of 15 minutes reports *"zero matches in the covered window; 7 minutes remain unverified."*
- **No Echo Corroboration**: Multiple forwarded copies of one upstream event are traced to their common origin and counted once.
- **Crash-Safe, Non-Replaying Recovery**: Reopening a case, switching views, or reattaching to a running job is strictly observation-only and never silently dispatches, retries, or approves work. Uncertain submissions stay visibly quarantined until reconciled against an authoritative receipt.

### Human-Directed, Machine-Scale Orchestration

Unlike traditional node editors that force operators to design a rigid graph before anything can run, ATLAS is designed around **live investigative composition**: launch independent investigative workflows first, inspect their progress and findings, and visually organize or connect them on the **Live Investigation Canvas** as the incident unfolds — while keeping full keyboard-accessible, linear alternatives available even when the Canvas is closed.

---

## What ATLAS Can Currently Do

> ### Current Status & Transparency
>
> **ATLAS is currently in active private engineering preview** (standalone **ATLAS Desktop 0.1.7** private preview over the **0.3.1** local investigation core). It is **not** yet production-ready, publicly licensed, or validated on live incidents or real external security platforms.
>
> All current verification uses **fictional scenarios, disposable local profiles, and controlled loopback fixtures** on Windows x64 with Node.js 26.15+ and built-in SQLite.

Within that controlled local scope, ATLAS already implements a substantial, working end-to-end architecture:

### 1. Zero-Setup, Local-First Investigation Engine (`src/` & CLI)

ATLAS runs immediately with **no workspace folder, no cloud account, no external case platform, and no LLM API key required**:

- **Structured Evidence Intake (`atlas.events/1`)**: Ingests local JSON event exports with explicit time windows, covered intervals, field mappings, upstream lineage IDs, deadlines, and restriction flags — keeping raw originals immutable and separate from normalized views.
- **Built-in Fictional Verification Exercises (Cases 104–107)**: Supports deterministic replay, interruption, resumption, and point-in-time inspection (`--as-of`) across scenarios testing partial coverage ("can the next shift trust a zero?"), competing deadlines, field-mapping invalidation, and unlinked environment-wide activity.
- **Hash-Chained SQLite Case Storage (Schema 4)**: Single-writer immediate SQLite transactions store case revisions, facts, delivery receipts, pending reservations, command dispositions, exchange receipts, relationship versions, and execution history with monotonic sequence numbers.
- **Correction & Revocation Cascades**: Withdrawing or correcting an identity/field mapping immediately holds dependent decisions, removes revoked visibility across active views, drafts, previews, and tooltips, preserves unaffected work, and retains still-authorized historical cuts as labeled superseded revisions.

### 2. Standalone Code OSS Investigation Workspace (`desktop/`)

ATLAS ships as an independently branded **Code OSS** desktop application with an ATLAS-owned built-in extension (46 contributed commands, 18 configuration settings, and 3 global keyboard shortcuts):

- **Full Normal IDE Editing Preserved**: Standard file Explorer, central code editors, split views, diffing, terminal, and keyboard workflows remain intact alongside investigative capabilities.
- **7 Native Left Activity Bar Families**:
  1. **Investigations & Cases** — Start fictional samples, import local exports, reopen cases, inspect status/findings/receipts, correct mappings, and prepare restricted handoffs.
  2. **Workflows** — Plan workflows, launch saved recipes (`Ctrl+Alt+Shift+W`), manage workflow/loop definitions, and restore saved runs.
  3. **Operations & Canvas** — Inspect live runs, open the central Operations workbench (`Ctrl+Alt+Shift+O`), Live Investigation Canvas, Loop Editor, and Model Turn receipts.
  4. **Methods & Specialists** — Manage investigative Skills, steering, and specialized analytical roles (128 original scoped role definitions sharing one foundational doctrine).
  5. **Powers & Packages** — Manage reviewed, pinned capability packages (inspecting a package never activates or executes it).
  6. **Memories** — Manage scoped preferences and workspace knowledge (`Ctrl+Alt+Shift+M`), strictly isolated from restricted case data.
  7. **Sources & Integrations** — Review observation source bindings, local tools, configured folders, and bounded receipts.
- **Persistent Right-Side Conversation Sidebar**: Explicitly separates **ordinary chat**, **local case recording**, and **explicit model consultation** — displaying the exact destination and effect before submission so case data never leaks into ordinary chat.
- **Central Operations & Live Investigation Canvas**: Single authoritative view for live workflow/loop monitoring, visual graph inspection, step-level control (`Pause`, `Resume`, `Stop`, `Answer`, `Add loops`, `Retry` — only when permitted by the owner), and linear accessible alternatives verified against automated accessibility checks.

### 3. Bounded Orchestration, Attention Management & Guarded Extensibility

- **Single Execution Registry & Capacity Governance**: Tracks concurrent workflows (bounded up to 3 active workflows, owned worker threads, deterministic child processes, and up to 128 jobs per case) with an opaque capacity ledger that prevents duplicate dispatch and quarantines uncertain attempts across crashes.
- **Single-Operator Attention & Calendar**: Tracks competing deadlines independently of severity scores, surfaces two imminent urgent decisions side-by-side, and computes review order and consequences of waiting.
- **Six Restricted SOC Products**: Generates case-scoped projections from one consistent authorized revision — Assessment, Timeline & Activity Graph, Command Brief / Situation Report, Coverage Gap Register, Latency Scorecard, and Detection / Query Proposals.
- **Guarded Integration Surfaces (Controlled Local / Loopback Testing)**:
  - **MCP Client & Task Wire**: Read-only catalog discovery, single-approved resource reads, background task observation, and live revocation handling tested against local loopback MCP fixtures.
  - **Pinned Local Tools & Watches**: Explicit executable and script SHA-256 pinning with no shell expansion; every execution requires review.
  - **Opt-In Offline Local Model Path**: Localhost-only (`127.0.0.1`) Ollama adapter contract (currently paused pending model qualification).
  - **Opt-In Preference Sync**: Separate encrypted local-folder and PKCE account sync contracts strictly scoped to personal preferences — never case records.

---

## What Is Not Yet Complete (Open Gates)

Honest engineering requires clearly separating what works in controlled local tests from what remains unproven. The following areas remain **open**:

| Area | Current State |
|---|---|
| **Release & Qualification Gates (G0–G8)** | All five formal public release gates remain **OPEN**. |
| **Live External Security Integrations** | Real production SIEM, EDR, cloud, and identity API connectors are not yet qualified; current tests use local exports and loopback fixtures. |
| **Human & Assistive-Technology Qualification** | Automated renderer and `axe` accessibility scans pass on local fixtures, but real responder timing benchmarks (including the Case 107 single-operator comparison) and assistive-technology user evaluations have not yet run. |
| **Local & Cloud Model Qualification** | Local model inference scoring and production provider trials remain held/paused pending dedicated evaluation grants. |
| **Cross-Platform & Public Packaging** | Current private builds target Windows x64 and are unsigned; macOS/Linux builds, signed installers, and public distribution pipelines are not yet built. |
| **Open-Source License Selection** | Final open-source license approval and public repository release remain pending. |

---

## Architecture

ATLAS is structured into four cleanly separated layers with a single authoritative owner per concern:

1. **Presentation Layer (Code OSS Workbench & ATLAS Built-In)** — Native Activity Bar trees, central Operations & Canvas editors, and the persistent right-hand conversation sidebar. UI views are strict projections and never bypass core owners.
2. **Deterministic Investigation Core (`src/`)** — Policy & scope gate, single-writer SQLite engine, evidence intake & origin deduplication, planner & competing-deadline attention engine, execution registry, and 128-role shared doctrine.
3. **Isolated Persistence Layer (SQLite Schema 4)** — Hash-chained case revisions, attempt/receipt journal, capacity ledger, and physically separate personal preference storage.
4. **Guarded Integration Boundary** — Local JSON exports, CLI replay/inspection host, loopback/authorized MCP client, SHA-256 pinned local tools, and opt-in offline model adapters.

---

### High-Level Conceptual & Operational Architecture

This view illustrates how a single defender moves from untrusted telemetry through the continuous investigative loop and deterministic guardrails to protected SOC outputs.

```mermaid
flowchart TB
    subgraph INPUTS["1. Authorized Inputs - All Treated as Untrusted Data"]
        direction LR
        EXPORTS["Local JSON Exports & Offline Cases"]
        APIS["Authorized Security APIs & MCP Servers"]
        CODE["Normal Codebase, Scripts & Workspace Files"]
    end

    subgraph IDE["2. Standalone ATLAS Desktop - Code OSS Investigation Workspace"]
        direction LR
        EDIT["Normal IDE Editing · Code, Diff, Terminal"]
        ACTBAR["7 Native Activity Bar Families · Cases, Workflows, Ops, Methods, Powers, Memory, Sources"]
        CHAT["Persistent Right Sidebar · Ordinary Chat vs. Case Draft vs. Model Review"]
        CANVAS["Central Operations & Live Investigation Canvas · Visual Graph + Linear Accessible Views"]
    end

    subgraph ENGINE["3. ATLAS Investigation Core - Continuous Investigative Cycle"]
        direction TB
        subgraph DOCTRINE["Foundational Cognitive Doctrine - Plain-English Judgment"]
            direction LR
            D1["Scientific Method & Competing Hypotheses"]
            D2["DFIR Tradecraft & Evidence Integrity"]
            D3["Adversarial Awareness & Shared-Origin Checks"]
        end

        subgraph CYCLE["5-Stage Continuous Inquiry Loop"]
            direction LR
            S1["1. Intake & Normalize · Deduplicate Origins"]
            S2["2. Plan & Rank · Competing Deadlines"]
            S3["3. Acquire Once · Capacity & Scope Gate"]
            S4["4. Investigate & Independently Verify"]
            S5["5. Decide, Correct & Hand Off"]
            S1 --> S2 --> S3 --> S4 --> S5
            S5 -.->|Corrections and gaps reopen affected questions| S2
        end

        subgraph GUARDRAILS["Deterministic Software Guardrails - Enforced in Code"]
            direction LR
            G1["Live Scope & Permission Revalidation"]
            G2["Coverage Honesty · Job vs. Coverage vs. Readiness"]
            G3["Non-Replaying Crash Recovery & Receipt Ledger"]
        end

        DOCTRINE --> CYCLE
        GUARDRAILS --> CYCLE
    end

    subgraph STATE["4. Isolated Local Persistence - SQLite Schema 4"]
        direction LR
        CASEDB["Hash-Chained Case History & Revisions"]
        REGDB["Execution & Attempt Receipt Registry"]
        PREFDB["Isolated Personal Preferences - No Case Data"]
    end

    subgraph OUTPUTS["5. Protected SOC Outputs & Permanent Confidentiality Boundary"]
        direction LR
        SOC["6 Restricted SOC Products · Assessment, Timeline, SitRep, Coverage Gaps, Latency, Detection Proposals"]
        HANDOFF["Shift Handoff Snapshot · Pending Holds, Rival Hypotheses & Next Safe Step"]
        CISO["Permanent SOC Boundary · Human-Reviewed Direct CISO Briefing Only"]
    end

    EXPORTS --> S1
    APIS --> S3
    CODE --> EDIT

    ACTBAR --> ENGINE
    CHAT --> ENGINE
    CANVAS --> ENGINE
    ENGINE --> CANVAS
    ENGINE --> CHAT

    CYCLE <--> CASEDB
    CYCLE <--> REGDB
    IDE <--> PREFDB

    S5 --> SOC
    S5 --> HANDOFF
    SOC -.->|Explicit human review and verified recipient only| CISO
```

---

### Detailed Technical & Component Architecture

This view maps the concrete desktop extension, core investigation modules, isolated SQLite stores, and guarded integration boundaries implemented in the current preview architecture.

```mermaid
flowchart TB
    subgraph HOST["Code OSS Desktop Host & ATLAS Built-In Extension - desktop/"]
        direction TB
        subgraph UI["Native UI & Webview Surfaces - Projection Only, Zero Hidden Dispatch"]
            direction LR
            TREES["7 Activity Bar TreeViews · workbench.mjs · 46 Commands"]
            SIDEBAR["Right Sidebar Webview · pane.html · chat-panel.mjs · chat-surface.mjs"]
            OPS["Center Operations & Canvas · operations.html · operations.mjs · artifact-preview.mjs"]
            MANAGERS["Library, Specs, Steering, Hooks & Memory UI · library.mjs · specifications.mjs · memory-manager.mjs"]
        end

        subgraph EXT_OWNERS["Extension Entry, Routing & Session Owners"]
            direction LR
            MAIN["Extension Entry & Case Owner · main.mjs · case-model.mjs · edit-review.mjs"]
            PROTO["Host Bridge, Protocol & Checkpoints · host.mjs · protocol.mjs · channel.mjs · checkpoint.mjs"]
            DELEG["Delegation, Threads & Goal Control · delegation.mjs · thread.mjs · goal.mjs · task-context.mjs"]
        end

        TREES --> MAIN
        SIDEBAR --> MAIN
        OPS --> PROTO
        MANAGERS --> PROTO
        MAIN <--> PROTO
        PROTO <--> DELEG
    end

    subgraph CORE["Deterministic Investigation Core - src/ - 54 ESM Modules"]
        direction TB
        subgraph GATE["Authorization, Contracts & Single-Writer Gate"]
            direction LR
            WS["Workspace & Policy Gate · workspace.mjs · contracts.mjs · protected-actions.mjs · profile.mjs"]
            WRITER["Single-Writer Transaction Engine · index.mjs · continuity.mjs · Immediate SQLite Tx"]
        end

        subgraph ANALYSIS["Evidence Intake, Correlation, Planning & Attention"]
            direction LR
            INTAKE["Intake & Origin Dedup · intake.mjs · observations.mjs · comparison.mjs"]
            PLANNER["Planner & Attention Calendar · planner.mjs · attention.mjs · progress.mjs"]
            EXCHANGE["Scoped Exchange & Graph Links · exchange.mjs · relationships.mjs · Max 3 Hops"]
            VIEWS["Authorized Projections & Privacy Fence · views.mjs · privacy.mjs · 6 SOC Products + CISO Gate"]
        end

        subgraph ORCH["Bounded Workflow Orchestration & Role Doctrine"]
            direction LR
            WF["Workflow & Loop Runtime · workflow.mjs · cycle.mjs · continuation.mjs"]
            EXEC["Execution Registry · executions.mjs · Up to 3 Workflows · 128 Jobs/Case"]
            ROLES["Shared Doctrine & 128 Roles · roles.mjs · specialists.mjs · child-agents.mjs · advisor.mjs"]
        end

        subgraph MEM["Scoped Memory & Sync Engine"]
            direction LR
            MEMCORE["Memory Store & Sync · memories.mjs · memory-sync.mjs · account-sync.mjs · Preferences Only"]
        end

        WS --> WRITER
        WRITER --> INTAKE
        WRITER --> EXCHANGE
        WRITER --> VIEWS
        INTAKE --> PLANNER
        PLANNER --> WF
        WF --> EXEC
        WF --> ROLES
        EXEC --> WRITER
        ROLES --> WRITER
    end

    subgraph STORAGE["Local Isolated Persistence - SQLite Schema 4"]
        direction LR
        DB_CASE["Case SQLite DB · Hash-Chained Revisions · Facts · Receipts · Pending Holds"]
        DB_CAP["Capacity & Attempt Ledger · Opaque Pre-Dispatch Tokens · Domain Quotas"]
        DB_PREF["Personal & Profile Store · Isolated From Case Evidence"]
    end

    subgraph BOUNDARY["Guarded Execution, CLI & Integration Boundary"]
        direction LR
        CLI["Headless CLI & Replay Host · bin/investigate.mjs · bin/atlas.mjs · src/transport.mjs"]
        MCP["Guarded MCP Client · mcp-wire.mjs · mcp-access.mjs · mcp-tasks.mjs · network-policy.mjs"]
        TOOLS["SHA-256 Pinned Local Tools & Watches · local-tools.mjs · tool-process.mjs · watch.mjs"]
        MODEL["Opt-In Local Model Adapter - Paused · ollama.mjs · 127.0.0.1 · service/broker.mjs"]
    end

    PROTO <--> WS
    DELEG <--> WF
    MANAGERS <--> MEMCORE
    CLI <--> WS

    WRITER <--> DB_CASE
    WRITER <--> DB_CAP
    MEMCORE <--> DB_PREF

    EXEC --> TOOLS
    PROTO --> MCP
    PROTO -.->|Explicit review and consent only - paused| MODEL
```

---

### Crash-Safe Single-Writer & Recovery Lifecycle

ATLAS separates **intent**, **submission**, **completion**, **coverage**, and **effect** so crashes, timeouts, or permission revocations never trigger duplicate dispatches or stale disclosures:

```mermaid
sequenceDiagram
    autonumber
    participant Operator as Defender UI / CLI
    participant Gate as Policy & Scope Gate
    participant Writer as Single-Writer SQLite Tx
    participant Ledger as Capacity & Attempt Ledger
    participant Source as Guarded Source / Worker

    Operator->>Gate: Request bounded check or workflow step
    Gate->>Gate: Revalidate case, owner, revision, grant & destination
    Gate->>Writer: Begin IMMEDIATE transaction with command fingerprint
    Writer->>Ledger: Reserve opaque capacity token before contact
    Ledger-->>Writer: Reservation committed (attemptId, deadline)
    Writer->>Source: Dispatch single authorized attempt

    alt Timeout or Process Crash After Possible Contact
        Source--xWriter: No reply / interrupted channel
        Writer->>Ledger: Mark attempt UNCERTAIN - keep slot quarantined
        Note over Operator,Ledger: Passive reopen or view switch issues ZERO retries
        Operator->>Gate: Reconnect & request explicit reconciliation
        Gate->>Source: Query original receipt by handle under current grant
    else Normal Completion With Partial Coverage
        Source-->>Writer: Terminal receipt + manifest + covered intervals
        Writer->>Ledger: Release capacity slot on confirmed terminal proof
        Writer->>Writer: Validate manifest & deduplicate upstream origins
        Writer-->>Operator: Project finding + explicit uncovered interval gap
    else Scope or Mapping Revoked Mid-Flight
        Operator->>Writer: Withdraw mapping / revoke grant
        Writer->>Writer: Commit revision, hold dependent decisions, purge revoked UI visibility
        Writer-->>Operator: Retain unaffected work + labeled superseded history
    end
```

---

## Security, Privacy & Operational Boundaries

ATLAS enforces strict defensive boundaries by design:

- **Defensive-Only Mandate**: ATLAS is built for authorized investigation, evidence analysis, detection engineering, and governed decision support — never unrestricted offensive automation.
- **Permanent SOC Confidentiality Boundary**: All incident investigation work remains inside the authorized SOC case. The **only** external briefing path supported by ATLAS is a deliberate, human-reviewed direct presentation by an authorized SOC analyst to a verified individual Lead Investigator/CISO (CISO was inserted as a place-holder to represent appropriate communication/escalation protocols). Automated external delivery, fallback recipients, or unreviewed broadcasts are prohibited by architecture.
- **Strict Scope Isolation**: Personal IDE preferences, workspace knowledge, restricted case records, and independent reviewer assessments occupy separate scopes and are filtered before retrieval. Case evidence is never injected into ordinary chat or personal preference sync.
- **Zero Telemetry & Local-First Privacy**: The local desktop and console emit no telemetry and make no unapproved outbound network requests.

---

## Open-Source Commitment & Licensing

The project author intends for all independently authored, lawfully distributable ATLAS capabilities to be released as **open-source software** so defenders and smaller security teams can benefit from reusable investigative methodology without relying on proprietary AI engineering teams.

Future community contributions are envisioned across:
- Investigative methodologies, forensic skills, and competing-hypothesis templates
- Evidence parsers, normalized adapters, and bounded MCP integrations
- Detection engineering workflows and offline replay verification suites
- Accessibility improvements, UI refinements, and cross-platform packaging
- Independent safety, privacy, and adversarial-resilience test cases

**Current Licensing Notice:** Because ATLAS is still in private pre-release engineering and formal license approval and release gates have not yet been finalized, the current private build carries `UNLICENSED` metadata and is not yet cleared for public redistribution. A formal open-source license and public contribution guide will accompany the first cleared public release.

---
