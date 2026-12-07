---
format_version: 1
id: visual.requirements.verification-strategy
kind: project-record
record_state: working
version: "0.1"
updated: "2026-12-07"
based_on: "docs/architecture/core-architecture-three-layer-v0.1.md"
---

# Verification & Testing Strategy — Accepted Direction, Illustrative Test Techniques

**Decision status:** **ACCEPTED — verification strategy** (owner discussion, 2026-12-07). The owner explicitly stated that the listed test methods, metrics, example graph sizes, example run counts and possible mechanisms are **examples**, not an exact or immutable implementation specification.

**Authority:** [Project scope](../project-scope-v0.1.md) · [Three-part architecture](../architecture/core-architecture-three-layer-v0.1.md) · [Phase 1 deterministic scope](../architecture/phase-1-deterministic-core-v0.1.md).

## 1. What is actually locked

**Goal:** Verify that the system presents source-grounded, useful and stable engineering information. No passing claim without tests that actually ran and meaningful evidence.

**Distinct verification approaches:**

- **TV-01 — Deterministic verification:** Verify deterministic code and contracts with repeatable automated checks, ordinarily in CI on relevant changes/commits. It covers behavior such as parsing, IR integrity, source verification, rendering, layout and performance. This applies from Phase 1.
- **TV-02 — LLM evaluation:** Separately evaluate the variable behavior of the LLM on representative engineering specifications before accepting/releasing LLM capabilities. This applies only after Phase 2 introduces the LLM; it must not cause Phase 1 to call an LLM.

**Boundary rules:**

1. **A test is evidence only if it executes the intended behavior** against identified input and revision and records a meaningful outcome. Empty/silent/skipped passes do not establish correctness.
2. **Grounding and correctness are distinct from JSON schema validity.** A syntactically valid result may still be invented or misleading.
3. **Source documents remain authoritative.** Tests, generated diagrams and model suggestions cannot silently approve or rewrite requirements.
4. **Preserve valid evidence when changing the system.** Recheck impacted guarantees; do not repeatedly redo unrelated verified work.
5. **Approach and exact checks are proportional to the actual Phase and risks.** Example test sizes, sampling counts and numerical thresholds do not automatically become universal acceptance gates.

## 2. TV-01: Illustrative deterministic CI techniques (NOT fixed test inventory)

| Example ID | Example technique | What it could demonstrate |
| --- | --- | --- |
| DT-E01 | Unit tests for parsers | Known Markdown/front-matter, YAML, OpenAPI, ADR or annotation inputs map correctly into structured data; invalid inputs do not create invented meaning |
| DT-E02 | Unit tests for IR merge and validation | Node/edge identity, traceability, conflict handling and deterministic output on fixed inputs |
| DT-E03 | Citation/source-reference verifier tests | Source files, line spans, requirement IDs and hashes resolve to the stated source revision; stale or fabricated locations are rejected or flagged |
| DT-E04 | Golden-file snapshots on fixed IR | Stable normalized graph structure, layout coordinates and meaningful rendered output under controlled conditions |
| DT-E05 | Large-graph performance exercises | Representative scaling behavior, including clustering/filtering or other chosen graceful-degradation techniques |

**Examples only:** `500–2,000 nodes` is a *possible workload*, not an accepted product capacity requirement. Snapshot serialization, latency limits, benchmark datasets, layout tolerance and chosen CI tooling remain to be designed.

**Evidence example:** Report code/source revision, fixture count, actual check execution, baseline, observed output, failures and skipped cases. Do not treat a green check with zero executed relevant cases as verification.

## 3. TV-02: Illustrative LLM evaluation suite (NOT fixed corpus or metric contract)

Maintain representative **real and synthetic engineering specification cases**, including messy, contradictory and incomplete documents, with known expected facts/relationships/ambiguities and source evidence where feasible. Preserve privacy and origin information.

| Example ID | Example evaluation lens | What it could establish |
| --- | --- | --- |
| LM-E01 | **Schema validity** | Whether outputs conform to the approved structured-output/IR contract; accepted records should pass the validator |
| LM-E02 | **Faithfulness / grounding** | Whether extracted nodes/edges are supported by source evidence; the goal is **no invented requirements in accepted authoritative-looking output** |
| LM-E03 | **Recall** | Whether known dependencies and ambiguities are discovered rather than silently missed |
| LM-E04 | **Structural stability** | Whether repeat interpretations of equivalent input generate excessive or misleading node/edge churn |

**Examples only:** "Approach 100%," "zero invented requirements," "minimal graph churn" and **five runs on the same spec** express desired quality or an example evaluation technique; none establishes a complete universal statistical test or approved numeric release threshold. The target of **no invented requirements being presented as source facts** remains a binding source-integrity principle inherited from the architecture. Model errors may be observed and reported without being promoted to source facts.

**Important test pitfall:** Five reads from the *same cache entry* are not five independent LLM evaluations. A stability evaluation should distinguish independently generated outputs from repeated retrieval of one result. Source-location verification alone does not prove that a quoted text logically supports the inferred edge; semantic evaluation is needed where that affects correctness.

## 4. Phase and release boundaries

- **Phase 1 — deterministic first:** Build and exercise suitable automated deterministic verification. No LLM calls to create or evaluate Phase 1 output.
- **Phase 2 — bounded LLM:** Add gated inference and task-appropriate independent evaluation, with tracked model/prompt/schema versions. LLM output is not automatically authoritative.
- **Phase 3 — engineer workflow:** Verify important human decision/override behavior and compatibility with Git-native records when those details are approved.

The earlier **GitHub-driven website** decision remains the initial delivery direction. This strategy does not select a CI service, deployment target or proprietary database.

## 5. Design review — misunderstandings avoided

| Review ID | Potential mistake | Correction / disposition |
| --- | --- | --- |
| VR-01 | Treat every listed example, metric, test count and graph size as a binding acceptance criterion. | **Resolved:** mark examples explicitly; lock verification intent and distinction of pipelines instead. |
| VR-02 | Confuse syntactically valid IR or existing line citations with true semantic correctness. | **Resolved at principle level:** require distinct assessment of source support where material. Exact oracle remains OPEN. |
| VR-03 | Count cache hits as independent LLM test runs and report artificially perfect stability. | **Resolved at principle level:** separate independent inference results from cache behavior; exact execution method OPEN. |
| VR-04 | Make Phase 1 depend on LLM evaluation. | **Resolved:** Phase 1 stays deterministic with no LLM calls. |
| VR-05 | Claim a green test job proves everything even when tests are missing/skipped. | **Resolved at principle level:** require executed-case evidence and scope-specific conclusions. |
| VR-06 | Assume deterministic visual output cannot change after legitimate source/design revisions. | **Resolved at principle level:** compare under controlled equal inputs; validate intended changes separately. |
| VR-07 | Freeze sample metrics before there are representative fixtures or observed baselines. | **OPEN:** derive meaningful test oracles and thresholds during detailed test design, and review them against real cases. |

**Review conclusion:** The strategy aligns with the accepted three-part architecture and deterministic-first Phase 1. The owner's examples are retained as examples, not secretly elevated into a rigid checklist. No implementation or automatic deployment is authorized by this record.

## 6. Open decisions and handoff

**Not yet fixed:** Which exact tests and metrics to run, which thresholds to use, how many evaluation repetitions are necessary, which real/synthetic corpus cases to use, exact CI/release timing, benchmark budgets, semantic-grounding oracle and tooling.

**Next design work:** Select the smallest sufficient checks for actual components and failure modes, create observable pass/fail evidence, test them on representative real cases, and then freeze the project-specific gate definitions for implementation. Do not reopen the accepted scope merely because a particular example technique changes.

## Change log

- **2026-12-07:** Recorded two complementary testing approaches and their evidence principles. Explicitly classified all supplied testing techniques, metrics and numeric values as illustrative following owner's clarification.
