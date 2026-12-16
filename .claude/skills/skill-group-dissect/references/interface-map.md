# Interface map

The interface map shows how the members connect: what each one hands to the others, whether the connection is actually instructed, and where the connections break. Build it from the *consumer* side: start from what each member expects to receive and ask who produces it. A consumer's expectation is the contract that matters, because it is what fails at run time. Taken together, the expectations also show which parts of each output are used at all; an output nobody consumes is dead weight or a missing link.

You build it by hand from the cards, so work in a fixed order and write each result down in `group-dissect/map.md`.

## Contents

- Step 1: the hand-off table
- Hand-off status
- Mismatch dimensions
- Step 2: the matrix
- Step 3: the ten checks
- Hand-off completeness (check 10)
- Layout of map.md

## Step 1: the hand-off table

Go through every input in every card. For each, look for the output that supplies it:

- an output in another member with the same artifact name (ignore case, folders and file extension), or
- an output whose `consumer` names this member while this input's `source` names that producer, even if the file names differ, or
- an output you judge to be the same artifact under another name. If you pair two items this way, write why in the `basis` column, because a judgment call must be visible.

Do not pair outputs and inputs just because both are called something generic (`output.json`, `result`). Pair them only when the files support it.

Record one row per hand-off: id (`H1`, `H2`, ...), from → to, output → input, basis (`name`, `declared pair`, or `judged: <why>`), status, mismatches. Inputs with no supplier go to check 1; outputs nobody takes go to check 2.

## Hand-off status

Each hand-off gets one status:

| Status | Meaning |
|---|---|
| `explicit` | Both sides state it: the producer says it delivers or hands off to the consumer, and the consumer says it comes from the producer. |
| `one_sided_producer` | The producer instructs the hand-off; the consumer never says it expects or reads it. |
| `one_sided_consumer` | The consumer expects the artifact from the producer; the producer never says it produces or passes it. |
| `implicit` | Neither side says anything; the only evidence is that names or fields line up. |

Control and data flow differ. `invokes` and `hands_off_to` references point from the referencing member to the target. `expects_from` and `reads` point from the target to the referencing member. When a member invokes another and takes the result, record both: an `invokes` reference and an input with `source: member:<id>`.

An *unwired* hand-off is a `one_sided_*` or `implicit` hand-off, or an input with a declared source and no matching output. It may still work in practice, because the model may infer the connection, but the files do not specify it. Report it as unwired, not as broken.

## Mismatch dimensions

For every hand-off, compare producer output with consumer input on:

- **Name**: different artifact names for the same hand-off.
- **Fields**: fields the consumer relies on that the producer does not list. Extra producer fields are informational. Compare after ignoring case and punctuation (`due_date` and `dueDate` are the same).
- **Format**: json vs csv, file vs message, one file vs many.
- **Location**: a different path or directory for the same artifact.
- **Units and semantics**: cents vs dollars, UTC vs local time, ids vs names. These live in the cards' assumptions and vocabulary, not in the fields list, so read them side by side.
- **Cardinality and timing**: one record vs a batch; synchronous return vs a file picked up later.
- **Starter**: who triggers the next member. A pipeline where each step says "pass to the next" but no one says who actually starts the next skill has a hand-off without a trigger.

## Step 2: the matrix

Write a table with one row per producer and one column per consumer. In each cell put the hand-off id and a status letter: `E` explicit, `P` one-sided producer, `C` one-sided consumer, `I` implicit. Leave the cell empty when there is no hand-off. For a control-only edge (one member says it hands off to another but no artifact is named), put `R` and the reference in the cell.

## Step 3: the ten checks

Run all ten and write a result for each. "None" is a result.

1. **Unmet inputs.** Inputs that name `member:<id>` as the source but have no matching output. Say whether that member exists and what it does produce. Inputs with source `unspecified` that are required go in a separate line ("no stated source").
2. **Orphan outputs.** Outputs that are not final, not for the user, not marked terminal, and not taken by any input. Also outputs that name a consumer who has no matching input (or does not exist).
3. **Dangling references.** Any reference, orchestration entry, input source or output consumer that points to a member that is not in the group.
4. **Mismatches.** From the hand-off table, every hand-off with a difference on any dimension above. Quote both sides.
5. **Trigger overlap.** Compare the triggers of every pair of members that work in the same area. Ask: could one realistic user request match both descriptions? Note the shared verbs and nouns. Also look for triggers that contradict each other. With many members, compare within the same chain or topic first.
6. **Entry points, reachability and cycles.** List the edges as `from → to` from the matrix. Entry points are the members whose card says `entry point: yes` (a user request can start there, because its trigger covers a request) and, as a separate list, those marked `unclear`, which also count as starting points for the reachability walk. A member with `entry point: no` is not an entry point just because nothing points to it. Follow the edges from the entry points: any member you never reach is *unreachable*, including a member with `entry point: no` that nothing points to. Follow edges from a member until you return to it to find cycles; for each cycle, note whether a user request can enter it and whether anything says how it ends. Group members into components: put two members together if any edge links them, in either direction. More than one component, or a member alone, means separate pieces.
7. **Orchestrators.** Members that sequence others (their card lists orchestrated members, or they instruct two or more invocations). State whether the group's flow needs one and whether one exists. Note competing orchestrators.
8. **Vocabulary conflicts.** The same term used with different meanings in different members, and different terms for what looks like the same thing (field names especially).
9. **Shared assumptions.** For each assumption category (`unit`, `environment`, `order`, `state`, `language`, `tooling`) that appears in more than one member, put the statements side by side and say whether they agree.
10. **Hand-off completeness.** See the next section.

## Hand-off completeness (check 10)

A hand-off that works needs more than a matching file name. For each hand-off in the trace, check whether the files say:

1. **What crosses**: the artifact and its fields.
2. **Format and place**: how and where it is passed.
3. **Who starts the consumer**, and with what instruction or objective.
4. **Boundaries**: what the consumer is and is not expected to do with it.
5. **Empty or failed case**: what happens if the artifact is missing, empty or invalid.

Items 3–5 are the ones most often absent. Missing items are evidence for findings (G2, G8, G9 in the taxonomy); they are not findings by themselves unless the group's own text implies they are needed.

## Layout of map.md

```markdown
# Group interface map

## Hand-offs
| id | from → to | output → input | basis | status | mismatches |

## Matrix (rows = producer, columns = consumer)
| from \ to | member-a | member-b | ... |

## Checks
1. Unmet inputs: ...
2. Orphan outputs: ...
... through 10.
```

Keep it short: a table row and a line per check. The evidence (quotes) lives in the cards; cite the card and line when a check result matters to a finding, and quote it in the finding itself.
