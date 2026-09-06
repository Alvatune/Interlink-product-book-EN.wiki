# The domain-specific model language

## Why a separate language is needed

In a configurable PLM system, the model's meaning may be distributed across a configuration tool, definition catalogs, installation packages, forms and software extensions. Interlink uses a specialized domain-specific model language, or DSL: a textual description of types, relationships and constraints. It supports engineering data without requiring an engineering revision for a warehouse, shipment or measurement result.

Its purpose is not to make a product specialist write programs. It provides one unambiguous form that can be:

- reviewed before release;
- compared between versions;
- applied consistently in different environments;
- checked for contradictions;
- turned into storage structures and application contracts;
- used to construct a migration plan.

## What the model describes

- domain types and their purposes;
- the way data changes: engineering work with revisions, updates to an operational record or the addition of an immutable fact;
- inheritance of shared attributes;
- attributes, units and required values;
- independent relationships and permitted endpoints;
- structure positions;
- reference datasets and maturity scales;
- composite and multivalued values;
- permitted areas of enterprise configuration;
- initial system and reference data;
- dependencies between modules.

## What is checked in advance

Before deployment, the system can detect:

- a duplicate stable identifier;
- an unknown parent type;
- an invalid reference;
- contradictory inheritance;
- a collision of physical names;
- a missing module dependency;
- an attempt to change a sealed area;
- an unsupported storage method.

An early rejection costs less than an error after production data has been loaded.

## Stable identifiers

A concept retains its stable identifier when it is renamed. This makes it possible to distinguish a simple name change from deleting an old definition and creating a new one.

For example, “Electrical cabinet” can be renamed to “Control cabinet” without losing its relationship to existing data and settings. A change of meaning that is incompatible with the old type requires a new definition and an explicit migration.

## Domain-model modules

A large model is assembled from versioned modules:

- basic engineering concepts;
- documents;
- requirements;
- manufacturing engineering;
- orders;
- service;
- an industry package;
- an enterprise extension.

A module declares its dependencies and owns its stable identifiers. An installation receives an exact set of modules, rather than an undefined “latest compatible” state.

## Changing the model

A new version is compared with the old one in terms of domain meaning:

- a type has been added;
- an attribute has been renamed;
- a field has become mandatory;
- an allowed range has changed;
- the set of relationship targets has expanded;
- an extension is being promoted to a standard field.

The current tools compare known definitions and check explicitly described transitions and renames. They do not independently decide that two different terms have the same meaning: a person confirms that. Code for constructing the physical schema and planning its changes already exists. Safe application of a complete transition to a production database, application validation and recovery from failures still need to be completed.

Definitions are first assembled into an exact release and then go through a verified installation. Matching database fields do not prove compatibility: a new release may change unit or rounding rules without changing the set of fields. An application is allowed to operate only when its compatibility with the installed release has been confirmed. The internal catalog and physical tables do not themselves become an independent source of domain meaning.

## What has been added for tables and different domains

The plan now includes independent descriptions of a row-based reference dataset, a complete multidimensional grid and a sparse coordinate map. These require not just fields to be fixed, but also axis types, the set of allowed values, the meaning of an empty result, the change method and the rules for exact historical reading.

For example, a list of standard screws need not contain every combination of diameter and length. A table of results from a defined test program, however, may require a cell for every material and every temperature. These are different promises to the user, even though both screens look like tables. The new definitions still need to be implemented; an existing combination of objects does not prove that all these forms are ready. See [[Tabular data|Tabular-data]].

## Three examples of working with the model

### A new pump-pressure attribute

The owner of the pump catalog asks to add test pressure separately from operating pressure. They define its meaning, units, required status and reference examples. The person responsible for the model checks the existing attributes: renaming operating pressure would be a mistake. A new field, population rules for mutable data and checks on consumers are then prepared. Earlier published content is not supplemented retrospectively: it retains its previous reading contract, and a new official value appears through a separate change. The user receives the new field only after a coordinated update.

### Renaming the control cabinet

The enterprise replaces the name “Electrical cabinet” with “Control cabinet”. If the type's meaning is unchanged, its stable definition is preserved and existing records do not become new objects. A previously signed document must retain its original presentation; the current name may be shown alongside it without rewriting the historical result.

### Restructuring a table of machining parameters

A manufacturing reference dataset originally depended on material and tool diameter. Later, the enterprise adds the cooling method. This is more than entering another row: it changes how machining parameters are selected. Before release, the team determines what each earlier value means for every new branch, which data needs further work and which old calculations continue to read the earlier dataset edition. Until ambiguities are resolved, the update cannot be declared ready.

## What the language deliberately does not do

This is not a language for arbitrary programs, interfaces or hidden handlers. Complex route calculations, geometry checks or supplier selection belong to a domain module. The model describes inputs, results, versions and constraints without trying to replace every application algorithm.

## Benefits for the product specialist

A product specialist can review the model through clear reports and views showing:

- which concepts are included in the release;
- what changed between releases;
- which settings the enterprise may configure;
- which data requires transformation;
- which domain requirement a new element satisfies;
- which example demonstrates its correctness.

An ordinary engineer does not edit the model language. In the target workflow of the host product, a requirement will pass through the domain owner, model architect, trial migration, review and a managed release. The user will then receive the updated record form, search, checks and integrations. The full pipeline has not yet been implemented; its intended workflow is explained in detail in [[How the enterprise model changes|Data-model-lifecycle]].

The contents of an exact release package and the installation steps are described in [[Model release package, installation and upgrade|Data-release-and-installation]].

## Implementation status

As documented on 6 September 2026, model parsing and validation, module assembly and some application views are implemented. The code also includes physical-schema construction and change planning. The new architecture still needs to be carried through safe installation, complete commands, queries and historical reading. The administration interface, new tabular forms and the entire user workflow have not yet been accepted as a finished product.

Related pages: [[The model language in detail|Data-model-language]], [[The object and data system|Object-model-and-data]], [[The object foundation|Object-foundation]] and [[Extensibility and migration|Extensibility-and-migration]].
