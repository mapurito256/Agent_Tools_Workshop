# GEM toolkit diagrams · v0

One flowchart per tool, showing its inputs, purpose, outputs and decision points. It accompanies `toolkit_v0_en.md`, which holds the evidence behind each decision. English version of `diagramas_kit_v0.md`. The diagrams use Mermaid, which GitHub and most Markdown viewers render directly.

**Revision (2026-12-15).** Adds the **T10 · Context architecture validator** diagram and updates the overview, T1, T4, T6, T7, T8 and T9 so that the toolkit covers the context base as a system: its layout, sectioning and loading, its coherence (including an index or orchestrator document) and a context-use contract. T10 keeps the last number but runs first in the evaluation phase.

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

How the ten tools connect and where the human decides (H1 to H6). T10 runs first in the evaluation phase.

```mermaid
flowchart TD
    N0["Methodology need"]:::input --> T1["T1 · Contract designer"]:::tool
    T1 --> H1{{"H1 · Approve contract,<br/>cases and verifiers"}}:::human
    H1 -->|"returned"| T1
    H1 -->|"approved"| T2["T2 · Contract-driven generator"]:::tool
    EXT["Hand-written or<br/>third-party component"]:::input --> T10
    COL["Whole context base"]:::input --> T10
    T2 --> T10["T10 · Context architecture validator"]:::tool
    T10 -->|"base cannot be loaded<br/>as declared"| B0["Block"]:::block
    T10 -->|"load map"| T3["T3 · Static validator"]:::tool
    T10 -->|"load map"| T5["T5 · Security auditor"]:::tool
    T10 -->|"coexistence sets"| T4["T4 · Collection coherence auditor"]:::tool
    T3 -->|"cannot be loaded"| B1["Block"]:::block
    T5 -->|"critical finding"| B2["Block"]:::block
    T5 -->|"non-critical findings"| H2{{"H2 · Accept risk"}}:::human
    H2 -->|"rejected"| B2
    T3 -->|"passes"| T6["T6 · Paired evaluation bench<br/>development cases"]:::tool
    H2 -->|"accepted"| T6
    T5 -->|"no findings"| T6
    T4 -->|"distractors and<br/>routing cases"| T6
    T6 --> H3{{"H3 · Validate verifiers<br/>and trace sample"}}:::human
    H3 --> T7["T7 · Trace analyzer<br/>and prioritizer"]:::tool
    T10 -.->|"structural findings"| T7
    T3 -.->|"findings"| T7
    T4 -.->|"conflicts and incoherence"| T7
    T5 -.->|"findings"| T7
    T7 -->|"P1 or P2 remain"| T8["T8 · Improvement proposer"]:::tool
    T8 -->|"new version"| T10
    T8 --> H4{{"H4 · Accept, reject<br/>or return"}}:::human
    T7 -->|"no P1 or P2 left"| R["T6 · Final evaluation<br/>held-out cases"]:::tool
    R --> H5{{"H5 · Publish, retire<br/>or continue"}}:::human
    H4 --> T9["T9 · Gate and registry"]:::tool
    H5 --> T9
    T9 --> H6{{"H6 · Stop or<br/>next iteration"}}:::human
    H6 -->|"next iteration"| T6
    T9 -.->|"change of content,<br/>model or harness"| T3
    T9 -.->|"artifact added, moved,<br/>renamed or removed"| T10

    classDef input fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef tool fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef human fill:#fde8e8,stroke:#c53030,color:#4a0d0d
    classDef block fill:#2d3748,stroke:#1a202c,color:#ffffff
```

---

## T1 · Contract designer

**Purpose:** define what the component must do before writing it, with minimal requirements and with its own tests. Since the revision it also writes the **context-use contract**: how the whole context base is meant to be laid out, loaded and owned.

```mermaid
flowchart LR
    subgraph IN["Inputs"]
        direction TB
        e1["Methodology need"]:::input
        e2["Domain"]:::input
        e3["Existing AGENTS.md and skills"]:::input
        e4["Current context base<br/>and T10 load map<br/>as a draft"]:::input
    end

    T1["T1 · Contract designer<br/>LLM with a deterministic template"]:::tool

    subgraph OUT["Outputs"]
        direction TB
        s1["Contract<br/>purpose · trigger<br/>inputs and outputs · criteria<br/>limits · token budget"]:::output
        s2["Evaluation cases with verifiers<br/>development and held-out<br/>includes negative cases"]:::output
        s3["Context-use contract<br/>role of each artifact · harnesses<br/>load mode · precedence<br/>owner per topic · budgets per level<br/>reading routes of the index"]:::output
    end

    H1{{"H1 · The human approves<br/>contracts, cases and verifiers"}}:::human
    NX["T2 · Generator"]:::next
    NX10["T10 · Architecture validator<br/>T4 · Coherence auditor"]:::next

    e1 --> T1
    e2 --> T1
    e3 --> T1
    e4 -.-> T1
    T1 --> s1
    T1 --> s2
    T1 --> s3
    s1 --> H1
    s2 --> H1
    s3 --> H1
    H1 -->|"approved"| NX
    H1 -->|"approved context-use contract"| NX10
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

    N10["T10 · Architecture validator<br/>then T3 and T5"]:::next

    e1 --> T2
    e2 -.-> T2
    T2 --> s1
    T2 -.- s0
    s1 --> N10

    classDef input fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef tool fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef output fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef note fill:#ffffff,stroke:#a0aec0,color:#718096,stroke-dasharray:2 2
    classDef next fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```

---

## T3 · Static validator

**Purpose:** check the component without running it. It blocks only if the component cannot be loaded; all other findings are candidates, prioritized after execution. Its scope is one component against its contract and the repository; references between context artifacts and the layout of the base belong to T10.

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

## T4 · Collection coherence auditor

**Purpose:** find problems that exist only between components: conflicts between skills and with AGENTS.md, and, since the revision, incoherence across the whole context base, including an index or orchestrator document. What it finds is then checked by execution, with distractor and routing cases.

```mermaid
flowchart LR
    subgraph IN["Inputs"]
        direction TB
        e1["Whole collection<br/>core · adapters · nested files<br/>index or orchestrator · all skills"]:::input
        e2["Context-use contract<br/>owner per topic"]:::input
        e3["T10 load map and<br/>coexistence sets"]:::input
        e4["Repository documentation"]:::input
    end

    T4["T4 · Collection coherence auditor<br/>LLM with semantic similarity"]:::tool

    subgraph OUT["Outputs · each finding says whether the documents coexist"]
        direction TB
        s1["Conflicting pairs<br/>overlapping triggers · duplicate skills<br/>contradictions with AGENTS.md or another skill"]:::output
        s2["Incoherence in the context base<br/>contradictions · same fact with different values<br/>fact outside its owner · adapter copying the core<br/>redundancy with repository documentation"]:::output
        s3["Index fidelity<br/>entry that does not match its target<br/>route to a document that does not cover the topic"]:::output
        s4["Distractor and routing cases<br/>for the activation test"]:::output
    end

    N6["T6 · Evaluation bench<br/>which skill or document the agent picks"]:::next
    N7["T7 · Prioritizer"]:::next

    e1 --> T4
    e2 --> T4
    e3 --> T4
    e4 --> T4
    T4 --> s1
    T4 --> s2
    T4 --> s3
    T4 --> s4
    s1 --> N7
    s2 --> N7
    s3 --> N7
    s4 --> N6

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
        e4["Distractor and routing cases from T4"]:::input
        e5["T10 load map<br/>defines with and without for a base"]:::input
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
        s1["Activation<br/>skills and on-demand<br/>context documents"]:::output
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
    e5 --> T6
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
        e1["Findings from T10, T3, T4 and T5"]:::input
        e2["Traces and results from T6"]:::input
        e3["T10 load map<br/>were the documents involved<br/>loaded or read?"]:::input
    end

    T7["T7 · Trace analyzer<br/>LLM reads traces · deterministic rules prioritize"]:::tool

    Q1{"Critical security, or the<br/>component or base cannot load?"}:::auto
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
    e3 --> T7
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

    s1["Proposal<br/>bounded diff · finding addressed<br/>expected effect · change in tokens<br/>structural operations allowed:<br/>copy → pointer · move to on demand<br/>merge or retire · fix index entry"]:::output

    RE["Re-evaluation<br/>T10 if the structure changes<br/>→ T3 → T5 → T6<br/>development cases"]:::next

    F{"Acceptance filter<br/>1 · effect does not drop<br/>2 · no new regressions<br/>3 · more tokens only with gain ≥ δ<br/>4 · activation does not get worse<br/>5 · no new T10 finding"}:::auto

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
    TS{"Was a context artifact added,<br/>moved, renamed or removed?"}:::auto
    N3["Re-entry<br/>T3 / T5 → T6"]:::next
    N10["Re-entry<br/>T10 first"]:::next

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
    s1 --> TS
    TS -->|"yes"| N10

    classDef input fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef tool fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef output fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef auto fill:#f3e8ff,stroke:#6b46c1,color:#2d1760
    classDef human fill:#fde8e8,stroke:#c53030,color:#4a0d0d
    classDef next fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```

---

## T10 · Context architecture validator

**Purpose:** check the context base as a system, without running the agent: what each harness actually loads, in what order and which file prevails; whether references between artifacts resolve; whether sectioning and budgets per load level hold; and whether all of this matches the approved context-use contract. It blocks only if the base cannot be loaded as declared. It runs first in the evaluation phase because T4 needs its coexistence sets and T6 needs its load map.

```mermaid
flowchart LR
    subgraph IN["Inputs"]
        direction TB
        e1["Context tree<br/>context files · index or orchestrator<br/>nested files · skills with resources"]:::input
        e2["Approved context-use contract<br/>from T1"]:::input
        e3["Harness profile per target<br/>file names · nested precedence<br/>import syntax and depth · skill discovery"]:::input
    end

    subgraph T10["T10 · Context architecture validator · deterministic"]
        direction TB
        a1["Inventory and roles<br/>declared vs present · orphans"]:::tool
        a2["Reference graph<br/>imports · pointers · links · index entries<br/>broken · cycles · depth"]:::tool
        a3["Load map per harness and entry point<br/>always · by path · on demand<br/>order · precedence · shadowed files"]:::tool
        a4["Sectioning and budgets<br/>always-loaded tokens vs contract<br/>skill body vs on-demand detail<br/>heading structure as a warning"]:::tool
        a5["Contract conformance<br/>roles · load modes · adapters point to the core"]:::tool
        a1 --> a2 --> a3 --> a4 --> a5
    end

    C{"Can the base be<br/>loaded as declared?"}:::auto
    B["Automatic block<br/>missing core file · broken mandatory import · cycle"]:::block

    subgraph OUT["Outputs"]
        direction TB
        s1["Load map<br/>per harness and entry point"]:::output
        s2["Reference graph"]:::output
        s3["Coexistence sets<br/>documents sharing a context window"]:::output
        s4["Structural findings<br/>with location and type"]:::output
    end

    N4["T4 · Coherence auditor"]:::next
    N3["T3 · Static validator<br/>T5 · Security auditor"]:::next
    N6["T6 · Evaluation bench<br/>with and without for a base"]:::next
    N7["T7 · Prioritizer"]:::next
    N1["T1 · Draft of the context-use<br/>contract for an existing base"]:::next

    e1 --> T10
    e2 --> T10
    e3 --> T10
    T10 --> C
    C -->|"no"| B
    C -->|"yes"| N3
    T10 --> s1
    T10 --> s2
    T10 --> s3
    T10 --> s4
    s3 --> N4
    s1 --> N6
    s1 -.-> N1
    s1 --> N7
    s4 --> N7

    classDef input fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef tool fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef output fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef auto fill:#f3e8ff,stroke:#6b46c1,color:#2d1760
    classDef block fill:#2d3748,stroke:#1a202c,color:#ffffff
    classDef next fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```
