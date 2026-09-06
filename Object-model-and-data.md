# The object and data system

## Types as the enterprise's language

Interlink must be able to describe real domain concepts rather than abstract records: a product, document, requirement, manufacturing operation, material, order, structure position, correspondence relationship and physical instance.

For each type, the model defines:

- whether engineering revisions are needed, a controlled mutable record is sufficient or an immutable fact is required;
- which attributes are mandatory;
- which values are allowed;
- which types it may be related to;
- who owns the relationship;
- which constraints the system must guarantee;
- where the enterprise may add its own attributes.

## The richness of the domain model

The target type system includes:

- objects with and without engineering revisions;
- inheritance of shared properties;
- independent typed relationships;
- structure positions with their own data;
- reference datasets and ordered scales;
- references to other domain objects;
- multivalued attributes with ordering and uniqueness;
- contextual data, such as the properties of a material at a particular plant;
- measured quantities with units;
- calculated values with known provenance;
- managed initial data and local extensions.

## Types are materialized into real storage structures

In the target physical model, a known domain type receives its own typed structures in PostgreSQL. Tools for constructing such a schema are already present in the code under development. Their existence does not yet mean a finished user-facing product or complete materialization of all revision rules and domain mechanisms.

For an engineering type, the target model distinguishes the stable object, engineering revision, immutable published content and working content. An operational record or fact receives its own appropriate storage form without requiring an engineering revision. A structure position or another significant relationship has its own data. Multivalued attributes use typed storage and belong to a specific owner.

Shared registries are needed to locate objects and verify reference ownership. They do not turn a gearbox's mass, a warehouse's address and a measurement result into rows of a shared “attribute name–value” table. Domain values remain in the structures of their own types.

```mermaid
flowchart TD
    A["Domain type"] --> B{"How does the data change?"}
    B -->|"Engineering work"| C["Object, revision,<br/>published and working content"]
    B -->|"Operational information"| D["Mutable record<br/>with conflict checks"]
    B -->|"An event that has occurred"| H["Immutable fact<br/>and a separate correction"]
    A --> E["Its own relationships"]
    A --> F["Constraints and indexes"]
    A --> G["Permitted extensions"]
```

The diagram shows a choice of change rules, not three independent products. Types, relationships, permissions and provenance are preserved in every case. Developing a design calls for engineering revision management. A warehouse reference record may use editable details with a change history, while individual test results may use immutable fact recording. A test report is a separate document: the process for preparing, revising and approving it is defined independently.

## Why “revision B” does not yet mean exact content

A designer corrects the surface-finish requirement of a gearbox housing in engineering revision B. During the work, saves change only the working content. After authorized publication, revision B receives new published content, while its earlier content remains immutable.

This leads to two different promises. A revision pin requires revision B to be used, but does not itself freeze all future authorized corrections within that revision. An exact order package retains the particular published content on which the order was approved. It does not start showing a corrected drawing merely because the revision letter has stayed the same. See [[revision selection|Version-selection-guide]].

A record without engineering revisions has a similar need without an artificial revision: if a carrier's decision used an earlier warehouse address, the exact value used and its provenance are retained. The warehouse address itself can continue to change for new operations.

## Why this matters for integrity

Within a declared domain rule, the database knows that a designation is mandatory and unique within its scope, that a reference points to an allowed type and that the designated main revision is unique for the given designation mode. One quantity rule cannot be imposed on every process: the quantity of an installed part is usually positive, while an action to “remove two parts” has a different meaning. Consistent constraints in storage and the domain command reject the error, rather than relying only on the application's form.

This does not eliminate application-level domain checks. For example, whether a set replacement is allowed depends on an engineering rule. But simple structural errors must not get through an alternative path.

## Why this matters for performance

For a particular type, the database can see the distribution of its values and use suitable indexes. Looking up a gearbox by designation does not require assembling the value from a universal attribute table. Where-used queries use an index on the direction of structure positions.

Expected benefits include:

- fewer generic joins when reading records;
- more accurate statistics for query planning;
- the ability to optimize a heavily used type independently of others;
- predictable costs for common operations;
- no two equally authoritative paths to the same widely used value.

The actual benefit depends on the model and must be confirmed by testing.

## How flexibility is preserved

### The released model

Core types and constraints undergo review and a managed release. This level is intended for product-wide and domain-specific semantics.

### Enterprise configuration

The model supplier defines in advance what the enterprise may change: for example, reference-list values, a permitted additional field or a local presentation form.

### Operational extension

A rarely used attribute can be added to a typed container for a specific type. It does not become an anonymous field on any object. If the attribute becomes widely used in search and reports, a managed migration moves it into the main structure.

## An example of an attribute's evolution

One pumping-station customer requires its own frame-coating class to be specified. Initially, the enterprise adds a validated extension only to the “Pumping station frame” type. A year later, the class is used in almost every order and report. It then receives a standard field, the accumulated values are migrated and reconciled, and the old path is closed.

This gives flexibility a path to maturity instead of permanent parallel storage.

## How it works for the user

In the target system, one model definition must consistently govern physical storage, constraints, commands, queries, record descriptions, integrations and semantics for agents. Write commands, the physical constraint executor and the complete path through a change package are not ready yet.

The complete chain is explained in [[How the model becomes a working system|Data-model-runtime]], while search, where-used analysis and named queries are covered in [[Search and queries from the user's perspective|Data-search-and-queries]].

## From records to tables, relationships and other industries

A table of standard screw sizes needs fast search and stable rows. Material tests at several temperatures and thicknesses need every declared point to be accounted for. Selecting a valve by medium and pressure needs only explicitly defined mappings. These forms use typed storage, but need not create a separate engineering revision for every cell. They are described in detail in [[the tabular-data materials|Tabular-data]].

An approved motor replacement and a compatibility check for a motor, drive and cable are also more than simple unrestricted references. The rule, the alternative selected for the order, the result of checking the final content and the installation fact must be distinguished. [[Replacements|Allowed-replacements]] and [[compatibility|Compatibility-matrices]] add this domain meaning on top of the shared model.

Beyond mechanical engineering, the same foundation can model deliveries, apparel collections and formulations. It does not establish that a finished industry application exists: warehouse reservation rules, food-product authorization and approval of a construction issue belong to the relevant module. See [[the object foundation|Object-foundation]] and [[cross-domain scenarios|Multidomain-scenarios]].

## Implementation status

As of 6 September 2026, the compiler, application-tool generation and evolving physical-schema construction tools already exist. The complete production installer, domain operations and reading under the updated rules still need to be finished. Domain-neutral records, tabular datasets, replacements and compatibility are described as target-behavior requirements, not finished screens. Expected integrity and workload benefits must undergo end-to-end validation and comparative measurement.

Next: [[Extensibility and migration|Extensibility-and-migration]]. The full collection of material on the type system, domain language, physical storage, workloads, migration, industry parallels and digital twins is assembled in [[the detailed data guide|Data-guide]].
