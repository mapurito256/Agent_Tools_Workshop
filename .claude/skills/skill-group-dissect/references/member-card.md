# Member card

A member card is the per-member record that the group analysis is built on. It captures what one skill or agent says about its own trigger, inputs, outputs and links to others, always with the text that supports it. The interface map is built from the cards, so a card must contain only what the member's files actually say.

## Contents

- Card template
- How to fill each part
- Quoting rules
- Subagent brief (for parallel dissection)
- Reusing earlier dissections

## Card template

One markdown file per member at `group-dissect/cards/<id>.md`. Use lists, not tables, so quotes containing `|` do not break the layout.

```markdown
# Card: invoice-intake

- **kind:** skill
- **path:** invoice-intake/SKILL.md
- **role:** Extracts invoice data from PDFs.
- **entry point:** yes — a user request can start here (trigger below)

## Stated purpose
- "Part of the invoice pipeline: intake, then validate, then approve, then report." — `invoice-intake/SKILL.md:8`

## Triggers
- "Use when the user uploads invoices or asks to process, import or ingest invoices." — `invoice-intake/SKILL.md:3`

## Inputs
- `invoice PDFs` — kind: file; source: user; format: pdf; required
  - "The user uploads one or more invoice PDFs." — `invoice-intake/SKILL.md:11`

## Outputs
- `invoices.json` — kind: file; consumer: member:invoice-validate; fields: vendor, invoice_number, due_date, total, line_items; format: json
  - "Write all extracted invoices to `invoices.json` with the fields `vendor`, ..." — `invoice-intake/SKILL.md:16`

## References
- `invoice-validate` — target kind: member; relation: hands_off_to; instructed: yes
  - "hand off to `invoice-validate` with `invoices.json`" — `invoice-intake/SKILL.md:17`

## Orchestrates
- none

## Assumptions
- Amounts are integer cents — category: unit
  - "Amounts are stored as integer cents (for example $12.50 is stored as 1250)." — `invoice-intake/SKILL.md:15`

## Vocabulary
- `total` — invoice total in integer cents
  - "Amounts are stored as integer cents" — `invoice-intake/SKILL.md:15`

## Unknowns
- Whether the OCR step is a script or a model call.
```

## How to fill each part

**kind / path / role.** `kind` is `skill`, `agent`, `command` or `other`. `path` is relative to the group root, so locations resolve. `role` is one line in your own words and carries no quote.

**Stated purpose and triggers.** Quote the frontmatter `description` and any "when to use" section. Several short quotes are better than one long one. `entry point` answers: *can a user request start here?* (`yes`, `no`, `unclear`), with the reason.

**Inputs.** Everything the member needs before it can work: files, fields or columns inside a file, user text, parameters, environment, tools.
- `source`: `user`, `external`, `member:<id>`, or `unspecified`. Use `member:<id>` only when the text says the input comes from that member. If the text names a file but not where it comes from, write `unspecified`.
- `fields`: the keys, columns or properties the member actually relies on. Leave it out when the text names none.
- `required`: say `optional` only when the text says so.

**Outputs.** Everything the member produces that something else could consume: files, fields, messages, state.
- `consumer`: `member:<id>`, `user`, `none` (explicitly terminal), or `unspecified`.
- Add `final` when the output is the deliverable the user receives.

**References.** Every mention of another member, tool, file or external system.
- `relation`: `invokes` (this member calls the target), `hands_off_to` (this member passes work or output to the target), `expects_from` (this member waits for the target's output), `reads` (reads a file the target produces), `mentions` (talks about it without any instruction).
- `instructed`: `yes` only if the text tells the model to do something with it. A passing mention is `no`. This distinction decides whether a link is *explicit* or merely *implicit*.
- `target kind`: `member`, `tool`, `file`, or `external`.

**Orchestrates.** Member ids this member sequences or dispatches, only if the text says it does.

**Assumptions.** Things the member takes for granted that another member could contradict. Category is one of `unit`, `environment`, `order`, `state`, `language`, `tooling`, `other`. Units, encodings, paths, who runs first and what state already exists matter most.

**Vocabulary.** Terms with a specific meaning in this member (field names, status words, role names). Record a term when the same word appears in other members or could be read two ways.

**Unknowns.** What you could not determine from the text. This feeds the *unverifiable* findings, so be honest here instead of guessing.

## Quoting rules

- Every claim about the member carries a quote and a location (`path:line` or `path:start-end`, relative to the group root). The exceptions are `role` and Unknowns, which are in your own words.
- Copy the quote from the file while it is open in front of you. Short is fine; use `...` inside a quote to skip text. Do not alter wording, merge sentences or fix typos.
- If a claim is your inference (no single line states it), write `[INFERENCE]` instead of a quote. Inferred items cannot carry a finding on their own.
- Quote the *source of the claim*, not a nearby heading.
- Get line numbers from the file itself, not by counting from memory. A wrong line number is a failure in the verification pass.

## Subagent brief

When dissecting members in parallel, give each subagent a self-contained brief (it cannot see this conversation). Use this template, filling the bracketed parts:

```
Objective: Produce one member card (markdown) for the skill/agent at [ABSOLUTE PATH], as part
of a group audit. You are describing what this member says about itself, not judging it.

Read: [MEMBER FOLDER or FILE], including its SKILL.md and every file in references/,
scripts/ and assets/ that SKILL.md points to. Group root for locations: [GROUP ROOT].

Output: write the card to [OUTPUT PATH]/cards/[ID].md following the template in
[PATH TO references/member-card.md] (read that file first). Reply only with the path and a
three-line summary: role, number of inputs/outputs, anything you could not determine.

Boundaries: read-only on the group. Do not read other members. Do not evaluate quality,
suggest fixes or compare with other members. Copy quotes verbatim from the open file with
path:line locations; if a claim has no direct text, mark it [INFERENCE]. If something is
unclear, put it under Unknowns instead of guessing.
```

After the subagents return, spot-check the quotes in each card that a finding will rest on by opening the cited line.

## Reusing earlier dissections

A dissection from another run or tool is a starting point. For each claim in it, check the quote against the current file. If the quote is gone or the file changed in a way that affects the claim, the dissection is stale for that member: redo the card and say so in the report's boundary section.
