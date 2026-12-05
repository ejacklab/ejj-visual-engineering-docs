# Catalogue of 27 presentation methods

The two research inventories contained 19 and 22 entries. Twelve pairs described substantially the same approach. Among the resulting 29 entries, 27 describe how information is presented, and two describe how materials are generated. [First report](../research/visual-engineering-research.html) · [Second report](../research/visual-engineering-docs-research.html)

## Two dimensions for choosing a method

Read down the first column to find the reviewer’s task. Then move across to the information the reader needs to inspect. Each method has one primary location for browsing. A method can serve more than one decision.

| Reviewer’s task | Scenario or example | Connections or boundaries | Comparable cases or measurements | Events or states over time |
| --- | --- | --- | --- | --- |
| **Understand the context · 8** | Storyboard or comic · decision-first page with expandable detail · scrollytelling | Scope board or context diagram · goal or impact tree · knowledge graph · multilevel architecture view | — | Architecture decision timeline |
| **Explain or predict behavior · 7** | Annotated worked example | Data transformation view following a record from input to output | Decision table | Sequence or swimlane view · state-transition model · algorithm stepper · algorithm animation |
| **Compare or choose · 5** | — | — | Trade-off matrix · weight-sensitivity view · aligned small multiples · what-if simulation · quantile dotplot | — |
| **Verify or challenge a claim · 7** | Specification by example | Requirements traceability matrix · claim–argument–evidence map | Coverage grid · verification evidence panel · property-based test visualization | Before-and-after counterexample trace |

A coverage grid reveals empty categories that may deserve a question. A traceability matrix shows which existing requirement links to a check. A verification panel then lets a reviewer inspect the actual observation and decide whether it supports the claim.

## Optional third dimension · interaction

| Interaction | Example using import IDs `A, B, A` |
| --- | --- |
| **Read** | Inspect the full expected sequence and its outcome at a glance. |
| **Drill down** | Open the linked requirement or evidence for the unchanged-store obligation. |
| **Step through** | Predict the effect of the final A before revealing the last step. |
| **Change an input** | Replace the final A with C to explore the unique-ID case, assuming all three identifiers are new and the input is otherwise valid. |

A method’s interaction level and its evidence provenance answer different questions. A simulator shows the result implied by its model; a test record can describe an observed run of a particular revision.

## Two authoring approaches

- **Diagrams as code** express a diagram in editable text.
- **AI-generated wikis and diagrams** use a model to generate documentation or views.

Either can produce several of the 27 methods. The reviewer’s task determines which output is useful. The default combinations are described in the [Explain, Choose and Verify patterns](../README.md).
