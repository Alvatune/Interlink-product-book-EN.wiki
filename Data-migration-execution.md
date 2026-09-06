# Executing a migration and proving equivalence

## Three distinct processes that must not be confused

It is important to distinguish:

1. **Preparing a model from source system descriptions**: producing draft types, properties and relationships for specialists to review. Products and orders have not yet been transferred.
2. **Initial migration from existing systems**: transferring domain data and validating user behavior across different architectures.
3. **Subsequent evolution of Interlink**: managing database transitions between versions of its domain model.

Initial migration requires mappings and domain validation. Subsequent migrations compare semantic model changes and the transformations required in the installed database. Part of the plan can be generated automatically, but transferring a value while changing its domain meaning requires an explicit rule.

An ordinary engineering edit is separate work: changing a pump's pressure is not a model migration. Saving its draft does not change the database schema or publish revision content. Publishing the agreed result does not mean installing a new model either.

## Production transition sequence

```mermaid
flowchart TD
    A["Named, consistent source system snapshot"] --> B["Validate and quarantine defects"]
    B --> C["Load reference data and definitions"]
    C --> D["Load stable objects"]
    D --> E["Load revisions and values"]
    E --> F["Load relationships and structures"]
    F --> G["Files, history and archival evidence"]
    G --> H["Technical reconciliation"]
    H --> I["Functional reconciliation"]
    I --> J["Load comparison"]
    J --> K["Cutover decision"]
```

The diagram shows semantic dependencies, not a universal order for individual records. The target loading plan must account for mutual references: necessary addresses and their ownership are prepared consistently, after which data completeness is checked. A production scenario is not considered validated until the structure, engineering revisions and exact states it relies on have been confirmed.

## Trial load

The first load runs in an isolated database. The target repeatability contract applies only to the same named source snapshot, exact model version, rules and transformation tool version. Each source record must retain one outcome: transferred, skipped with approval, quarantined, awaiting a safe retry or failed permanently; warnings are attached separately.

Errors are not corrected silently. They appear in a report:

- source entity;
- violated rule;
- chosen action;
- responsible person;
- result of revalidation.

The target database is opened for this load only after the installed model package has been verified. The package fixes exact definitions, dependencies, transition rules and historical reading rules. Matching release numbers or field names are insufficient. If the actual database differs, migration stops until the cause is established.

## Technical reconciliation

Checks cover:

- counts of objects, engineering revisions, published states, working copies, relationships and values in the agreed categories;
- preservation of source system global identifiers and the mapping table;
- absence of dangling references;
- correctness of designated main revisions and references to published content;
- absence of extra active drafts of one revision within one workspace; parallel workspaces are not automatically treated as duplicates;
- provenance of revisions and states, including branches, copying and retained change justifications;
- validity of relationship endpoints;
- reference data and units of measure;
- file checksums;
- the complete list of excluded and quarantined data.

Matching row counts alone is insufficient: one generic source system row may become several domain rows in Interlink, or several technical records may combine into one object.

## Functional reconciliation

The same user scenarios are performed in the source system and target environment:

- search by designation and attributes;
- open a record and revision history;
- obtain a structure under selected conditions;
- find where a component is used;
- pin an engineering revision and, separately, pin an exact published state;
- apply persistent revision preferences to individual positions, including their suspension and restoration through the lifecycle;
- effectivity;
- documents and references;
- change an object;
- orders and production structures;
- reference tables, formulas, approved replacements and compatibility matrices;
- permissions and available actions.

The comparison concerns user outcomes and explanations of discrepancies, not the internal number of tables. For example, obtaining the same tree today is insufficient: checks must confirm that a revision pin behaves as expected after the content of that same revision changes, while a historical order handover remains unchanged.

## Differential structure comparison

For a set of reference products, both systems receive one retained set of conditions: source snapshot identity, model version, root product, site, series or order, effective time, policy and explicit selection context. Compare:

- positions present;
- selected objects, engineering revisions and exact content where required;
- quantities;
- order;
- selection reasons;
- errors and ambiguities;
- documents and production data.

A known discrepancy between historical sources about the source system's precedence of effectivity and bindings cannot be resolved by assumption. It is checked on the target installation and recorded in the migration profile.

For replacements, check the entire set: which positions are removed and added, in what quantities and by whose decision. If alternatives are configured for a particular original revision, that revision and its applicable rules must be established first, rather than reading a single general alternatives list for the object. Compatibility is checked against the actual selected content as well as variant names: a new material or power rating may change whether a combination is permitted.

For a reference table, compare actual rows, units, calculation rules and the meaning of empty values. Completeness across all axis combinations is checked only for a dataset explicitly declared to be a complete grid. The absence of a screw with an 8 mm diameter and 175 mm length from a standard-parts catalog is not, by itself, a migration defect.

## Load comparison

The same profiles are tested:

- individual reads;
- a record with typical attributes;
- broad queries;
- structure expansion at different depths;
- component where-used queries;
- concurrent work by users and agents;
- writes and change conflicts;
- bulk import;
- reading a published snapshot.

Results include user waiting time, operation throughput, behavior at peaks and resource consumption. The technical team supplies detailed measurements. Only this protocol supports a justified statement about where Interlink is faster than the source system and the operational cost of the new model.

## Cutover rehearsal

At least two full rehearsals on fresh copies of the data precede the production transition. Measure:

- downtime;
- export, load and validation time;
- quarantine volume;
- integration switching time;
- the recovery procedure before the point of no return;
- users' ability to perform critical operations.

The initial target schema upgrade procedure assumes a maintenance window: no new operations are admitted, operations already started finish, and the database is then changed. A transition without downtime is not promised. If installation is interrupted after partially completed transformations, the application remains closed until verified recovery; the old model cannot simply be enabled over an already changed database.

Migration from an existing system separately checks the latest changes since the source snapshot and handover of sole write authority. The recovery plan must account for data users have already created in Interlink. Simply enabling an old source system copy will not restore it: the plan needs a proven reverse transfer, a prohibition on new writes during the verification period, or a previously agreed point after which another corrective approach applies.

## Subsequent Interlink migrations

After the transition, a new version of the domain description is compared with the old one by the stable meaning of its definitions, not only by their names. Changes fall into these categories:

- usually data-compatible: a new optional attribute or a search accelerator; installation duration must still be checked;
- conditionally compatible: a required field with backfilling, a tighter constraint or promotion of an extension to a column;
- destructive: deletion, domain narrowing, a change in reference scope or storage strategy.

Renaming is recognized separately through stable identity and an explicit transition description. Major changes in the target process follow “expand → transfer → validate → switch → remove the old representation.” This is a transformation sequence, not a promise of uninterrupted application operation. Only a long-running step specifically designed for batch processing can resume from a confirmed checkpoint; the basic contract does not promise resumability for every step, an overall percentage or a universal retry button.

The operator must distinguish an attempt that has started, a confirmed successful installation and the model currently authorized for operation. An error does not make an attempt successful, and a lost response does not prove failure. In the latter case, the actual outcome must first be established. Applications are newly admitted only after the transformed data, history and conformity of the entire installed package have been verified.

## Protecting history

A destructive migration must not destroy:

- immutable published content of engineering revisions;
- their structure content;
- exact immutable snapshots of every order handover and baseline snapshots;
- the exact context and provenance of snapshots;
- the ability to read old evidence formats and correctly interpret their values.

History needs more than retained identifiers. The exact old model, rules for reading numbers, units and reference values, and the files themselves must be retained. A file checksum confirms that retrieved bytes match, but is not a substitute for the file. If the new representation does not preserve meaning, migration keeps the earlier representation with its readers or performs a proven lossless transfer. Without this, deletion of required data is blocked.

A historical publication is not rebuilt using the current reference data and report template. Permission to open it is nevertheless checked against the user's current authority: an access right retained from the past does not become an indefinite authorization.

## Example 1. Renaming a document type

An enterprise renames the “Purchased equipment record” type to “Component record.” The type's meaning and stable document addresses are preserved. The specialist approves a rename, not the creation of a new type followed by reloading. After installation, search uses the new name, while old links and order history still open. If required fields change at the same time, that is a separate part of the plan with its own data validation.

## Example 2. A mandatory accuracy grade

A mandatory accuracy grade is introduced for one million gears. Some old records contain it only in drawings. A property that allows an empty value is introduced first; a manufacturing engineer enters confirmed values and resolves unclear cases for future work. Readiness of working data is then checked, and the requirement is introduced for subsequent publications through the agreed transition. Earlier published states are not backfilled retrospectively: they remain readable under the old model, while a later clarification has its own justification. The system does not insert a “default” grade just to complete the migration successfully.

## Example 3. Promoting a pump extension

“Abrasive content” was initially maintained as a local extension on pump records. It is now regularly used to select seals and becomes a regular numeric property in the model. Values such as “2%,” “0.02 fraction” and “see questionnaire” cannot be transferred using one mechanical rule. The first two can be converted to an agreed unit only after confirming the same basis: for example, that both express a mass fraction. If one means mass fraction and the other volume fraction, that conversion is insufficient. The third requires a domain decision. After validation, current work uses one value path; old publications retain their earlier interpretation and are not renamed retrospectively.

## Example 4. Narrowing permitted relationship types

For machine tooling, the “Working documentation” relationship previously allowed any document but now allows only drawings and instructions. Validation also finds test reports and equipment records. The data owner decides how to represent these relationships in the new model or rejects the narrowing. Relationships in an already approved document set must remain readable: correcting the active model does not authorize deletion of the historical basis for release.

## Cutover decision

Transition is permitted when:

- no critical technical discrepancies remain;
- owners have confirmed the functional reference scenarios;
- the quarantine volume has been accepted;
- the load profile meets expectations;
- integrations have passed rehearsal;
- the archive and recovery have been tested;
- one data owner has been appointed after cutover.

## Acceptance criteria

1. Loading the same snapshot with the same model, rule and transformation tool versions is repeatable and traceable to the source record.
2. All exceptions are listed rather than lost.
3. Reference structures match in their domain outcome.
4. Ownership and meaning of historical states are verified; file content is available and matches its checksums.
5. Two rehearsals fit within the agreed window.
6. The comparative load report is reproducible.
7. No dual authoritative write path remains after cutover.
8. A destructive migration cannot proceed without proof that history is preserved.
9. Installation failure and a lost response do not open the application on a partially transformed database.
10. Exact-state checks, persistent revision preferences, replacement sets and tabular reference data are included in the applicable reference scenarios rather than deferred as optional improvements.

## Implementation status

In the documented September 2026 snapshot, model validation, semantic comparison, risk classification and a planner that describes a transition without applying it to a live database already exist. The foundation of the model catalog exists; creation of domain tables is being developed separately. A full installation executor, safe activation, a production source system loader and comparative acceptance tools do not yet form a complete end-to-end mechanism. The process described is the target procedure against which readiness for the first migration must be demonstrated.

## Related documents

- [[Strategy for migrating existing data|Data-migration-strategy]]
- [[The domain language and model versions|Data-model-language]]
- [[Releasing and installing a verified model|Data-release-and-installation]]
- [[Status and risks|Data-status-risks-acceptance]]
- [[Multidimensional tables|Multidimensional-tables]]
- [[Mappings across multiple axes|Coordinate-maps]]
- [[Compatibility matrices|Compatibility-matrices]]
