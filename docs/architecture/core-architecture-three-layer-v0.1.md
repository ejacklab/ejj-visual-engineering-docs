---
format_version: 1
id: visual.requirements.core-architecture
kind: project-record
record_state: working
version: "0.1"
updated: "2026-12-07"
based_on: "docs/project-scope-v0.1.md"
---

# Requirements Visualization — Three-Part Core Architecture

**Purpose:** Record the owner's accepted architecture boundaries in EJJ MD Format 1, identify the remaining decisions and review the design for mistakes before implementation.

**Status:** The three architectural parts and their stated responsibilities are **ACCEPTED as a design direction** by the owner on 2026-12-07. Detailed algorithms, schemas, technology selection, test oracles and execution plan are **NOT YET APPROVED**. This document does not authorize implementation or publication.

**Related accepted scope:** [Project scope v0.1](../project-scope-v0.1.md). **Engineering principles:** [EJ Engineering Foundations](https://github.com/661818yijack/ej-engineering-foundations/blob/main/00-engineering-foundations.md). **Existing proposed visualization workflow:** [Requirements-to-Visualization Workflow v0.3](../requirements-to-visualization-workflow.md) (proposal, not accepted implementation).

## 1. Context and scope inheritance

- **Product:** LLM-assisted developer application for a human to understand software requirements and related engineering documents visually.
- **Human user:** Project owner/developer. **Agent users:** ChatGPT and other supported engineering agents working from authoritative information.
- **Authoritative content:** Engineering documents in GitHub repositories; generated views, inferences and summaries are derived and must not silently modify the source.
- **First delivery direction:** Website generated and refreshed after relevant repository changes. GitHub Pages is a candidate only if publication/privacy is suitable. Existing GitHub integrations can serve agents initially.
- **Not implied:** WSL2-only deployment, a new backend service, an embedded ChatGPT plugin/MCP server, a selected rendering framework, a database, or an LLM call on every build.

The three parts below are **logical architecture responsibilities**. They do not require three processes or three deployment services.

## 2. Accepted decisions

| ID | Part | Owner-accepted decision | Acceptance boundary |
| --- | --- | --- | --- |
| ARCH-01 | Deterministic Layer — The Foundation | Handles file ingestion, syntax parsing, dependency graph construction, layout algorithms, rendering and state management. | Same input and relevant execution conditions must produce repeatable deterministic processing results. |
| ARCH-02 | LLM Layer — Bounded Intelligence | Handles interpretation tasks not adequately handled by deterministic code: structured entity extraction from prose, contradiction flags, conceptual/domain grouping and plain-English summaries for progressive disclosure. | Its results remain inferred/derived information and must not silently become authoritative source facts. |
| ARCH-03 | The Contract — Canonical IR | Defines the shared intermediate representation for the visual model between processing and presentation. | Every graph node and edge carries the required provenance metadata. |
| ARCH-04 | Provenance | Required metadata: source file, line numbers, requirement ID, content hash and `source: "deterministic"` or `source: "llm_inferred"`. | Both nodes **and** edges must be traceable; missing/ambiguous mapping cases need an explicit design decision, not fabricated provenance. |
| ARCH-05 | Human distinction | Visual presentation must distinguish explicitly stated facts from AI-inferred relationships. | The interface must not present an inference as though it was stated in the source. |

**Data contract field names below are illustrative names for the required concepts, not an approved JSON Schema.** The exact type, normalization, multiplicity and treatment of unavailable values remain open.

## 3. End-to-end logical flow

```mermaid
flowchart TD
  A["Authoritative GitHub documents / identified revision"]
  A --> B["Deterministic: ingest and parse"]
  B --> C["Source-backed structured elements"]
  B -. "Only where interpretation adds value" .-> D["Bounded LLM: proposed entities, conflicts, groupings, summaries"]
  D --> E["Validate and label LLM-derived proposals"]
  C --> F["Canonical IR / provenance contract"]
  E --> F
  F --> G["Deterministic: dependency graph, layout, rendering and state"]
  G --> H["Human-readable website: distinguish source-backed facts vs inferred relationships"]
  A -. "Existing supported GitHub access" .-> I["AI agents"]
```

This is a **logical data-flow sketch**, not an approved decision about exact build order, runtime hosting, cache design or which processing module first materializes the graph. The canonical IR governs all visual graph nodes/edges regardless of which producer discovered them. The deterministic layer retains responsibility for constructing the dependency graph from accepted/labelled input.

## 4. Preferred processing algorithms (candidate design, not approved code)

### 4.1 Deterministic processing

```text
PROCEDURE BUILD_DETERMINISTIC_VIEW(source_revision, config):
  IDENTIFY authoritative inputs and their exact revisions.
  INGEST supported files; PARSE their syntax and explicit references.
  RECORD source provenance for extracted information.
  VALIDATE required metadata for each node and edge.
  CONSTRUCT the dependency graph from supported structured inputs.
  APPLY deterministic layout and rendering rules.
  MANAGE view state without modifying authoritative source files.
  FOR fixed source content, validated IR, code/config and relevant
      execution conditions, REQUIRE repeatable deterministic output.
  REPORT unsupported syntax, unmapped provenance and failed checks;
      DO NOT invent missing requirements or relationships.
```

**Boundary:** The deterministic guarantee applies to deterministic operations on equivalent inputs and relevant conditions. It does **not** promise that two independent LLM inference runs generate identical IR; that question must be solved separately if repeatable whole-site builds require it.

### 4.2 Bounded LLM interpretation

```text
PROCEDURE INTERPRET_WHEN_NEEDED(source_context, requested_view):
  CHECK whether deterministic extraction or existing records suffice.
  IF no material interpretation gap exists: SKIP the LLM.
  ELSE:
    PROVIDE the relevant scoped source context and requested output.
    REQUEST candidate extracted entities, contradiction flags,
      domain groupings or summaries as applicable.
    REQUIRE references to supporting source text for claims.
    MARK every resulting claim/relationship as inferred unless
      separately validated as a direct source-backed extraction.
    VALIDATE structure, supported references and contract fields.
    DO NOT edit the source, approve requirements or adopt proposals.
    PASS only well-identified candidates to the Canonical IR path;
      REPORT unsupported or unresolved proposals separately.
```

**Boundary:** Flagging a contradiction means identifying a candidate inconsistency, not deciding that an accepted requirement is invalid. Groupings and summaries are presentation aids, not new project requirements. Exact LLM model, invocation mode, privacy controls and any independent verification policy remain open.

### 4.3 Canonical IR acceptance and rendering

```text
PROCEDURE ACCEPT_VISUAL_ELEMENT(candidate):
  CHECK that candidate is a graph node or edge with the required
    source-file, line-number, requirement-ID, content-hash and
    deterministic/llm_inferred provenance fields.
  CHECK references against identified source content and revision.
  DO NOT fabricate an ID, line range or hash to pass validation.
  IF a required field cannot be represented honestly:
    FLAG the affected element for the unresolved schema decision;
    DO NOT display it as a fully grounded authoritative fact.
  IF origin is llm_inferred:
    PRESERVE an explicit inferred indication through the UI.
  IF origin is deterministic:
    DO NOT assume that deterministic derivation alone proves
      a relationship was explicitly stated in source prose.
  RENDER only with the required factual/inference distinction.
```

These are **proposed control-flow sketches** expressing the accepted boundaries. They are not proofs of execution or a substitute for an implementation specification.

## 5. Canonical IR — required concepts and unresolved representation

Every visual graph **node** and **edge** must contain these concepts:

| Field concept | Purpose | Accepted requirement | Detail to settle |
| --- | --- | --- | --- |
| `source_file` | Originating authoritative document | Required for each node/edge | Repository, path, branch/revision representation |
| `line_numbers` | Location in the source | Required for each node/edge | Range(s), cross-file and multi-span references |
| `requirement_id` | Requirement identity | Required for each node/edge | Non-requirement objects, relations spanning multiple IDs |
| `content_hash` | Bind element to relevant source content | Required for each node/edge | Hash input, algorithm, normalization and update invalidation |
| `source` | Derivation route | Exactly `deterministic` or `llm_inferred` | Treatment of deterministic-derived, not explicitly stated relationships |

A relation inferred from **two different files** might require multiple source locations. A derived domain grouping might have **no single requirement ID**. Those cases expose a genuine contract question: **do not silently use dummy IDs, invented line numbers or misleading metadata**. Preserve the accepted field concepts; decide cardinality, absence handling and source attribution before approving the schema.

Also, **`deterministic` describes the producing method, not necessarily whether the source explicitly states a relationship.** Therefore the binary provenance flag alone may be insufficient to implement ARCH-05. The design must preserve the user's exact two-value flag while determining whether a distinct factual-status indication or strict producer restriction is necessary. That additional representation is **OPEN**, not an approved extra field.

## 6. Illustrative acceptance probes — proposed, not yet approved

| ID | Case | Expected observation to validate |
| --- | --- | --- |
| EX-01 | Same source revision, fixed IR/config and deterministic implementation | Repeatable graph structure/layout/render result within defined normalization conditions. |
| EX-02 | Explicit requirement with known line span and ID | Rendered node traces to correct source file, lines, ID and hash. |
| EX-03 | LLM proposes a dependency not stated by source | Rendered relationship is visibly inferred; source text is unmodified. |
| EX-04 | LLM flags two possibly contradictory requirements | Flag remains a finding for review, not an automatically modified requirement. |
| EX-05 | A graph edge depends on two files/requirements | Schema behavior must be settled and honestly traceable; no invented one-file origin. |
| EX-06 | A source file changes and site rebuilds | Derived provenance and stale/cached results are checked against the relevant updated source revision; a failed build cannot falsely claim an updated view. |
| EX-07 | Source document is private but target website can be public | Publication is held until an authorized privacy-safe delivery choice exists. |

These probes specify **questions for subsequent acceptance design**. They have **not been run** and do not constitute an approved Definition of Done.

## 7. Design review — findings and corrections applied

**Review method:** (1) compare every architecture decision with the owner's three-part statement and [accepted scope](../project-scope-v0.1.md); (2) walk explicit and inferred node/edge cases through the proposed data flow; (3) check repeatability, source integrity, privacy and authorization boundaries against applicable Engineering Foundations.

| ID | Severity | Review observation | Treatment in this record | Remaining state |
| --- | --- | --- | --- | --- |
| RV-01 | HIGH | A two-value producer flag (`deterministic`/`llm_inferred`) does not automatically distinguish *explicit facts* from all *derived* relationships. | Preserved the approved flag and explicitly documented the need to distinguish factual status. | **OPEN — schema/UI decision** |
| RV-02 | HIGH | Multi-source edges and non-requirement groupings do not naturally fit one file, one line range and one requirement ID. | Prevented invented provenance; recorded cardinality and absence handling as unresolved. | **OPEN — schema decision** |
| RV-03 | MEDIUM | LLM results can vary, so the complete site cannot be asserted repeatable without controlling or fixing inference inputs. | Scoped deterministic repeatability to deterministic operations on fixed IR/source/config; LLM rerun policy open. | **OPEN — build/inference decision** |
| RV-04 | MEDIUM | A content hash is ambiguous unless its source bytes, algorithm and normalization are defined. | Recorded exact hash semantics and invalidation behavior as open. | **OPEN — IR contract decision** |
| RV-05 | HIGH | GitHub-backed generation could expose confidential source content if a publicly accessible site is chosen. | Inherited scope privacy boundary and blocked automatic assumption of public GitHub Pages hosting. | **OPEN — publication decision before deployment** |

**Review conclusion:** The accepted **three-part architecture is coherent as a direction**, and no fourth layer or new product feature is necessary to express it. The canonical IR details are **not yet implementable without decisions about RV-01/RV-02/RV-04**. The proposed algorithms illustrate the owner's intent and avoid claiming that a text-only review proves runtime correctness.

## 8. Handoff and decision boundary

**Accepted now:** The deterministic foundation, bounded LLM interpretation, the canonical provenance-bearing IR, and visually distinguishing explicit source facts from AI-inferred relationships.

**Still open:** Exact IR schema and validation, inferred-relationship factual status, multi-source/missing-ID representation, hash semantics, repeatable inference/build behavior, frontend/backend choices, privacy-safe hosting, detailed requirements/acceptance and the approved execution plan.

**Current task completed by this record:** Document and review the architecture decision only. **Do not** interpret publication of this document as approval to implement, deploy, run an LLM on private files, edit authoritative engineering records, or relax the required provenance fields.

## Change log

- **2026-12-07** — Initial three-part design baseline, proposed processing algorithms, illustrative probes and pre-implementation review; based on the owner's stated architecture and the previously recorded project scope.
