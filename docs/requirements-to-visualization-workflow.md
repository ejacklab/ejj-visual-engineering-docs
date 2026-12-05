# Requirements-to-Visualization Workflow (v0.1)

**Status:** Proposed first draft — not approved as a standard  
**Project:** EJJ Visual Engineering Documentation  
**Stage:** Develop  
**Purpose:** Convert authoritative EJJ Markdown into meaningful, human-readable engineering graphics **without reducing or changing its meaning**.

This workflow follows the confirmed [Define findings](define-findings.md). The source Markdown stays authoritative for AI agents; human-facing graphics are derived views. The workflow addresses **semantic understanding before presentation**, not merely styling Markdown as HTML.

## Workflow at a glance

```mermaid
flowchart TD
  A["01 · Read authoritative requirements"] --> B["02 · Extract engineering meaning"]
  B --> C["03 · Reconstruct semantic views"]
  C --> D{"04 · Gate A: meaning verified?"}
  D -- "No: correct specific unsupported items" --> B
  D -- "Yes" --> E["05 · Select visual methods"]
  E --> F["06 · Compose human-readable document"]
  F --> G{"07 · Gate B: fidelity and usability checked?"}
  G -- "No: correct specific defect" --> F
  G -- "Yes, or unresolved limits reported" --> H["Report outcome and stop"]
```

## Seven steps and required outputs

| Step | Work | Required output |
| --- | --- | --- |
| **01. Read the authoritative requirements** | Identify the exact source revision, source status, scope and the human question the presentation should help answer. | Source reference, revision, status and reading objective. |
| **02. Extract engineering meaning** | Identify entities, obligations, conditions, exceptions, constraints, decisions, states, relationships and evidence. Keep IDs and provenance. Do not silently infer unknown facts. | Structured semantic inventory with source references and unresolved items. |
| **03. Reconstruct semantic views** | Express meaning through **data flow, process flow, use cases, and graph-based relationships**. Use all four for complex material when applicable; do not invent meaningless views for a simple document. | Complementary semantic diagrams, each linked to supported source elements. |
| **04. Verify semantic understanding — Gate A** | Compare each significant node, edge, action and condition against the source. Check for omissions, invented relationships, changed approval states and false implications. | Checked semantic model; defects corrected or uncertainty explicitly marked. |
| **05. Select suitable visual methods** | Use the reader's question and the information structure to choose from the [27 researched presentation methods](methods.md). Explain what each selected graphic makes easier to understand. | Small set of justified presentation methods. |
| **06. Compose the human-readable document** | Combine meaningful graphics, complete source-grounded text, readable hierarchy and interaction where it adds value. Make facts, proposals, assumptions, simulations and observed evidence distinguishable. | Human-readable document; full authoritative information remains accessible. |
| **07. Verify the presentation — Gate B** | Compare the derived views with the original Markdown and inspect readability, navigation, representation quality and status fidelity. Ask whether the graphic communicates actual meaning rather than simply decorating text. | Verification findings, unresolved limits and final report. |

## The four semantic views

| View | Questions it must help answer |
| --- | --- |
| **Data-flow diagram** | Which information enters, moves through, changes, persists or leaves the system? |
| **Process-flow diagram** | Which actions and conditions determine progress, failure or stopping? |
| **Use-case diagram** | Who interacts with the system, for which purpose, and with what responsibility? |
| **Graph-based relationship diagram** | Which requirements, policies, resources, approvals, evidence and constraints depend on one another? |

The diagrams are **intermediate representations of engineering meaning**. They are not a mandate to put four decorative diagrams in every final human-facing document.

### Example from CROW

Source: [CROW objectives and core requirements at `5caf059e80c49fee2208d278f9bcddc5bd419217`](https://github.com/ejacklab/crow/blob/5caf059e80c49fee2208d278f9bcddc5bd419217/docs/draft/crow-objective-and-core-requirements.md).

**F05-R02:** Before retirement, compare a resource's current identity and state with the removal plan. Stop that action if the resource changed **or** active work still needs it.

The process view must show both stop conditions. The relationship view can show related permission and protection requirements. **Passing this check does not authorize deletion:** other CROW requirements still govern removal. CROW's source is a **draft**, and its proposed additions and decisions are **not approved**.

## Verification gates and stopping rule

**Gate A — meaning preservation before visual design**

- Material entities, obligations, relationships and exceptions are traceable to the identified source and revision.
- Proposed or unapproved content is not presented as an approved requirement.
- Missing or contradictory information is marked as unresolved instead of silently resolved.
- Correct only the specific failed part; do not restart approved Discovery or Define work.

**Gate B — actual human-facing value**

- Conditions, constraints, exceptions, IDs and evidence status remain accessible and faithfully represented.
- Visuals expose structure or meaning that would be harder to perceive in dense text; a styled paragraph alone is not sufficient proof of visualization value.
- Reading and navigation are usable at the intended viewing size. Interactions, if present, work and have an accessible way to reach important content.
- Findings distinguish **verified outcomes**, **known limits** and **untested comprehension gains**. A prototype is not evidence that user comprehension improved.

**Stop** after the agreed outputs and applicable gates are checked and a result is reported. If a material defect blocks a credible result, identify it precisely. Do not continue researching or multiplying options merely because more possibilities exist.

## Research basis and boundaries

This is a **proposed workflow synthesized from existing research**, not a validated EJJ-specific standard:

- Tamara Munzner, *Visualization Analysis and Design*: domain/task abstraction before encodings and interaction.
- [DiagrammerGPT (COLM 2024)](https://diagrammergpt.github.io/): structured diagram planning before rendering, with auditing.
- [Infogen (ACL 2025)](https://aclanthology.org/2025.acl-long.1003/): extract structured infographic information before visual generation.
- [OpenAI Codex code modernization guide](https://developers.openai.com/cookbook/examples/codex/code_modernization): program, data-flow, design and validation documents to support bounded engineering work.
- [Earlier EJJ visual research](../research/visual-engineering-research.html) and [second report](../research/visual-engineering-docs-research.html).

**Not authorized by this draft:** changing CROW or EJJ requirements, replacing the Markdown source, declaring visualization effectiveness without user evidence, or approving any final visual design.
