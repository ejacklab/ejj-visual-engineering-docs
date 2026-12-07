---
format_version: 1
id: visual.requirements.telemetry-feedback
kind: project-record
record_state: working
version: "0.1"
updated: "2026-12-07"
based_on: "docs/architecture/core-architecture-three-layer-v0.1.md"
---

# Telemetry, Engineer Overrides and Evidence-Driven Improvement

**Decision status:** **ACCEPTED — cross-phase capability and improvement loop** (owner decision, 2026-12-07). Telemetry and use of human corrections as evaluation/improvement evidence are required design directions. The specific listed signals, implementations and techniques illustrate how to deliver that goal; do not interpret them as a complete frozen telemetry schema.

**Source of the decision:** Owner's request to track operational metrics and capture engineer overrides as high-signal training/evaluation data.

**Inherits:** [Project scope](../project-scope-v0.1.md), [three-part core architecture](core-architecture-three-layer-v0.1.md), [Phase 1 deterministic-first scope](phase-1-deterministic-core-v0.1.md) and [verification strategy](../verification/verification-testing-strategy-v0.1.md).

## 1. Purpose and accepted boundaries

**Primary objective:** Make system failures and human corrections observable, preserve their evidence, and use recurring failure patterns to improve deterministic processing or the bounded LLM evaluation suite.

**TM-01 — Operational telemetry:** The system shall make relevant failures, costs and quality signals observable, with sufficient context to locate affected processing stages and distinguish real success from missing measurements.

**TM-02 — Human-override evidence:** When an engineer explicitly corrects a visual/IR interpretation or an LLM inference, preserve the correction as a traceable, durable feedback record, without treating it as automatic permission to edit authoritative specifications.

**TM-03 — Learning loop:** Periodically review observed failure patterns. Where a verified generalizable pattern can be handled reliably by deterministic parsing, ASTs, regexes or heuristics, evaluate moving that behavior to the deterministic layer. Otherwise or additionally, add relevant cases to the curated LLM evaluation corpus and use them to assess future prompt/model changes.

**TM-04 — Source and human authority:** GitHub engineering documents stay authoritative. A rejected inferred edge is not silently regenerated over a saved human override. A correction to a displayed classification is not the same as approval to modify the source specification. Promotion of an inferred link into the canonical spec requires an explicit authorized source change.

**TM-05 — Privacy and proportionality:** Preserve useful diagnostic evidence without assuming permission to export private specifications, source code, raw prompts or personal identifiers to external telemetry/training systems. Collection, retention, redaction and access must be designed for the actual deployment.

These are **product requirements/directions**, not a selected monitoring stack, data backend or implementation plan.

## 2. Operational metrics — illustrative signal catalogue

| ID | Signal | Question answered | Phase |
| --- | --- | --- | --- |
| TM-M01 | Parser error rate | Which sources/formats fail, and how often relative to attempted parses? | Phase 1 onward |
| TM-M02 | LLM latency | Which inference operations are slow, with relevant request and workload context? | Phase 2 onward |
| TM-M03 | Cache hit/miss rate | Is content-addressed caching reducing unnecessary LLM work? | Phase 2 onward |
| TM-M04 | Schema-validation retries/failures | How often must LLM output be retried, rejected or handled as invalid? | Phase 2 onward |
| TM-M05 | Grounding-rejection count/rate | How many proposed claims/links fail source-grounding validation? | Phase 2 onward |
| TM-M06 | Engineer override/correction patterns | Which inferred links and classifications are repeatedly rejected or changed? | When override controls exist (Phase 3 direction) |

**Example measurements are not exhaustive.** Chosen instrumentation must support meaningful denominators, explicit error categories and scoped revision/configuration context. Never confuse a *zero counter* with an unavailable or uninstrumented signal. Do not claim an improvement without comparable before-and-after observations.

**Instrumentation should be proportionate:** Routine counts and timings need not capture entire source documents or high-cardinality user/content identifiers. Exact tooling (e.g., a telemetry SDK, logs, CI artifacts or a repository-backed record format) remains open.

## 3. Human override event — candidate evidence contract

When an engineer performs a meaningful corrective action (examples: deletes/rejects an LLM-inferred dependency, fixes a misclassified requirement, corrects an inappropriate domain grouping or changes a view placement), preserve enough information to reproduce and evaluate what changed.

| Candidate field or concept | Why it matters |
| --- | --- |
| Event identity and action | Distinguish deletion/rejection, classification correction, layout preference or proposed promotion |
| Source document and revision | Evaluate the correction against the actual authoritative text |
| Affected IR node/edge and provenance | Identify which source-backed or inferred claim was corrected |
| Prior value and corrected value/disposition | Form a reproducible before/after case |
| Processing/model/prompt/schema version where applicable | Attribute failure to the relevant producing behavior |
| Human intent/reason when supplied | Avoid assuming every override proves an LLM defect |
| Capture state and review classification | Distinguish recorded, pending review, validated case and accepted fix |

The above is a **candidate contract**, not an approved JSON Schema. The event format may use a version-controlled sidecar/annotation or another storage approach that respects the Git-native source-of-truth direction. An override affecting display state is not automatically a source-spec edit.

**Durability boundary:** A UI must not report a correction as saved unless the selected persistence mechanism confirms it. If recording fails, expose the failure and preserve the engineer's ability to recover the correction rather than silently losing it.

## 4. Proposed improvement loop (algorithm illustration)

```text
ON meaningful engineer correction:
  IDENTIFY affected source revision, IR node/edge and prior output.
  RECORD action, before/after evidence and producer version where relevant.
  PRESERVE the human decision so the next derived view does not
    silently overwrite it.
  DO NOT alter authoritative source requirements unless separately authorized.

PERIODICALLY review a relevant set of correction/failure records:
  GROUP cases by observed behavior, not merely by similar wording.
  CHECK whether each is a real model/parser defect, an unsupported
    inference, a changed requirement, or simply a view preference.
  IF a repeatable, source-grounded deterministic rule could solve it:
    PROPOSE the narrowest deterministic rule.
    TEST positive and counterexample cases before adoption.
    CHECK that valid existing behavior is preserved.
  IF the case reflects LLM variability or interpretation ambiguity:
    CURATE a versioned evaluation case with expected grounded evidence.
    TEST current and proposed model/prompt behavior on the relevant corpus.
  ACCEPT only independently supported changes through the normal
    engineering review process.
  RETAIN the failure evidence and relevant regression cases.
```

**The two improvement routes are complementary, not mutually exclusive.** A failure can motivate both a deterministic guard and an LLM regression case. Moving work out of the LLM is a candidate cost/reliability optimization, **not an automatic rule**: a fragile regex overfitted to one example is not necessarily better than a bounded LLM.

## 5. Phase integration and delivery constraint

| Phase | Telemetry-related work |
| --- | --- |
| **Phase 1: Deterministic Core** | Establish useful parser, IR and rendering diagnostics and tests of their instrumentation; no LLM calls. |
| **Phase 2: Bounded LLM** | Instrument latency, cache behavior, schema/grounding failures and evaluation inputs/outputs within approved privacy boundaries. |
| **Phase 3: Engineer-first workflow** | Capture user corrections/overrides durably, preserve precedence across regenerations, and feed reviewed high-signal cases into tests and evaluation. |

**Deployment issue to design:** The initial delivery direction is a GitHub-driven, potentially static website. A static GitHub Pages site does **not by itself** provide a private durable server endpoint for recording human edits or operational events. Select a privacy-safe mechanism (such as a Git-backed review/export flow, CI artifacts for build telemetry, or a separately authorized service) only when its scope is needed. This does not reopen the website-first decision.

## 6. Verification examples (not fixed acceptance inventory)

| Example ID | Observation that would matter |
| --- | --- |
| TM-E01 | Trigger a known parser error; verify an observable error signal, correct classification and a meaningful attempt denominator. |
| TM-E02 | Force a rejected citation; confirm the rejection increments an appropriate signal without publishing sensitive source text. |
| TM-E03 | Override an inferred edge; regenerate the visual view; verify the recorded human decision survives and source files are unchanged. |
| TM-E04 | Simulate a failure to save the override; verify the UI does not falsely claim the decision was persisted. |
| TM-E05 | Add a recurring error case to deterministic tests or the evaluation corpus; verify real execution against the case and observe regressions. |
| TM-E06 | Test a proposed deterministic replacement on both target cases and counterexamples; verify it does not overfit or degrade valid behavior. |

Use test oracles, datasets and thresholds chosen for the actual implementation. These are **illustrations**, not automatically mandatory six tests.

## 7. Independent design review — ambiguities to resolve later

| Review ID | Material finding | Boundary or disposition |
| --- | --- | --- |
| TM-RV01 | "Telemetry" can accidentally become an entire logging platform unrelated to user value. | **Bounded:** instrument signals needed to diagnose correctness, latency/cost and high-signal user corrections; choose the smallest sufficient implementation. |
| TM-RV02 | A correction event may encode preference, changed input, a parser defect or an LLM hallucination. | **Open classification design:** do not label every override a model bug or training truth without review. |
| TM-RV03 | Human override persistence and repo-source authority can conflict if a UI silently writes back. | **Boundary set:** preserve sidecar/display decisions; require explicit permission for source-spec promotion. |
| TM-RV04 | Private repository content or developer data could leak into telemetry or a training system. | **Open security/privacy design:** establish retention, access, redaction and any data-use consent before capture/export. Internal evaluation candidates are not authorization for external model training. |
| TM-RV05 | Repeated LLM runs can erase a rejection unless the override is applied after generation and resolved against the current source revision. | **Open implementation:** require the selected design to preserve applicable human decisions and handle stale/conflicting overrides visibly. |
| TM-RV06 | Empty counters, missing denominators and cached results can create false performance/quality conclusions. | **Boundary set:** track executed operations and applicable case counts; separate missing data from genuine zero. |
| TM-RV07 | Moving every recurring complaint into regex/heuristics risks brittle rules and regressions. | **Boundary set:** verify scope, counterexamples, source support and overall result before adopting a deterministic replacement. |
| TM-RV08 | A static website cannot automatically persist private override events without a chosen delivery mechanism. | **Open architecture choice:** resolve when designing feedback persistence; do not silently add hosting infrastructure. |

**Review conclusion:** Telemetry is consistent with the accepted deterministic/LLM/Canonical-IR architecture and supports its verification strategy. It is a **cross-cutting capability**, not a fourth architecture layer or a change to the first-phase no-LLM decision. The remaining concerns are detailed design questions, not reasons to block recording the accepted goal.

## 8. Decision boundary

**Accepted:** Capture relevant operational signals; preserve engineer corrections as high-signal evidence; periodically inspect failure patterns; improve reliability by verified deterministic rules and/or curated LLM evaluation cases; respect human authority and the canonical source.

**Still open:** Exact telemetry system, event schema, persistence, collection point, private-data controls, sampling/retention policies, evaluation cadence, thresholds and automatic versus reviewed routing of feedback cases.

**Not authorized here:** Publishing private specifications, sending raw source/prompts/user corrections to third-party model-training services, silently modifying accepted requirements, building a fourth architectural layer, or deploying monitoring infrastructure.

## Change log

- **2026-12-07** — Recorded the owner's telemetry and override-based improvement decision; reviewed authority, privacy, storage, evaluation and deterministic-rule boundaries.
