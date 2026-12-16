# Verification pass

The last phase of every run. Nothing automated checks the report, so this pass is what stands between a plausible report and a trustworthy one. Do it after the report is fully written, and do it from the files, not from memory.

If you have a subagent tool, give this pass to a fresh subagent that has not seen your work: hand it the report path, the group folder and this checklist, and ask it to return a list of failures with the line of the report and what is wrong. A reader who did not write the report finds what its author cannot see. If you have no such tool, do it yourself as a separate pass.

## Contents

- 1. Structure
- 2. Every finding
- 3. Every quote
- 4. Wording
- 5. Verdict section
- 6. Recording the pass

## 1. Structure

- [ ] The report has the eight sections of `report-template.md`, in order.
- [ ] Section 1 has a quoted stated purpose with a location, **or** says "No stated purpose found" (or its translation) and labels the inferred purpose `[INFERENCE]`.
- [ ] Section 4 labels any order the files do not state as `[INFERRED ORDER]`.
- [ ] Section 6 has a table with one row per concept and the columns Concept, Sound?, Implemented by current instructions?, Evidence.
- [ ] Every member named anywhere in the report exists in the boundary table (or is marked as missing from the group).

## 2. Every finding

For each `### F-NNN` heading:

- [ ] The id is unique and ids run F-001, F-002, ... in order.
- [ ] **Scope** is `group` or `member`.
- [ ] **Type** is exactly `concept error`, `execution error` or `unverifiable`.
- [ ] **Category** starts with a code G1 to G12 from `issue-taxonomy.md`.
- [ ] **Members**, **Observation**, **Evidence** and **Impact** are all present.
- [ ] A finding typed `concept error` or `execution error` has at least one evidence bullet: a quote, or an `(absent)` bullet that says what was searched and where when the finding is about something that is missing. An `(absent)` bullet cannot support a claim about what a file says.
- [ ] A finding typed `unverifiable` has an **Unverifiable because** line saying what is missing.
- [ ] The type passes the test: *imagine the same design written without slips (names aligned, every needed line present). Would the problem remain?* Yes → concept error. No → execution error. Cannot tell from the text → unverifiable.
- [ ] Every `(absent)` bullet says what was searched and where.

## 3. Every quote

For every quote bullet in the report (`- "…" — `path:line``):

- [ ] Open the cited file at the cited line.
- [ ] The quoted words appear there, exactly. Differences in capitalization of a heading marker or in markdown emphasis characters do not matter; a changed, added or dropped word does.
- [ ] The line number is correct, or within two lines of the quote for a quote that spans lines. A quote found elsewhere in the file with the wrong line number is still a failure: fix the number.
- [ ] If the quote uses `...` to skip text, each part appears in order in the same passage.
- [ ] The quote supports the claim it is attached to. A true quote beside an unrelated claim is a failure.
- [ ] No paraphrase sits inside quotation marks anywhere in the report, including in sections 2 to 4.

A quote that cannot be found is removed or replaced with the correct text. If the finding depended on it, re-examine the finding: it may be wrong.

## 4. Wording

Read the whole report once for sentences that tell the reader what to change, add, rename, remove or build. They fail even when polite or conditional. Typical forms: "should be renamed", "needs to be fixed", "recommend", "suggest", "consider adding", "the fix is", "it would be better to", "must be added", a section titled Recommendations, Fixes, Remediation or Next steps. Apply the same reading to their equivalents in the report's language (in Spanish, for example, "debería", "se recomienda", "hay que"). Rewrite each as the observable failure, for example "B reads `supplier`; A writes `vendor`" instead of "A should write `supplier`".

Allowed because they describe evidence rather than a remedy: the **Evidence that would settle it** line under a DEFER verdict, and the **Phases recoverable from the sound concepts** line under REDO_FROM_PHASES.

## 5. Verdict section

- [ ] Exactly one `**Verdict:**` line, with exactly one of `CONTINUE`, `REDO_FROM_PHASES`, `SPLIT_INTO_SUBGROUPS`, `DEFER`.
- [ ] `**Where the problems sit:**` and `**Confidence:**` are present.
- [ ] The rationale cites finding ids and concept rows that exist in the report.
- [ ] The rationale does not justify the verdict by counting problems ("there are seven issues"). It says where they sit and what kind they are.
- [ ] The verdict follows the decision procedure in `verdict-rubric.md` in order; if it does not, either the verdict or the findings are wrong.
- [ ] `DEFER` has **Determinant fact**, **Why it is determinant** and **Evidence that would settle it**.
- [ ] `SPLIT_INTO_SUBGROUPS` has a subgroup table (Subgroup, Members, State), and each State is one of `CONTINUE`, `REDO_FROM_PHASES` or `DEFER`.
- [ ] `REDO_FROM_PHASES` has the **Phases recoverable** line (or says none are defined).

## 6. Recording the pass

End section 8 of the report with one line: `**Verification:** <who did it: you or a fresh subagent>; <number of quotes checked>; <what was corrected, or "no corrections needed">`. Be accurate: if you did not check every quote, say how many you checked.
