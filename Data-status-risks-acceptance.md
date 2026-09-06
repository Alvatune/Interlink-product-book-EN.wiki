# Status, risks and the validation program

## Why design intent must be distinguished from a finished capability

The Interlink architecture already describes the future data system in considerable detail, but its parts are at different stages. Product decisions need to distinguish the main status labels:

- **implemented**: the capability is present in the current main version and is checked automatically;
- **under development in working code**: an implementation exists in ongoing work, but must not be presented as an accepted release;
- **established by contract**: the behavior has been accepted in the architecture, but the complete working path is not yet finished;
- **planned**: the direction and implementation stage have been defined;
- **open question**: the decision needs experience, measurements or a product choice.

This distinction strengthens the product's case: specialists see a clear path from an already working core to production use, rather than an unsupported promise.

These are not sequential stages that every capability must pass through. They are independent labels for reading tables and documents:

```mermaid
flowchart TB
    K["Capability status label"] --> A["Implemented<br/>present in the main version and checked"]
    K --> B["Established by contract<br/>meaning accepted, full path unfinished"]
    K --> C["Planned<br/>direction defined"]
    K --> D["Open question<br/>data, measurements or a choice needed"]
    K --> E["Working implementation<br/>not yet an accepted release"]
```

## Maturity map

This documentation snapshot is dated 6 September 2026. Individual verified components do not mean that the user scenario, production database upgrade or transition to new revision rules is complete.

| Capability | Current status | What is still required |
|---|---|---|
| Parsing and validating the model-definition language | Implemented in the main code | Extend validation as new constructs are introduced |
| Combining modules and calculating an immutable model fingerprint | Implemented in the main code | Validate against a complete production package |
| Typed application tools and their generation | Implementation is evolving; generation is available through the command line | Realign dependent tools with the new revision model and demonstrate the complete domain workflow |
| Creating real tables for core types and relationships | Present in current unfinished work on the physical schema | Complete acceptance, the new revision projection and alignment with installation |
| Creating constraints and core indexes | Part of the evolving physical schema and its checks | Validate new ownership and integrity rules, then measure the workload |
| Planning transitions between models | Model comparison and plan construction are implemented | Extend the plan to complete safe application and the new architectural contracts |
| Applying changes to a live database | The complete production installer and recovery are not yet finished | Repeatable installation, a journal, conformance checks, safe rejection and recovery |
| Commands to create and change domain objects | A target capability; the write mechanism does not yet exist | One path for checks, the host product's authority rules and audit |
| Executing typed queries | Result-shape contracts are evolving; there is no PostgreSQL query executor yet | A query builder and executor, measurements and user-facing search |
| Managed enterprise configuration | The architectural contract is accepted | A catalog of installed settings and three-way upgrades |
| Typed runtime extensions | The architectural contract is accepted | Storage, validation, search and promotion of widely used attributes into standard fields |
| Engineering revision, published content and working content | The new architecture is accepted; existing components need coordinated reworking | Separate addressing, concurrent work, publication and historical reading |
| Mutable records and immutable facts without mandatory engineering revisions | The domain-neutral foundation contract is accepted | End-to-end examples covering logistics, measurements and exact retention of supporting evidence |
| Indexed tables, complete grids and coordinate maps | Separate contracts and work stages are accepted | Checks of keys, scopes, completeness, historical editions, search and import |
| Approved replacements and compatibility | Domain contracts on top of the shared model are accepted | Contextual selection, set replacements, final content validation and validation of the agreed scenarios |
| Migrating source-system metadata and data | The strategy is described | Extraction tools, a draft model, trial runs and reconciliation |
| Operation under heavy agent workloads | Architectural mechanisms are planned | A load-test environment, query profiles and validation of limits |
| Digital twin of physical instances | The direction is accepted; early checks of facts, instances and the two time dimensions are included in the architecture plan | Executable domain modules, actual configurations and subsequent signal integration |

## Which claims are already supported

### What can be stated now

- Interlink builds the system around domain types and relationships with optional PLM rules, rather than a single universal attribute store.
- Model types are intended to be materialized into real PostgreSQL tables with suitable constraints and indexes.
- A model change is treated as a managed migration, rather than a hidden metadata edit.
- The architecture provides for different rates of evolution: the released model, enterprise configuration and typed operational extensions.
- Users, integrations and agents must use common rules for reading, changing data, permissions and audit.
- The chosen digital-twin direction progresses from the design model to physical units, lots and facts with retained history.

### What can be stated as an expected benefit

Domain-specific tables, targeted indexes and predictable queries are expected to reduce the overhead of universal storage. The Interlink architecture is therefore designed for intensive reading, structure traversal and parallel agent actions. Measurements still need to confirm the supported scale and stability under load.

Until measurements are complete, it is not possible to promise a particular number of simultaneous agents, a fixed advantage across all queries or guaranteed acceleration of every source-system database. Results depend on structure size, attribute distributions, hardware, PostgreSQL configuration, access-control characteristics and the operation profile.

### What cannot yet be declared ready

- automatic migration of an arbitrary source-system database without assessment;
- continuous changes to a production database's structure without a planned maintenance window;
- a finished digital twin covering the complete lifecycle;
- demonstrated performance at every target scale;
- automatic, conflict-free upgrades of any user configuration.

## Main risks and how they are managed

| Risk | How it would appear | How it is reduced |
|---|---|---|
| The domain model fixes incorrect type boundaries too early | Frequent, costly table changes | A pilot implementation, analysis of real enterprise data, stable identifiers and disciplined changes |
| Flexibility reverts to an uncontrolled universal container | Difficult search and unpredictable data quality | Extensions are scoped to a specific type, validated and promoted to standard fields as their use grows |
| Migration loses hidden semantics in the source data | Data that is formally complete but interpreted incorrectly | An inventory of forms, handlers and practices; product-specialist involvement; reference mechanical-engineering scenarios |
| Two systems change the same dataset at the same time | Diverging content versions and structures | One authoritative write source at each stage, a fixed cutover window and a repeatable fallback plan |
| Agents bypass checks for speed | An error spreads widely | A shared command boundary, the acting principal's context, linked operations and immutable audit |
| Large-scale structure traversal overloads the database | Increasing response time and memory use | Indexes on relationship directions, streaming results, snapshots, caching and measurements at target volumes |
| The digital twin turns PLM into a telemetry store | Uncontrolled growth and competing workloads | Signals and engineering context in Interlink, with high-frequency time series in a specialized external store |

## Load-validation program

### Test scales

The plan includes several data-volume tiers so that the result does not depend on a small demonstration dataset:

- tens of thousands, hundreds of thousands and millions of domain objects;
- hundreds of thousands, millions and tens of millions of structure positions;
- shallow and deep structures, including depths of up to one hundred levels;
- one million physical units and up to ten million facts with retained history for the future physical-instance twin.

### Operations to measure

- opening a record and retrieving its current content;
- selecting revisions by status, date and pinned choice;
- expanding a structure through several levels;
- where-used queries;
- large-scale constraint checks by agents;
- writing concurrent changes with conflict control;
- reading an order snapshot or an agent's context;
- reconstructing the actual configuration as of a date.

For each operation, the measurements record typical and slow response times, memory use, the execution plan, the number of affected rows and behavior as concurrency increases. System-generated structure queries are compared with manually prepared queries returning the same result under the same selection and access rules. The pilot-validation plan sets a target of no more than 1.5 times the execution time for the agreed structure scenarios. This is a criterion for the Interlink executor, not a promise to speed up any system.

## Validation program for migrating existing data

Successful migration is not defined solely by matching row counts. Acceptance includes:

1. Completeness of types, content versions, relationships, values and reference datasets.
2. Preservation of stable mappings between source and target entities.
3. Matching reference structures and where-used results.
4. Reproducibility of an issued configuration as of a selected date.
5. Validation of the enterprise's additional attributes.
6. Individual investigation of every quarantined record.
7. A repeat trial migration with the same result.
8. A verified return to the source system before final cutover.

## Product questions that still need to be resolved

### Scope of the first production release

The mandatory set of types and operations for the first enterprise must be defined: which kinds of products, documents, relationships, reference datasets and lifecycle states are included in the release, and which remain extensions.

### Permitted database-change window

Some changes to large tables cannot safely happen instantly. An agreed product operating mode is needed: a scheduled window, staged data population, temporary compatibility between application versions and fallback rules.

### Enterprise extension policy

The policy must establish who may create an additional attribute, who approves its promotion into the standard model, which attributes may be searched and indexed, and how conflicts are resolved when a package is upgraded.

### Agent workload profile

A reproducible load test needs a forecast of agent use in Alvatune: the number of active agents, read and change frequencies, typical structure depth, context-snapshot size and the proportion of concurrent operations on the same object.

### Digital-twin boundary

The first commercially useful workflow must be clarified: build-to-order manufacturing, warranty service, replacement management, lot traceability or diagnostics. The architecture supports the overall direction, but the first release must deliver a bounded and measurable result.

## Conditions for making a production-readiness claim

Interlink can be positioned as a validated foundation for heavy workloads once all the following conditions are met:

- a complete vertical slice works on a real PostgreSQL database;
- the schema is generated from the domain model without manual corrections;
- the transition and its planned recovery method succeed repeatably: this may mean returning to a verified copy or making a controlled forward correction, rather than necessarily a reverse migration;
- a reference set of existing data has been migrated with demonstrated preservation of meaning;
- the target structure and effectivity scenarios handle the agreed volume;
- agent workloads do not bypass checks or audit;
- measurement results are published with the test-environment configuration and limitations.

Until then, the accurate statement is: **Interlink is designed to reduce specific storage costs and operate under heavy concurrent workloads. Supported volumes, response times and limits of applicability still need to be confirmed through measurements.**

## What is checked before the new architecture is fixed

New domains cannot be postponed entirely until an industry product exists; otherwise, restrictive assumptions may already have become embedded in the core. Small checks must therefore demonstrate in advance that a warehouse address can change without an engineering revision, that a measurement record is corrected through a separate fact and that a table of one million numbers does not create one million objects with engineering revisions.

For reference data, grid completeness and whether mandatory values are known are checked separately. For maps, the checks cover coordinate stability, explicitly defined absence semantics and the exact edition of the supporting data. Compatibility checks cover the entire required combination, not just successful pairs; set replacement checks cover the whole set, not a partially applied substitution.

For an order and an agent, the checks establish that the earlier basis actually used is preserved after new rules appear, and that a new action is rejected if the current authorization has been lost. There is no contradiction: reproducing the past and being allowed to act today answer different questions.

## Related documents

- [[Physical database structure|Data-database-materialization]]
- [[Performance and agent workloads|Data-performance-and-agents]]
- [[Executing and validating migration|Data-migration-execution]]
- [[End-to-end mechanical-engineering examples|Data-engineering-examples]]
