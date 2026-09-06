# How product specialists participate in migrating existing data

## Migration is collaborative domain work

An automated load can transfer rows, but cannot decide by itself what constitutes mandatory business semantics, a historical exception or a data error in a particular source system installation. Migration is therefore organized as joint work by enterprise specialists, domain owners, the Interlink architect, implementation teams and operations.

The aim is more than matching record counts. It must be demonstrated that users can perform mandatory scenarios and obtain results whose equivalence can be explained wherever behavior must be preserved.

The specialist's practical deliverable is an agreed profile of a particular installation: which capabilities are used, what must be preserved, which examples verify it and who accepts the result. The absence of a required mechanism in today's Interlink implementation does not make a source system requirement inapplicable. A temporarily limited pilot scope is acceptable, but does not close the remaining gap.

## Main participants

| Participant | Primary responsibility |
|---|---|
| Source system product specialist | Explain actual semantics, configuration variants and user expectations |
| Key users | Confirm working scenarios and exceptions |
| Domain owner | Accept target terminology, cleanup and permitted differences |
| Interlink model architect | Build the target typed model |
| Migration specialist | Extract, map, transform and prove provenance |
| Operations | Prepare environments, the window, retries, cutover and monitoring |
| Integration owner | Manage temporary coexistence and external identifiers |

## The complete transition path

```mermaid
flowchart TD
    A["Survey the source system installation"] --> B["Fix the source snapshot and boundaries"]
    B --> C["Extract types, settings and actual data"]
    C --> D["Map source system meanings to Interlink"]
    D --> E["Classify mandatory, local, obsolete and erroneous elements"]
    E --> F["Assemble the target model and transformation rules"]
    F --> G["Perform a trial load (target)"]
    G --> H["Resolve quarantine and discrepancies (target)"]
    H --> I["Compare scenarios, structures and load"]
    I --> J{"Has the transition been proven?"}
    J -->|"No"| D
    J -->|"Yes"| K["Rehearse and perform production cutover (target)"]
    K --> L["Reconcile after transition and resolve outstanding cases"]
```

The diagram describes the required project process. Trial loading, provenance, quarantine, write-back and cutover tools do not yet constitute a ready product.

## Step 1. Survey the particular installation

Migration cannot be planned without a defined source and data scope. Record:

- versions and installed modules;
- custom types, attributes and reference data;
- lifecycles and permissions;
- revision selection mechanisms;
- hard bindings, persistent revision preferences, working contexts and iteration restoration;
- structures, production statements and orders;
- reference tables, formulas, approved replacements and compatibility rules;
- integrations, files and archives;
- volumes, structure depth and workload;
- known user workarounds;
- retention and legal evidentiary requirements.

The survey result has an owner and a date. If the installation continues to change, deviations are managed separately.

The assessment extends beyond product structure. Requirements and confirmations, approval processes, schedules, forms and reports, saved searches, subscriptions and distributed exchange may also be mandatory parts of enterprise operations. For each area, record the variant in use, the information source and a key user who can confirm the scenario.

## Step 2. An immutable source snapshot

A repeatable migration requires a named source snapshot with proven consistency and exact boundaries. A consistent transactional source snapshot is preferred. If the data cannot be obtained in one snapshot, record the capture start and end, the initial and final change-log positions, event ordering and the rule for reconciling the delta. If source completeness cannot be proven, the corresponding transfer mode is blocked. A timestamp alone is insufficient.

If the source system remains in operation until cutover, changes after the snapshot enter a separate incremental change log. The team must prove that no interval is missing between the initial export and this log. Data from different moments must not be mixed and declared complete. Changes to source rules or metadata are also accounted for.

## Step 3. Mapping meanings

For each significant concept, record:

- the source system term and description;
- physical sources and storage variants;
- actual user rules;
- the target Interlink type, property or relationship;
- identity and revision rules;
- value transformations;
- permitted losses or behavior changes;
- a verification example;
- the decision owner.

Columns that look alike may have different meanings, while one source system meaning may be stored through several paths. The mapping relies on how the system and its users work, not just on a table name.

For history, the mapping describes the object, engineering revision, exact published state and unfinished draft separately. For example, revision B of a pump housing may keep its label after corrected content is published. An old order must continue to reference the earlier exact state, and a hard binding to revision B must retain the meaning confirmed for that source system installation. Substituting one reference type for another may not show up in the first export but can change the outcome of later work.

## Step 4. Classifying legacy material

Each element belongs to one group:

- a mandatory function to reproduce;
- a local enterprise requirement;
- a historical artifact retained for reading only;
- erroneous or incomplete data that needs cleanup;
- a source system implementation detail that should not be transferred literally;
- an open question without sufficient evidence.

The decision to leave old data only in an archive must be as explicit as the decision to bring it into active use. A user requirement differs from the source system's internal structure: the mechanism can be implemented differently, but the mandatory user outcome must be preserved and verified.

## Step 5. Drafting the target model

Interlink modules are assembled from the mapping. The source system specialist reviews a clear domain report, rather than the model language:

- which types, engineering revisions, published states and working copies will appear;
- how the structure and positions are represented;
- what becomes engineering revision selection, exact-state selection, effectivity or a rule;
- how iterations and history will be preserved;
- which reference datasets are combined or separated;
- where behavior has deliberately changed.

After domain agreement, a verified model package is prepared with exact dependencies and installation rules. The specialist must not approve “the model in general”: the decision concerns the specific content on which the examples passed. A changed package or transformation rule requires renewed validation of the affected area. The installer must confirm that the package matches the database before permitting a load and subsequent user work.

## Step 6. Trial load

The target loader must process batches using stable source identifiers. Resumption is possible only for a long-running step specifically designed for it, from a confirmed checkpoint, with the source snapshot, model version, rules and transformation tool version unchanged. A universally safe retry of any step is not promised.

Each source record receives exactly one mutually exclusive outcome:

- transferred;
- skipped under an approved rule;
- quarantined;
- awaiting a safe retry;
- failed permanently.

Warnings and diagnostics accompany the outcome and do not constitute a second outcome. The provenance chain must connect the source snapshot and record, run and batch, target model fingerprint, rule edition, transformation tool version, decision and author.

## Target quarantine review interface

The future host product interface must present a domain case to the product specialist. The host product stores assignments, owners, deadlines, authority and decisions; the migration subsystem links these to source and target identities.

- the object in the source system and its context;
- why the automatic rule did not work;
- proposed target alternatives;
- the number of similar records;
- the impact of the decision;
- sample documents and structures;
- the owner and deadline.

An authorized owner's decision may apply to one object, a proven group or become a new edition of a general transformation rule. A bulk rule is tested on a sample first. Each correction preserves its author, justification, source snapshot and rule edition and does not rewrite provenance retrospectively.

### Example

In the source system, the “Material” field sometimes contains a steel grade, sometimes a reference-data link and sometimes the text “per drawing.” Migration does not place everything into one Interlink string field. References are mapped to the reference data, grades are normalized, and “per drawing” becomes a separate uncertainty indicator with an assignment to the owner if material is mandatory.

## Proving technical completeness

Reconcile:

- counts of source and target objects by class;
- identities and revisions;
- relationships and positions;
- files and content fingerprints;
- reference data and values;
- quarantine, errors and exceptions;
- coverage of the entire source snapshot.

The statement “the queue has been processed” is insufficient. Every source record must be shown to have been transferred or to be in a known, accepted state.

The number of states need not equal the number of engineering revisions, and several workspaces do not imply several different products. The report therefore presents these categories separately. It also allows a particular Interlink result to be traced to its source record and migration rule; otherwise a discrepancy found later is hard to correct safely.

## Proving functional equivalence

Key users perform the same business scenarios with one retained set of conditions: the source system snapshot, exact model version, site, effective time, policy and explicit revision selection context:

- find an object and its revision;
- open its record and history;
- expand its structure;
- select revisions in known source system modes;
- check persistent revision preferences at different positions using the same object, including behavior after lifecycle transitions;
- initiate and carry out a change;
- create a production statement and order;
- open an exact historical publication;
- perform an exchange and verify the result.

Negative cases are also required: the user has no access; no eligible revision exists; several rules conflict; a replacement set is only partly populated; mandatory compatibility has not been proven. “Not established” does not become “permitted,” and a missing Interlink capability is not disguised as a source data defect.

The comparison covers selected objects, revisions, reasons, errors and subsequent actions, not just screens.

## Differential structure comparison

For verification products, the source system and Interlink receive an agreed set of conditions: source snapshot identity, exact model version, root product, site, series or order, effective time, policy and explicit selection conditions. Compare:

- positions present;
- selected objects and replacements;
- engineering revisions and exact published states where the scenario requires them;
- quantities and units;
- depth and repeated occurrences;
- effectivity;
- reasons for differences.

Every difference is classified as a migration error, accepted new semantics, a source data defect or an open question. It does not disappear into aggregate statistics.

In the new model, an approved replacement description, a selection for a particular order and an installation fact are different things. A verification example must pass through all required stages. If source system alternatives belong to the original revision, this dependency is checked too: the list for revision B must not be substituted for revision C simply because they belong to one object. A multidimensional reference table additionally requires reconciliation of axis roles, units, the actual set of combinations, formulas and the meaning of unfilled cells.

## Load testing

Search, record views, where-used queries, deep structures, change packages, bulk loading and agent queries are measured at a volume close to that of the enterprise. Requirements are assessed against the infrastructure and scenario, not just the average duration of one operation.

## Cutover strategies

### Single transition

Suitable where the boundary is clear, the downtime window is acceptable and integrations are fully ready. Writes in the source system domain being transferred stop, the latest changes since the source snapshot are transferred and reconciled, and writes in Interlink are then opened to users. The sequence must exclude any interval in which both systems independently accept changes to the same data.

### Phased transition by domain

Domains move in sequence. The source of truth and permitted reference directions are defined for each in advance. Two systems must not be allowed to change the same object independently.

### Companion mode over the source system

The source system remains authoritative, while the new system reads exact external objects, analyzes and coordinates work. Write-back is a target mechanism of the host product and a separate connector, not a ready Interlink function. The intention and external operation number are durably stored before calling the source system. If the action accompanies a local change, they must not be committed independently: otherwise the change could be saved while the instruction for the source system is lost. Authority is checked both during preparation and before sending.

A lost response is recorded as an “unknown outcome.” The same unchanged action may be retried only under a previously verified contract that actually protects that specific source system operation from duplication. Without such a contract, its result must first be established at the source. A timeout, an unavailable record view or the absence of a record in a lagging replica does not prove that the action did not occur. Until it is resolved, the user sees pending confirmation, not false success or permission to create another order.

## Cutover rehearsal

The team repeats the entire procedure:

- final snapshot;
- delta;
- duration of every operation;
- switching applications and integrations;
- verification scenarios;
- the stop-or-continue decision;
- recovery;
- communication to users.

The production window plan is based on the measured rehearsal.

A separate rehearsal scenario covers a decision to return after new Interlink data has appeared. The domain owner chooses an acceptable approach in advance: temporarily accept no new writes, demonstrably transfer them back, or correct the situation within the new system. A source system backup alone contains none of the users' new decisions and is therefore not a complete recovery plan.

## After the transition

Enhanced reconciliation operates for an agreed period. Open discrepancies have owners. The source system snapshot, exact model and reference-data editions, value-reading rules and necessary files are retained under the accepted policy. A revision number or file checksum alone is insufficient for reproduction.

The old system is not automatically destroyed after the first successful day. Archiving and shutdown conditions are defined separately.

## Example 1. Part history and iterations

A hydraulic cylinder housing has engineering revision D, two known published states and intermediate iterations of a new working edit. One iteration was used for trial manufacturing. The source system specialist establishes which files and authorizations actually survive. Migration retains the published history and the working iteration as working evidence or a restore point, without inventing a publication event. The designer can restore the draft to the required content, but official use of the result requires separate validation and publication. If the original authorization was not retained, the report states that the available data does not confirm that the use at the time was authorized.

## Example 2. A production statement and order

Migration must distinguish an independent production statement with its own revisions, a live production order and the exact immutable snapshot of **every** handover of that order for execution. They must not be merged into one object merely because they occur in sequence in certain source system processes. An order already handed over is read from its snapshot without live reselection. Replanning changes working data first; a new snapshot appears at a separate subsequent handover for execution, without altering the earlier handover.

The verification scenario checks statement creation, approval, order creation, replanning and preservation of the previous handover.

For example, in an order for twenty pumps, the second handover authorizes a different electric motor for only five units that have not yet been assembled. Migration must distinguish the approved alternative, the decision for those five units and confirmation of the motors actually installed. One general “replacement completed” attribute would erase the significant distinction between plan and fact.

## Example 3. Custom tooling

One plant has created a local tooling type in the source system with its own attributes and files. The architect and manufacturing engineer decide whether it becomes a local Interlink module or part of a shared manufacturing-engineering module. A trial migration of a boring fixture checks its relationship to the operation, diameter range, drawing of the required state and authorization for use. If the permitted-diameter rule previously resided in a form handler, transferring the record alone is insufficient: the rule receives a target implementation and a separate acceptance example.

## Example 4. A size reference table and replacement set

Not every combination of diameter and design variant is permitted in the bearing assembly reference table. In addition, one old bearing may be replaced with a set consisting of a different bearing type and an adapter sleeve. The manufacturing engineer checks two independent things: finding an existing size and applying the complete set in a particular assembly. A missing reference-table row is not filled with an invented product; an incomplete set is not treated as an approved replacement. After selection, compatibility of the exact dimensions and materials of the selected parts is checked. This example exposes errors invisible in a comparison of total record counts.

## Criteria for the transition decision

Transition is permitted when:

- source and delta boundaries are proven;
- mandatory scenarios have passed;
- owners have approved the differences;
- quarantine is in an agreed acceptable state;
- each migrated object has a proven link to its source record and snapshot, and a quarantine decision retains its author and justification;
- integrations and external identifiers have been verified;
- companion mode has been tested for a lost response, the safe-retry contract and subsequent reconciliation with the source system;
- load meets the targets;
- rehearsal confirms the window;
- recovery has been tested;
- one write owner is defined after cutover, and recovery accounts for new changes;
- users have been trained on the new mechanisms;
- Interlink's implementation status matches the selected scope, and missing functions are not concealed by promises of manual workarounds.

## Implementation status

The strategy and evidence requirements have been updated to the September 2026 target contracts. Existing model validation and comparison tools must not be confused with a ready installer or existing-data migration tool. There are not yet end-to-end production tools for extraction, loading with provenance, a quarantine review interface, write-back or a comparative test environment. A real transition project must begin with a survey and pilot environment, not a promise to convert the entire database automatically. Assignments, owner decisions and user screens belong to the host product; this defines responsibility and is not a reason to exclude them from implementation acceptance.

Related documents: [[migration strategy|Data-migration-strategy]], [[execution and proof|Data-migration-execution]], [[the model lifecycle|Data-model-lifecycle]], [[release and installation|Data-release-and-installation]], [[open migration questions|Questions-migration]].

New acceptance areas: [[reference tables|Reference-tables]], [[approved replacements|Allowed-replacements]], [[compatibility matrices|Compatibility-matrices]], [[agent actions and traceability|Agents-and-traceability]].
