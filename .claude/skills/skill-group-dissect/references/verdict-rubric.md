# Verdict rubric

The verdict answers one question: *given where the problems sit, is it reasonable to continue building on this group as it is?* It is a judgment about structure. It is not a repair plan and not a score.

## Contents

- The four verdicts
- Decision procedure
- Do not count problems
- Qualified and combined verdicts
- Writing the rationale

## The four verdicts

| Verdict | Use when | Where the problems sit |
|---|---|---|
| `CONTINUE` | The connecting structure is sound and can be traced end to end. Problems are inside members, or are execution errors that leave the shape of the group untouched. | members, or individual hand-offs |
| `REDO_FROM_PHASES` | One or more concept errors sit in the connecting structure itself: the division of labor is incoherent, hand-offs are contradictory or impossible, or the flow cannot start or finish as specified. Building on it carries the flaw forward. | the connecting structure |
| `SPLIT_INTO_SUBGROUPS` | The group is really several groups, or the problems concentrate in identifiable subgroups while the rest is healthy. The map shows separate components or dense clusters, and the findings line up with them. | particular subgroups |
| `DEFER` | A fact that would change the verdict cannot be established from the evidence available (a missing file, an external tool, runtime behavior). | unresolved on current evidence |

"Phases" in `REDO_FROM_PHASES` means the distinct stages the group's own sound concepts imply. The report names the phases it can recover from the concepts that hold up (Phase 5 table); it does not design them. If the group defines none, say that no phases are defined.

## Decision procedure

Go in this order and stop at the first that applies.

1. **Is there a determinant unverifiable fact?** A fact is *determinant* if the verdict would differ depending on whether it holds. If yes and it bears on the group as a whole → `DEFER`. If it bears on one subgroup only, go on to step 2 and give that subgroup the state `DEFER`. State the fact, why it is determinant, and what evidence would settle it. Do not defer for facts that would not change the outcome; list those under limits.
2. **Are the problems or the structure localized in subgroups?** If the map has two or more components (or clusters) and the confirmed findings, the differing purposes, or a determinant unknown confined to one subgroup concentrate in some of them → `SPLIT_INTO_SUBGROUPS`. Name each subgroup, its members, and its state (`CONTINUE`, `REDO_FROM_PHASES` or `DEFER`).
3. **Is there a confirmed group-scope concept error in the connecting structure?** → `REDO_FROM_PHASES`.
4. **Otherwise** → `CONTINUE`. Every remaining finding is member-scope, or an execution error that does not alter how the members connect.

A determinant unknown confined to one subgroup does not erase what the evidence shows about the rest: step 2 records it as that subgroup's state. The `**Verdict:**` line always carries exactly one token.

## Do not count problems

The verdict does not depend on how many findings there are.

- Many execution errors across hand-offs, with a coherent structure → still `CONTINUE`.
- A single concept error in the connecting structure (for example, a flow that cannot start) → `REDO_FROM_PHASES`.
- A pile of findings concentrated in one corner, with the rest healthy → `SPLIT_INTO_SUBGROUPS`, not a redo of everything.

The reasoning must refer to *which* findings and *what kind*, citing finding ids and rows of the concepts-vs-execution table.

## Qualified and combined verdicts

State one main verdict on the `**Verdict:**` line. Add nuance underneath, never by listing several verdicts on that line.

- **Per-subgroup states** (for `SPLIT_INTO_SUBGROUPS`): a short table with each subgroup and one of `CONTINUE`, `REDO_FROM_PHASES`, `DEFER`.
- **Conditional note** (for `DEFER`): "If <fact> holds, the structure is `CONTINUE`; if not, `REDO_FROM_PHASES`." This is allowed because it describes how the evidence decides, and it is not a recommendation.
- **Confidence** line: `high`, `medium` or `low`, with one sentence on what limits it.

## Writing the rationale

A good rationale is three to six sentences that:

1. says where the problems sit (members, connecting structure, subgroups, unresolved);
2. names the findings (F-ids) and concept rows it rests on;
3. says why the other three verdicts do not apply, in one sentence each when they are close calls;
4. contains no counts of issues, and no remedy.

Weak: "There are 7 issues, so the group should be rebuilt."
Strong: "All confirmed findings are execution errors at individual hand-offs (F-001, F-003, F-004). The sequence intake → validate → approve is stated by each member and each concept in the table is sound, so the connecting structure holds; the verdict is CONTINUE."
