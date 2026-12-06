# Requirements-to-Visualization Workflow (v0.2)

**Status:** Revised proposal — not approved as a standard  
**Project:** EJJ Visual Engineering Documentation  
**Stage:** Develop  
**Purpose:** Convert authoritative EJJ Markdown into meaningful, human-readable engineering graphics **without reducing or changing its meaning**.

This workflow follows the confirmed [Define findings](define-findings.md). The source Markdown stays authoritative for AI agents; human-facing graphics are derived views. The workflow addresses **semantic understanding before presentation**, not merely styling Markdown as HTML.

## Workflow at a glance

```mermaid
flowchart TD
  A["01 · Read authoritative requirements"] --> B["02 · Apply CND-01–05; extract applicable E01–E06"]
  B --> C["03 · Build only applicable semantic views"]
  C --> D{"04 · Gate A: supported meaning?"}
  D -- "Correctable material defect" --> B
  D -- "Supported scope; isolate unknowns" --> E["05 · Select visual methods"]
  D -- "Required meaning cannot be established" --> J["Report Blocked; stop affected work"]
  E --> F["06 · Compose human-readable document"]
  F --> G{"07 · Gate B: required criteria supported?"}
  G -- "Incomplete: authorized targeted correction feasible" --> F
  G -- "Complete" --> H["Report Complete; stop"]
  G -- "Blocked: required criterion cannot be established" --> I["Report Blocked; preserve work"]
```

## Seven steps and required outputs

| Step | Work | Required output |
| --- | --- | --- |
| **01. Read the authoritative requirements** | Identify the exact source revision, source status, scope and the human question the presentation should help answer. | Source reference, revision, status and reading objective. |
| **02. Extract engineering meaning** | Apply [CND-01–05](semantic-extraction-conditions-and-elements.md) to decide which of **E01–E06** require extraction, reuse, or no additional work. Always preserve source identity, approval status and material provenance. Do not invent unknown facts. | Minimum sufficient semantic inventory with source references and material unknowns. |
| **03. Reconstruct semantic views** | Evaluate **data flow, process flow, use cases and graph-based relationships** individually. Construct a view **only when it clarifies a material relationship, behavior or decision**; zero, one, or several views may be sufficient. | Applicable source-linked semantic views; no mandatory diagram count. |
| **04. Verify semantic understanding — Gate A** | Check material nodes, edges, actions and conditions against the source. Correct supported defects; isolate **Unknown / Open** claims and prevent affected unsupported visuals. Continue independently verified portions when they remain useful and within scope. | Verified semantic meaning for the scope proceeding, with unresolved material claims clearly excluded or marked. |
| **05. Select suitable visual methods** | Use the reader's question and the information structure to choose from the [27 researched presentation methods](methods.md). Explain what each selected graphic makes easier to understand. | Small set of justified presentation methods. |
| **06. Compose the human-readable document** | Combine meaningful graphics, complete source-grounded text, readable hierarchy and interaction where it adds value. Make facts, proposals, assumptions, simulations and observed evidence distinguishable. | Human-readable document; full authoritative information remains accessible. |
| **07. Verify the presentation — Gate B** | Check fidelity, visible meaning, navigation and any required interactions against the agreed task criteria. Distinguish verified rendering from **untested human comprehension**. Apply [F06 completion states](https://github.com/661818yijack/ej-engineering-foundations/blob/main/06-sufficient-quality.md). | Evidence and a truthful **Complete / Incomplete / Blocked** result. |

## Conditional selection of the four semantic views

**Decision rule:** For each candidate view, ask: *If we omit it, will the reader miss a material relationship, condition, boundary or decision that the existing text or other views do not sufficiently communicate?* Generate only the views for which the answer is **yes**. Reuse an existing adequate view instead of redrawing it.

| Candidate view | Generate when the reader must understand… | Otherwise |
| --- | --- | --- |
| **Data-flow diagram** | The movement, transformation, storage or release of information, or the distinction between inputs and outputs. | Omit when no relevant data movement needs a separate view. |
| **Process-flow diagram** | Ordering, branches, conditions, failures, or stopping actions. | Omit when the rule is already understandable without a procedural diagram. |
| **Use-case diagram** | Multiple actor goals, permissions, responsibilities or system boundaries that affect interpretation. | Omit when actors and goals are already unambiguous or irrelevant. |
| **Graph-based relationship diagram** | Cross-requirement dependencies, constraints, approvals or evidence links whose connections change the interpretation or decision. | Omit when a local reference or simpler structure suffices. |

**Zero diagrams is valid** if none adds necessary understanding. Multiple diagrams are valid when each answers a distinct consequential question. These views are intermediate representations, **not mandatory sections of the final human-readable document**. Skipping a view never removes its underlying source information.

### Example from CROW

Source: [CROW objectives and core requirements at `5caf059e80c49fee2208d278f9bcddc5bd419217`](https://github.com/ejacklab/crow/blob/5caf059e80c49fee2208d278f9bcddc5bd419217/docs/draft/crow-objective-and-core-requirements.md).

**F05-R02:** Before retirement, compare a resource's current identity and state with the removal plan. Stop that action if the resource changed **or** active work still needs it.

The process view must show both stop conditions. The relationship view can show related permission and protection requirements. **Passing this check does not authorize deletion:** other CROW requirements still govern removal. CROW's source is a **draft**, and its proposed additions and decisions are **not approved**.

## Verification gates and stopping rule

**Gate A — meaning preservation before visual design**

- Every **material claim in a view being carried forward** is traceable to the identified source and revision.
- Proposed or unapproved content is not presented as an approved requirement.
- If a fact is missing, ambiguous or contradictory, mark it **Unknown / Open** and block only the affected inference or view. An Unknown label does **not** validate an unsupported visual claim.
- Independently verified portions can proceed if they remain useful, without silently claiming the blocked portion was understood.
- Correct only a specific confirmed defect. If required meaning cannot be established, report **Blocked** for the affected result rather than reopening Discovery or Define.

**Gate B — actual human-facing value**

- Conditions, constraints, exceptions, IDs and evidence status remain accessible and faithfully represented.
- Visuals expose structure or meaning that would be harder to perceive in dense text; a styled paragraph alone is not sufficient proof of visualization value.
- Reading and navigation are usable at the intended viewing size. Interactions, if required, work and have an accessible way to reach important content.
- **Do not claim measured comprehension improvement without a user evaluation.** For a prototype task, verified fidelity, rendering and required interactions may suffice; a human comprehension study is required only if the agreed task makes that claim or test necessary.
- Apply F06 to the requested scope: **Complete** when all applicable required criteria have supporting evidence; **Incomplete** when required work or evidence remains and authorized feasible correction can continue; **Blocked** when a required condition cannot be established within authority or limits. Reporting uncertainty alone cannot turn missing required evidence into a pass.

**Bounded correction loop:** On a failed gate, name the specific unmet criterion, correct only the affected extraction, view or presentation, and recheck the affected guarantees. Reuse verified work. Continue while targeted correction is authorized, feasible and within the task's limits. Otherwise report the truthful F06 state and stop. Do not restart approved Discovery or Define, or multiply diagrams and reviews without decision-changing value.

## Research basis and boundaries

This is a **proposed workflow synthesized from existing research**, not a validated EJJ-specific standard:

- Tamara Munzner, *Visualization Analysis and Design*: domain/task abstraction before encodings and interaction.
- [DiagrammerGPT (COLM 2024)](https://diagrammergpt.github.io/): structured diagram planning before rendering, with auditing.
- [Infogen (ACL 2025)](https://aclanthology.org/2025.acl-long.1003/): extract structured infographic information before visual generation.
- [OpenAI Codex code modernization guide](https://developers.openai.com/cookbook/examples/codex/code_modernization): program, data-flow, design and validation documents to support bounded engineering work.
- [Earlier EJJ visual research](../research/visual-engineering-research.html) and [second report](../research/visual-engineering-docs-research.html).

**Not authorized by this draft:** changing CROW or EJJ requirements, replacing the Markdown source, declaring visualization effectiveness without user evidence, or approving any final visual design.
