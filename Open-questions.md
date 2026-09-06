# Open questions

## Why publish questions?

An architectural description cannot replace the experience of a specialist who works with users and knows real deployments. Enterprise requirements depend on processes, roles, integrations, local rules and the nature of the data. These conditions need to be clarified before declaring a scenario covered.

An open question is not a gap to conceal. It is a starting point for future discussion and a way to avoid committing to the wrong decision too early.

This section has been updated to reflect the Interlink target model of **6 September 2026**. The current plan includes separating an engineering revision from its content, independent contexts, persistent revision preferences at positions, atomic application of changes, exact history, independent alternative selection for orders and explicit limits on agent authority. The questions help test these decisions against enterprise needs and clarify process settings, deployment scope and acceptance criteria. A reasoned objection may lead to a decision being reconsidered; the planned mechanisms still need to be implemented and tested.

## How the questionnaire is organized

A question is included if its answer can change:

- a required user outcome;
- the domain model;
- the boundary between Interlink and an external system;
- migration rules;
- an acceptance or load-testing scenario;
- a development priority.

Closely related follow-up questions are combined. The questions are grouped into nine topics:

1. [[The enterprise, users and required scenarios|Questions-installation]]
2. [[Objects, revisions, lifecycle and changes|Questions-versions-and-changes]]
3. [[Product structure, configuration and revision selection|Questions-composition]]
4. [[Documents, CAD, search and engineering services|Questions-documents]]
5. [[Manufacturing engineering, orders, production and physical instances|Questions-orders]]
6. [[Roles, permissions, processes and integrations|Questions-roles-and-integration]]
7. [[Configuration, data migration and operations|Questions-migration]]
8. [[Agents, digital twins, testing and development|Questions-agents]]
9. [[Reference tables, multidimensional data, replacements and compatibility|Questions-tables-and-compatibility]]

The new ninth topic explores recently added capabilities without repeating the entire discussion of product structure. The precedence of hard bindings and persistent revision preferences, contexts and global alternatives remains in the revision-selection topic; complete replacement sets, the meaning of gaps and evidence of compatibility belong to the new topic.

## How to answer productively

Start with a recent real case rather than a general statement that “the system must support this”:

> Show us the most recent order that had to be recalculated after a structure change. What changed, who made the decision and what stayed unchanged?

After the ordinary case, it helps to explore an exception and a failure:

- when the rule works differently;
- what happens in a conflict;
- who has the authority to accept a risk;
- what the user considers unacceptable;
- which result must remain in the history.

## What evidence is useful?

- An anonymized object, structure, order or change.
- A screenshot explaining the conditions.
- A configuration export without confidential data.
- An approved procedure.
- An anonymized exchange package.
- The log of a completed process.
- A reproducible example in a test deployment.

A verbal answer helps formulate a hypothesis. A verifiable example with a stated scope closes the question. Do not publish production databases, employee names, contracts, access keys or confidential drawings in the public book: an anonymized model and an agreed description of the actions are sufficient.

## How to keep the list manageable

1. Do not add a question if its answer changes neither a decision nor a check.
2. Do not repeat a question separately for every role; describe the differences within one item.
3. First establish which modules are actually used.
4. Add a clarification to the existing topic.
5. Move a settled answer into the main chapter and an acceptance scenario.
6. Distinguish a general requirement, an industry standard and a local enterprise rule.
7. Do not ask a product specialist to choose internal storage; ask about observable results, timing, volumes and acceptable errors.
8. Do not treat a capability's absence from the first pilot as a decision to exclude it from the overall target model.

## What is retained when a question is closed?

| Field | Content |
|---|---|
| Answer | An unambiguous statement in domain terms |
| Scope | Enterprise, process, module and role |
| Example | A real product or process |
| Exceptions | When the rule works differently |
| Evidence | A document, configuration or experiment |
| Decision | Preserve the outcome, achieve it differently or agree a change to the scope of the specific deployment |
| Acceptance | How to verify the expected result in Interlink |
| Owner | Who confirms the decision |

## Where to start a product discussion

There is no need to go through every question at once. In the first meeting, describe the enterprise environment, main roles and a few key scenarios; unknown conditions can be clarified later. Then choose the most important areas: for example, structures and changes, or manufacturing engineering, reference data and orders. If the enterprise's task involves agents or digital twins, discuss it immediately alongside access, history and retention requirements, without waiting until all the mechanical-engineering topics have been completed.

Conflicting examples are especially useful: different alternatives for two revisions of the same object, removal and restoration of a persistent revision preference, an incomplete production order, an empty reference-table cell, two overlapping replacement sets and a lost handover acknowledgement. These cases help distinguish similar explanations and produce a testable requirement.

Next: [[How to join the discussion|How-to-participate]].
