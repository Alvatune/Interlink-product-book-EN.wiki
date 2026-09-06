# Enterprise settings and conflict resolution

## Why different configuration modes are needed

Enterprises must be able to evolve the model without repeatedly modifying the core. But using the same “Add field” button for every change leads either to rigidity or to an unmanaged collection of metadata.

Interlink's target architecture separates three modes by cost and responsibility. The model language, module composition, the initial model for delivered value lists and building blocks for comparing model versions are implemented. An operational settings catalog, storage of local changes, an administrative user interface and commands for runtime extensions are not yet available. The following describes the process the product should reach, rather than an administrative menu already available.

## Mode 1. Permitted configuration

Applies where the semantic framework is already defined. Examples include:

- adding a value to a corporate reference dataset;
- configuring a display name;
- defining a revision selection profile;
- configuring a permitted maturity level;
- configuring the scope of an already installed module within predefined limits.

In the future, a setting must be validated, linked to the exact installed model version and leave the fundamental storage type unchanged. The host product defines its scope, release and permissions.

Presentation settings, selecting permitted rule parameters and changing the executable rule itself are different actions. For example, choosing a predefined selection profile for a plant is possible within the installed framework. Introducing a compatibility calculation method unknown to the system cannot be achieved simply by entering new setting text: it requires a validated capability extension and its release. By contrast, rearranging fields on a personal screen usually belongs to host-application data and does not change the enterprise model.

## Mode 2. An additional typed attribute

In the target mode, an enterprise will be able to add an infrequently used local property within a permitted scope. Its name, type, unit, permitted values, owners and search availability will be defined.

Such an attribute must not be an arbitrary bag of text. The future workflow will know its type and validate commands, although bulk queries involving it may cost more than queries on a standard physical column. Storage and commands for runtime extensions are not yet implemented.

## Mode 3. A new model version

Required when there is a new domain type, relationship, mandatory constraint, frequently used field or a change affecting the physical schema and contracts.

In the target process, the model version will undergo a complete release, migration and installation. Model comparison, change planning and the definition catalog already have implementations; domain-table creation is local work undergoing separate verification. This is not yet a complete installation executor: it must establish evidence of data transformation, preservation of history and application conformity with the installed model.

The boundary follows the meaning of the change, not the presence of a button in the future interface. Adding an allowed “material — coating” pair to an already installed compatibility table changes domain data. Changing the rules for interpreting such a pair, its value type or its set of dimensions revises the model contract. Similarly, a new temperature measurement result does not require a new model version, whereas adding a “humidity” axis to a reference table requires checking the table's form and the treatment of old data. See [[Tabular data|Tabular-data]] and [[Compatibility matrices|Compatibility-matrices]].

## The model administrator's user interface

The following describes the target host-product interface, not a current Interlink screen.

```mermaid
flowchart TD
    A["Installed module catalog"] --> B["Active enterprise model"]
    B --> C["Permitted configuration scopes"]
    C --> D["Proposed change"]
    D --> E["Preliminary impact"]
    E --> F["Conflicts and missing data"]
    F --> G["Testing"]
    G --> H["Approval and promotion"]
    H --> I["Installed-state history"]
```

The administrator must see both local changes and their provenance: a standard delivery, an industry module, a corporate setting or a runtime extension.

## How an additional attribute is created

1. The user department describes its meaning and examples.
2. The administrator chooses a permitted type and the meaning of ownership: lasting object information, engineering-revision information, mutable working content, an ordinary operational record or an individual immutable fact.
3. Defines the value type, unit, required-value rules and reference dataset.
4. The definition undergoes the prescribed type and structural-conflict checks. The existing compiler provides a foundation for this validation; a complete workflow for accepting runtime extensions is not yet available.
5. The future installation analyzer will show the impact on existing data and search.
6. Testing is performed on a copy, including opening earlier published states. Saving a new value in working content must not itself publish that value for production use.
7. An authorized owner releases the setting.
8. The host application displays the attribute in its designated generic area or receives a separate form update.

## When a local attribute should be promoted

In the target workflow, the host product will be able to gather signs of demand:

- populated for a large share of objects;
- involved in frequent searches;
- needed by several modules or enterprises;
- affects selection, a structure or a mandatory constraint;
- requires a dedicated index;
- its meaning has stabilized.

The product owner will decide on promotion. A new model version is then released, and the future migration executor creates a standard field, transfers values and retires the old extension form after the prescribed compatibility period. There is no automatic promotion today.

## Conflict with a new delivery

### Matching names

A supplier adds a standard “Coating class” attribute, while the enterprise already has a local attribute with that name. The name alone does not prove identical meaning. The system shows definitions, types, units and uses.

Options:

- confirm matching semantics and migrate to the standard field;
- retain two concepts with distinct names;
- reject the delivery until it is revised;
- create an explicit transformation.

### Matching identity

Two modules use one stable identifier for different definitions. The build is blocked: automatic resolution is impossible.

### Incompatible constraint

The new model makes a field required or narrows a range, while local data do not conform. Installation shows the exact records and requires a migration decision.

### Interface conflict

A local form expects an old property that is being deprecated. The release package identifies the incompatible consumer and does not declare the upgrade fully ready without a transition plan.

## Initial reference datasets and local values

A standard module can already describe a basic value list: machine code, ordering, a localized label, at most one default value and an indication that configuration is permitted. The enterprise's actual ability to add local values, as well as ownership, scope, effective period, active status and replacement, belong to the future host-product settings catalog.

A module upgrade must not erase local values. If a new standard value duplicates a local one, mapping and preservation of references are required.

## Settings across several enterprises

In an installation serving multiple enterprises, the configuration scope must be explicit: the whole group, a legal entity, plant, project or another approved dimension. The user sees why a value is available at one site and unavailable at another.

Scope must not replace permissions. Domain applicability answers where a setting takes effect, while permissions answer who may see, select or change it. Both checks are mandatory; belonging to a plant does not automatically grant access to its restricted data. An inaccessible value must also not be presented as nonexistent and silently replaced with another.

## Target examples

The following examples illustrate the expected behavior of the future settings and extensions workflow.

### Example 1. Heat-treatment designations

A plant adds “low-temperature nitriding” to a configurable manufacturing reference dataset. A specialist first confirms that this is a new permitted entry in an existing dataset, rather than a change to the meaning of a closed list. The value is checked for duplication and receives a reference to a standard and a plant scope. After the authorized dataset release, the operation form and search offer the new option without creating a separate domain type. An earlier manufacturing publication continues to show the dataset and choice with which it was released.

### Example 2. Eddy-current inspection report

A local “eddy-current inspection report number” attribute is initially proposed for a part. Analysis reveals an important distinction: the requirement to perform this inspection belongs to the part's engineering definition, whereas the report itself belongs to a particular test of a lot or physical instance. One attribute on the revision would lose information about repeat tests. The model therefore links the part to separate reports, while retaining an infrequently used local report attribute as a typed extension.

When inspection expands across the whole product line, the attribute begins to participate in frequent searches and reports. The product team converts it to a standard field with verified transfer of values. Old reports remain independent facts: they are not recreated as new engineering revisions or merged merely because their numbers match.

### Example 3. Equipment digital passport module

An enterprise enables a module for physical instances, measurements and maintenance. This is a new domain with relationships and its own change rules, rather than a set of fields on the main part. An installed pump record may contain mutable operating information, a pressure measurement is an individual immutable fact, and the pump design has engineering revisions with published states. The module is installed as a validated dependency, and its subsequent development provides a foundation for a digital twin. The shared foundation does not require every measurement to pass through an engineering change package.

## Errors and recovery

Preparing a new official version of a setting does not change content already in use. Saving work and releasing it are distinct. At the same time, not every setting must have engineering revisions: an operational record may use a separate managed change mode, while an official reference-dataset edition retains exact published content. An erroneous value already included in retained historical evidence is not silently rewritten: a correction or explicit supplement is released under the contract for the relevant data.

When a conflict is detected before changes are applied, the production system may continue using the previous compatible model version. If installation has already partially changed storage, work remains stopped until recovery or completion of the transition is confirmed. Merely having the previous model version number is insufficient to declare the environment safe. A new delivery does not become partially active.

## Implementation status

Acceptance must demonstrate that matching names do not merge different meanings, an upgrade does not erase local values, a new setting does not rewrite old evidence, and promotion of an attribute leaves one consistent way to read its value. A separate negative example is required: an unsupported setting must be rejected before production work is opened, rather than saved as supposedly active.

The extensibility levels and their constraints are described as the target architecture. A complete corporate settings catalog, administrator interface, automated conflict analysis and extension promotion are not yet available. These capabilities must develop after the core model and migration workflow has been confirmed.

Related documents: [[Extensibility|Data-extensibility]], [[Model lifecycle|Data-model-lifecycle]], [[Release and installation|Data-release-and-installation]], [[Digital twins|Data-digital-twins]].
