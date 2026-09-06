# Extensibility and migration

## Flexibility with control

An enterprise needs to create its own types, attributes, forms and rules. Interlink must support this configuration by separating changes according to their scope, authority and consequences.

### Core model

Defines stable domain concepts, key relationships and constraints. It changes through a new model version, validation, release and installation. A model version is not an engineering revision of a product: the former determines which data and actions are permitted; the latter belongs to a particular domain object.

### Enterprise configuration

The model provider defines the permitted boundaries in advance. The enterprise can change values, add allowed elements or configure views without rewriting the sealed meaning of the core.

### Runtime extension

In the target mode, an occasional additional attribute can be created for a particular extensible type. Its value remains typed and cannot accidentally appear on any arbitrary object. Such an attribute does not promise the same indexing and validation capabilities as a regular field. When it becomes widespread, mandatory or critical to selection, it is promoted into the core model through a separate verified transition.

None of these levels means unrestricted changes to the production structure on the fly. A future form editor must produce a verifiable description and follow the common release process, rather than create a second independent model source.

## Delivering the model across environments

Configuration must not exist solely inside the working database. Each deployment needs an exact inventory:

- core model version;
- set of domain modules;
- permitted enterprise settings;
- initial data;
- history of applied transitions;
- report of deviations from the expected state.

This allows test and production environments to be compared by a verifiable inventory rather than an administrator's recollection.

The exact package that passed testing is delivered to production. Successful description validation, an installation attempt and a confirmed active installation are distinct. After an upgrade, an old application does not continue operating merely because the visible field names match. Its rules must be confirmed to match the actually installed model.

## Why migrating existing data means transferring meaning

Historical tables in the source system reflect storage arrangements but do not fully explain user meaning. A rule may reside in metadata, a form, an extension or established practice.

Migration therefore starts with an inventory:

1. Source system version, modules and enterprise configuration.
2. Actual types, attributes, relationships and reference data.
3. Lifecycles, permissions, forms and rules.
4. Software extensions and integrations.
5. Data volumes and quality.
6. Mandatory user scenarios.

## Drafting the new model

Source system metadata can help create a draft Interlink model, but does not automatically become the new source of truth. A product specialist checks:

- whether the stable object, engineering revision, working content and immutable published state have been distinguished correctly;
- which relationships are structure positions;
- whether an attribute belongs to the object, revision, its content or a relationship;
- which data are ordinary operational records or immutable facts that do not require engineering revisions;
- what is actually used;
- which historical constructs need a more explicit mechanism.

Reference tables, multidimensional dependencies, approved replacements and compatibility rules are considered separately. They cannot be reduced to attachments or arbitrary text attributes if users must quickly find a cell, validate a set or explain an earlier decision.

## Stable mappings

Every migrated object retains a provable mapping between the source and new entity. An existing global source system identifier may be accepted where it actually identifies a stable domain entity, does not conflict and meets the new model's rules.

The mapping table is needed for repeated runs, integration checks and discrepancy analysis.

Published history requires more than a mapping of numbers. It needs exact content, files and rules for reading values, units, tables and selection conditions. If the source system did not retain a particular historical state, migration records the limits of what can be proven; it does not create a plausible reconstruction and present it as a reliable snapshot of the past.

## Quarantine instead of guessing

If a record cannot be interpreted unambiguously, migration does not invent a value. It places the case in quarantine with a clear reason:

- duplicate designations;
- contradictory identifiers;
- a missing mandatory revision;
- a dangling relationship;
- a damaged file;
- an unknown unit of measure;
- a discrepancy between two storage paths.

The responsible specialist decides whether to correct the data, transform it under an approved rule or retain a known exception.

## Proving equivalence

Row counts are only the first check. Acceptance compares:

- object and revision history;
- structure and where-used results;
- selected revisions under the same conditions;
- documents and exact files;
- permissions and visibility;
- orders and published snapshots;
- hard bindings, persistent revision preferences, approved replacements and compatibility under the particular installation's conditions;
- reference tables, multidimensional data and lookup results;
- required reports;
- behavior on error.

## Cutover

At every stage, a dataset has one source of writes. Parallel reading and comparison may be allowed for a period, but independent writes to both systems create discrepancies that are hard to resolve.

Transfer, reconciliation and recovery are rehearsed repeatedly before cutover. The decision to enable writes in Interlink follows criteria agreed in advance.

Final reconciliation must account for the source system's latest changes: either stop the relevant writes at an agreed boundary, or apply a previously verified incremental transfer procedure and then close the old write path. If users have already started creating data in Interlink, simply restoring an earlier source system copy can lose their work. The recovery plan must account for these new actions and external effects.

## Three practical examples

### An additional pump housing characteristic

A plant needs an “internal coating code.” First, it determines whether the code describes the housing design, a particular published state or the actual coating on a manufactured instance. Only then does it choose where to store it. A working value can be prepared separately; production use requires the prescribed release. An old order does not receive the new code retrospectively.

### A gearbox archive with differing structures

In the source system, two orders for the same gearbox use different states of the bearing assembly. Transferring the gearbox's revision number and its present-day structure is insufficient. The team records the conditions for each order, checks exact nested states and files, and then compares results. If the original system cannot prove one of the old structures, that case remains an explicit exception for the data owner to decide.

### A digital record for an operating pump

After migrating the design, the enterprise adds maintenance. A vibration measurement becomes a separate fact, the current installation location a managed operational record, and the design an engineering definition. All are linked to the same pump instance. The system can therefore develop beyond traditional PLM without turning every measurement into a new engineering revision. The retained dataset an agent used to decide on a repair remains separate, verifiable evidence.

## Implementation status and limits of the commitment

The model language, validation, derived application views, model version comparison, initial migration planning and definition catalog already have implementations. Full installation, safe cutover, runtime extensions and production migration of existing data still require development and acceptance. The procedures described are a target plan. It preserves mandatory user outcomes, but their completeness is demonstrated through specific enterprise scenarios and data, not through similar names.

Detailed questions: [[Configuration, migration and operations|Questions-migration]]. Extended scenarios and the validation program are collected in [[the type system and data guide|Data-guide]], [[model release and installation|Data-release-and-installation]], [[the shared object foundation|Object-foundation]], [[tabular data|Tabular-data]] and [[agent actions and traceability|Agents-and-traceability]].
