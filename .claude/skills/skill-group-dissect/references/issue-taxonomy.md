# Issue taxonomy

How to turn candidates and observations into confirmed findings, and how to classify them.

## Contents

- Finding format
- Scope
- Type
- Group-level checks G1–G12
- Cross-reference to MAST failure modes
- Confirmed vs unverifiable
- What is not a group-level finding

## Finding format

Every finding in the report has the same fields (exact layout in `report-template.md`): ID, title, scope, type, category (a `G` code below), members involved, observation, evidence (verbatim quotes with locations, or an absence statement with what was searched), and impact. *Impact* states what goes wrong in observable terms ("`invoice-validate` receives no `vendor` field and cannot match the supplier list"). It never says what to change.

## Scope

- **group**: the problem arises between members or in the structure that connects them (hand-offs, triggers competing, the flow as a whole). Most findings in this skill are group-scope.
- **member**: the problem is contained in one member and does not affect how it connects to the others. Report a member-scope finding only when it matters to the group's behavior (for example, a member that contradicts its own stated purpose in a way another member relies on). Exhaustive single-skill review is a different task.

## Type

Decide with one question about the design, not about a literal reading of the text: **imagine the same design written without slips (names aligned, every needed line present). Would the problem remain?** A literal reading would leave a wrong name or a missing line in place, so it cannot be the test.

| Answer | Type | Meaning |
|---|---|---|
| Yes, it remains | **concept error** | The design idea is flawed, contradictory or impossible. Written without slips, it would still fail. |
| No, it disappears | **execution error** | The idea is sound, but the text does not carry it: a wrong name, a missing line, a mismatched field. |
| The text cannot tell | **unverifiable** | The outcome depends on something outside the evidence: an external tool or service, runtime state or model behavior, or a file that is not in the group. |

Examples:

- Two steps each wait for the other's output before starting, and neither can be started by a user → concept error (the loop has no way in).
- Step A writes `vendor`, step B reads `supplier` → execution error (the pipeline idea is fine; one name is wrong).
- Step B calls `compliance-check`, which is not in the folder and whose output format is defined only there → unverifiable.

If you cannot decide between concept and execution, look at whether fixing it would change how members connect (concept) or only the content of one connection (execution). That is a way to *classify*, not a license to propose the fix.

## Group-level checks

Run each check. The "Where to look" column says which Phase 2 check or part of the cards suggests candidates; every candidate must be confirmed in the files.

| Code | Check | Where to look |
|---|---|---|
| G1 | **Hand-off mismatch**: name, fields, format, location, units or cardinality differ between what one member produces and what the next expects | map check 4 (mismatches) |
| G2 | **Unwired hand-off**: an output nobody consumes, an input with no producer, or a one-sided or implicit hand-off | map checks 1, 2 and 10; hand-offs whose status is not `explicit` |
| G3 | **Dangling reference**: a member refers to a member, file or tool that is not in the group | map check 3; unresolved paths in `boundary.md` |
| G4 | **Trigger overlap or conflict**: two members claim the same request, or triggers contradict each other, so routing is ambiguous | map check 5 |
| G5 | **Coverage gap**: a request class implied by the group's purpose, or a stage of its flow, has no member whose trigger covers it | purpose vs triggers, trace dead ends |
| G6 | **Contradiction**: two members assert incompatible rules about the same thing (naming, ordering, ownership of a file, who decides) | map checks 8 and 9; reading the rules side by side |
| G7 | **Incompatible assumptions**: units, language, environment, tools, existing state or run order differ between members | map check 9 |
| G8 | **Orchestration gap**: a multi-step flow with no one specifying the sequence or who starts the next member; competing orchestrators; a cycle with no stated start or end; members unreachable from any entry point | map checks 6, 7 and 10 |
| G9 | **Verification gap**: no member checks the final output, validates a hand-off, or defines what to do when a hand-off is empty or invalid | map check 10 (hand-off completeness) |
| G10 | **Vocabulary drift**: the same word means different things in different members, or one thing has several names | map check 8 |
| G11 | **Parallel or duplicate members**: two members cover the same responsibility, for example two versions of the same stage side by side | map check 5; similar ids or similar outputs |
| G12 | **Unclear boundary**: a member is referenced but missing, versions are mixed, or it is unclear whether a member belongs to the group | `boundary.md` problems and group documents |

A single underlying problem can show up under several codes. Report it once under the code that best names it and mention the others in the observation.

## Cross-reference to MAST failure modes

The MAST taxonomy (Cemri et al., "Why Do Multi-Agent LLM Systems Fail?") groups multi-agent failures into specification issues, inter-agent misalignment and task-verification failures. The mapping below is off by default; add a `MAST ref` line to findings only when the user asks for it. It is a label, not evidence, and a loose fit is worse than no label.

| MAST mode | Closest checks |
|---|---|
| FM-1.2 Disobey role specification | G4, G11 |
| FM-1.5 Unaware of termination conditions | G8 |
| FM-2.2 Fail to ask for clarification | G7, G9 |
| FM-2.4 Information withholding | G2 |
| FM-2.5 Ignored other agent's input | G1, G2 |
| FM-2.3 Task derailment | G5, G8 |
| FM-3.1 Premature termination | G8, G9 |
| FM-3.2 No or incomplete verification | G9 |
| FM-3.3 Incorrect verification | G9 |

MAST describes failures observed in running systems. This skill reads instructions, so it finds *conditions that make such failures likely*, not failures that occurred. Word findings that way.

## Confirmed vs unverifiable

A finding is **confirmed** only if the quotes (or the stated absence search) establish it by themselves. If establishing it needs a guess about behavior, mark it **unverifiable** and say in `Unverifiable because` what is missing. Do not downgrade a real problem to unverifiable to avoid a verdict, and do not upgrade a doubt to confirmed to make the report look decisive.

Unverifiable is also the right type for claims about *absence in places you did not look*. If you searched only the member's SKILL.md and the logic could live in a referenced file you did not open, open it or mark the finding unverifiable.

## What is not a group-level finding

- Style, length or wording problems inside a single skill that do not change how it connects to others.
- Disagreement with the group's design choices when the files are consistent with each other. This skill checks that the group *fits together*, not that you would have built it differently.
- Anything you would only know by running the group. Note it under "Limits of this analysis".
