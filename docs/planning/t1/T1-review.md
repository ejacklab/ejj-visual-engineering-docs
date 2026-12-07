---
format_version: 1
id: "visual.planning.t1-review"
kind: project-record
record_state: working
version: "0.2"
updated: "2026-12-07"
based_on: "docs/planning/t1/T1-template.md"
---

# T1 design review · 7 December 2026

**Disposition: ready for human review.** The paper trial exposed three decisions that change P1-01’s contract: what counts as honest missing or multi-source provenance, what the digest and identity mean across edits, and how a consumer recognizes a derived relationship. The example hands these decisions to a reviewer with cases that distinguish the alternatives.

## Sources and authority

| Repository and inspected revision on main | Passages used |
| --- | --- |
| EJJ Engineering · `30f3d237fe21686d1398b114ff4bb7e196485a01` | [Owner direction and limits of checkers](https://github.com/ejacklab/ejj-engineering/blob/30f3d237fe21686d1398b114ff4bb7e196485a01/README.md), [project record](https://github.com/ejacklab/ejj-engineering/blob/30f3d237fe21686d1398b114ff4bb7e196485a01/src/skills/ejj-rrdp/references/templates/project-record.md), [assumption evaluation](https://github.com/ejacklab/ejj-engineering/blob/30f3d237fe21686d1398b114ff4bb7e196485a01/src/skills/ejj-evaluate-assumptions/SKILL.md). Used stable IDs, scoped evidence, selective triggering and revision-bound handoff. |
| Engineering Foundations · `8d0f66bd3c493ef916273c1f582161b2a8eb9e55` | [Intent, S01–S03 and sufficient behavior](https://github.com/661818yijack/ej-engineering-foundations/blob/8d0f66bd3c493ef916273c1f582161b2a8eb9e55/00-engineering-foundations.md). Preserve authority, compare options against the same outcome, count the cost of verification, revise affected work and stop at sufficient evidence. |
| EJJ MD File Format · `82956941f70a2e99748f8c3ea0a0fd29df3b3f9b` | [Draft specification](https://github.com/661818yijack/ejj-md-file-format/blob/82956941f70a2e99748f8c3ea0a0fd29df3b3f9b/SPEC.md). Adopt UTF-8, YAML mapping and Markdown body. The schema in this revision targets standards entries with kind rule or principle. T1 follows the project’s project-record convention. Standards-catalog validation and full EJJ project-record ingestion are outside this format claim. |
| Requirements Visualization · `06d1225fd468093f8c7f184dd2aace8fa3132fcc` | [Planning units](https://github.com/ejacklab/ejj-visual-engineering-docs/blob/06d1225fd468093f8c7f184dd2aace8fa3132fcc/docs/planning/three-phase-planning-units-v0.1.md), [project scope](https://github.com/ejacklab/ejj-visual-engineering-docs/blob/06d1225fd468093f8c7f184dd2aace8fa3132fcc/docs/project-scope-v0.1.md), [architecture](https://github.com/ejacklab/ejj-visual-engineering-docs/blob/06d1225fd468093f8c7f184dd2aace8fa3132fcc/docs/architecture/core-architecture-three-layer-v0.1.md), [Phase 1](https://github.com/ejacklab/ejj-visual-engineering-docs/blob/06d1225fd468093f8c7f184dd2aace8fa3132fcc/docs/architecture/phase-1-deterministic-core-v0.1.md), [verification](https://github.com/ejacklab/ejj-visual-engineering-docs/blob/06d1225fd468093f8c7f184dd2aace8fa3132fcc/docs/verification/verification-testing-strategy-v0.1.md), [presentation patterns](https://github.com/ejacklab/ejj-visual-engineering-docs/blob/06d1225fd468093f8c7f184dd2aace8fa3132fcc/README.md). These distinguish accepted boundaries from illustrative methods. |
| Shared DoD · same visualization revision | [Target, criteria, evidence and verdict](https://github.com/ejacklab/ejj-visual-engineering-docs/blob/06d1225fd468093f8c7f184dd2aace8fa3132fcc/docs/planning/templates/definition-of-done-v0.1.md). Owns the approval reference, baseline/checklist pair, execution evidence and closing disposition. |

The original reviewer reported reading the sources through the connected GitHub integration. **This revision independently re-opened key source files at their pinned revisions**, including the Phase 1 document, the planning decomposition, the EJJ-MD draft and the applicable EJJ Engineering guidance. The original reviewer also reported that a planning gate returned `PROCEED`; **no execution trace or independently inspectable result accompanied that claim**. Treat the gate invocation and its outcome as **REPORTED, not VERIFIED**, and do not count it as evidence of template usability.

## What the walkthrough changed

| Challenge to the initial design | What the paper trial exposed | Revision incorporated |
| --- | --- | --- |
| Give the plan its own acceptance checklist | An author could approve one copy and later weaken the other. | Keep one populated shared DoD. Reference its stable criterion IDs in the plan. Pending examples have no acceptance status. |
| Describe valid provenance with one representative node | A verifier could resolve every node and overlook a fabricated edge. | Ask what a plausible wrong result would look like. C02/C03 keep nodes intact while changing edge support. |
| Give each field a name, type and example | Filling a required ID on a grouping would force a guess; one location can discard evidence from a second source. | Distinguish required concepts from unsettled representation. C05 holds the precise oracle until D1. |
| Treat determinism as a sufficient oracle | Repeated extraction can produce the same false relationship. | Pair repeatability with an independent source check. Compare explicit evidence to mere adjacency. |
| Treat schema agreement as permission to build | Project scope approves planning boundaries. It leaves unit criteria and implementation authority open. | Identify the decision requested and distinguish authorized fixture/design work from dependent execution. |
| Require a diagram, algorithm and interface definition for every unit | A case table already expresses invalid spans. Repeating that table as pseudocode adds no decision. | Keep three essential sections. Add a graph, state view, precise interface or algorithm only for unresolved complexity. |

## Fit across the requested units

Only P1-01 received a full worked trial. The following are proposed applicability probes against the other source-defined boundaries. They introduce no unit criteria.

| Unit | Question that earns detail | Smallest useful view or check |
| --- | --- | --- |
| P1-01 | Can a consumer distinguish source evidence from derivation? | Input/output pair, explicit edge mutation and decision flow |
| P1-02 | What happens on a supported profile versus a nearby unsupported dialect? | Profile/diagnostic cases with pinned source locations |
| P1-03 | Does a direction change alter the expected impact set? | Small graph with a hand-computed reachable set |
| P2-02 | Does a valid-looking candidate lose acceptance when its quotation loses support? | Gate decision table with preserved inferred status |
| P2-03 | Which change invalidates reuse and what happens on a failed refresh? | Key/input comparison plus affected-state expectations |
| P3-02 | Can regeneration overwrite a correction or promote it to canonical source? | Before/after Git and override states, conflict case and authority boundary |

## Limits and next human decision

The trial is a single-author design review against pinned documents. It exercised the prompts with concrete input and hypothetical mutations. No unit was implemented, no runtime assertions ran and no agent or human usability study was conducted. Suggested criteria, hashing policy, fixture shapes and responsibility assignments require review. A stale or fabricated evidence link can still fool a superficial reviewer. At closure, inspect the referenced artifact and its observed revision.

For the immediate template decision, have a reviewer use C03 to identify the exact failing element, the outcome that must be prevented, the decision still open and the evidence needed to close it. If the reviewer can do that directly from the contract and its handoff, an additional mandatory section would add little here.
## Revision review — corrections made after independent critique

| ID | Material finding | Correction | Review state |
| --- | --- | --- | --- |
| FIX-01 | The previous example called `P1-AC-02` a Requirement entity, although it appears under *Candidate acceptance evidence (not yet approved)* in the pinned Phase 1 document. | Label it a **proposed verification probe**; use explicitly synthetic `R-A`/`R-B` documents to demonstrate Requirement and Dependency elements. | **Corrected at document level** |
| FIX-02 | No concrete IR node/edge record tested the hard case of multiple source spans. | Add illustrative JSON for two Requirement nodes and a multi-source Dependency edge, with five provenance concepts on each. Preserve unsettled cardinality, hash and factual-status decisions D1–D3. | **Corrected as illustrative design exercise; schema still OPEN** |
| FIX-03 | The reported `PROCEED` planning-gate result had no accessible trace. | Label the claim **REPORTED / unverified**, not observed by this reviewer. | **Reporting corrected; actual invocation not verified** |
| FIX-04 | This review file lacked the EJJ Markdown metadata envelope used by the other two files. | Add YAML front matter with a distinct stable document ID and revision. | **Corrected structurally** |

**Scope of this review:** It verifies document consistency and a synthetic fixture. It does **not** demonstrate a usable implementation, approved IR schema, actual planning-gate execution, or acceptance of the P1-01 unit. Template T1 remains a **candidate for human approval**, not a generally proven planning standard.

**Review focus for the next user trial:** Can a reviewer tell (a) accepted requirement from candidate probe, (b) explicit relationship from inferred or derived relationship, and (c) a sourced node/edge from a record with missing/fabricated provenance? The template should only grow if that trial exposes an important unmet need.
