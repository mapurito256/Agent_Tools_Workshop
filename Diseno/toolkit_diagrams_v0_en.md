# GEM toolkit diagrams · v0

One flowchart per tool, showing its inputs, purpose, outputs and decision points. It accompanies `toolkit_v0_en.md`, which holds the evidence behind each decision. English version of `diagramas_kit_v0.md`. The diagrams use Mermaid, which GitHub and most Markdown viewers render directly.

## Legend

```mermaid
flowchart LR
    E["Input"]:::input
    T["Tool"]:::tool
    S["Output"]:::output
    D{"Automatic decision"}:::auto
    H{{"Human decision"}}:::human
    B["Block"]:::block
    N["Another toolkit tool"]:::next

    classDef input fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef tool fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef output fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef auto fill:#f3e8ff,stroke:#6b46c1,color:#2d1760
    classDef human fill:#fde8e8,stroke:#c53030,color:#4a0d0d
    classDef block fill:#2d3748,stroke:#1a202c,color:#ffffff
    classDef next fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```

---

## Overview

How the nine tools connect and where the human decides (H1 to H6).

```mermaid
flowchart TD
    N0["Methodology need"]:::input --> T1["T1 · Contract designer"]:::tool
    T1 --> H1{{"H1 · Approve contract,<br/>cases and verifiers"}}:::human
    H1 -->|"returned"| T1
    H1 -->|"approved"| T2["T2 · Contract-driven generator"]:::tool
    EXT["Hand-written or<br/>third-party component"]:::input --> T3
    EXT --> T5
    T2 --> T3["T3 · Static validator"]:::tool
    T2 --> T5["T5 · Security auditor"]:::tool
    COL["Whole collection"]:::input --> T4["T4 · Collection auditor"]:::tool
    T3 -->|"cannot be loaded"| B1["Block"]:::block
    T5 -->|"critical finding"| B2["Block"]:::block
    T5 -->|"non-critical findings"| H2{{"H2 · Accept risk"}}:::human
    H2 -->|"rejected"| B2
    T3 -->|"passes"| T6["T6 · Paired evaluation bench<br/>development cases"]:::tool
    H2 -->|"accepted"| T6
    T5 -->|"no findings"| T6
    T4 -->|"distractors"| T6
    T6 --> H3{{"H3 · Validate verifiers<br/>and trace sample"}}:::human
    H3 --> T7["T7 · Trace analyzer<br/>and prioritizer"]:::tool
    T3 -.->|"findings"| T7
    T4 -.->|"conflicts"| T7
    T5 -.->|"findings"| T7
    T7 -->|"P1 or P2 remain"| T8["T8 · Improvement proposer"]:::tool
    T8 -->|"new version"| T3
    T8 --> H4{{"H4 · Accept, reject<br/>or return"}}:::human
    T7 -->|"no P1 or P2 left"| R["T6 · Final evaluation<br/>held-out cases"]:::tool
    R --> H5{{"H5 · Publish, retire<br/>or continue"}}:::human
    H4 --> T9["T9 · Gate and registry"]:::tool
    H5 --> T9
    T9 --> H6{{"H6 · Stop or<br/>next iteration"}}:::human
    H6 -->|"next iteration"| T6
    T9 -.->|"change of content,<br/>model or harness"| T3

    classDef input fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef tool fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef human fill:#fde8e8,stroke:#c53030,color:#4a0d0d
    classDef block fill:#2d3748,stroke:#1a202c,color:#ffffff
```

---

## T1 · Contract designer

**Purpose:** define what the component must do before writing it, with minimal requirements and with its own tests.

```mermaid
flowchart LR
    subgraph IN["Inputs"]
        direction TB
        e1["Methodology need"]:::input
        e2["Domain"]:::input
        e3["Existing AGENTS.md and skills"]:::input
    end

    T1["T1 · Contract designer<br/>LLM with a deterministic template"]:::tool

    subgraph OUT["Outputs"]
        direction TB
        s1["Contract<br/>purpose · trigger<br/>inputs and outputs · criteria<br/>limits · token budget"]:::output
        s2["Evaluation cases with verifiers<br/>development and held-out<br/>includes negative cases"]:::output
    end

    H1{{"H1 · The human approves<br/>contract, cases and verifiers"}}:::human
    NX["T2 · Generator"]:::next

    e1 --> T1
    e2 --> T1
    e3 --> T1
    T1 --> s1
    T1 --> s2
    s1 --> H1
    s2 --> H1
    H1 -->|"approved"| NX
    H1 -->|"returned"| T1

    classDef input fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef tool fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef output fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef human fill:#fde8e8,stroke:#c53030,color:#4a0d0d
    classDef next fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```

---

## T2 · Contract-driven generator

**Purpose:** write the component from the approved contract, within its budget. It does not write its own tests, and its output is never accepted without measurement.

```mermaid
flowchart LR
    subgraph IN["Inputs"]
        direction TB
        e1["Approved contract"]:::input
        e2["Successful and failed trajectories<br/>optional"]:::input
    end

    T2["T2 · Contract-driven generator<br/>LLM · interchangeable generators"]:::tool

    subgraph OUT["Outputs"]
        direction TB
        s1["Component<br/>SKILL.md with resources<br/>or AGENTS.md"]:::output
        s0["Does not produce evaluation cases"]:::note
    end

    N3["T3 · Static validator"]:::next
    N5["T5 · Security auditor"]:::next

    e1 --> T2
    e2 -.-> T2
    T2 --> s1
    T2 -.- s0
    s1 --> N3
    s1 --> N5

    classDef input fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef tool fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef output fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef note fill:#ffffff,stroke:#a0aec0,color:#718096,stroke-dasharray:2 2
    classDef next fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```

---

## T3 · Static validator

**Purpose:** check the component without running it. It blocks only if the component cannot be loaded; all other findings are candidates, prioritized after execution.

```mermaid
flowchart LR
    subgraph IN["Inputs"]
        direction TB
        e1["Component"]:::input
        e2["Contract"]:::input
        e3["Repository<br/>for AGENTS.md paths and commands"]:::input
    end

    subgraph T3["T3 · Static validator"]
        direction TB
        d1["Deterministic<br/>format and schema · tokens against budget<br/>paths, commands and references"]:::tool
        d2["LLM<br/>missing or short description · non-actionable content<br/>consistency of documentation, scripts and configuration"]:::tool
    end

    C{"Can it be loaded?"}:::auto
    B["Automatic block"]:::block
    s1["Findings with location,<br/>type and static severity"]:::output
    N6["T6 · Evaluation bench"]:::next
    N7["T7 · Prioritizer"]:::next

    e1 --> T3
    e2 --> T3
    e3 --> T3
    T3 --> C
    C -->|"no"| B
    C -->|"yes"| N6
    T3 --> s1
    s1 --> N7

    classDef input fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef tool fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef output fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef auto fill:#f3e8ff,stroke:#6b46c1,color:#2d1760
    classDef block fill:#2d3748,stroke:#1a202c,color:#ffffff
    classDef next fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```

---

## T4 · Collection auditor

**Purpose:** find problems that exist only between components. What it finds is then checked by execution, with distractor cases.

```mermaid
flowchart LR
    subgraph IN["Input"]
        direction TB
        e1["Whole collection<br/>AGENTS.md · CLAUDE.md · all skills"]:::input
    end

    T4["T4 · Collection auditor<br/>LLM with semantic similarity"]:::tool

    subgraph OUT["Outputs"]
        direction TB
        s1["Conflicting pairs<br/>overlapping triggers · duplicates<br/>contradictions with AGENTS.md or another skill"]:::output
        s2["Distractor cases<br/>for the activation test"]:::output
    end

    N6["T6 · Evaluation bench<br/>which skill the agent picks"]:::next
    N7["T7 · Prioritizer"]:::next

    e1 --> T4
    T4 --> s1
    T4 --> s2
    s1 --> N7
    s2 --> N6

    classDef input fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef tool fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef output fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef next fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```

---

## T5 · Security auditor

**Purpose:** prevent a dangerous component from running. It analyzes code and instructions together and, when needed, runs the component in a sandbox.

```mermaid
flowchart LR
    subgraph IN["Inputs"]
        direction TB
        e1["Third-party component<br/>or version with new or changed scripts"]:::input
        e2["Contract<br/>declared capabilities and limits"]:::input
    end

    subgraph T5["T5 · Security auditor"]
        direction TB
        a1["Script analysis<br/>dangerous patterns"]:::tool
        a2["Instruction analysis<br/>injection, exfiltration, escalation"]:::tool
        a3["Declared versus<br/>used capabilities"]:::tool
        a4["Sandbox execution<br/>when needed"]:::tool
    end

    s1["Security findings<br/>with location and severity"]:::output
    C{"Severity?"}:::auto
    B["Automatic block"]:::block
    H2{{"H2 · The human accepts<br/>or rejects the risk"}}:::human
    N6["T6 · Evaluation bench"]:::next

    e1 --> T5
    e2 --> T5
    T5 --> s1
    s1 --> C
    C -->|"critical"| B
    C -->|"non-critical"| H2
    C -->|"no findings"| N6
    H2 -->|"accepts"| N6
    H2 -->|"rejects"| B

    classDef input fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef tool fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef output fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef auto fill:#f3e8ff,stroke:#6b46c1,color:#2d1760
    classDef human fill:#fde8e8,stroke:#c53030,color:#4a0d0d
    classDef block fill:#2d3748,stroke:#1a202c,color:#ffffff
    classDef next fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```

---

## T6 · Paired evaluation bench

**Purpose:** measure whether the component actually helps, by running the same tasks with and without it in each agent and model configuration.

```mermaid
flowchart LR
    subgraph IN["Inputs"]
        direction TB
        e1["Validated component<br/>passed T3 and T5"]:::input
        e2["Contract cases<br/>development at every iteration<br/>held-out only at H5"]:::input
        e3["Configurations<br/>agent and model"]:::input
        e4["Distractors from T4"]:::input
    end

    subgraph T6["T6 · Paired evaluation bench · in containers"]
        direction TB
        r0["Run WITHOUT the component"]:::tool
        r1["Run WITH the component"]:::tool
        v["Deterministic verifiers<br/>LLM judge only when no verifier exists"]:::tool
        r0 --> v
        r1 --> v
    end

    subgraph OUT["Outputs per configuration"]
        direction TB
        s1["Activation<br/>skills only"]:::output
        s2["Paired effect<br/>with interval"]:::output
        s3["Repairs and regressions<br/>case by case"]:::output
        s4["Cost<br/>tokens · time · calls"]:::output
        s5["Stored traces"]:::output
    end

    H3{{"H3 · The human validates verifiers<br/>and reviews a sample of traces"}}:::human
    N7["T7 · Prioritizer"]:::next

    e1 --> T6
    e2 --> T6
    e3 --> T6
    e4 --> T6
    T6 --> s1
    T6 --> s2
    T6 --> s3
    T6 --> s4
    T6 --> s5
    s5 --> H3
    H3 --> N7

    classDef input fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef tool fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef output fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef human fill:#fde8e8,stroke:#c53030,color:#4a0d0d
    classDef next fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```

---

## T7 · Trace analyzer and prioritizer

**Purpose:** decide what to fix first based on real risk. What matters is whether the problem shows up during execution and what effect it has, not how many findings there are.

```mermaid
flowchart LR
    subgraph IN["Inputs"]
        direction TB
        e1["Findings from T3, T4 and T5"]:::input
        e2["Traces and results from T6"]:::input
    end

    T7["T7 · Trace analyzer<br/>LLM reads traces · deterministic rules prioritize"]:::tool

    Q1{"Critical security<br/>or cannot load?"}:::auto
    Q2{"Reached<br/>in the traces?"}:::auto
    Q3{"Causes failures<br/>or regressions?"}:::auto

    P0["P0 · Block"]:::block
    P1["P1 · Address first"]:::output
    P2["P2 · Address if the methodology<br/>uses the affected models"]:::output
    P3["P3 · Record<br/>fix only if it saves tokens"]:::output

    N8["T8 · Improvement proposer"]:::next
    N9["T9 · Registry"]:::next
    NR["If no P1 or P2 remain:<br/>final evaluation on held-out cases"]:::next

    e1 --> T7
    e2 --> T7
    T7 --> Q1
    Q1 -->|"yes"| P0
    Q1 -->|"no"| Q2
    Q2 -->|"no"| P3
    Q2 -->|"yes"| Q3
    Q3 -->|"yes"| P1
    Q3 -->|"no, or only on some models"| P2
    P1 --> N8
    P2 --> N8
    P3 --> N9
    T7 -.-> NR

    classDef input fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef tool fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef output fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef auto fill:#f3e8ff,stroke:#6b46c1,color:#2d1760
    classDef block fill:#2d3748,stroke:#1a202c,color:#ffffff
    classDef next fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```

---

## T8 · Improvement proposer

**Purpose:** turn priority findings into concrete, measured change proposals. It never applies changes, and it can propose removing content as well as adding it.

```mermaid
flowchart LR
    subgraph IN["Inputs"]
        direction TB
        e1["P1 and P2 findings"]:::input
        e2["Contract"]:::input
        e3["Current component"]:::input
    end

    T8["T8 · Improvement proposer<br/>LLM · autonomous techniques only as a source"]:::tool

    s1["Proposal<br/>bounded diff · finding addressed<br/>expected effect · change in tokens"]:::output

    RE["Re-evaluation<br/>T3 → T5 → T6<br/>development cases"]:::next

    F{"Acceptance filter<br/>1 · effect does not drop<br/>2 · no new regressions<br/>3 · more tokens only with gain ≥ δ<br/>4 · activation does not get worse"}:::auto

    H4["H4 · Human review"]:::next
    X["Discarded<br/>recorded in T9"]:::output

    e1 --> T8
    e2 --> T8
    e3 --> T8
    T8 --> s1
    s1 --> RE
    RE --> F
    F -->|"passes"| H4
    F -->|"fails"| X
    X -.->|"another proposal"| T8

    classDef input fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef tool fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef output fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef auto fill:#f3e8ff,stroke:#6b46c1,color:#2d1760
    classDef next fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```

---

## T9 · Review gate and registry

**Purpose:** let the human decide with all the evidence in front of them, and keep every decision traced in git together with what justifies it.

```mermaid
flowchart LR
    subgraph IN["Input · evidence pack"]
        direction TB
        e1["Diff and finding addressed"]:::input
        e2["Paired effect per configuration<br/>with interval"]:::input
        e3["Repairs and regressions<br/>case by case"]:::input
        e4["Change in tokens and cost"]:::input
        e5["New findings from T3 and T5"]:::input
        e6["Representative traces"]:::input
        e7["Held-out result<br/>for H5 only"]:::input
    end

    H4{{"H4 · Proposal<br/>accept · reject · return"}}:::human
    H5{{"H5 · Version<br/>publish · retire · continue"}}:::human
    H6{{"H6 · Cycle<br/>stop · next iteration"}}:::human

    T9["T9 · Git registry<br/>deterministic"]:::tool

    s1["Commit with decision, rationale,<br/>author, date, contract, version,<br/>configuration and results"]:::output

    TR{"Did the content, model<br/>or harness change?"}:::auto
    N3["Re-entry<br/>T3 / T5 → T6"]:::next

    e1 --> H4
    e2 --> H4
    e3 --> H4
    e4 --> H4
    e5 --> H4
    e6 --> H4
    e7 --> H5
    H4 --> T9
    H5 --> T9
    H6 --> T9
    T9 --> s1
    s1 --> TR
    TR -->|"yes"| N3

    classDef input fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef tool fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef output fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef auto fill:#f3e8ff,stroke:#6b46c1,color:#2d1760
    classDef human fill:#fde8e8,stroke:#c53030,color:#4a0d0d
    classDef next fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```
