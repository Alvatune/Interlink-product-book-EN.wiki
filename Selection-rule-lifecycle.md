# How selection rules are created, tested and changed

## Why describing the algorithm is not enough

The enterprise itself creates a substantial share of the conditions for forming a structure: effectivity, main designations, soft and hard bindings, alternatives, set replacements and departmental rules. Without an owner, editions and tests, even a good algorithm will produce unpredictable results.

Interlink's target approach is to manage the meaning of every decision and retain **which edition and which inputs were actually used**. This does not mean that every change must go through the same package.

## What changes and who is responsible

| Type of change | Typical owner | Result retained |
|---|---|---|
| New object type, parameter or condition type | Model architect and domain methods specialist | Model version and the necessary data transition |
| Shared or personal rule built from permitted conditions | Methods specialist or authorized user | New edition of a named rule |
| Assignment of a rule to a production operation | Application process owner | Configuration version and permitted scope of use |
| Effectivity, position binding or replacement declaration | Domain data owner | Managed change to a specific object or structure |
| Persistent selection context | Project or collaboration owner | Edition of assignments, their basis and permitted relationships with other contexts |
| One-time order decision | Planner and approvers | Separate decision with a scope, authority and exact supporting evidence |

The catalog of shared and personal rules is managed data. Not every criterion change requires a release of the entire model. But a new condition type cannot be introduced through a workaround if the model and execution mechanism do not yet support it.

## General sequence

The owner defines the need, prepares a working edition, tests it on representative products and compares the result with the current edition. After acceptance, the actual entity that changed is released: the model, rule, configuration, context or domain data.

```mermaid
flowchart TD
    A["Define the need and owner"] --> B["Prepare a working edition"]
    B --> C["Test against reference cases"]
    C --> D["Compare changes in the result"]
    D --> E{"Is the edition accepted?"}
    E -->|No| B
    E -->|Yes| F["Release the corresponding rule or data"]
    F --> G["Authorize use within the required scope"]
    G --> H["Observe the results of new resolutions"]
```

Saving a working edition is not publication. Approval concerns specific content. If that content changes, it must be checked again according to the process rules. Already published snapshots are not recalculated.

## What different participants see

The author and authorized participants receive the working edition. The reviewer sees its exact content, test set and before/after comparison. Ordinary users continue to apply the current authorized edition.

Viewing rights do not grant release rights. A background calculation and an agent receive explicitly defined rules, parameters and authority; the last change made in a user's window does not become their hidden setting.

```mermaid
flowchart TD
    A["Reviewer receives a specific edition and test results"] --> B["Decide on this content"]
    B --> C{"Has the content changed since the decision?"}
    C -->|Yes| D["Repeat the required tests and approval"]
    C -->|No| E["Check authority and current release conditions"]
    D --> B
    E --> F["Release the verified edition without changing its basis"]
```

Approval does not concern the rule name alone. The second diagram explains why editing a criterion that has already been reviewed requires returning to verification, rather than quietly including the edit in a release.

## Example 1. Changing a production rule

A methods specialist prepares a new edition of a rule for a pumping station: in addition to documentation approval, it now requires supplier qualification for the assembly site.

They test a production order, an experimental project, a missing supplier, a revoked revision and two incomparable revision families. The comparison shows which positions changed selection, where a problem appeared and where the rule still selects the same content.

If the added criterion uses data and conditions already provided for, a rule edition is released. If supplier qualification is not represented in the model at all, the model must first be extended and the data prepared.

A previously approved exact order remains linked to its own edition and content. The appearance of a new rule does not itself rewrite the order. However, current mandatory prohibitions are checked separately before a new issue.

## Example 2. Introducing a cover from series 145

The gearbox owner defines use of a new cover from series 145. The system shows the old ranges and checks series 144, 145 and 146, as well as an order crossing that boundary.

If another rule already takes effect from series 150 and creates ambiguity, the change is not published as valid. The owner clarifies the scopes. When a change notice changes the cover, fasteners and drawing together, the consistency of the complete change is checked, not just one row.

After publication, new live resolutions use the corresponding effectivity edition. The archived order snapshot does not change.

## Example 3. A persistent revision preference

A designer has preferred seal revision 03 at a particular position in a pump assembly. This is a durable intention, not a temporary package setting. It is retained when the owning object's content is published.

A configured lifecycle transition may suspend this choice. The reason for suspension is stored separately from immutable content. A permitted later transition may restore the effect of that same intention.

If an engineer explicitly deleted the choice or replaced it with a new one, an old process event must not restore the earlier decision. “Suspend”, “delete” and “disregard in this view” have different meanings. These distinctions must be checked when migrating persistent revision preferences.

## Example 4. An approved replacement of a pump with a set

The master data team prepares a declaration: the old pump may be replaced by a new pump together with an adapter plate and fasteners. The direction of replacement, scope of use, quantities, mandatory participants and interface constraints are checked.

A permitted alternative is not yet the order's selected alternative. The set is then bound to specific positions in the structure, the responsible person accepts the choice, and the system checks the entire result, including the exact content of the selected components.

If the authorization belongs to a particular revision of the original pump, that revision is established first and its declaration read. The rule of a different source revision is not substituted based on the shared object name.

Release of the declaration, the order decision and physical installation on the product are three different results. None is recorded automatically after another.

## Managing revision pins and main designations

A hard binding always specifies the required precision: engineering revision or exact content. In a regulated process, the prescribed system or process action creates it; ordinary user assignment is a soft binding. An application product on Interlink may separately authorize a specialist to assign a hard binding manually. This is a distinct extension of permissions, not an automatic right of every designer.

A correction within the same revision is not a change of revision; a signed document set requires an exact basis regardless of which action created the reference.

A main designation identifies an engineering revision within an explicitly named scope. Changing it does not alter revision content or recalculate old snapshots. If the designation changes together with the lifecycle or displacement of the previous main revision, the mandatory associated actions are performed consistently.

## Developing the configurator and compatibility rules

The model defines available parameters and values. A methods specialist describes position inclusion conditions, complete replacement alternatives and mandatory constraints on combinations. The order manager selects a permitted configuration.

Tests must cover more than individual pairs of parts. Compatibility may depend on three or more participants: for example, the controller, drive, firmware and connection method. Some conditions are checked before final selection; others are checked against the selected exact content.

A missing row in an incomplete matrix does not automatically mean either permission or prohibition. Drawing a conclusion from absence requires the completeness and scope of the relevant table to be established explicitly.

## Investigating an error after release

The responsible person receives a reproducible case: product, position path, purpose, parameters, editions used and an explanation of the outcome. They then determine what is wrong:

- the order's input conditions;
- the control data of a specific object;
- the rule edition;
- the model itself or an unsupported mode;
- insufficient information for verification;
- access rights or technical execution.

These causes require different actions. A model error must not be corrected by manually substituting a revision in every order, nor may an access denial be presented as the absence of a suitable component.

## Changing and reverting an edition

An undesirable edition is not edited retrospectively. A correction is released, or an authorized previous edition is reinstated through a managed operation where that is permitted and compatible with current data.

For the model, the database state and the possibility of a safe transition are considered. For a rule, its history and activation scope are retained. For a domain structure, new published content is created; the old content is not rewritten.

A new rule does not have to automatically revoke a previous exact approval. The retained basis, a decision to move to a new edition and a current mandatory restriction that actually prohibits further use must be distinguished.

## Assessing quality after deployment

Useful measures include the proportion of unresolved positions, fallback frequency, causes of conflicts, unexpected changes in live structures and the time needed for complete resolution. Metrics help locate problems but do not change a rule without its owner's decision.

The reference set must include ordinary and negative cases: an exact-state pin, a soft binding and its restoration, a context conflict, an effectivity boundary, missing data, an inaccessible object, a complete set replacement and incompatible final states.

## What to check with the enterprise specialist

Establish who edits shared and personal rules, which actions run automatically at lifecycle steps, which bulk actions are used and where an exact match to a historical result is required.

Acceptance:

1. Model, rule, context and structure changes are not conflated.
2. Saving a working edition does not make it official.
3. Changing approved content requires the prescribed repeat verification.
4. A persistent revision preference is not deleted when a package closes.
5. Manual deletion is not reversed by a later automatic restoration.
6. An approved replacement is not automatically considered selected or installed.
7. Final compatibility is checked against the complete selected set.
8. Old snapshots and the editions used remain explainable.

## Implementation status

This page describes the target process for managing rules and control data. Specific editors, administrative user interfaces, test sets and metrics belong to later implementation stages. The order of dependencies between replacements and selection has already been defined in domain terms; exact profiles preserving the behavior of source-system installations are confirmed through comparative testing.

## Related documents

- [[Configurable rules|Selection-custom-rule]]
- [[Effectivity|Selection-effectivity]]
- [[Persistent revision preferences|Selection-soft-concretion]]
- [[Selection contexts|Selection-contexts]]
- [[Set replacements|Selection-group-substitution]]
