# How the model becomes a working system

## Why explain the internal path in product terms

“A type is materialized as a table” describes only part of the result. A product specialist needs to understand the entire chain: how one model definition affects storage, validation, search, commands, the interface and agent work together.

Interlink aims to spare different teams from having to program the same meaning in six places.

As of the documentation snapshot dated 6 September 2026, Interlink already reads, validates and normalizes the model, assembles modules and generates some application representations. The code also contains physical-schema construction, descriptions of its creation, a metadata catalog and migration planning. However, safe production upgrades, complete execution of commands and queries, and the entire user journey below still require implementation and acceptance. A new architecture is not considered ready merely because its predecessor already has tables.

## One model, several consistent interfaces

```mermaid
flowchart TD
    A["Enterprise domain model"] --> B["Physical database schema: building blocks exist"]
    A --> C["Validation of the model itself (implemented)"]
    A --> C2["Validation of existing and new data (planned)"]
    A --> D["Typed commands (planned)"]
    A --> E["Typed queries and structure traversal (planned)"]
    A --> F["Descriptions for object forms and integrations (planned)"]
    A --> G["Semantics for agents (planned)"]
    B --> H["Working domain service"]
    C --> H
    C2 --> H
    D --> H
    E --> H
    F --> H
    G --> H
```

The model provides consistency, but does not mean every screen appears fully automatically. The host application uses a prepared interface description and adds domain-specific layout, processes and permission checks. The table structure itself is not a form-building specification. The “planned” label means that the corresponding complete workflow has not yet been implemented.

## What happens when the model is built

### Module resolution

The system combines the base model, industry modules and permitted enterprise extensions. Dependencies must be explicit. If a manufacturing engineering module uses the “Material” type, its exact compatible model version is known in advance.

### Semantic validation

Types, properties, relationships, units, constraints, inheritance, indexes and stable identifiers are checked. An error blocks release before the physical database is created.

### Storage-plan construction

Physical-schema construction for the currently supported scope already exists in code. The target redesign separates the stable object, engineering revision, its immutable content and the working copy. Domain attributes remain in typed tables, while a small shared registry provides consistent addressing and ownership. This redesign still needs to be carried through installation, writing and reading.

### Creating indexes and constraints

The current physical-schema implementation already describes constraints and search acceleration mechanisms. They must be aligned with the new model and checked together with executable operations. The database prevents some write errors, but checking a complete structure, compatibility or permissions cannot be reduced to a single field constraint.

### Verified release and application admission

Finding tables with suitable names in the database is not enough to start work. Installation must confirm the exact model release, module composition, actual storage structure and compatibility of the connected application. An upgrade attempt, a successful installation and the release currently in use are different events. A failed attempt must not appear to be a successfully active new model.

For example, two deliveries describe the same “Flow rate” field, but one rounds to tenths and the other to hundredths. Identical table layouts do not make them interchangeable. The system must know which rules govern saving and reading the value. If compatibility is not confirmed, work is blocked until the delivery is corrected, rather than continuing with a supposedly suitable schema.

### Creating the typed interface

Some typed representations are already implemented: identifiers, records, relationships and conversion of result rows already obtained into domain records. Typed write commands and execution of PostgreSQL queries remain future capabilities.

## How a user write passes through the system

Consider changing the material of a pump housing.

```mermaid
sequenceDiagram
    participant U as User
    participant A as Application interface
    participant I as Interlink
    participant D as Database

    U->>A: Select a material and state the basis
    A->>A: Check user permissions (planned)
    A->>I: Typed domain command (planned)
    I->>I: Validate context, model and domain rules (planned)
    I->>D: Save a working copy in the selected work (planned)
    D-->>I: Confirm physical constraints (planned)
    I-->>A: Result or domain error
    A-->>U: Show the new working state and its impact
```

The user does not know the table name. The saved edit is available in the authorized workspace, but does not yet change the housing's official content. Publishing it requires a separate operation that checks the basis, approvals and complete result. The diagram shows the target path for an engineering edit, not a mandatory change package for every field in every domain.

For example, a user corrects a contact number in an existing warehouse record; the system checks that another participant has not changed the record. A measurement result is recorded differently: a new immutable fact is created and linked to the measured physical instance. Write contracts without engineering revisions can be chosen for these operations. Permission checks, protection against concurrent writes, history of required actions and a clear operation outcome remain common.

## How reading will work in the future

1. The application interface supplies the purpose and an explicit reading mode.
2. If a revision must be **selected**, the application also supplies an explicit selection context. Reading already specified exact content, history, an unversioned object or a completed snapshot does not require this context.
3. Interlink constructs an authorized typed query.
4. The database uses physical tables and indexes.
5. The revision layer either selects an engineering revision and the required content, or reads the exact specified state without recalculation. Pinning a named revision alone does not freeze its content.
6. The result is returned with sufficient provenance and continuation for large lists.

In the target workflow, the same domain query will be available to the user interface, an integration and an agent through a controlled interface. This should reduce discrepancies between channels. Current permissions and the application's admission to the particular data scope are checked before reading; a result from an acceleration store does not bypass these checks.

For a historical order, more than a parts list is retained. Exact file content, the necessary model definitions and rules for interpreting values are also required. A model update must not silently read an old quantity using new units or replace an old label in an evidentiary document. A modern name may be shown alongside it while preserving the original meaning. The document's purpose determines what is retained and for how long, rather than a promise to keep everything indefinitely.

## Why actual tables support performance

In a generic store, each field is often recorded as a separate “object — property name — value” row. Searching for gearboxes by designation, size and mass requires repeatedly joining one large table and converting values.

In Interlink's target physical schema, frequently used properties will occupy columns of their type. The database will know in advance that mass is a number with a unit, designation is a string with a uniqueness rule, and a material reference points to a permitted type.

This allows the system to:

- build narrow domain-specific indexes;
- use database statistics for query planning;
- partition very large tables according to a chosen strategy;
- enforce constraints without an additional traversal;
- serve heavily used types predictably;
- scale reads and background calculations.

Target performance figures must be confirmed by load tests with production-scale data and operations. The architectural choice creates the conditions, but does not replace measurement.

## How extensibility is preserved

Not every rare local attribute requires rebuilding a heavily used table. The model distinguishes:

- standard properties with physical columns;
- configurable values within a permitted framework;
- bounded runtime extensions for infrequent data.

In the future, if an extension becomes widespread, participates in frequent searches or an important constraint, its owner will be able to promote it into the standard model. The target executor will then create a column and index and perform a managed migration. This operational workflow is not yet implemented.

Interlink thus combines pilot flexibility with production performance, but does not promise “any field at any time at no cost”.

## How the model affects the user's object form

The application must receive a purpose-built user-interface description consistent with the installed model. This is not arbitrary reading of internal definitions or guessing meaning from table names. The description needs:

- names and explanations;
- value type and unit;
- required-value rules;
- permitted values;
- ownership by the object or its revision;
- available operations;
- search and sorting attributes;
- diagnostic messages.

A consistent form can be built on this basis. The product team additionally defines grouping, hints, bulk operations and specialized views. An automatically generated form alone is insufficient for a complex structure or manufacturing process editor. Adding a field to the model also does not automatically make it available to an older version of every external application: consumer compatibility is checked separately.

## How the model affects integrations

In the target workflow, an external system will receive a versioned contract. The host product must confirm compatibility for each consumer; it is not promised automatically to an unknown application.

The application and integration must not read or write domain data directly through physical tables as a supported business interface: this loses the revision mode, selection rules, history and checks. Direct writes are prohibited. Diagnostic reads by a database administrator may be used for operations, but are not an application contract and must not independently interpret domain meaning.

## How the model will help agents

An agent should receive domain types, properties, relationships, units, constraints and permitted commands, rather than an unstructured database export. This will reduce the chance of confusing mass with length, an object with a revision, or working content with an official state.

Agents will substantially increase the number of reads, comparisons and proposals. In the target system, physical tables and indexes should help sustain the load, while the host platform must separately restrict direct database access through permissions, credentials and network controls.

An agent's proposal follows the authorized path for that kind of data. Engineering publication requires the prescribed preparation and approval; an ordinary operational action need not create a change package. In every case, the agent receives no way around the rules. A significant decision records the context actually used, not merely the start time. See [[Agent traceability|Agents-and-traceability]].

## How errors are handled

### Model error

An error in the model itself is already detected during the build and blocks manifest release. Detecting installation errors belongs to the future migration executor.

### User-data error — target write behavior

The command is rejected before application: a required value is missing, a unit is wrong or a reference points to an ineligible type. The user receives a domain explanation.

### Concurrent change — target write behavior

The system detects that the official basis or record has changed and does not lose another person's work. The user refreshes the context or resolves the package conflict.

### Installation error — target migration behavior

The migration plan stops at a controlled boundary. Operations can see which steps completed, which did not and which recovery method is provided. A lost response is not proof that an action did not occur: its actual outcome is checked first. Simply rerunning everything could duplicate a transfer or activation.

### Slow query — target execution and monitoring behavior

Monitoring associates a delay with the type, query, data volume and model version. A remedy may involve an index, model change, projection or scenario restriction, but not a hidden change in the domain result.

## Example 1. Bearing search

Once the physical schema and queries are implemented, a designer will be able to search for radial bearings by bore diameter, load capacity and manufacturer. These attributes will be typed and indexed, and search will return portions of results with units and applied conditions.

After the frequently used “clearance class” attribute is added, impact analysis proposes a physical column and index. Trial migration populates the value from a reference dataset, and incomplete records are assigned to the owner of master and reference data.

## Example 2. A multilevel machine structure

A planner expands the large structure of a machining center. Physical relationship tables and exact direction definitions let the database traverse the tree efficiently. Selection consistently applies explicit conditions at every level. The selection reason can be requested for verification; the necessary provenance is retained when an evidentiary result is created. An ordinary view does not have to archive every alternative considered.

For repeated high-volume reads, a technical projection — a replaceable representation that accelerates access — may be used in the future. It can lag behind the source of truth, so it must report its version and freshness, can be rebuilt or deleted, and does not serve as a release or audit basis without a freshness check. Issuing an order still constructs and validates the complete structure with every selected engineering revision and its exact published state.

## Example 3. Agent proposals at scale

In the target scenario, hundreds of agent tasks analyze components approaching obsolescence. They use bounded queries with continuation, authorized reuse of results and a managed queue, instead of exporting the whole database. A significant proposal retains the exact content read and creates a change only through an authorized command.

Load limits and priorities belong to the host platform; Interlink provides a predictable domain interface.

## New tabular forms use the same path

An indexed reference dataset, a complete multidimensional table and a sparse coordinate map must not become separate data islands. Their forms, units, references, permissions and change rules follow the same verified model release. Dataset content changes through its own domain process: adding a row is not always a model change, whereas restructuring axes or changing the meaning of a value may be.

For example, a manufacturing engineer adds a new consumption-rate row for a size already described. This is work with data. Adding a “cooling type” axis changes the reference dataset's form and requires analysis of old rows and consumers. [[Tabular data|Tabular-data]] explains this distinction in detail; the new capabilities are not yet a completed extension of the current language.

## How the model, application and database relate

Interlink's target architecture should reduce the gap between metadata and the physical schema: heavily used types will be materialized as optimizable tables, and consistent constraints and contracts will be derived from one model. This creates potential for conventional PostgreSQL optimization and strict validation, which still needs to be confirmed.

In return, disciplined model releases and explicit migrations are required. An arbitrary field cannot be added to a production installation without control while guaranteeing unchanged performance.

## Implementation status

Model validation and assembly, and some application representations are implemented; the code contains mechanisms for constructing and describing the physical schema, the metadata catalog and a migration plan. The complete revised path for installation, writes, queries and historical reading has not yet been accepted. User interfaces, operational extensions, tabular forms and agent orchestration remain target capabilities. High-load potential must be confirmed through measurements that include mandatory checks and history retention.

Related documents: [[Model lifecycle|Data-model-lifecycle]], [[Physical materialization|Data-database-materialization]], [[Performance and agents|Data-performance-and-agents]], [[Search and queries|Data-search-and-queries]].
