---
format_version: 1
id: "visual.planning.p1-01.t1-example"
kind: project-record
record_state: working
version: "0.2"
updated: "2026-12-07"
based_on: "https://github.com/ejacklab/ejj-visual-engineering-docs/blob/06d1225fd468093f8c7f184dd2aace8fa3132fcc/docs/planning/three-phase-planning-units-v0.1.md"
---

# P1-01 · Canonical IR and Provenance

**For human review.** The planning unit is agreed. Its schema, unit criteria and implementation authority remain open. This example requests review of the proposed contract cases and the decisions they expose.

[Boundary](#boundary) · [Contract](#contract) · [Handoff](#handoff)

## Boundary

A graph consumer needs to follow each displayed node **and each edge** back to the source supporting it. P1-01’s deliverable is an agreed, testable intermediate representation (IR). Parser implementations belong to P1-02 and graph analysis to P1-03. Both can use agreed fixtures before all parsers exist. [Planning units, Phase 1](https://github.com/ejacklab/ejj-visual-engineering-docs/blob/06d1225fd468093f8c7f184dd2aace8fa3132fcc/docs/planning/three-phase-planning-units-v0.1.md)

| Source facts | Consequence for this contract |
| --- | --- |
| [Phase 1, §2](https://github.com/ejacklab/ejj-visual-engineering-docs/blob/06d1225fd468093f8c7f184dd2aace8fa3132fcc/docs/architecture/phase-1-deterministic-core-v0.1.md) names Requirement, Actor, Component, Constraint, Dependency and Open Question as minimum types. | Supply a type contract covering each. Preserve unresolved information as such. |
| [ARCH-03/04/05 and RV-01/02/04](https://github.com/ejacklab/ejj-visual-engineering-docs/blob/06d1225fd468093f8c7f184dd2aace8fa3132fcc/docs/architecture/core-architecture-three-layer-v0.1.md) require traceability and a visible distinction between explicit facts and AI inferences. | Preserve source file, line numbers, requirement ID, content hash and the two producer values `deterministic` and `llm_inferred`. Cardinality, absence and hash semantics need decisions. |
| [Phase 1 scope](https://github.com/ejacklab/ejj-visual-engineering-docs/blob/06d1225fd468093f8c7f184dd2aace8fa3132fcc/docs/architecture/phase-1-deterministic-core-v0.1.md) excludes LLM calls. GitHub engineering documents remain authoritative. | Phase 1 exercises deterministic production only. Future candidate compatibility can be reviewed using a static example. Source edits and UI implementation are outside this handoff. |
| [Phase 1, §6 — Candidate acceptance evidence](https://github.com/ejacklab/ejj-visual-engineering-docs/blob/06d1225fd468093f8c7f184dd2aace8fa3132fcc/docs/architecture/phase-1-deterministic-core-v0.1.md#L112-L117) lists `P1-AC-02`. | `P1-AC-02` is a **proposed verification probe**, not an approved requirement or automatically an IR Requirement node. Preserve that source status. |

## Contract

**Pinned source check → expected meaning.** At commit `06d1225fd468093f8c7f184dd2aace8fa3132fcc`, line 117 of the [Phase 1 source](https://github.com/ejacklab/ejj-visual-engineering-docs/blob/06d1225fd468093f8c7f184dd2aace8fa3132fcc/docs/architecture/phase-1-deterministic-core-v0.1.md#L112-L117) contains `P1-AC-02` under **“Candidate acceptance evidence (not yet approved)”**. It proposes verifying truthful provenance for nodes and edges; **it is not an accepted Requirement entity**. Line 116 contains another candidate probe, `P1-AC-01`. Their adjacency does not establish a dependency. For concrete Requirement-node and Dependency-edge records below, use the **separate synthetic fixture**; do not misclassify these proposal rows as accepted engineering requirements.

**Proposed contract cases.** IDs below are local design references. Expected outcomes are prospective. No case has run.

| Case | Input or mutation | Expected result and distinguishing check |
| --- | --- | --- |
| C01 · valid node | Synthetic Requirement `R-A` in `fixtures/A.md`, with the same bytes and settings repeated | Resolve its cited span to the synthetic source, compare substantive IR and stable identity under the agreed rule. A nonempty filename alone proves little. |
| C02 · explicit edge | Synthetic fixture: file A states “R-A depends on R-B”; file B declares R-B and repeats that dependency. | Resolve both endpoints and the edge’s evidence. Remove *all* dependency statements while keeping both nodes; the edge must lose explicit support. Removing only one statement leaves the other as a potential source. |
| C03 · corrupt provenance | Keep valid nodes; move only the edge’s cited span to an unrelated line, or supply a mismatching digest. | Surface the offending edge and prevent it being presented as source-backed. Check that affected output, not just a diagnostic count. |
| C04 · meaning | Use neighboring rows 116–117, then a synthetic static future candidate marked llm_inferred. | Neither adjacency nor producer identity establishes an explicit dependency. Verify that the fixture cannot emerge as an accepted explicit fact. No model invocation. |
| C05 · representation | The illustrated edge is supported by two files; a separate grouping has no natural requirement ID. | Preserve all support or diagnose inability to represent it. Inspect for discarded spans, dummy IDs or invented lines. Exact permitted result awaits D1; the JSON arrays are an option, not an accepted schema. |
| C06 · model and identity | Examples for all six minimum types; change source content, then move unchanged text to another line. | Compare types, IDs, locations and recomputed hashes under D2. A content edit and a location-only edit exercise distinct promises. |

### Concrete synthetic node and edge (illustrative, not approved IR schema)

These are **invented test inputs**, not project requirements or actual files in GitHub. Line numbers are one-based. The optional representation choices (scalar vs arrays for `source_file`, `line_numbers`, `requirement_id`, and `content_hash`) deliberately expose open decision **D1**, rather than deciding it by example.

```text
fixtures/A.md
1  R-A: Review submitted change before merge.
2  R-A depends on R-B.

fixtures/B.md
1  R-B: Verify expected behavior.
2  R-A depends on R-B.
```

The example digests below were **actually computed as SHA-256 over the quoted UTF-8 line text, excluding the line terminator**. This is a reproducible *fixture convention only*, not the selected production hash algorithm, normalization rule or cross-revision identity policy.

```json
{
  "nodes": [
    {
      "id": "R-A",
      "type": "Requirement",
      "source_file": "fixtures/A.md",
      "line_numbers": [1],
      "requirement_id": "R-A",
      "content_hash": "sha256:dd3f0f2458fdf4a518217a78f56529d0e2e0b97a08a60ca15217588accf7923f",
      "source": "deterministic"
    },
    {
      "id": "R-B",
      "type": "Requirement",
      "source_file": "fixtures/B.md",
      "line_numbers": [1],
      "requirement_id": "R-B",
      "content_hash": "sha256:95778da1d2ac8456de6dc963e5cbe3d371ed81f9b77784ae5028fd9623f57060",
      "source": "deterministic"
    }
  ],
  "edges": [
    {
      "type": "Dependency",
      "from": "R-A",
      "to": "R-B",
      "source_file": ["fixtures/A.md", "fixtures/B.md"],
      "line_numbers": [
        {"source_file": "fixtures/A.md", "line": 2},
        {"source_file": "fixtures/B.md", "line": 2}
      ],
      "requirement_id": ["R-A", "R-B"],
      "content_hash": [
        "sha256:0f571ca1a67d484c3890948b0cea934524cfe879b7c1788872bd22073198cefd",
        "sha256:0f571ca1a67d484c3890948b0cea934524cfe879b7c1788872bd22073198cefd"
      ],
      "source": "deterministic"
    }
  ]
}
```

**Contract challenge:** Every node and edge carries the accepted five provenance concepts, but the **types/cardinality** of those fields remain open. A single-file edge and a multi-file edge may need an explicit agreed source-reference structure. The `source` flag identifies the producing route, **not** by itself the factual/explicitness status. For C04, a future `llm_inferred` edge may be modelled *statically*, without an LLM call. Do not accept the JSON example as a final schema, test run, approval or authorization to implement.

```mermaid
flowchart TD
    A["Pinned source and candidate element"] --> B{"Support resolves under the contract?"}
    B -->|No| C["Diagnostic identifies the affected element"]
    B -->|Yes| D{"What supports this relationship?"}
    D -->|Explicit statement| E["Traceable explicit edge"]
    D -->|Computed association| F["Apply agreed derivation policy"]
```

*Proposed decision flow for relationship fixtures.* The source sets the honesty constraint. The representation and diagnostic policy below still need agreement.

| Open decision | Proposal for review and consequence |
| --- | --- |
| D1 · multiple spans, missing ID, invalid support | Prefer a collection of source references and explicit absence with a reason where admissible. Compare against restricting export to representable elements. C03/C05 distinguish loss of useful elements from fabricated support. Decide whether rejection is per element or per batch before promising either. |
| D2 · hash and identity | Trial a digest of exact referenced bytes with the Git revision and a separately defined logical identity. Compare whole-file hashing on an unrelated edit. Agree algorithm, byte boundaries, line endings, rename/move behavior and collisions before freezing C01/C06 expectations. |
| D3 · producer and factual status | Compare restricting exported edges to explicit statements with carrying a separate derivation status. Preserve the accepted two producer values in either design. Check whether consumers can distinguish C02 from C04 under both options. |

## Handoff

| Prerequisite | Proposed action and role | Output and review point |
| --- | --- | --- |
| Source scope available | Contract author prepares pinned explicit, cross-file and invalid fixtures and the six-type inventory. | Reviewer traces expected meaning directly to source. Fixture design can proceed while D1–D3 are open. |
| Cases available | Contract author and parser/graph consumers compare D1–D3 on the same fixtures. Unit decision authority to be identified. | Record agreed semantics and affected IDs. Hold schema freeze wherever two outcomes remain permissible. |
| Semantics agreed | Contract author issues versioned schema/interface and fixture expectations. Consumers review a valid node, a valid edge and a corrupted edge at their handoff. | Present the identified contract and a populated unit DoD for agreement. A Phase 1 parser or rendering implementation is unnecessary for this contract review. |
| Accepted unit criteria and applicable authority | Verifier checks the actual delivered contract against the agreed examples, including mutations and repeatability. | Save inputs, observed output, revision, case counts and skips with criterion IDs. Reopen only affected guarantees on mismatch. |

**Acceptance record outstanding.** Proposed grouping for the [shared DoD](https://github.com/ejacklab/ejj-visual-engineering-docs/blob/06d1225fd468093f8c7f184dd2aace8fa3132fcc/docs/planning/templates/definition-of-done-v0.1.md): `P1-01.DOD-01` for model and identity (C01/C06), `P1-01.DOD-02` for resolvable node/edge provenance and invalid support (C01–C03/C05), and `P1-01.DOD-03` for source meaning and producer distinction (C02/C04). No unit baseline approval, implementation result or completion verdict is supplied. Next review decision: settle admissible representations in D1 using C05.