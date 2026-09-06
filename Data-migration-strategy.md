# Strategy for migrating an existing database

## Migration is more than copying tables

During a transfer, tables, revisions or statuses with the same names must not be assumed to have the same meaning in the source system and Interlink. Copying rows directly may be insufficient. Migration begins by surveying the particular installation: its types, attributes, relationships, revisions, rules, reference data, local extensions and handlers. The participants determine where to transfer the data and which user actions must produce an agreed result after the transition.

The concepts to be transferred depend on the source. If it has no engineering revisions, iterations or field-level history, migration must not invent them retrospectively. Available information is transferred with its provenance; unknown information remains an explicitly identified gap. Any new operating rules needed are agreed separately from the preservation of historical data.

The aim of the transition is to demonstrably transfer the following, rather than reproduce the old database structure:

- the identity of objects and documents;
- engineering revisions, their published content and significant working history;
- structures and relationships;
- values and their scopes;
- reference data and enterprise settings;
- significant states and effectivity;
- files and archival evidence;
- provenance and necessary permissions;
- users' functional scenarios.

This page describes the **target transition process**, not a ready-made automatic conversion. In particular, having tools to validate models and create Interlink tables does not mean that the importer, user-facing tools or production cutover are ready.

```mermaid
flowchart TD
    A["Survey the source system installation"] --> B["Inventory metadata and data"]
    B --> C["Draft the Interlink model"]
    C --> D["Review mappings"]
    D --> E["Deploy the target schema"]
    E --> F["Trial load"]
    F --> G["Compare expected behavior with Interlink"]
    G -->|"Discrepancies"| C
    G -->|"Equivalence confirmed"| H["Rehearse cutover"]
    H --> I["Production transition"]
```

## Stage 1. Define the boundaries of the source system installation

An abstract system cannot be migrated. The product version, database management system, installed modules, data volume, local types, lifecycle configuration, integrations and external handlers must be recorded.

Identify separately:

- vendor-supplied metadata;
- enterprise metadata;
- attributes stored separately for particular types;
- ad hoc extensions;
- forms and rules that contain domain logic;
- data whose integrity is maintained only by code;
- obsolete definitions or definitions no longer used;
- differences between production, test and development databases.

The result is a source profile and a list of uncertainties. Without these, performance and completeness comparisons are meaningless.

## Stage 2. Extract the metamodel

A tool is planned for the selected source to extract type and relationship descriptions and prepare a draft model in Interlink's domain-specific language, or DSL. The feasibility and completeness of extraction depend on the source interfaces and are verified separately. The draft does not transfer product data or automatically become the active model: specialists must check the meaning of the definitions and their behavior using examples.

For each definition, record:

- global and local identifiers, where they exist, their format, uniqueness scope and reuse rules;
- name and hierarchy;
- revision behavior;
- attributes, their types, multiplicity and scope;
- permitted relationships and constraints on the number of participants;
- physical data slices and indexes;
- lifecycle and maturity levels;
- local forms, handlers and rules;
- proposed Interlink module and ownership level.

## Stage 3. Build the mapping

It is especially important to distinguish four concepts: the “Gearbox housing” object, its engineering revision B, the exact published content of that revision and an unfinished working edit. A single revision can receive new published states without changing its label. Saving a draft or restoring its earlier content does not itself publish anything.

| Source system data | Representation in Interlink | Specific decision |
|---|---|---|
| Object type | Type definition in an Interlink module | Clarify purpose, properties and change rules |
| Object and its revisions | A stable object and distinct engineering revisions | Do not turn revisions into different products |
| Published content of a revision | An immutable state of that revision | Preserve exact content and available publication evidence |
| Working copy and intermediate iterations | A draft, restore point or separate historical evidence | Do not present unfinished work as published |
| Relationship type | A typed relationship | Clarify whether it connects objects, revisions or exact states |
| Structural relationship | A structure position with content selection rules | Preserve the place of use, quantity and binding scope |
| Attribute | A property with an explicit owner | Distinguish properties of the object, revision content and specific use |
| Multivalued attribute | The owner's collection of values | Preserve order and duplicates where they matter |
| Object/revision reference | A reference with the corresponding meaning | Revision selection and exact-state pinning are not interchangeable |
| Reference data | A value list, object catalog or tabular dataset, according to the original meaning | Preserve stable codes, properties, active editions and lookup rules |
| Promotion level | Engineering maturity | Do not confuse it with the approval workflow |
| Form/handler | The host product or a domain module | Do not transfer executable logic as data |

The mapping covers both the data and the decision about what will not be transferred. An obsolete type may remain in an archive rather than become part of the new active model.

A hard binding preserves the selected **engineering revision** if that is what the source setting means. It must not silently become a pin to the content on the migration date: later edits to the same revision would then stop appearing where users expect them. A persistent revision preference also requires the specific position, scope, and rules for suspension and restoration during lifecycle transitions. A single general preference for the whole object is no substitute.

The mapping must also cover the newly detailed areas: reference tables, multidimensional mappings, complete replacement sets and compatibility matrices. For example, replacing two parts with three must not be split into independent pairs, and an empty reference-table cell must not become a zero value or an automatic prohibition. Establish the original meaning first, then choose its Interlink representation.

## Stage 4. Define the identity strategy

Every Interlink domain object has a stable, portable identifier. If the source has a compatible globally unique identifier, it may be retained when its provenance is confirmed and no conflict exists. Otherwise, an Interlink identifier is assigned and an explicit mapping to the source key is retained. Matching part designations or filenames do not prove identity.

Target Interlink addresses are created for revisions and their content, while mappings to source records are retained in a migration register. This register distinguishes the source installation, object, revision, state and working iteration. Repeating a load must not create another copy of an already migrated revision.

Local numeric keys, if used by the source, do not become a second internal Interlink key. They are retained in an external mapping table or as a business attribute where there is a real need.

## Stage 5. Clean and classify the data

Some source system integrity may be enforced by application logic, and local extensions may have their own rules. Actual data must therefore be checked before loading, even if the enterprise has used it for years:

- references to missing objects;
- values of an unknown type;
- duplicate stable numbers;
- incompatible object/revision pairs;
- relationships with invalid endpoints;
- conflicting designated main revisions within one scope, where its rules require a single choice;
- values outside the reference data;
- discrepancies between shared and separate storage of type attributes;
- orphaned files and snapshots.

Each class receives a policy: correct it in the source system, transform it during the transition, load it into quarantine or exclude it with a signed report.

## Stage 6. Assemble the target modules

The recommended separation is:

- Interlink base types;
- a module covering mandatory source system scenarios;
- enterprise domain modules;
- a temporary migration mapping module;
- host product functions: forms, permissions, processes and integrations;
- an archive module for history that does not participate in new operations.

This keeps local specifics separate from the core and makes later upgrades manageable.

The agreed description is validated and included in a prepared model package together with exact dependencies, transition rules and historical readers. That same verified package is installed in the test database and then in production. An application must not be allowed to operate merely because the model description was parsed successfully or the tables already exist: the package must be proven to match the actual database state.

## Transition strategies

### Single cutover

Writes in the agreed source system scope are stopped, the latest changes since the initial snapshot are transferred, checks are performed, and write authority is then handed to Interlink. This suits an acceptable maintenance window and a limited number of integrations. If validation fails, cutover has not occurred; loaded data alone does not authorize acceptance of new production changes.

### Phased transition by domain

For example, the materials reference data moves first, followed by documents and products. Each domain must have one authoritative owner. Dual writes without a strict contract are prohibited.

### Companion mode

The source system remains the owner, while Interlink stores observations or an imported projection to validate new functions. This is useful for Alvatune and pilot operation, but does not count as a completed migration.

If companion mode requires writes back to the source system, the host product and a dedicated connector perform them, rather than background Interlink logic. The intention, external operation number and exact message content are durably stored before sending; authority is checked again before the actual call to the source system. If the response is lost, the outcome is unknown. Without previously verified protection against duplicate execution, the result must first be established in the source system; blindly resending is not allowed. The full operating contract is described in [[How product specialists participate in migrating existing data|Data-migration-operating-model]].

## Example 1. A material attribute in two source system storage paths

The material of a pump housing appears in two source storage locations: its record shows steel grade 20L, while a prepared report shows 25L. The migration team does not automatically choose the later value. A manufacturing engineer and the data owner establish which path is authoritative and check the drawing and report rules. Once decided, the material is transferred as one verifiable reference to the reference data. The user receives a clear correction report; unresolved housings remain in quarantine.

## Example 2. A part object and its revision

A gearbox housing has revisions A and B. Revision B has two retained published states and a subsequent working edit to the wall thickness. Migration preserves one object, two engineering revisions, the available published-content history and separate unfinished work. An order handed over before the thickness change must open the earlier exact content, while the engineer must be able to continue the draft. Neither creating five different housings nor declaring the latest working edit an active publication is acceptable.

## Example 3. A custom tooling type

At a toolmaking plant, “Housing boring fixture” is a local source system type with a permitted diameter, a link to an operation and special numbering. The type and its data become part of an enterprise module. Its user form and number assignment belong to the host product. During trial migration, the manufacturing engineer checks not only the record but also the search for suitable fixtures, drawing history and the prohibition on using retired tooling. Migrated fields do not automatically satisfy these scenarios.

## Example 4. Historical iterations

Ten intermediate iterations of a hydraulic cylinder have survived, but the supplier received a drawing from one particular iteration. That iteration requires preservation of the actual file sent and the available evidence supporting it. The other iterations are classified as restore points or archived working history. If the source did not retain delivery confirmation or the old file content, the migration report identifies the missing files or confirmations instead of recreating a historical document from today's template.

## Open questions

- Which source system version and configuration is the first migration target?
- Which source system global identifier can be accepted as the target identity without conversion?
- How many local handlers contain domain logic?
- Which iterations and logs must remain readily readable in operation?
- What downtime window is acceptable?
- Is a read-only archive with legal evidentiary value possible?
- Which integrations must switch simultaneously?

## Strategy readiness criteria

1. The source profile is recorded.
2. Every active source system definition has a decision on its target location.
3. A mapping of identities and attribute scopes exists.
4. Every class of defective data has a policy.
5. Each dataset has one chosen owner at every stage.
6. Forms and handlers are separated from the transferable domain model.
7. Scenarios for proving equivalence are defined.
8. Hard bindings and persistent revision preferences are checked both on migration day and after subsequent changes and lifecycle transitions.
9. Rules cover transfer of the source system's latest changes, handover of write ownership and recovery that accounts for new Interlink data.

## Implementation status

The strategy follows the target contract updated in September 2026. Building blocks exist for model validation, comparison of model versions and plan generation. They are not a production-ready installation pipeline or a source system loader. Survey, transfer, quarantine, comparative validation and cutover tools still need to be implemented and verified on a particular installation. The first migration must include domain review and several full rehearsals.

## Related documents

- [[Executing and proving a migration|Data-migration-execution]]
- [[Architectural decisions|Data-architecture-decisions]]
- [[The model language and stable definitions|Data-model-language]]
- [[Reference tables|Reference-tables]]
- [[Approved replacements and sets|Allowed-replacements]]
- [[Compatibility matrices|Compatibility-matrices]]
