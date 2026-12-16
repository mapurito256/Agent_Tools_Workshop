---
name: skill-group-dissect
description: Diagnostic audit of a SET of skills or agent definitions treated as one system. Dissects each member, maps how triggers, inputs, outputs and hand-offs connect, finds group-level problems (unwired or mismatched hand-offs, trigger overlap, coverage gaps, contradictions, incompatible assumptions), separates sound concepts from flawed execution, and issues a structural verdict (continue, redo from phases, split into subgroups, or defer). Diagnostic only; it never proposes fixes or a redesign. Use whenever the user wants to review, audit, dissect or sanity-check a group, suite, pipeline, plugin or family of skills or agents together, asks whether skills hand off correctly or overlap, or whether to keep building on or redo a multi-skill design, even if they never say "dissect". Also for Spanish requests such as auditar, diagnosticar o revisar un grupo de skills. Not for reviewing or improving one skill alone.
---

# Skill Group Dissect

Audit a *set* of skills or agent definitions as one system. Each member can be fine on its own while the group fails at the seams: a request never reaches the right member, one member's output is not what the next one reads, or nobody actually specifies the overall workflow. This skill finds those seam failures and says where the structure is sound and where it is not.

**It is diagnostic, not corrective.** The deliverable is a group report and a structural verdict. No fixes, no replacement design. A repair plan written before the structure is understood anchors on the current design and hides the question the reader actually has: *should we keep building on this or not?* Describe what breaks and why; leave remedies to a later step.

Everything here is done by reading files and writing markdown. No code is run. That makes the checks below deliberate steps you carry out, so do not skip them: they are what keeps the report honest.

## Evidence rules (apply in every phase)

- **Quote verbatim, with a location.** Format: `"exact text" — path/file.md:41`. Never put a paraphrase inside quotation marks, and never quote from memory: copy the words from the file you just read. Nothing checks quotes automatically, so the verification pass in Phase 7 is the only safeguard, and one invented quote undermines the whole report.
- **Absence is a claim.** Say what you searched: `(absent) searched B/SKILL.md for any instruction that consumes plan.json`.
- **Label inference.** Anything not directly stated in the files is tagged `[INFERENCE]`; an ordering you deduced rather than read is tagged `[INFERRED ORDER]`. If the group has no stated purpose, say so and mark your reading of its purpose `[INFERENCE]`.
- **Do not guess runtime or external facts.** Behavior that depends on a tool, service, model or file outside the evidence is *unverifiable*. Record it as such instead of deciding either way.
- **No remedies.** If a sentence tells the reader what to change, add, rename or remove, rewrite it as the observable failure ("B reads `supplier`; A writes `vendor`").
- **One term per concept.** member, hand-off, candidate (an unconfirmed observation), finding (a confirmed one), concept, execution. Do not alternate synonyms.

## Workflow

Copy this checklist and tick it off. Each phase ends with a gate: do not start the next phase until the gate holds.

```
- [ ] 0. Boundary      → members listed, missing parts, purpose quoted or marked inference
- [ ] 1. Member cards  → one card per member, every claim quoted (`role` and Unknowns excepted)
- [ ] 2. Interface map → every input/output linked or classified; ten checks run
- [ ] 3. Concept/trip  → division of labor + traced request(s)
- [ ] 4. Audit         → findings with scope, type, quotes
- [ ] 5. Concepts vs execution
- [ ] 6. Verdict       → one of four, justified structurally
- [ ] 7. Report        → written, then verification pass done
```

Work in a folder named `group-dissect/` next to the group (or where the user says): `boundary.md`, `cards/<id>.md`, `map.md`, `report.md`.

### Phase 0: Set the group boundary

1. Explore the path you were given. A *member* is a folder with a `SKILL.md`, a markdown file with frontmatter under an `agents/` or `commands/` folder, or any skill, agent, command or hook definition file the user names explicitly. Skip test folders and a skill's own `references/`, `scripts/` and `assets/` (they are resources, not members).
2. For each member note: id (frontmatter `name`, else folder name), kind, path, its frontmatter `description` (this is its trigger text), size, and bundled files. Note problems: no frontmatter, no description, name different from the folder, two members with the same id.
3. Find how members refer to each other. Search the text of every member (its `SKILL.md` and bundled files) for the id of every *other* member, and for file paths it points to (`references/...`, links). Record each mention with its location, and each path that does not exist. A bare file name that is not found (for example `plan.md`) is often just an artifact the member produces; treat it as a weak lead.
4. Look for group-level documents: a README, a plugin manifest, an orchestrator skill, a shared preamble.
5. Find the stated purpose of the group as a whole and quote it. If there is none, write "No stated purpose found" and your reading as `[INFERENCE]`.
6. Decide the boundary. If the folder holds clearly unrelated skills, state which you included and why and continue; ask only if the boundary would change the verdict. One member is not a group: say so and stop.
7. Write `boundary.md`: member table, mentions between members, unresolved paths, group documents, purpose, missing or unclear components.

Gate: member list, missing/unclear list, purpose quote or labelled inference.

### Phase 1: Dissect each member into a card

Read `references/member-card.md` for the card template, quoting rules and the subagent brief.

- With 4 or more members and a subagent tool, fan out: one subagent per member (batch tiny members), all launched in the same turn with the self-contained brief from the reference. Parallel agents cost many times the tokens of one pass, so with 3 or fewer members do the cards yourself. If you have no subagent tool, do them all yourself, one at a time.
- If the user supplies earlier dissections, treat them as leads, not evidence. Re-read the files and keep only claims whose quotes still match; a dissection with quotes that no longer match is stale, so redo that member.
- Write each card to `group-dissect/cards/<id>.md`.

Gate: every member has a card, and each quote in each card was copied from the file, not remembered. Spot-check the quotes that a later finding will rest on.

### Phase 2: Build the interface map

Read `references/interface-map.md` and follow its procedure: a hand-off table (what each member's output becomes in another member's input, with a hand-off status), the producer×consumer matrix, and ten checks (unmet inputs, orphan outputs, dangling references, mismatches, trigger overlap, entry points and reachability, orchestrators, vocabulary conflicts, shared assumptions, hand-off completeness). Write the results to `group-dissect/map.md`. "None" is a valid result for a check; say so.

Gate: every input and output is linked or classified (user-supplied, external, final deliverable, declared terminal, or unspecified), and all ten checks have a result.

### Phase 3: Describe the group's concept and trip

Write the intended division of labor in your own words, then trace one to three representative requests hop by hop: which member receives it, what crosses each hand-off, and why that member is next. Mark any order the files do not state as `[INFERRED ORDER]`. Where the trace cannot continue (nothing consumes the output, nobody starts the next member), stop the trace there and say so; that stopping point is evidence.

Gate: the division of labor is written, and each traced request ends at a named member or at a stated stopping point.

### Phase 4: Audit group-level problems

Read `references/issue-taxonomy.md`. For each confirmed candidate write a finding with:

- **Scope:** `group` (arises between members or in the structure) or `member` (contained in one member).
- **Type**, decided with this test about the design, not about a literal reading of the text: *imagine the same design written without slips (names aligned, every needed line present). Would the problem remain?*
  - Yes → **concept error** (the design itself is flawed or contradictory).
  - No, the idea is sound but the text fails to carry it → **execution error**.
  - The text cannot settle it (external tool, runtime state, missing file) → **unverifiable**.
- Verbatim quotes with locations, and an **Impact** that states what breaks, with no remedy.

Candidates from the Phase 2 checks are leads. Confirm each against the files before it becomes a finding; discard the ones that do not hold up.

Gate: every finding has scope, type, category, verbatim quotes or a stated absence search, and an impact, and every candidate from Phase 2 is either confirmed or discarded.

### Phase 5: Separate concepts from their execution

List the ideas the group relies on (for example "intake normalizes data before validation") and, for each, whether the idea is sound and whether the current instructions actually implement it. This shows what is worth preserving even if the implementation is flawed. A concept can be sound and unimplemented; a flawed concept can be perfectly implemented.

Gate: every concept the trace or the findings rely on has a row, with both questions answered.

### Phase 6: Give the structural verdict

Read `references/verdict-rubric.md`. Choose one of `CONTINUE`, `REDO_FROM_PHASES`, `SPLIT_INTO_SUBGROUPS`, `DEFER`. The verdict says *where the problems sit* (inside members, in the connecting structure, in particular subgroups, or unresolvable on current evidence). Justify it with the findings and the concept/execution table. Never justify it by counting problems: one concept error in the connecting structure outweighs many execution errors in members.

Gate: exactly one verdict is chosen by the decision procedure, with the extra fields its form requires (determinant fact, subgroup table or recoverable phases).

### Phase 7: Write the report and verify it

Write `group-dissect/report.md` using the exact structure in `references/report-template.md`. Then run the verification pass in `references/verification-checklist.md`: re-open each cited file and confirm every quote and location, check every finding's fields, scan for wording that proposes a change, and check the verdict section. If you have a subagent tool, give that pass to a fresh subagent that has not seen your work (hand it the report, the group folder and the checklist), because a reader who did not write the report catches what the author misses. Otherwise do it yourself in a separate pass, reading from the files and not from memory. Fix every failure, then record the pass in the report's last section.

Gate: the verification pass lists no open failure and is recorded in section 8 of the report.

## Finishing

Reply with the verdict, the three to five findings that drive it, and where the report lives. Do not paste the whole report back. Send `report.md` (and `map.md`) as files where the environment allows.

## Edge cases

- **Agent definitions, commands, hooks:** treat as members when their files are in scope. Their frontmatter `description` plays the role of a trigger.
- **MCP tools, external scripts, services not in the folder:** record as external dependencies. If a hand-off or the verdict depends on their behavior, the finding is *unverifiable*.
- **Members that load other members dynamically** (by computed name): record the reference, mark the target unverifiable.
- **Large groups (more than about 12 members):** cards in parallel; keep the report structure of `references/report-template.md` and group its sections 2, 5 and 6 by the map's components; keep in full the findings the verdict depends on and list the rest in one line each in section 8.
- **Nothing is wrong:** say so. A group with sound structure gets `CONTINUE` and few or no findings; do not invent problems to fill the template.
- **Language:** write the report in the language the user wrote to you. Keep verdict tokens and finding field labels in English so the structure stays consistent.

## Reference files

| File | Read when |
|---|---|
| `references/member-card.md` | Phase 1: card template, quoting rules, subagent brief |
| `references/interface-map.md` | Phase 2: hand-off status, hand-off table, the ten checks, matrix |
| `references/issue-taxonomy.md` | Phase 4: finding format, group-level checks G1–G12, classification tests |
| `references/verdict-rubric.md` | Phase 6: decision procedure for the four verdicts |
| `references/report-template.md` | Phase 7: exact report structure and evidence format |
| `references/verification-checklist.md` | Phase 7: the verification pass |
