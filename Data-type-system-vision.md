# Why the type system is the product foundation

## More than a field catalog

The Interlink type system is more than an administrative catalog of record forms. It describes the enterprise's domain: which objects exist, which states they pass through, how they relate, which data belong to the object as a whole and which to a particular engineering revision, which constraints must hold, and how the structure can be extended.

This allows the same platform to provide a foundation for different products: PLM/PDM, requirements management, manufacturing process planning, order management, Alvatune and a future digital twin system. Each product adds its domain modules without creating a new, incompatible object core.

A model compiler, module assembly and application tool generation exist today, alongside tools under development for physical schema generation and transition planning. The complete installation, domain write and read path under the new architecture still needs to be completed and accepted. The user capabilities described below represent the intended way of working, rather than a list of delivered screens.

## The product proposition

Interlink brings together two values that have traditionally been in tension:

- **Metamodel flexibility**: the enterprise can develop its own vocabulary of objects, relationships and attributes.
- **Application rigor**: known types are checked in advance, and the database knows their physical structure and constraints.

The design needs to combine the ability to add new properties with predictable data storage and validation. Interlink provides for two coordinated development paths: the core domain structure is compiled into a typed schema, while infrequent additional properties are stored as managed extensions. A frequently used extension can be promoted into the core schema. This is a chosen tradeoff, not a claim that every other architecture is necessarily slower or less flexible.

```mermaid
flowchart TD
    A["Vendor base model"] --> D["Resulting enterprise model"]
    B["Enterprise settings<br/>within permitted boundaries"] --> D
    C["Domain modules<br/>PLM, requirements, processes"] --> D
    D --> E["Validated physical schema (target)"]
    D --> F["Shared vocabulary for people, applications and agents"]
    D --> G["Versioned evolution without hidden differences between environments"]
```

## What a type defines

A type answers several product questions at once:

- What is the entity called, and how should it be shown to the user?
- Does it use engineering revisions?
- Which attributes and relationships are permitted?
- Which values are required, unique or range-limited?
- Can enterprise settings be added at runtime?
- How are the data physically stored and indexed?
- Which commands and queries does an application module receive?
- How does a definition change translate into a database change?

Interlink brings data definitions together in one verifiable model. Application processes, approval and industry rules use it, but do not follow automatically from a list of fields: they need explicit rules and acceptance checks of their own.

### Not all data need engineering revisions

A gearbox design has a designation, engineering revision B, the published content of that revision and a working edit in the designer's workspace. Saving an edit does not release a new revision or change the content used by production. When publication is permitted, the system saves new immutable content; the earlier content remains the basis of packages already issued.

A warehouse address works differently: it can be changed with authorization and conflict checks, without releasing an engineering revision of the warehouse. A diameter measurement result is different again: it cannot be silently overwritten, and an error is corrected through a new linked record. For a historical decision involving the warehouse address, the exact value used is retained. This is an intentional preservation of decision evidence, rather than mandatory archiving of every keystroke.

This choice of record form makes it possible to use Interlink in logistics, quality management and other domains without artificial design procedures. See [[The shared object foundation|Object-foundation]].

## Why real tables do not reduce flexibility

At first glance, a dedicated table for each concrete type may seem like a return to a rigid schema. In practice, flexibility moves to a managed level:

1. A new type is added through a model declaration, rather than manual programming of the core.
2. The compiler creates coordinated physical and application artifacts.
3. A migration moves the existing database to the new version.
4. The enterprise retains permitted local settings.
5. Infrequent additional fields can appear in a typed extension without an immediate table rebuild.
6. If a field becomes widely used, a standard migration promotes it to a core column.

The system therefore remains extensible while changes become visible and deliberate.

## Value for different participants

### For the product specialist

Familiar constructs remain: objects, engineering revisions, relationships, product structures, reference attributes, lists, effectivity and configuration. What changes is how reliability is ensured: fewer rules reside only in core memory and local database settings.

### For the model administrator

A change has a version, an understandable difference, dependency checks and a predictable route between environments. Customer settings must not disappear during a vendor update.

### For the product developer

A known object is no longer a generic record whose properties must be looked up by string name. Incompatibilities are detected earlier, and queries are built from a consistent model.

### For operations

The database schema, indexes and constraints are known in advance. Differences between the release and the database are detected at deployment or startup. Hotspots can be measured and optimized without introducing a second authoritative storage path.

### For Alvatune agents

An agent receives the same type vocabulary as a person and an application. Its actions are tied to an exact type, model version and run provenance. This reduces the risk of two agents interpreting the same field differently or bypassing object constraints.

## Example 1. A gearbox family

An enterprise creates a base Product type and derives Gearbox, Shaft and Gear from it. A gearbox designation belongs to the persistent object, mass and material belong to the content of an engineering revision, and the product structure is stored as typed positions. Different content states can be published successively within revision B: an order issued earlier needs the exact state, not just the letter B.

Adding an accuracy grade property changes the gearbox model. In the target process, the responsible person releases the definition, checks the permitted values and checks the transition for existing data. Once installed, the model prevents an unrelated grade code from being saved. If a designer instead selects another already permitted grade for a particular gearbox, that is a change to domain data, rather than a new release of the enterprise model.

## Example 2. A document and its purpose

A drawing and a manufacturing instruction are different document types that inherit common details. The describes product relationship has attributes of its own: the document's purpose and scope of application.

This is more than an unqualified reference. The database knows the permitted types at both ends, and the user receives understandable forward and reverse descriptions of the relationship.

## Example 3. Equipment at different plants

One machine model is used at plants A and B with different local designations, responsible departments and maintenance standards. The machine model × plant combination has its own contextual data, with uniqueness enforced for that combination, rather than a collection of duplicate rows. Serialized machines and their asset numbers remain separate physical instances.

These contextual data can be extended with new production attributes without changing the machine model's identity. If a standard was the basis of a maintenance plan, the content of the standard that was used needs to be retained, rather than only today's relationship with the plant.

## Example 4. Extending a pump record

The service department adds an infrequently needed preservation condition field to selected pumps. Initially, it exists as a typed extension only on instances that need it. When the field starts being used for most pumps and in regular queries, the administrator promotes it into the core model and a separate column.

Its meaning to the user stays the same, while storage can be better suited to bulk filters and reports. The benefit is verified by measurement, rather than by the mere existence of a separate column.

## Principles brought together by the type system

- Domain depth: objects, engineering revisions and structure positions with their own identity and meaning.
- Explicit physical structure: known types materialize in typed tables.
- Verifiable delivery: the model description produces coordinated artifacts.
- Managed extensions: enterprise settings have declared boundaries.
- Controlled evolution: migrations are validated, applied according to a plan and recorded in a log.

These principles need to work together: one domain model defines the meaning of data, typed queries and commands. Tables or code generation alone do not prove that the user workflow is correct.

## Product acceptance criteria

1. A realistic enterprise model can be expressed without generic string-based workarounds.
2. A new domain type does not require a change to the Interlink core.
3. The same model semantics produce consistent tables, constraints, software contracts and a migration.
4. Enterprise settings survive a vendor update or produce an explicit conflict.
5. A widely used extension can be promoted to a core column without changing its domain semantics.
6. Users and agents receive the same definitions of types and relationships.

## Implementation status

The model language, its compiler, inheritance and module assembly have implementations. Application tool generation, physical schema generation and transition planning are already represented in the code under development. This does not demonstrate complete support for every described record form, an update to a production database or working application processes. New revision rules, neutral records, tabular datasets and runtime extensions must pass separate end-to-end checks; an advantage under load has not yet been established by comparative measurements.

## Related pages

- [[Domain capabilities of the type system|Data-type-system-capabilities]]
- [[Physical materialization|Data-database-materialization]]
- [[Extensibility|Data-extensibility]]
