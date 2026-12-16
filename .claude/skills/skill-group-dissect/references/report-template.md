# Report template

Use this structure exactly, in this order. The verification pass in `verification-checklist.md` checks against it. Write prose, including fixed phrases such as "No stated purpose found", in the user's language; keep the field labels (`**Scope:**`, `**Type:**`, ...) and verdict tokens in English.

## Contents

- Evidence line format
- Template
- Field values

## Evidence line format

Evidence lines are bullets in this exact shape, so each one can be checked against the file it cites:

```
- "exact text copied from the file" — `path/relative/to/root.md:41`
- "text spanning lines" — `path/SKILL.md:12-14`
- (absent) searched `path/SKILL.md` for any instruction that consumes `plan.json`
```

Use straight double quotes; the separator is an em dash. Inside a quote, `...` skips text. The location is in backticks.

## Template

````markdown
# Group Dissect Report: <group name>

**Date:** <date>  **Root:** `<group root>`  **Members analyzed:** <n>
**Prior dissections reused:** none | <which, and whether any were stale>

## 1. Group boundary

| Member | Kind | Path | Status |
|---|---|---|---|
| <id> | skill/agent/command | `<path>` | complete / missing part / unclear |

**Missing or unclear components:** <list, or "none found">

**Stated purpose:**
- "<verbatim purpose>" — `<path>:<line>`

(or, if none exists:)
**Stated purpose:** No stated purpose found. **[INFERENCE]** <your reading of the purpose, and what it is based on>.

## 2. Members

For each member, 3–5 lines: role in your words, trigger (one quote), what it takes in and gives out. Link nothing here that the cards do not support.

## 3. Group map

<Paste the hand-off table and the matrix from `map.md`.>

**Entry points:** ...  **Orchestrator(s):** ...  **Subgroups (components):** ...
**Hand-off status summary:** <n explicit, n one-sided, n implicit, n unmet inputs, n orphan outputs>

## 4. Concept and trip

**Intended division of labor:** <short paragraph in your words>

**Trace of request 1:** "<the request>"
1. <member> receives it because <trigger quote>. It produces <artifact>. 
2. <next member> receives <artifact> because <instruction quote>. ... **[INFERRED ORDER]** (if the order is not stated)
Stops at: <where the trace cannot continue, and why>

## 5. Findings

### F-001 — <short title>
**Scope:** group
**Type:** execution error
**Category:** G1 Hand-off mismatch
**Members:** <id> → <id>
**Observation:** <1–3 sentences stating what is the case>
**Evidence**
- "<quote>" — `<path>:<line>`
- "<quote>" — `<path>:<line>`
**Impact:** <what breaks, observable, no remedy>

### F-002 — <short title>
**Scope:** group
**Type:** unverifiable
**Category:** G3 Dangling reference
**Members:** <id>
**Observation:** ...
**Evidence**
- "<quote>" — `<path>:<line>`
- (absent) searched `<folder>` for a member named `<x>`
**Impact:** ...
**Unverifiable because:** <what is missing and why the text cannot settle it>

## 6. Concepts vs execution

| Concept | Sound? | Implemented by current instructions? | Evidence |
|---|---|---|---|
| <idea the group relies on> | yes / partly / no / unclear | yes / partly / no / unclear | F-001, "<short quote>" `<loc>` |

## 7. Structural verdict

**Verdict:** CONTINUE
**Where the problems sit:** members | connecting structure | subgroups | unresolved
**Confidence:** high | medium | low — <one sentence on what limits it>
**Rationale:** <3–6 sentences: where the problems sit, the F-ids and concept rows it rests on, why each other verdict does not apply; no counts, no remedies>

(For SPLIT_INTO_SUBGROUPS add a table: Subgroup | Members | State; each State is CONTINUE, REDO_FROM_PHASES or DEFER.)
(For DEFER add: **Determinant fact:** ...; **Why it is determinant:** ...; **Evidence that would settle it:** ...; **Conditional reading:** if ... holds, CONTINUE; if not, REDO_FROM_PHASES.)
(For REDO_FROM_PHASES add: **Phases recoverable from the sound concepts:** ... or "none defined".)

## 8. Limits of this analysis

What was not examined, what the files cannot show (runtime behavior, external tools), and which parts of the map rest on hand-offs you judged rather than read.

**Verification:** <who did the verification pass: you or a fresh subagent>; <number of quotes checked>; <what was corrected, or "no corrections needed">
````

## Field values

- **Scope:** `group` or `member`.
- **Type:** `concept error`, `execution error` or `unverifiable`.
- **Category:** a code and name from `issue-taxonomy.md` (G1–G12).
- **Verdict:** exactly one of `CONTINUE`, `REDO_FROM_PHASES`, `SPLIT_INTO_SUBGROUPS`, `DEFER`.

Finding ids are `F-001`, `F-002`, ... in order of appearance and are referenced by id in sections 6 and 7.
