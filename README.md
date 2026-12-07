# Visual engineering documentation

## Current application planning scope (accepted baseline)

**Planning-unit baseline:** [Three-phase planning decomposition](docs/planning/three-phase-planning-units-v0.1.md) — **5 units in Phase 1, 4 in Phase 2, 4 in Phase 3 (13 total)**.

**T1 candidate for review:** [Reusable template](docs/planning/t1/T1-template.md) · [P1-01 worked example](docs/planning/t1/T1-P1-01-example.md) · [Independent review and corrections](docs/planning/t1/T1-review.md). T1 remains a proposed planning format; the worked example contains explicitly synthetic fixture records and does not approve an IR schema or implementation. These are coherent planning boundaries, not mandatory micro-tasks; verification and telemetry remain integrated across applicable units. Detailed implementation choices and examples remain open. The [reusable Definition of Done template](docs/planning/templates/definition-of-done-v0.1.md) defines the evidence-backed completion record for every planning unit; actual unit criteria are established when that unit is planned.

Our first application planning exercise is a **GitHub-driven, human-readable requirements and engineering-document visualization website**. See [Project scope v0.1](docs/project-scope-v0.1.md) for the accepted boundaries, two user groups, source-of-truth protection, automatic updates, and decisions still open. The [three-part core architecture](docs/architecture/core-architecture-three-layer-v0.1.md) records the accepted deterministic, bounded LLM and canonical IR responsibilities, with a separate review of unresolved contract decisions. The [Phase 1 deterministic-core scope](docs/architecture/phase-1-deterministic-core-v0.1.md) locks down IR definition, structured parsers, and visual engine capabilities **without LLM calls**, while leaving exact technology and the implementation plan open. The [verification and testing strategy](docs/verification/verification-testing-strategy-v0.1.md) defines separate deterministic and LLM evaluation approaches; listed tests, metrics and numerical values are illustrative, not mandatory. The [telemetry and engineer-feedback decision](docs/architecture/telemetry-feedback-and-learning-v0.1.md) records operational observability, durable human corrections, and the evidence-driven loop from recurring failures to deterministic rules or evaluation cases. Apply [Engineering Foundations](https://github.com/661818yijack/ej-engineering-foundations/blob/main/00-engineering-foundations.md) when planning this scope; the Foundations remain general-purpose principles, not project-specific requirements.

This records scope only. It does not approve implementation, GitHub Pages publication of private data, an MCP plugin, or a final implementation repository.

**Research checkpoint · 5 December 2026 · Draft for human review**

A human reviewer may need to understand a requirement, choose a design, or decide whether observed behavior meets a criterion. Start with the question the reader must answer. Combine presentation methods in one document when a second view helps answer it.

## Two defaults and one optional design comparison

For a first trial, use a **behavior brief** to explain what a feature should do and a **verification brief** to judge what the build actually did. Put a routine design choice and its reason in the behavior brief. Give **design comparison** its own section or document when two viable options differ on a consequential case, a plausible change in assumptions could reverse the choice, or a separate design decision needs review.

The behavior brief pairs scope with a worked input and expected output. The verification brief pairs requirement and check IDs with actual observations on an identified revision. Both can appear in one feature review. The number of documents depends on the reader’s decision and the evidence available.

This is a proposed starting point for review. The three reusable combinations below are drawn from the research. The Foundations’ WHAT and S02.1 guidance asks which agreed outcome an addition serves, what is already covered, and what observation would close a remaining gap. F04 and F06 connect a verdict to its evidence and the stopping point to sufficient assurance. [Engineering Foundations at the reviewed revision](https://github.com/661818yijack/ej-engineering-foundations/blob/23d6fb29c28e492de0f47ec434ac3ca1d2f5d9ae/00-engineering-foundations.md)

## Three reusable combinations

| Pattern | Reader’s question | Smallest useful combination | When another view earns its place |
| --- | --- | --- | --- |
| **Explain** · engineering explainer | What problem are we solving, and what should happen? | A short objective and scope summary with an annotated example of input, behavior and expected outcome. | Add a decision table for branching rules, a sequence or state view for ordering, or a step-through trace for a difficult algorithm. |
| **Choose** · design decision record | Which option fits the agreed outcomes and constraints, and why? | A trade-off matrix comparing options under the same conditions, plus a short record of the choice, rationale and uncertainty. | Add a what-if or weight-sensitivity view when changing a plausible assumption could reverse the choice. Apply hard constraints before weighting preferences. |
| **Verify** · verification report | Which claims can we accept on this revision, and which remain open? | A requirement-to-check matrix plus an evidence panel containing the expected outcome, actual observation and justified verdict. | Add the smallest counterexample trace that exposes a failure, or a claim–argument–evidence map when the inference needs examination. |

A requirements draft often needs **Explain** alone. A design proposal can combine **Explain + Choose**. A completed feature review may use **Explain + Choose + Verify**. A focused test report can use **Verify** alone. The combinations depend on the decision in front of the reader.

## Worked example · an import with duplicate identifiers

The illustrative requirement says an import containing duplicate identifiers must be rejected and must leave stored records unchanged. The accompanying valid-input requirement calls for storing otherwise valid records with new, unique identifiers. [Source requirement at the reviewed revision](https://github.com/661818yijack/ejj-requirements-standard/blob/be55df8a0d0bd7a94d0a7c538d2c6ccb12b55268/examples/software.md)

| Section of a feature review | What to show |
| --- | --- |
| **Explain** | For input IDs `A, B, A`, the last A repeats. The expected result has two parts: rejection and preservation of previously stored records. |
| **Choose** | If a design decision is needed, compare candidates on that exact input. Record how each candidate would preserve the original store and which constraint distinguishes the candidates. |
| **Verify** | Hypothetically, a test records rejection but omits the before-and-after store comparison. Rejection has supporting evidence. Preservation remains open, so the full requirement cannot receive a passing verdict from that observation. |

Approval of requirement wording and acceptance of a build are separate decisions. Label which decision the document requests. A presentation can describe expected behavior, simulated behavior or a recorded observation. Keeping that distinction visible prevents an illustration from being mistaken for an execution result.

## Research materials

| File | Contents |
| --- | --- |
| [Combined method catalogue](docs/methods.md) | 27 presentation methods arranged by reviewer task and information structure, plus an optional interaction dimension. |
| [First research report · interactive HTML](research/visual-engineering-research.html) | 19 methods illustrated on the same draft JSONL export case, with evidence and tools. |
| [First research report · printable PDF](research/visual-engineering-research.pdf) | Printable version of the first report. |
| [Second research report · interactive HTML](research/visual-engineering-docs-research.html) | 22 catalogue entries and ten interactive illustrations using a duplicate-record import case. |

The three patterns summarize the two research reports for practical review. Their effectiveness on EJ’s own documents has not been measured.
