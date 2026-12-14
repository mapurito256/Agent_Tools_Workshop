# GEM toolkit · v0

A proposed toolkit for creating, auditing, testing and improving context files (AGENTS.md, CLAUDE.md and equivalents) and skills under supervised improvement. This is a draft for review: no tool has been designed or implemented yet.

English version of `kit_herramientas_v0.md`. The Spanish document is the reference version.

**Conventions**

- Page numbers are physical pages of the PDFs in `Papers_PDF/`. In Harness Engineering, page 1 is the Preprints.org cover page.
- Every quotation was checked against the PDF.
- `[inference]`: a design decision with no direct support in the reference base.
- `[external]`: a tool outside the base, found on the web and not thoroughly verified. It was not added to the base.

**Document keys**

| Key | Document (`Papers_PDF/`) |
| --- | --- |
| SWESB | SWE-Skills-Bench.pdf (arXiv 2603.15401v2) |
| SB | SkillsBench.pdf (arXiv 2602.12670v4) |
| AGMD | Evaluating AGENTS.md.pdf (arXiv 2602.11988v1) |
| SR | SkillReducer… Token Efficiency.pdf (arXiv 2603.29919v2) |
| WSI | Why Static Skill Inconsistencies… Risks.pdf (arXiv 2610.18927v1) |
| ASW | Agent Skills in the Wild.pdf (arXiv 2601.10338v1) |
| MSB | MalSkillBench.pdf (arXiv 2606.07131v1) |
| TSAS | Towards Secure Agent Skills.pdf (arXiv 2604.02837v2) |
| SG | SkillGen… Synthesis.pdf (arXiv 2605.10999v1) |
| WPDS | What Prompts Don't Say….pdf (Findings of ACL 2026) |
| PE | Promptware Engineering.pdf (arXiv 2503.02400v1) |
| SASE | Agentic Software Engineering.pdf (ACM TOSEM 2026) |
| PS | Papersmith.pdf (arXiv 2612.04686v1) |
| XY | Agent Skills for Large Language Models.pdf (arXiv 2602.12430v1) |
| AR | Agent READMEs.pdf (ACM TOSEM 35(11), 2026) |
| CAT | Configuring Agentic AI Coding Tools….pdf (arXiv 2602.14690v1) |
| HE | Harness Engineering for Language Agents.pdf (Preprints.org v2) |
| SOK | SoK Agentic Skills….pdf (arXiv 2602.20867v1) |

---

## 1. Toolkit table

Nine tools. The *Evidence* column refers to the list E1 to E26 after the table.

| # | Tool | Phase | Input | Output | Deterministic or LLM | Who decides | Evidence | Existing tools that cover it | Gap it fills |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Contract designer** | Generate | Methodology need; domain; existing AGENTS.md and skill collection | Contract (purpose, trigger, inputs and outputs, acceptance criteria, limits, token budget). Evaluation cases with verifiers, split into development and held-out sets, including negative cases ("must not activate") | LLM assisting with a deterministic template | **Human:** approves the contract, cases and verifiers | E1, E2, E3, E4 | Anthropic's skill-creator, which drafts evals and triggering queries `[external]` | Nobody writes requirements and cases before the component; the Agent Skills standard has no contract |
| T2 | **Contract-driven generator** | Generate | Approved contract. Optional: successful and failed trajectories | Component (SKILL.md with resources, or AGENTS.md). It does **not** generate its own evaluation cases `[inference]` | LLM, with interchangeable generators | — Its output always goes to evaluation | E5, E6, E7, E8 | SkillGen (base, github.com/yccm/SkillGen); skill-creator `[external]` | Generation bounded by contract and budget; output is never accepted without measurement |
| T3 | **Static validator** | Evaluate | One component and its contract | Findings with location, type and static severity: format and schema; missing or short description; tokens against budget; non-actionable content; inconsistencies between documentation, scripts and configuration; paths and commands in AGENTS.md that do not exist | Deterministic (format, tokens, references) and LLM (semantic consistency, non-actionable content) | **Automatic block** only if the component cannot be loaded. Everything else does not block: it is prioritized after execution (T7) | E9, E10, E11, E12, E13 | skills-ref and skref (standard validation); agnix; ctxlint; agents-lint `[external]` | Auditing against the contract, not only the format; one validator for both skills and context files |
| T4 | **Collection auditor** | Evaluate | The whole collection: AGENTS.md, CLAUDE.md and all skills | Conflicting pairs: overlapping triggers, duplicate skills, skill instructions that contradict AGENTS.md or another skill | LLM with semantic similarity | Does not decide. Its findings feed the distractor activation tests (T6) and T7 | E14, E15, E4 | agents-lint detects discrepancies between AGENTS.md and CLAUDE.md `[external]`. Nothing covers conflicts between skills | Conflicts only exist at the collection level; no tool measures them `[largely inference]` |
| T5 | **Security auditor** | Evaluate | Third-party component, or a version with new or modified scripts | Security findings (injection, exfiltration, escalation, supply chain), declared versus used capabilities and, when needed, behaviour observed in a sandbox | Deterministic (patterns, script analysis), LLM (instructions) and sandbox execution | **Automatic block** on a critical finding. **Human:** accepts or rejects the risk of non-critical findings | E16, E17, E18, E19 | SkillScan (base, ASW); Snyk Agent Scan (cited in MSB, p.14); skill-scanner (also checks AGENTS.md and CLAUDE.md); SkillGuard `[external]` | Reasoning jointly over code and instructions; enforcing the contract's limits; re-auditing when content changes |
| T6 | **Paired evaluation bench** | Evaluate | Component that passed T3 and T5; contract cases; agent and model configurations | Per configuration: (a) activation, skills only, with positive, negative and T4 distractor cases; (b) paired effect with and without the component; (c) repairs and regressions per case; (d) cost in tokens, time and calls; (e) stored traces | Deterministic (verifiers, counts, statistics). LLM only as a judge when no verifier exists | **Human:** validates the verifiers and reviews a sample of traces | E20, E21, E22, E23, E7, E8 | Harbor (base: used by SB); skill-creator benchmark mode `[external]`; SWESB code (base) | One protocol for skills and context files; results linked to each contract case and each version |
| T7 | **Trace analyzer and prioritizer** | Evaluate → Improve | Findings from T3, T4 and T5; traces and results from T6 | Findings prioritized by real risk: whether they are reached during execution, which cases and models they affect, and their measured effect (§2.4) | LLM to read traces; deterministic rules to prioritize | — Prepares evidence; does not decide | E24, E21, E7 | None known `[inference]` | Prioritizing by real risk rather than by number of findings |
| T8 | **Improvement proposer** | Improve | Prioritized findings; contract; component | Proposal with: a bounded diff, the finding it addresses, the expected effect and the change in tokens. Allows operations that **remove** content. Every proposal goes back through T3, T5 and T6 before reaching the human | LLM; autonomous techniques only as a source of proposals | — Proposes; never applies | E25, E10, E3, E5 | SkillReducer (base); skill-creator description optimization `[external]` | Proposals tied to evidence and measured before review |
| T9 | **Review gate and registry** | Decide | Evidence pack (§2.2) | Decision (accept, reject, return, publish or retire) with rationale, author and date, stored in git together with the contract, version, configuration and results. Triggers re-evaluation when content, model or harness changes | Deterministic | **Human** | E26, E19, E12, E22 | git and PR review `[inference]`; HarnessCard (HE) as a configuration record | An evidence pack specific to components; traceability between finding, change, effect and decision |

### Evidence cited

**Requirements and contract**
- **E1** · WPDS p.1: «Underspecified prompts are 2x as likely to regress across model or prompt changes». → The contract fixes the requirements so that a version does not depend on the model guessing them.
- **E2** · WPDS p.1: «a systematic process of proactive requirements discovery, evaluation, and monitoring». Also PE p.1: «prompt requirements engineering, design, implementation, testing, debugging, and evolution». → Requirements come before the component.
- **E3** · WPDS p.1: «simply specifying all requirements does not consistently help». → The contract asks only for the necessary requirements, not every possible one.
- **E4** · AGMD p.1: «unnecessary requirements from context files make tasks harder» and «human-written context files should describe only minimal requirements».

**Generation**
- **E5** · SB p.1: «Focused Skills with at most three modules outperform larger or exhaustive bundles». → A limit on modules and tokens in the contract and the generator.
- **E6** · SG p.1: «a human-readable artifact that can be inspected before use».
- **E7** · SB p.7: «Self-generated Skills land below the no-Skills baseline on all three configurations» (−8.1 to −11.5 pp, confirmed in the PDF). → T2 output is never published without going through T6.
- **E8** · SB p.7: «generated packs the solver never discovers». → Activation must be tested as well as effect.

**Static validation**
- **E9** · SR p.3: «Descriptions are poorly calibrated: 26.4% are missing or too short, causing routing failure». The abstract (p.1) says «lack routing descriptions entirely»; the body widens it to «missing or too short».
- **E10** · SR p.1: «over 60% of body content is non-actionable».
- **E11** · WSI p.1: «contractual conflicts are pervasive in practical skill ecosystems, impacting over 64% of all examined skills».
- **E12** · AR p.1: «evolve like configuration code through frequent, small additions». → Validate every version, not just once.
- **E13** · CAT p.1: «Skills predominantly rely on static instructions rather than executable workflows». → Most skills are text only; the validator must cover prose, not just scripts.

**Collection**
- **E14** · SOK p.11: when several skills apply, current systems «lack an explicit conflict-resolution policy». The paper treats this as an open problem.
- **E15** · SWESB p.1: «harmful skills anchor the agent on their own templates and override the task's explicit instructions». → One case of conflict between a skill and the instructions in force.

**Security**
- **E16** · ASW p.1: «26.1% of skills contain at least one vulnerability», and skills with scripts are «2.12× more likely to contain vulnerabilities than instruction-only skills». → T5 always runs when there are new or changed scripts.
- **E17** · MSB p.1: «Supply-chain scanners and prompt-injection defenses each see only one half of a skill». → T5 combines code and instruction analysis.
- **E18** · MSB p.1: it admits samples only if their malicious behaviour «fires inside a Docker sandbox». → Some threats can only be confirmed by execution.
- **E19** · TSAS p.1: «a capability declaration mechanism to which the specification attaches no enforcement semantics». TSAS p.23 proposes «delta-based consent, in which re-approval is triggered only when a content diff exceeds a configurable behavioral threshold». → The contract's limits are verified, and a content change goes back through the gate.

**Paired evaluation**
- **E20** · SWESB p.1: «no standard procedure tests an individual skill before installation». SB p.1: SkillsBench «establishes paired evaluation as the foundation for rigorous measurement of Skill efficacy».
- **E21** · SWESB p.1: it classifies each skill as «Golden (significantly helpful), Ineffective (no significant effect), or Harmful (significantly detrimental)». SG p.1: it measures «repairs (cases where the skill fixes a baseline failure) and regressions (cases where the skill breaks a baseline success)».
- **E22** · SWESB p.3: «40 of 98 skills change sign between two harnesses running the same model». HE p.2: «many reported agent gains may be partly harness-sensitive rather than purely model-driven». → Results are reported per configuration, and the configuration is recorded.
- **E23** · SB p.7: «High Skill Invocation Rate does not guarantee high resolution». AGMD p.1: context files increase «inference cost by over 20%». → Activation, effect and cost are measured separately.

**Prioritization**
- **E24** · WSI p.1: «static defect volume cannot reliably reflect real-world agent performance degradation»; risk is «jointly determined by execution reachability and agent post-execution behavior»; and «weaker models frequently follow erroneous skill specifications».

**Improvement**
- **E25** · SR p.1: «a less-is-more effect where removing non-essential content reduces distraction in the context window». WSI p.1: «Skill repairing consistently improves task success rates, yet the performance benefits exhibit strong model heterogeneity».

**Human decision**
- **E26** · SASE p.10: «a human reviewer should focus on auditing a structured Merge-Readiness Pack. This is a bundle of evidence». PS p.1: «each gate decision is recorded with its rationale and date». XY p.1: «a four-tier, gate-based permission model that maps skill provenance to graduated deployment capabilities».

---

## 2. Flow between tools

### 2.1 Diagram

```
 Need ──► T1 Contract designer ──► [H1] Human approves contract, cases and verifiers
                                          │
                                          ▼
                            T2 Generator (or a hand-written / third-party component)
                                          │
                ┌─────────────────────────┼───────────────────────────┐
                ▼                         ▼                           ▼
       T3 Static validator       T5 Security auditor          T4 Collection auditor
   (cannot load → auto block)   (critical → auto block;       (conflicts → distractors
                │                rest → [H2] human)            for T6, findings to T7)
                └────────────┬────────────┘                           │
                             ▼                                        │
               T6 Paired evaluation bench  ◄──────────────────────────┘
               (DEVELOPMENT cases; per configuration)
               [H3] Human validates verifiers and a sample of traces
                             │
                             ▼
               T7 Trace analyzer and prioritizer
                             │
               ┌─────────────┴──────────────┐
         P1–P2 findings              no findings left to address
               ▼                            ▼
     T8 Improvement proposer       Final evaluation on HELD-OUT cases (T6)
               │                            ▼
  back to T3 → T5 → T6 (development)   [H5] Human: publish, retire or continue
               ▼                            │
  [H4] Human: accept, reject or return      ▼
               │                       T9 Registry
               └──► T9 Registry ──► next iteration (or [H6] stop)

 Re-entry triggers (T9): change of content, model or harness → T3/T5 → T6.
```

### 2.2 Human decision points

| Point | What the human decides | With what evidence | Support |
| --- | --- | --- | --- |
| **H1** · Approve contract | Whether the purpose, trigger, criteria, limits and budget are correct and minimal; whether the cases and verifiers represent real use | Contract; cases with examples; existing collection (to avoid duplicates) | E2, E3, E4 |
| **H2** · Accept security risk | Whether a third-party component with non-critical findings may be executed | T5 findings with their location; declared versus used capabilities; sandbox result if any | E16, E17, E19 |
| **H3** · Validate the evaluator | Whether the verifiers, and the LLM judge when used, measure what the contract asks for | Sample of traces with verdicts; agreement between the judge and human labels | E20 · sampling protocol `[inference]` |
| **H4** · Review a proposal | Accept, reject or return with guidance | **Evidence pack:** diff; finding addressed and its priority; paired effect on development cases per configuration, with interval; repairs and regressions case by case; change in tokens and cost; new findings from T3 and T5; 2 or 3 representative traces | E21, E22, E26 |
| **H5** · Publish or retire | Publish the version; or **retire the component** if it turns out Ineffective or Harmful on the held-out cases | The H4 pack plus the held-out result (once per publication) and the Golden / Ineffective / Harmful classification | E21, E4 |
| **H6** · Stop or reopen the cycle | Stop the cycle or reopen it after a model or harness change | T9 history: iterations, cumulative effect, cost | E1, E22 |

Held-out cases are used only at H5, because if the human saw them at every iteration, they would pick changes tailored to those cases `[inference]`.

### 2.3 What is detected without execution and what requires execution

| Without execution (T3, T4, static T5) | Requires execution (T5 sandbox, T6, T7) |
| --- | --- |
| Format, schema and required fields | Whether the skill activates when it should and not when it should not (E8, E23) |
| Missing or too-short description (E9) | Whether the component improves, does not change or worsens the outcome (E20, E21) |
| Tokens against budget; non-actionable content (E10) | Regressions: cases that used to pass and now fail (E21) |
| Inconsistencies between documentation, scripts and configuration (E11) | Whether an inconsistency is reached during execution and whether the model propagates it (E24) |
| Paths, commands or files cited in AGENTS.md that do not exist | Whether a skill overrides the task's or AGENTS.md's instructions (E15) |
| Overlapping descriptions, duplicates and textual contradictions between components (E14) `[partly inference]` | Which of two conflicting skills the agent picks (activation with distractors) |
| Dangerous patterns in scripts; capabilities used but not declared (E16, E19) | Malicious behaviour through prompt injection (E17, E18) |
| — | Real cost (tokens, time, calls) (E23) |
| — | Dependence on model and harness (E22, E24) |

General rule: **static analysis finds candidates; execution decides whether they matter.** Only failures that prevent loading the component and critical security findings block without execution (E24, E16).

### 2.4 Prioritization by real risk

T7 assigns each finding a priority based on two questions, following E24: is it reached during execution? and what effect does it have?

| Priority | Condition | Action |
| --- | --- | --- |
| **P0** | Critical security finding, or the component cannot be loaded | Block; it is not run in T6 |
| **P1** | Reached in the traces and associated with failing cases or regressions | Goes to T8 first |
| **P2** | Reached, but with no measured effect; or it affects only some models | Goes to T8 if the methodology uses those models (E24: weaker models propagate errors) |
| **P3** | Not reached in any trace | Recorded; fixed only if it reduces tokens without losing effect (E25) |

The number of findings is **not** used to prioritize or as a quality metric (E24). That is why a global score is discarded (§3).

### 2.5 When a change is accepted and when the cycle stops

**Acceptance rule (filter before H4).** A proposal reaches the human only if, on the development cases and in every target configuration, it meets all of the following:

1. **Effect:** the paired effect does not drop, and rises by at least δ if the proposal adds content.
2. **Regressions:** no case that used to pass now fails, beyond a declared tolerance r.
3. **Tokens and cost:** if they increase, the increase must be justified by an improvement of at least δ. Proposals that remove content without losing effect always pass (E25, E5, E4).
4. **Activation:** activation does not get worse, including against the T4 distractors.

δ, r and k are set in the proposal's pilot study `[inference]`.

**Stopping.** The cycle stops at the first of these conditions:

- no P1 or P2 findings remain;
- two consecutive iterations pass without an accepted proposal;
- the budget of k iterations or of cost is reached;
- the human decides so (H6).

The single held-out evaluation (H5) follows `[inference]`.

**Against growth without effect.** There are three mechanisms:

- rule 3;
- the contract's token budget, which T3 checks;
- the option to **retire** the component at H5. Retirement as a valid outcome is supported by E21 (Ineffective or Harmful) and E4 (context files can make outcomes worse).

**Re-entry.** T9 reopens evaluation when content changes (E19, delta-based consent), or when the model or harness changes (E22, E1).

---

## 3. Discarded or merged candidates

| Candidate | Decision | Why |
| --- | --- | --- |
| Single-skill consistency auditor | **Merged into T3** (static validator) | It takes the same input (one component) at the same moment (before execution). Keeping it separate would read the component twice. It is extended to context files: AGENTS.md commands and paths checked against the repository. Its output does not block, because E24 shows that the number of inconsistencies does not predict harm. |
| Collection auditor | **Kept (T4)**, with its dynamic part **merged into T6** | Its input is different (the collection) and conflicts do not exist in an isolated component (E14, E15). But only execution shows which skill the agent picks: so T4 generates distractors and T6 runs them. It is the tool with the least support in the base (§4). |
| Security auditor | **Kept (T5)**, separate from T3 | It runs before any execution of the component, needs a sandbox (E18), combines code and instructions (E17) and has its own decision point (H2). The proposal had it inside the static validator; it is separated because of these three differences. |
| Functional verification | **Kept as T6**, merging **activation tests** and the **cost meter** | Activation, effect and cost come from the same runs; measuring them separately would multiply execution cost. They are reported separately because high activation does not guarantee effect (E23). Context files have no activation test, because they are always loaded. |
| Improver | **Kept as T8**, with restrictions | It does not apply changes; every proposal is measured before it reaches the human; it allows removing content (E25). |
| Cost meter | **Merged**: the static token count into T3 and the execution cost into T6 | It needs neither its own input nor its own moment. |
| Decision log | **Merged with the versioned registry in T9** | The decision and the version must live in the same commit so that traceability does not depend on cross-referencing two logs (E26). |
| Generator that also writes its own evaluation cases (as in the proposal) | **Changed**: cases move to T1 and are approved by the human | If the generator writes its own tests, it can fit them to what it generated `[inference]`. E7 shows that what the model generates on its own is not reliable. |
| Global static quality score (one number per component) | **Discarded** | E24: the volume of static defects does not reflect real degradation. A single number hides what is reached and what is not. |
| Autonomous optimizer as a toolkit tool | **Discarded as a tool**; kept as a source of T8 proposals and as baseline C5 | It contradicts the proposal's supervised improvement. Moreover, the base lacks the work needed to design it (§4). |
| Trace analyzer | **Added (T7)** | Without it, findings cannot be prioritized by real risk (E24) and regressions cannot be explained to the human (E15, E21). |
| Contract designer | **Added (T1)** | Needed to write the requirements before the component (E1, E2, E3). |

---

## 4. Open questions and gaps in the base

### Open questions (require your decision)

1. **Evaluation cases outside the generator.** The toolkit departs from the proposal: cases are written by T1 and approved by the human, not by the generator. Do you accept this? If so, the proposal's tool table needs updating.
2. **Nine tools versus seven in the proposal.** The collection auditor, a separate security auditor and the trace analyzer are added. Should the proposal's architecture be adjusted, or should these be grouped as sub-modules of the seven?
3. **Target configurations.** E22 requires per-configuration evaluation. Which agent and model combinations does your methodology use? They determine the cost of T6 and whether P2 findings are addressed.
4. **Fidelity of context files.** AGMD p.1 says that «coding agents tend to respect their instructions», but there is no rule-by-rule adherence measure. Should fidelity be measured by reading traces in T7, or only the effect in T6?
5. **Thresholds δ, r and k, and the H3 sample size.** They are set in the pilot. Which tasks make up that pilot is still undefined.
6. **Cost of human review.** There is no evidence on how many proposals a person can review or which parts of the evidence pack they use (the proposal's H3). Should the number of proposals per iteration be capped?

### Gaps in the base that block the design

| Gap | Blocks | Missing document (cited in the proposal, absent from the base) |
| --- | --- | --- |
| Conflicts and selection among many skills | T4 and T6's distractor activation tests | Liu et al. 2604.04323 (selection among 34,000 skills). The base only has SOK p.11, which frames it as an open problem. |
| Autonomous improvement and skill evolution | T8 (which techniques to use as proposal sources) and baseline C5 | Meta-Harness, EvoSkill, CoEvoSkills, Meta Context Engineering |
| Continuous evaluation of skills (CI) | Integrating T3 and T6 into CI and re-evaluating when the model changes | AEVAL, ACES, SkillTester |
| Quality-guaranteed generation | Alternatives to SkillGen for T2 | MIND-Skill, SkillFoundry, SkillCenter |
| Human review with an evidence pack | The design of H4 and hypothesis H3 | No empirical studies in the base: SASE is a vision and PS is qualitative |
| Bias of LLM judges | H3 and the use of judges in T6 and T7 | None in the base or in the proposal |

### External tools consulted `[external]`

Not thoroughly verified; several are recent projects whose names are reused by unrelated projects.

- **Agent Skills standard validation:** skills-ref, https://github.com/agentskills/agentskills/tree/main/skills-ref · skref, https://docs.rs/crate/skref/latest
- **Context file linters:**
  - agnix, which also validates SKILL.md: https://github.com/agent-sh/agnix/wiki
  - ctxlint: https://github.com/YawLabs/ctxlint
  - agents-lint: https://giacomo.github.io/agents-lint/
- **Skill security:**
  - Snyk Agent Scan, cited in MSB: https://github.com/snyk/agent-scan
  - skill-scanner: https://pypi.org/project/skill-scanner/
  - SkillGuard: https://github.com/obielin/skillguard
  - skillscan-security, cited in MSB: https://github.com/kurtpayne/skillscan-security
- **Evaluation:**
  - Harbor, used by SB: https://github.com/harbor-framework/harbor
  - Anthropic's skill-creator (evals, with/without-skill benchmark, description optimization): https://claude.com/resources/articles/improving-skill-creator-test-measure-and-refine-agent-skills
