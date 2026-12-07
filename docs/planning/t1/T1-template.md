---
format_version: 1
id: "visual.planning.t1"
kind: project-record
record_state: working
version: "0.2"
updated: "2026-12-07"
based_on: "https://github.com/ejacklab/ejj-visual-engineering-docs/blob/06d1225fd468093f8c7f184dd2aace8fa3132fcc/docs/planning/templates/definition-of-done-v0.1.md"
---

# T1 · Deterministic and contract engineering plan

**Use one copy per planning unit.** Give the copy a stable unit-specific ID. Set its date, version and `based_on` to the actual planning baseline. Replace prompts with the decisions an implementer needs. Keep the three sections below. Remove authoring instructions and unused conditional detail before handoff.

[Boundary](#boundary) · [Contract](#contract) · [Handoff](#handoff)

## Boundary

**〈Unit ID and name〉 · 〈decision requested and current authority〉**

〈Who needs what result, why it matters, and the smallest observable deliverable. Identify what this unit owns, what a neighbor supplies or consumes, and which constraints must survive success and failure.〉

| Source at exact revision and locator | Binding outcome, constraint or dependency |
| --- | --- |
| 〈link to authoritative passage and its existing ID〉 | 〈what an implementer must preserve〉 |

Use **source fact** for what an examined record actually says, **proposal** for a design awaiting agreement, **example** for an illustration and **open** for a decision still needed. Also carry the **status of the cited source statement**: a candidate acceptance probe, draft or proposed criterion is **not** an accepted requirement simply because it has an ID or appears in a source document. For an accepted choice, give its decision reference and scope. Record conflicting authorities where they change behavior.

## Contract

| Case / source or criterion ID | Input and precondition | Observable output or state, including failure effects | How a reviewer can distinguish success from a plausible wrong result |
| --- | --- | --- | --- |
| 〈stable ID〉 | 〈specific fixture or condition at the real boundary〉 | 〈result visible to the consumer, plus state that must survive〉 | 〈independently derived expectation or comparison〉 |

Keep the status of each input and expected result explicit: an illustrative fixture or proposed oracle is not an approved source requirement or executed observation. Use enough cases to distinguish the promised behaviors. Include a meaningful adverse case when bad input, a retry, or a partial result can change the outcome. Identify the producer and consumer, the unit of comparison, and conditions held fixed for repeatability. Link precise schema, fixtures or reference data once they exist. Cross-reference the shared DoD by ID wherever its criterion already says this.

**Add detail only where two reasonable implementations could disagree.**

| If the disagreement concerns… | Capture the smallest detail that settles it |
| --- | --- |
| Fields, identity, compatibility or ownership | Interface table or annotated input/output pair with invariants and invalid-input policy |
| Ordering, branches or recovery | Decision table, state view or short pseudocode showing the decisive branch and observable effect |
| Topology, data movement or trust boundaries | Labeled Mermaid flow or relationship graph showing who reads, writes, accepts or rejects |
| A consequential unsettled choice | Options and distinguishing case, proposed choice and reason, decision authority, affected cases and work that can continue |
| Long technical material | Link a versioned appendix, specification or fixture at its first use |

## Handoff

| Order or prerequisite | Action and responsible role | Reviewable output and check | Stop or recovery condition |
| --- | --- | --- | --- |
| 〈agreed input or decision〉 | 〈bounded action〉 | 〈artifact, consumer or review method and case IDs〉 | 〈what holds this step and how to resume〉 |

Name the next executable action and its authority. Include a deadline, resource limit, telemetry or migration step only when it changes execution. When evidence changes, reopen affected cases and consumers and retain the other decisions.

**Acceptance record.** Link the unit’s populated [shared Definition of Done](https://github.com/ejacklab/ejj-visual-engineering-docs/blob/06d1225fd468093f8c7f184dd2aace8fa3132fcc/docs/planning/templates/definition-of-done-v0.1.md) and its approval revision, or identify who still needs to agree it. During planning, leave candidate criteria pending. Keep the agreed baseline, checklist, actual evidence and closure verdict in that record. Reference the observed revision, executed cases, actual outputs and material skips there. If an empty run, stale artifact or skipped adverse case could produce the same green result, the affected claim remains open. Use the shared Complete / Incomplete / Blocked rules and name the affected IDs. A plan handoff can be ready while unit verification is pending.
