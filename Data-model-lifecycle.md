# How the enterprise model changes

## What a product specialist needs to know

An ordinary designer, manufacturing engineer or planner does not work directly with the model's domain language. They describe a need: add an attribute, a new document type, a relationship, a reference dataset or a rule. Designated specialists prepare the model, and the user receives a validated object form, search, commands and constraints.

A model change is a managed product delivery within the enterprise, rather than an administrator editing a table on the fly.

The following describes the **target production process**. Model reading and validation, generation of derived application representations, semantic comparison of model versions, initial migration planning and a definition catalog are already implemented. Creation of domain tables is part of local work undergoing separate verification. The complete installer, assessment of the live database before a transition, production switchover and administrative user interface are not yet ready. Having a change plan does not mean it can already be executed safely at an enterprise.

The model describes more than engineering data. A gearbox design needs engineering revisions and immutable published states; the current assignment of a forklift to a trip may need only a managed operational record; weighing a shipment needs a new immutable fact. Revising the model defines these rules, while daily work creates and changes data in the form already installed. Saving a design draft, publishing its state and installing a new model are three different actions.

## Participants and responsibilities

### Domain product specialist

Describes the business need, terminology, examples, required values, data-entry rules and expected user scenarios. Responsible for meaning, without needing to know the database structure.

### Domain model architect

Determines whether the need calls for a new type, attribute, relationship, reference dataset, state or extension. Checks opportunities for reuse and avoids creating a second term for an existing meaning.

### Enterprise model administrator

Prepares the change in the domain language used to describe the model, assembles modules and manages local settings. Works with technical diagnostics, within the permitted language constructs.

### Data and migration owner

Determines how to populate a new required attribute for existing records, map old values and handle ambiguities.

### Operations specialist

Performs a trial installation, measures duration, locking and load, and prepares switchover, monitoring and recovery.

### Host application developer

Uses the published model and typed contracts for object forms, processes and integrations. Must not bypass the model by writing directly to storage.

### Ordinary user

Checks that the new capability makes sense in actual work: the field appears in the right group, search uses it, errors are understandable and old objects open correctly.

```mermaid
sequenceDiagram
    participant P as Product specialist
    participant M as Model administrator
    participant D as Data owner
    participant O as Operations
    participant U as Ordinary user

    P->>M: Provide the need and acceptance examples
    M->>D: Show the new model and its impact on data
    D-->>M: Confirm transformation and exceptions
    M->>O: Deliver the exact release package
    O->>O: Perform trial installation and checks
    O-->>U: Open the updated user interface
    U-->>P: Confirm the application scenario or report an issue
```

## The complete path from need to user interface

```mermaid
flowchart TD
    A["User need"] --> B["Clarify meaning and ownership"]
    B --> C["Choose the level: standard model, configuration or extension"]
    C --> D["Prepare a new model version"]
    D --> E["Validate terms, relationships, constraints and compatibility"]
    E --> F["Show impact on data, search, commands and integrations"]
    F --> G["Run a trial migration on a copy (planned)"]
    G --> H{"Result accepted?"}
    H -->|"No"| C
    H -->|"Yes"| I["Release the complete model package (planned)"]
    I --> J["Install and transform data (planned)"]
    J --> K["User receives the updated interface (planned)"]
    K --> L["Monitor the result and plan the next model version"]
```

The “planned” label means that release, migration, installation and user-interface updates have not yet been implemented as a complete workflow. The working model compiler provides the foundation for this path, but does not replace it.

## Step 1. Describe the need

A good requirement answers more than “which field should we add?” It also states:

- who enters its value;
- which objects it applies to;
- whether the value is shared by the object, belongs to an engineering revision or its content, a current operational record or an individual fact;
- whether it is required;
- who may change it;
- whether it participates in search, a structure, revision selection, a report or an integration;
- what happens to old data;
- which real examples and exceptions exist.

### Example

“Add a climatic design category” is insufficient. For an electric motor, it may belong to a particular revision and affect the eligibility of an alternative and the configuration of an order. For a housing size, it may be a shared classification property. These cases require different models.

## Step 2. Choose the extension level

### Standard closed model

Used for fundamental concepts on which system guarantees depend: a stable object, a typed relationship and a data-change contract. Enabling the engineering module adds an engineering revision, its published state, a change package and a snapshot. An enterprise cannot arbitrarily redefine the meaning of an enabled mechanism, but a domain-neutral transportation model need not enable the entire engineering set.

### Configurable part

Provides permitted lists, maturity levels, labels, rule profiles and other parameters within a predefined semantic framework.

### Enterprise extension

Used for a local attribute or additional domain type that should not immediately become part of the shared product. An extension has an owner, scope and constraints.

### New standard module

If a local need recurs, affects several areas and acquires stable semantics, it can become a versioned module of the shared model. This is a separate decision, not automatic promotion of every customer field.

## Step 3. Prepare a model version

The model administrator describes types, properties, relationships, units, constraints, indexes and initial reference datasets in the DSL, the domain-specific language for describing the enterprise model.

Stable internal identifiers allow a user-facing term to be renamed without losing history. The visible name may change from “Material grade” to “Material designation”, while data and integrations continue to refer to the same meaning.

A model version consists of modules. For example, the shared engineering foundation, a manufacturing engineering module, a pumping equipment module and a local enterprise extension are assembled into one consistent product.

## Step 4. Model validation and future database assessment

The implemented compiler validates the model description itself before installation:

- whether identifiers are duplicated or conflict;
- whether all referenced types and properties exist;
- whether inheritance and relationships are valid;
- whether units and ranges are consistent;
- whether modules are compatible;
- whether transitions and renames supported by the language are unambiguous.

Validating a description is not the same as assessing a production database. The existing comparison of model versions can identify an added or removed property or a changed constraint and prepare an initial transition plan. It does not prove that every live record satisfies the new rule. The future complete installation analysis must separately report, for example, “the property becomes required, but 18,420 existing parts have no value”, and show an agreed way to handle those records.

## Step 5. Impact analysis

**Target mechanism.** Before release, consequences should be shown across several layers. Complete automated analysis of the live database, user interfaces and integrations is not currently available.

### Data

Which records need values populated, transformation or exception handling? Which values fall outside the new list or range?

### Storage and performance

Which actual tables, columns, constraints and indexes will be created or changed? How much will storage volume and installation time increase?

### User interfaces

Which object forms, search forms, trees, reports and explanations need to display the new attribute? What happens to an old saved filter?

### Commands and integrations

Which operations need to supply the new value? Which external contracts need a new version and a compatibility period?

### Rules and agents

Does the attribute participate in revision selection, effectivity or agent decisions? Will the agent receive an exact description of the field, its units and permitted values?

## Step 6. Trial migration

**Target mechanism.** To accept the complete installation workflow, the new model must be installed on a controlled copy of real data. The process will measure:

- how many objects were transformed;
- which records could not be mapped;
- which constraints were violated;
- how long transformation and indexing take;
- which locks occur;
- whether key object forms, searches, structures and integrations work;
- whether the result matches the expected acceptance examples.

Ambiguous cases form a managed cleanup list with assigned owners. They are not replaced with arbitrary values to make completion statistics look better.

## Step 7. Review and release decision

**Target process of the host product.** The decision should be based on the complete package:

- the statement of need;
- the new model version;
- impact analysis;
- the transformation plan;
- trial migration results;
- user examples;
- load measurements;
- the installation and recovery plan;
- known limitations.

A change after review requires the affected parts to be checked again. A model release must refer to exact content, just as a domain change does.

## Step 8. Installation

**Target mechanism.** The operations workflow must:

1. Obtain the exact validated release package, rather than rebuild the model from whatever source files happen to be on the server.
2. Check the package against the initially installed model version, the actual storage state and a compatible application.
3. Prepare recovery, stop admitting new operations and wait for those already started to finish. Then repeat relevant checks: earlier results may have become stale.
4. Apply the accepted transformation plan and check existing data, constraints and the readability of retained history.
5. Record confirmed successful installation, and only then make this model version active.
6. Admit compatible applications. An old open session must not silently continue writing under the previous rules.

The first production profile is planned to use a controlled service shutdown during the transition. Updates without downtime remain a separate future direction: even adding a field cannot be declared safe in advance for every application and data volume. A complex type split, column removal or bulk population requires a separate maintenance window and rehearsal.

History distinguishes an installation attempt, a confirmed successful installation and the currently active model version. A failed attempt is not presented as an installed release; an earlier successful installation remains a historical fact after moving to the next one.

## Step 9. What the ordinary user receives

After the future complete release, the user should see a domain result, rather than the model language or a database table:

- a new field in a clearly named group on the object form;
- its unit and permitted values;
- search and filtering;
- a new required-value rule;
- a clear error for invalid input;
- use of the attribute in a structure, report or integration;
- value-change history in the correct form: working content, a published state, an operational record or an individual fact.

If the host application does not yet support the new attribute, the model release cannot be declared fully delivered to the user. The model and interface may be delivered separately in technical terms, but the product plan must show both parts.

## How a local enterprise attribute works

### Example. Internal coating code

One plant needs an “internal coating code” attribute for pump housings. This is not a common property of all products in Interlink.

1. The product specialist defines the coating reference dataset, required-value rules and its relationship to manufacturing engineering.
2. The architect chooses a local extension of the pump housing revision.
3. Analysis identifies 4,800 existing revisions without a value.
4. For current design work, values are loaded from manufacturing process sheets after verifying their provenance. If a value must become part of a new official housing state, it undergoes separate publication. Old published content is not supplemented retroactively: a later clarification is stored separately, or the archive continues to show an explicitly identified unknown value.
5. Trial migration checks the object form, search, report and transfer to the manufacturing execution system (MES).
6. After release, users receive the field, and agents receive a typed description rather than arbitrary text.

If several enterprises later use the same meaning, the extension can become a standard module through a separate migration that preserves data identity.

## Example 2. A new tooling type

A plant introduces interchangeable robot grippers as independent objects. Their design requires engineering revisions and exact published states; a manufactured gripper requires a physical instance; an inspection for wear requires a separate measurement result. All these data are related, but they do not have artificially identical lifecycles.

This is more than one additional field. The architect models the type, its revisions and its relationships to equipment and manufacturing operations. Impact analysis includes the object form, tooling tree, search by load capacity, maintenance and MES integration. A pilot runs on one line first, before the module is expanded.

## Example 3. A required accuracy grade

Accuracy grade becomes required for gears. The database contains historical revisions without a value.

The migration policy distinguishes:

- working content of active engineering revisions, for which the value must be populated before the next publication;
- earlier published states, which retain their original content and an explicitly identified historical unknown; a later clarification is not presented as knowledge available on the release date;
- new publications, which cannot be permitted without a value.

This preserves history while improving the quality of new data.

## Conflicting local modules

The current compiler stops mechanically detectable conflicts, such as an identical stable identifier with incompatible definitions. It cannot infer from names whether two different identifiers have the same meaning. “Motor climatic design category” and “Product placement category” cannot be merged without a human decision merely because both fields use the same list.

The future administrator interface should show module owners, areas of use and resolution options: reuse a shared term, retain independent concepts or develop a new shared construct.

## Rollback and subsequent correction

Simply shutting down the application does not undo a database transformation already performed. The recovery plan therefore depends on the type of change:

- before allowing new production writes, the designated earlier copy may be used if preservation of the necessary work has been confirmed and external effects reconciled;
- after production writes begin, a subsequent corrective migration is often required;
- destructive changes are preceded by a deprecation period and backup retention;
- published data history is not rewritten retroactively.

In the target complete process, the host product must retain the provenance, plan, actual result and verification measurements of every release. The current compilation manifest contains a narrower set of information and is not a complete installation record.

Keeping the number of the previous model version is insufficient for history. Its exact description and the rules for reading values, units and files must be retained, or a verified method of reading them after transformation must be provided. For example, an old pressure calculation must open with the units and rounding method under which it was approved. A convenient new representation may appear alongside it, but cannot replace the earlier evidence. If a transition makes required history unreadable, it is prohibited even with users stopped.

An update also does not turn previously approved work into an automatically authorized operation under the new model. An unfinished change package, import or agent task is checked for compatibility again. If significant content or the rules used to validate it have changed, a new decision by the responsible person is required.

## Why this approach was chosen

Interlink builds data-structure evolution around verifiable model delivery. In the target system, frequently used types are materialized as actual tables, and reading and modification use consistent application contracts. A model change is checked both as a schema transformation and for preservation of data meaning, permissions and mandatory user scenarios.

The benefit is not that changes become unconditionally instantaneous. They become explainable, reproducible and verifiable before affecting the production database.

## Implementation status

As of the book update on 6 September 2026, the model language and validation, generation of derived application representations, compilation manifest, semantic comparison of model versions, initial migration planner and definition catalog are implemented. Creation of domain tables is present in local work undergoing separate verification. These building blocks do not establish readiness for production installation. Transition execution, coordinated activation, application admission controls, complete impact analysis and the administrative user interface remain planned. This document defines that target delivery process.

Related documents: [[Model language|Data-model-language]], [[Materialization|Data-database-materialization]], [[Extensibility|Data-extensibility]], [[Installation and system operation|Data-model-runtime]], [[Migrating existing data|Data-migration-strategy]], [[The domain-independent foundation|Object-foundation]], [[Tabular data|Tabular-data]], [[Agent actions and traceability|Agents-and-traceability]].
