# Sources, status, and trust

## What the current edition is based on

The Wiki was aligned on 6 September 2026 with Interlink's current architectural decisions and detailed technical documentation. It draws on descriptions of the data model, revision management, changes, orders, shared object foundation, tabular data, replacements, compatibility, and requirements for agent work.

This is an accessible explanation for engineering data management specialists, not a standalone technical specification. Internal paths, restricted materials, and internal decision identifiers are not published. Links between chapters of this book are sufficient for introduction and discussion.

Requirements are refined using anonymized production examples, interviews with process owners, and acceptance datasets. Code and tests are used to verify actual readiness. [[Industry requirements|Domain-requirements]] and [[Data architecture tradeoffs|Data-design-tradeoffs]] explain the scope and accepted compromises.

## What to do when sources disagree

For Interlink's target behavior, accepted architectural decisions take precedence, followed by specialized behavioral specifications and then detailed explanations. Analysis and plans help explain the reasons and sequence, but do not override accepted behavior.

Code and tests answer a different question: what actually works already. An accepted decision does not prove implementation; an older interface does not invalidate an agreed redesign. When sources disagree, both the documentation and the transition plan need clarification. An accepted decision can itself be reconsidered following verification or discussion of a user scenario. Such reconsideration is recorded explicitly, together with its reasons and the affected requirements.

When reading, preserve the distinctions in meaning: a persistent revision preference is not a temporary preference, a package is not a workspace, and an engineering revision is not a single immutable body of content. For an overview, see [[The architectural design|Foundation-update]].

## Where to find an explanation

| Area | Main Wiki route |
|---|---|
| Shared model and types | [The object foundation](Object-foundation), [The data system](Data-guide) |
| Revisions, bindings, contexts, and iterations | [Revision selection](Version-selection-guide) |
| Preparing and applying a change | [Change packages](Change-package-guide), [Workspaces](Workspaces-and-parallel-work) |
| Orders, publication, and execution | [Orders](Orders-guide) |
| Reference datasets, grids, and maps | [Tabular data](Tabular-data) |
| Alternatives and constraints on combinations | [Approved replacements](Allowed-replacements), [Compatibility](Compatibility-matrices) |
| Agent decision evidence and safety | [Traceability](Agents-and-traceability), [Safe actions](Agent-safe-actions) |
| Implementation and future verification | [Roadmap](Current-state-and-roadmap) |

## How to interpret statements

| Wording | Meaning |
|---|---|
| Implemented | Executable evidence of a particular, limited behavior |
| Accepted | A required target decision, not necessarily a finished feature |
| Planned | Work and its verification remain to be done |
| Expected | There is a basis for a hypothesis, but measurements are needed |
| Open | A reliable answer cannot be chosen without additional evidence |

Future tense in scenarios describes target operating rules, not a promised delivery date. The book's edition date is not the completion date for the listed features.

## Limits on the applicability of scenarios

Requirements are tested within a defined scope: enterprise, process, role, data, and settings. Migration also requires consideration of the source's version and actual behavior. One specialist's answer cannot automatically be applied to every user, and an observation from one process cannot be declared a universal platform rule.

Particular care is needed when checking the order of binding and alternative selection, the meanings of “main” and “latest”, context groups, iterations, authority, and behavior with incomplete data. If the exact outcome is unknown, it remains a [[question to investigate|Open-questions]] rather than being filled in with a plausible guess.

## How a disputed question is resolved

First, the required user outcome and its scope are described. The permitted conditions, a normal example, and a conflicting example are then recorded. A specialist confirms the expected result; the team determines the Interlink solution and adds a repeatable test.

The related chapter and its status are then updated. Correcting the text does not yet mean the code has been corrected, and a successful example does not mean the entire feature is ready.

## Public information and the limits of commitments

The Wiki must not contain restricted product specifications, personal data, internal addresses, or access secrets. An anonymized example must preserve the domain meaning without disclosing enterprise materials.

Industry examples are not statements of certification or compliance with a particular regulation. Performance, migration completeness, and scenario coverage must be demonstrated through tests. An AI discussion assistant using this book must distinguish facts, decisions, plans, and unknowns.
