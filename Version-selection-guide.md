# Revision selection in Interlink: a guide

## Who this is for and why

This section is for product specialists, design engineers, manufacturing engineers, configuration specialists and implementation leads. No programming knowledge is required. The central question is: **how should Interlink produce an engineering result that is correct for each task and explain it to the user?**

The material reflects the target architecture as of 6 September 2026. Accepted decisions do not mean that all capabilities are ready: they define behavior for implementation, data migration and future acceptance testing.

## First, agree on the terms

| Concept | What it means |
|---|---|
| Object | The gearbox, part or document itself, regardless of its revisions |
| Engineering revision | A revision with a stable designation, provenance and lifecycle, such as “Housing, revision B” |
| Published state | The immutable content of that revision after a particular completion of work |
| Working copy | Editable material of a selected engineering revision; saving it does not yet publish it |
| Structure position | A particular place where a child object is used in its parent's content |
| Workspace | A place for ongoing work with unfinished material |
| Selection context | A saved set of revision assignments and, where needed, assignments of their content |
| Context group | A consistent combination of assignments from several contexts for joint reading |
| Change package | Selected edits and actions that are checked and committed together |
| Revision pin, hard binding | A requirement to use one engineering revision without substituting another |
| Exact state | A requirement to read particular immutable content |
| Persistent revision preference, soft binding | A durable preference for an engineering revision at an individual position |
| Temporary preference | A trial setting with an explicitly limited scope and duration; not a replacement for a persistent revision preference |
| Read and selection inputs | The complete inputs to an operation: purpose, profile, contexts, coordinates, content mode and other relevant information |
| Effectivity | Conditions under which a revision applies to a product, series, serial number or date |
| Selection profile | An explicitly selected order in which sources interact, such as the production or editing profile |
| Named rule | A saved shared or personal selection rule with parameters and a rule edition |
| Immutable snapshot | The complete exact result for the declared scope of an issue, order or exchange |
| Named iteration | A retained checkpoint in engineering work that can be compared and restored after that work has finished |

Revision B can receive corrected published content without becoming C. “Pin to B” and “retain exactly the content of B that was signed” are therefore different requirements. A context can outlive a package, and a persistent revision preference can outlive several publications. These distinctions matter before reading the individual rules.

## Recommended reading route

1. [[Revisions, structure and configuration|Versions-and-composition]] — the overall picture and main distinctions.
2. [[How revision selection works|Selection-overview]] — why selection has separate stages and what one mechanism means.
3. [[How users work with revision selection|Selection-user-work]] — inputs, roles, explanations, error correction and official results.
4. [[Building a product structure from end to end|Selection-end-to-end]] — how the mechanisms work together on real products.

Then explore three connected topics in more detail: [[persistent revision preferences|Selection-soft-concretion]], [[contexts and context groups|Selection-contexts]], and [[iterations and restoration|Selection-iterations]].

## How the solution fits together

```mermaid
flowchart TD
    A{"What is the user opening?"} -->|"Live work"| B["Inputs and product structure"]
    A -->|"Historical handover"| C["Exact snapshot data"]
    B --> D["Revisions and their content"]
    D --> E["Compatibility and explanation"]
    E --> F["Separate preparation for publication"]
```

Live selection answers the current question under the specified conditions. A snapshot reads an answer already retained and does not recalculate it. Neither viewing data nor saving a working copy automatically causes publication.

In live selection, the production profile places effectivity ahead of the context and an active persistent revision preference. Interlink's editing profile can explicitly give the context priority. Both use the same mechanism to select a revision and then its content. Hard constraints and required precision are checked before a result is returned; an error does not authorize switching to a more convenient rule.

## All scenarios by topic

### Bindings, contexts and work

- [[Revision pins and exact-state pins|Selection-exact-fixation]] — how to retain a revision or particular content without confusing these guarantees.
- [[Persistent revision preferences|Selection-soft-concretion]] — manual selection, capturing the displayed revision, automatic preference assignment, bulk actions, lifecycle and restoration.
- [[Contexts and linked groups|Selection-contexts]] — assignments, automatic additions, change notices, conflicts and independent completion.
- [[Work and change packages|Selection-change-package]] — preparing a future structure and the boundary of official publication.
- [[Temporary preferences for exploration|Selection-temporary-preference]] — trial choices and ways to retain useful decisions.
- [[Applying changes sequentially|Selection-sequential-changes]] — consistent revision selection during application, without requiring all work to be merged.
- [[Iterations, comparison and restoration|Selection-iterations]] — durable work history, restoration into working copies and separate publication.

### Effectivity and rules

- [[Effectivity by product, series and date|Selection-effectivity]] — introduction conditions, exclusions, boundaries and ambiguity.
- [[The designated main revision|Selection-main-version]] — a managed designation that need not identify the newest revision.
- [[The latest eligible revision|Selection-latest-version]] — recency within a declared set, without accidentally choosing an experimental branch.
- [[Selection by maturity|Selection-maturity]] — lifecycle, readiness, authorization for use and signatures on exact content.
- [[Shared and personal rules|Selection-custom-rule]] — named alternatives, parameters and explicit selection in different windows.
- [[How rules are created and changed|Selection-rule-lifecycle]] — the methodology specialist's responsibilities, testing, rule editions and effects on results.
- [[Fallback results or no eligible revision|Selection-no-match]] — when a warning is acceptable and when the operation must stop.
- [[Viewing all revisions|Selection-all-versions]] — analyzing history without presenting a list of multiple choices as a production structure.

### Configuration, replacements and exact handover

- [[Position inclusion conditions|Selection-position-presence]] — moving from an overcomplete structure to a selected configuration.
- [[Global alternatives|Selection-global-analog]] — directional replacement authorizations, including those that apply to a revision of the source object.
- [[Set replacements|Selection-group-substitution]] — completely replacing several positions with several others.
- [[The approved replacements library|Allowed-replacements]] — reusing decisions, associating them with a structure and selecting them for an order.
- [[Compatibility matrices|Compatibility-matrices]] — checking participants together, including their exact content.
- [[The exact structure of an order|Selection-order-snapshot]] — a complete handover snapshot, its history and its distinction from actual installation.

## Three examples connecting the topics

### A gearbox for series 080 and 145

Bearing revision A applies to the earlier series and B to the later one. B may already be the designated main revision, but effectivity for the earlier series retains A. The design work on C must not enter an order without an explicit choice of mode and authorization. Effectivity, the context, the main rule and visibility of working material all interact here.

### A pump with two different preferences

The suction and discharge flanges use the same seal family, but preferences for B and D have been retained. They belong to the positions and remain after the work finishes. A lifecycle transition can temporarily suspend them, and a defined restoration action can reinstate the previous intentions. That restoration must not undo the manual removal of one choice. This is part of the complete domain behavior of persistent revision preferences; a temporary setting cannot replace it.

### Servicing an old press

The specialist first reads the exact earlier handover of the press. Separately, they select a modern replacement for the directional valve together with an adapter plate. Authorization is checked for the source revision; the revisions of the new participants are then selected, and the compatibility of the complete set is checked. A named iteration retains the alternative before testing. After the tests, restoration can return the material only to work; the official repair kit is issued through a separate action. Replacement authorization alone does not create a record of actual installation either.

## What still needs confirmation with enterprise specialists

Unknown details of an installation cannot be replaced with convenient assumptions by Interlink. Real examples are needed of source ordering, intersecting series and dates, automatic context additions, restoration of revision preferences, sequential application, set replacement alternatives and acceptable fallback results.

Checks cover more than the final revision number: permissions, scope, content, errors, history and behavior during parallel work all matter. Known mandatory expected behavior remains a requirement; an unverified detail of a particular customization is recorded as a question rather than declared to be a missing capability.

## Implementation status and evidence

An architectural description or storage structures do not yet prove that selection, migration or user-facing tools are ready. Completeness will be demonstrated through executable scenarios and data from a pilot installation. The book explains design decisions; it does not announce the release of a finished product.

See [[current state and roadmap|Current-state-and-roadmap]], [[scenarios and solutions|User-scenarios-and-solutions]], [[questions about product structure|Questions-composition]], [[glossary|Glossary]], and [[trust and sources|Trust-and-sources]].
