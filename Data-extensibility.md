# Extensibility, enterprise configuration and model evolution

## Flexibility without turning each installation into a separate product

A PLM system must accommodate the enterprise's particular needs. But if any definition can be freely changed directly in the live database, every implementation gradually becomes a unique product that is difficult to upgrade.

Interlink's target architecture separates changes into three speeds. The language, namespaces and module composition are implemented today; the code also contains foundations for the physical schema, metadata catalog and migration planning. However, a complete operational workflow for local settings, their reconciliation, export and promotion to standard fields is not yet available. A definition catalog alone does not give an administrator a safe configurator for a working enterprise.

```mermaid
flowchart TD
    A["Base model protected<br/>from arbitrary edits"] --> D["Resulting enterprise model"]
    B["Permitted settings<br/>labels, lists, stages (planned)"] --> D
    C["Typed extensions<br/>during operation (planned)"] --> D
    C --> E["Export the change (planned)"]
    E --> F["New validated model version"]
    F --> G["Promote the extension to a column (planned)"]
    G --> D
```

## Level 1. Closed model

Types, key relationships, attribute scopes, physical storage and core constraints are closed to arbitrary changes by default. They evolve through a new model version, review and a managed upgrade. The model description language itself does not necessarily change version: adding an ordinary enterprise type uses a language capability already supported.

This is not restriction for its own sake. Changing a relationship endpoint or the scope of a revision attribute can change the meaning of millions of rows. It must be controlled as carefully as releasing a new application version.

## Level 2. Configurable elements

The supplier may explicitly permit the enterprise to change:

- labels and translations;
- icons;
- value-list entries;
- default values;
- stages within fixed maturity zones;
- other explicitly declared dimensions.

In the future, upgrades must use three-way reconciliation: the previous delivery, new delivery and local change are compared. Untouched content is updated, local edits are retained, and competing changes become explicit conflicts. This is permitted only within a configuration scope opened in advance. A local decision cannot override a mandatory delivery constraint without specific authority. This operational mechanism is not yet fully implemented.

## Level 3. Runtime extensions

In the target workflow, an administrator will be able to create a new typed definition for types authorized in advance, without immediately changing the table. For example, an enterprise may add a “heat-treatment area code” or “preservation category”.

An extension retains:

- a stable name in the enterprise namespace;
- a logical type;
- a permitted list or range;
- its scope of application;
- its author and time;
- filtering and indexing capability;
- the ability to export it back into the model.

An arbitrary key–value pair cannot simply be created. This prevents undocumented fields with different meanings. A permitted additional field also does not automatically receive the same search speed and physical reference checks as a standard field. In some cases, a controlled write operation performs validation; this difference must be considered when choosing storage.

## Promoting a heavily used extension

If an extension becomes an important part of the product, its owner will be able to move it into the base model. In the target process, a new model version is released, and the upgrade executor transfers values to standard storage, enables constraints and switches the primary reading path. The decision is not made automatically based on usage frequency: meaning, data quality and consequences for applications are checked first.

For example, two different interpretations of “climatic design category” discovered during transfer cannot be mechanically merged into one code. The responsible person clarifies the mapping, resolves ambiguous records and checks search. Old exact results continue to be read under their retained contract. After switchover, there must not be two equally authoritative sources of the current value.

The attribute's meaning and the mapping between old and new data must be preserved. Whether promotion retains the local definition's internal identifier or creates a new standard definition with an explicit mapping still requires a separate decision. This should not be confused with an ordinary rename of an existing type.

This preserves both the speed of an initial implementation and the ability to optimize a mature scenario.

## Modules as units of organizational development

Separate domains are delivered as modules: design engineering, manufacturing engineering, requirements, orders, quality and the digital twin. A module has a release, dependencies and its own definition scope. It can add ordinary records and immutable facts, as well as engineering object types.

Benefits:

- teams can develop domains independently;
- the host product records the exact validated product composition;
- identical local names in different modules do not necessarily conflict;
- upgrading one module becomes a visible new version of the composed model;
- Alvatune can add its own long-lived types without changing the Interlink core.

## Comparing approaches

| Approach | Strength | What must be controlled | Interlink's approach |
|---|---|---|---|
| A rich enterprise configurator familiar to enterprise specialists | Quickly represents local concepts and rules | Dependencies, transfer between environments and reproducibility | A delivered model and explicitly permitted enterprise changes |
| Configuration during operation | Quickly adds infrequent data | Value meaning, permissions, search quality and upgrade cost | Typed extensions within predefined limits |
| Managed industry packages | Repeatable product composition | Module compatibility and preservation of local changes | Exact releases, trial upgrades and explicit conflicts |
| Enterprise-owned definition scopes | Independent extension development | Concept collisions and ownership | Stable definitions with known owners and dependencies |

The table compares architectural techniques rather than ranking products. Different PLM systems combine them differently; having a configurator does not itself imply the absence of managed delivery. Interlink must demonstrate the usability and upgradeability of its chosen combination in real scenarios.

## New tables also evolve the model

The planned user-facing reference-data editor must not create arbitrary structures that bypass model validation. If an enterprise changes a table's form — adds a “cooling type” axis, changes units or changes a map result from an object to exact content — old data and consumers must be analyzed.

Entering another row into an already installed form is usually work with data, rather than the release of a new type. The saving method follows the purpose: an engineering reference dataset may use a working copy and publication; an operational reference dataset changes through a controlled write; a laboratory measurement result is added as a new fact. An ordinary save need not create an exact archive of every keystroke.

When a table is used as a calculation or release basis, the necessary exact content is retained separately. Changing an axis or adding a value does not retroactively expand the old edition. See [[Tabular data|Tabular-data]].

## Target examples

All examples below show the expected behavior of an operational workflow that is not yet complete. The domain owner defines the meaning of the change, the administrator prepares a permitted setting, and installation of the delivered model undergoes a separate compatibility check.

### Example 1. A new material status

An enterprise adds “Approved for repair only” to a configurable list. A label alone is insufficient: the permitted operations and the status's relationship to the overall eligibility scale must be defined. The supplier later adds “Prohibited for new orders”. Compatible independent values are retained; if both sides change one underlying meaning differently, the system shows a conflict. Old release decisions are not recalculated merely because a new list entry appears.

### Example 2. Climatic design category field

In the first implementation, the field is added as a typed extension for pumps. A year later, it participates in the configuration of most orders. The field is included in a domain module, transferred to a column and indexed, while user forms continue to show the same attribute.

### Example 3. Machine maintenance module

A service team delivers a module with “Maintenance schedule” and “Service event” types. The module depends on the base equipment type but has its own version. An upgrade of the PLM foundation checks compatibility in advance.

### Example 4. Localized operation names

The supplier corrects the English translation, while the enterprise adds Polish and changes the Russian label. Within the permitted scope, translations are reconciled separately: non-overlapping changes are retained, while two edits to the same label become an explicit conflict. A previously signed manufacturing document must retain its original presentation. A modern translation does not rewrite its evidentiary history.

## The cost of manageability

A closed structure cannot be changed instantly in the live database. A release and migration are required. This is slower than an unrestricted configurator, but provides repeatability across development, testing and operations. The third level accommodates urgent local fields.

## Acceptance criteria for the target mechanism

1. A closed invariant cannot be changed through an administrative form.
2. A permitted setting survives a supplier upgrade.
3. A supplier–enterprise conflict has an exact report.
4. An extension has a type and domain before its first value appears.
5. An extension can be exported as a patch and moved into the base model.
6. After promotion, there is one canonical reading path.
7. Module composition and versions are reproducible in a clean environment.

## Implementation status

Ownership levels and modular organization are accepted; module composition and namespaces are implemented. The metadata catalog, physical schema and migration planning already have building blocks. However, reconciliation of operational settings with the live database, export, extension promotion, safe installation and the final configurator have not yet been accepted as one working process.

## Related documents

- [[DSL and modules|Data-model-language]]
- [[Database materialization|Data-database-materialization]]
- [[Migration execution|Data-migration-execution]]
