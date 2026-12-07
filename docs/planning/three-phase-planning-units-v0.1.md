---
format_version: 1
id: visual.requirements.planning-decomposition
kind: project-record
record_state: working
version: "0.1"
updated: "2026-12-07"
based_on: "docs/project-scope-v0.1.md"
---

# Requirements Visualization — Three-Phase Planning Decomposition

**Status:** **ACCEPTED PLANNING BASELINE — 13 meaningful planning units** (owner request to estimate and lock the count, 2026-12-07). This is a *planning decomposition*, not a full execution plan, guarantee of effort, final technical design, permission to implement or permanent prohibition against justified regrouping.

**Owner rule:** Plan the whole product **at a high level**, then work one meaningful unit at a time. Decompose further only when a real technical need justifies it. Do not reopen the accepted goal or unrelated decisions whenever one component changes.

## 1. Sources and inherited constraints

- [Accepted project scope](../project-scope-v0.1.md): GitHub engineering documents stay authoritative; website-first delivery and repository-driven updates; respect privacy.
- [Three-part architecture](../architecture/core-architecture-three-layer-v0.1.md): deterministic foundation + bounded LLM + Canonical IR with provenance.
- [Accepted Phase 1 direction](../architecture/phase-1-deterministic-core-v0.1.md): prove visual value **without any LLM calls**; IR, parsers and visual engine.
- [Verification strategy](../verification/verification-testing-strategy-v0.1.md): deterministic verification and separate LLM evaluation; named techniques and figures are *examples*, not a complete fixed checklist.
- [Telemetry and feedback](../architecture/telemetry-feedback-and-learning-v0.1.md): capture useful operational evidence, preserve human corrections, route reviewed patterns into deterministic improvements or regression evaluation.
- **Phase 2 and Phase 3 descriptions** originate in the owner's conversation: their direction is agreed but detailed design has not been committed as a separate specification. The examples of libraries, interface formats and delivery channels are **illustrative options**, not additional mandatory products.

## 2. Locked planning-unit count

| Phase | Purpose | Planning units |
| --- | --- | ---: |
| Phase 1 — Deterministic Core | Establish an accurate, useful, GitHub-driven visual website using deterministic processing only | **5** |
| Phase 2 — Bounded LLM | Add model assistance under structured, grounded, cache-aware and verified controls | **4** |
| Phase 3 — Engineer-First Integration | Make human decisions durable, enable source-authorized workflow changes and turn feedback into improvements | **4** |
| **Total** | | **13** |

**Counting rule:** A unit owns a coherent engineering outcome, its interfaces and enough verification to prove the intended behavior. An algorithm function, a parser format, a metric, a test case or a UI control is **not automatically a separate plan**.

## 3. Phase 1 — Five planning units

| ID | Planning unit | Ownership boundary / completion outcome |
| --- | --- | --- |
| **P1-01** | **Canonical IR and Provenance** | Define model types, identities, node/edge provenance, validation and explicit-versus-derived meaning, with truthful handling of multi-source elements. Produce an agreed, testable data contract. |
| **P1-02** | **Source Ingestion and Parsers** | Read identified source revisions; support the selected profiles for Markdown with front matter, YAML, OpenAPI, ADRs and code annotations; turn explicit source content into verifiable IR. All format-specific parsers belong to this unit. |
| **P1-03** | **Graph and Analysis Engine** | Construct source-supported dependencies; provide impact relationships, source-supported state transitions and Git-revision comparisons without inventing connections. |
| **P1-04** | **Visual Engine and Human UX** | Deliver deterministic layout and readable progressive disclosure, focused views, navigation, and visible source traceability. Evaluate comprehension/visual usefulness with representative engineering questions, not appearance alone. |
| **P1-05** | **Website and GitHub Integration** | Assemble the website and automate relevant repository-change builds; verify source revision integrity, build outcomes, delivery usability and a privacy-safe publishing choice before deployment. |

**Dependency shape:** P1-01 establishes the contract for the others. P1-02 and P1-03 can develop against agreed fixtures/interfaces. P1-04 may develop against fixture IR before all parsers exist. P1-05 can build the delivery path incrementally. **Do not require a complete linear handoff before an early vertical slice.**

**Phase 1 boundary:** No model calls. The deterministic verification and appropriate observability work happen *inside these five units*, not in a separate mandatory plan.

## 4. Phase 2 — Four planning units (high-level only)

| ID | Planning unit | Ownership boundary / completion outcome |
| --- | --- | --- |
| **P2-01** | **Bounded LLM Extraction and Structured Output** | Choose worthwhile unstructured/semi-structured interpretation tasks, bound inputs and outputs, and produce typed IR candidates using the shared contract. |
| **P2-02** | **Grounding, Validation and IR Acceptance Gates** | Verify quotations/locations and source support; reject or flag unsupported claims, preserve inferred status and prevent model output from silently becoming accepted requirements. |
| **P2-03** | **Content-Addressed Caching and Inference Orchestration** | Reuse compatible inference results, invalidate when relevant content or inference configuration changes, and make latency/cost and failure handling visible. |
| **P2-04** | **LLM Evaluation and System Integration** | Curate representative evaluation cases, assess schema/grounding/recall/stability as appropriate, and verify model-derived views integrate safely with the existing website/IR. |

**Phase 2 boundary:** Reuse Phase 1 graph/layout/rendering and Canonical IR, not a second visualization stack. A golden corpus, counts, metrics and release thresholds must be derived from representative failure modes; illustrative numerical examples are not frozen obligations. This unit owns **model-specific release evaluation**, while ordinary tests remain integrated across all units.

## 5. Phase 3 — Four planning units (high-level only)

| ID | Planning unit | Ownership boundary / completion outcome |
| --- | --- | --- |
| **P3-01** | **Human Review and Override Controls** | Provide meaningful engineer actions for layout pinning, inferred-link rejection, classification correction and requests to promote an inferred relation. Differentiate view preferences from source-authoritative decisions. |
| **P3-02** | **Git-Native Override Persistence and Authority** | Keep human corrections durable across regeneration and source revisions; handle conflicts/staleness; preserve provenance. Promotion into canonical source requires explicit authorized source modification, not a silent sidecar rewrite. |
| **P3-03** | **Existing Engineering Workflow Integration** | Fit the product into suitable Git/PR/CI/IDE usage with minimal friction. Local CLI, IDE extension and CI artifact workflows are **options to evaluate**, not separate deliverables that must all be built. Reuse the Phase 1 website where appropriate. |
| **P3-04** | **Engineer Feedback and Continuous Improvement** | Convert reviewed override/failure patterns into useful regression/evaluation cases and/or tested deterministic rules; verify improvements and guard against brittle overfitting. |

**Phase 3 boundary:** General telemetry instrumentation is *cross-cutting*; P3-04 owns the distinctive **feedback-to-improvement workflow**. A proprietary database, additional backend, new MCP tool or multiple alternative client applications are not required by this grouping.

## 6. Cross-cutting responsibilities — zero extra standalone plans

The following must be included in the applicable work, with meaningful checks, but are **not separate top-level planning units solely for administrative symmetry**:

- **Verification:** Tests execute real relevant cases; no vacuous green checks; each plan produces scoped evidence and identifies what was not checked.
- **Telemetry:** Emit signals that diagnose actual failures/costs and preserve feedback at the stage where the behavior exists; no Phase 1 LLM instrumentation requirement.
- **Security and source integrity:** Protect private repository information, retain revision/provenance identity, and never promote model suggestions to authoritative requirements without authorization.
- **Integration checks:** Check contracts at boundaries (parser → IR, IR → graph, IR/graph → UI, LLM candidates → gates, override → persisted state). Do not introduce a separate plan unless integration reveals an independent material engineering objective.

## 7. Why this is the minimum coherent split

| Split decision | Rationale |
| --- | --- |
| **Five** in Phase 1, rather than the existing three broad workstreams | The existing visual-engine scope contains graph analysis, presentation and website delivery with distinct outputs/risks; splitting those into P1-03, P1-04 and P1-05 prevents one oversized “visual engine” plan. |
| **Four** in Phase 2 | Extraction, grounding/acceptance, cache/orchestration and model evaluation have different failure modes and evidence needs; each supports a coherent independently reviewable outcome. |
| **Four** in Phase 3 | User interaction, Git-native decision persistence, workflow delivery and feedback-driven improvement are distinct outcomes; separate only at this level. |
| No plan per parser/metric/UI view | They are subfeatures or test techniques of an existing coherent unit, not separate planning objectives. |
| No new “testing plan” or “telemetry plan” by default | Both are quality and evidence requirements that must run where the component works; this avoids documentation-only verification. |

## 8. Planning control and change policy

1. **Locked planning baseline:** 5 + 4 + 4 = **13 planning units**. Keep their ownership boundaries and IDs stable for planning and reporting.
2. **Detail only the next applicable unit:** For work about to begin, derive its requirements, interfaces, acceptance evidence, design and execution steps. Other units remain high-level until needed.
3. **No goal drift:** Reuse the accepted scope/architecture and each completed contract; revisit only a proven affected boundary.
4. **Evidence-based adjustment:** A unit may be merged, split or reframed if actual design/testing shows the boundary is wrong. Record the reason, impact and updated plan mapping, without losing previously accepted work. Changing the count requires an explicit recorded planning revision rather than silently adding units.
5. **No implied implementation authority:** This record commits to how the work is **organized**. Detailed technology, staging, dates, personnel, thresholds, and deployment are still open.

## 9. Quick consistency review

| Review ID | Risk checked | Outcome |
| --- | --- | --- |
| PD-R01 | Phase 1 accidentally depends on model calls | **PASS:** Phase 1 is explicitly deterministic only. |
| PD-R02 | LLM adds new sources of truth | **PASS:** Phase 2 uses shared IR and grounding gates; source authority preserved. |
| PD-R03 | Example delivery mechanisms become mandatory | **PASS:** CLI/IDE/CI alternatives remain options. |
| PD-R04 | Verification and telemetry duplicated as top-level implementation plans | **PASS:** Cross-cutting duties assigned to relevant units; special LLM evaluation and human feedback have phase-specific outcomes. |
| PD-R05 | Phase 1 remains too broad or phases are atomized into tiny plans | **PASS at estimation level:** 5/4/4 separates outcomes while keeping format-specific/UI-specific details under their parents. |
| PD-R06 | GitHub Pages assumed safe for private requirements | **PASS:** Privacy-safe publication required before deployment. |
| PD-R07 | Planning count interpreted as immutable engineering truth | **PASS:** Fixed baseline for coordination, revisable with recorded evidence. |

**Review limitation:** These are document-level consistency checks, not empirical proof of implementation feasibility, performance or effort. Final workload may shift with representative sources and engineering evidence.

## Change log

- **2026-12-07:** Accepted planning-count baseline of five units in Phase 1, four in Phase 2 and four in Phase 3; preserved cross-phase verification/telemetry and evidence-based regrouping.
