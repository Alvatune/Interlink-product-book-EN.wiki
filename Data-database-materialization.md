# How types materialize in a physical database

## What “a type becomes a table” means

In the target Interlink architecture, a type description defines physical storage as well as the record form. Pump pressure, gearbox mass and motor power are stored in appropriately typed fields. The database uses this information to search and validate data, rather than reconstructing the record from a generic collection of properties each time.

The current code already includes physical schema generation, creation of its PostgreSQL description and change planning. These building blocks do not yet amount to a production-ready installation or an implementation of the entire revised storage model. This page describes the accepted target result as of the documentation snapshot of 6 September 2026.

- A type without engineering revisions will receive consistent domain storage, usually its own table.
- An engineering type will receive separate storage for persistent data, designated engineering revisions, their immutable published content and working copies.
- A relationship type will have its own table.
- A structure position will have a table with endpoints, quantity, order and explicit revision pinning.
- A multivalued core attribute will have a value table of its own type.
- An object combination will have storage that prevents the same combination from being created twice.
- A standard single-valued attribute will become a typed column, while repeated values may have separate storage.
- Declared constraints will become PostgreSQL keys, checks and indexes.

This is what model materialization means: domain definitions acquire a real physical form that the database optimizer can understand.

```mermaid
flowchart TD
    A["Gearbox type"] --> B["Table of persistent gearbox objects"]
    A --> C["Engineering revisions, published content and working copies"]
    D["Contains relationship"] --> E["Structure position table"]
    F["Material attribute"] --> C
    G["List of gearbox operating modes"] --> H["Repeated typed values"]
    I["Model constraints"] --> J["Foreign keys, checks and indexes"]
    J --> B
    J --> C
    J --> E
    J --> H
```

## The common registry does not replace domain tables

Interlink plans a small common registry of addressable objects and content. It makes it possible to check an object's type, which engineering revision owns a published state and whether a reference is permitted. For example, a test report will be able to reference a pump, gearbox or electric motor if the model permits those equipment types.

The common registry does not store pressure, mass, price and document text as property-name/value rows. Domain characteristics remain in their own typed storage. Shared addressing and real domain tables complement one another: the former supports reference consistency, while the latter provide expressiveness and optimization.

## Physical separation of object and engineering revision

A persistent object, such as Pump housing NC-80, retains its identity throughout its history. Its engineering revision B is a designated generation of the design. Within that revision, the editable working copy is distinguished from published immutable content.

If the process permits editing revision B without assigning a new designation, another published state can appear within it. The old state remains available for exact reproduction. Saving a working edit does not publish anything by itself. “Use revision B” and “use exactly the content approved on 15 May” are therefore different reference requirements.

Persistent properties, such as the designation, need not be repeated in every state. Material and mass belong to content. The model determines where each property belongs; the interface does not guess.

Not all information needs engineering revisions. A contact number is stored as a field in a warehouse record; correcting it checks that another participant has not changed the record concurrently. A temperature measurement can be added as an immutable fact and corrected by a new fact. Both methods use shared storage, relationship and access-control capabilities. They do not require a Part object or an engineering change notice process.

This separation has practical benefits:

- Designation uniqueness is expressed as an ordinary database rule.
- An object reference is independent of the number of revisions.
- A reference to a specific revision is physically different from a floating reference.
- The database prevents a revision of one object from being passed off as a revision of another.
- History and current selection are not mixed in one row.

Identifier names and types must unambiguously show what is being addressed: the persistent object, engineering revision or its exact content. One field must not change meaning depending on the screen or an implicit reading mode.

## Real constraints instead of late validation

Interlink aims to delegate everything the database management system can reliably check to the database:

- Whether a value is required.
- Number uniqueness.
- Whether a reference belongs to a permitted object.
- Whether a specifically selected revision belongs to its object.
- Whether a reference-list entry is permitted.
- Whether a current pointer is valid within the declared selection scope.
- Whether a working copy belongs to its engineering revision and workspace.
- The upper bound of relationship cardinality.
- Tuple-combination uniqueness.
- Non-overlapping effectivity periods or, in future, periods of facts with retained history.

Operation checks provide domain-specific diagnostics earlier, while database constraints remain the last line of protection during concurrency and failure. Not every complex rule can be expressed as one database constraint: structure completeness, configuration compatibility and permission to publish are checked for the coordinated result as a whole.

The target model has no global prohibition on two working copies of one object. Different workspaces may pursue parallel design efforts; their bases are compared and conflicts resolved before publication.

## Indexes follow model semantics

Coordinated fast-search capabilities are planned for domain references. Product structures have separate planned paths to:

- Retrieve the children of an assembly revision in the correct order.
- Find every use of a component.
- Find a particular position lineage.
- Select the current or working revision.
- Load a complete snapshot through sequential range reads.

Additional indexes can be declared in the model. The index set therefore reflects the actual queries of a particular type, rather than trying to serve every possible scenario through one generic table.

## Why this can be faster than generic storage

The architectural advantage comes from several factors:

1. A value resides in a column of the correct type, rather than one of several generic columns.
2. Reading a record does not require reconstructing every field from a collection of attribute-value rows.
3. PostgreSQL statistics describe a specific domain column.
4. An index is created for a known query profile.
5. Validated references protect data integrity; their effect on speed is included in tests.
6. A frequently accessed type does not require a choice between generic storage and an additional projection.
7. A predictable query shape can be compared with a reference plan in advance.

This storage provides a foundation for high concurrent load. The expected effect is tested on specified models, queries, volumes, access permissions and hardware, including the costs of the common registry, history, indexes and concurrent writes. An index also has a cost: it takes space and slows some changes.

## Retaining flexibility for infrequent fields

Not every infrequent field warrants an immediate column. Extensible types are planned to have a local container for additional values. Unlike an anonymous generic collection of property-value pairs, every such value must have a typed definition. Until it is promoted to a standard field, the same physical constraints and search speed cannot be promised.

If a field becomes widely used or participates in critical searches, its owner can decide to promote it to a standard field. This is a validated release and data migration, rather than an automatic response to a growing query count:

```mermaid
flowchart LR
    A["Infrequent typed extension"] --> B["Observe actual use"]
    B --> C{"Has the field become widespread or frequently queried?"}
    C -->|"no"| D["Keep it in the flexible container"]
    C -->|"yes"| E["Approve the new standard field and search design"]
    E --> F["Migrate values"]
    F --> G["One authoritative read path"]
```

The target Interlink rule is that promotion replaces the previous path for current reads, rather than creating a second equally authoritative source for the value. An older form may remain where needed to read retained historical results.

## A distinct place for tabular data

A size reference table does not necessarily need to become thousands of separate engineering parts. The plan includes [[reference tables|Reference-tables]], [[complete multidimensional tables|Multidimensional-tables]] and [[coordinate maps|Coordinate-maps]]. Their values must also have typed, indexed storage.

One installed form, “heat transfer coefficients by material and temperature”, will be able to serve several datasets and their exact editions. Each calculation does not need a separate physical table. Completeness of all cells is checked only for a declared complete grid; an ordinary reference table and a sparse map need not contain every mathematically possible combination.

## Example 1. Finding a gearbox by designation

A designer searches for Gearbox RC-250. The designation is stored as a standard property with a defined fast-search path. Content is then shown in the selected mode: official, working or historical. Finding the object does not decide which engineering revision the user should apply. A particular issued order package opens from its exact snapshot, while a new working order variant is calculated separately under explicit conditions.

## Example 2. Expanding a machine's structure

A manufacturing engineer expands the structure of a machining center with reused hydraulic blocks. Positions distinguish two installation locations for the same hydraulic block, their quantities and local conditions. Forward and where-used search capabilities help locate the relevant relationships quickly. A live structure requires content selection; a structure already handed over to production is read from an exact snapshot. A new hydraulic block release does not change yesterday's order.

## Example 3. A measured housing mass

A supplier states the housing mass in grams, while the enterprise works in kilograms. This requires a consistent rule for units, precision and rounding as well as a numeric field. An old calculation must be read using the rule under which it was recorded. A numeric field alone does not prove the entire chain correct.

## Example 4. An infrequent supplier field

A coating code is used for a small proportion of parts and is initially maintained as a permitted extension. Later, purchasing uses it to select tens of thousands of positions every day. The model owner prepares a transition to a standard field; a trial update identifies empty and ambiguous values. The production database switches only after those values have been handled in an agreed way.

## Acknowledged costs

- The number of tables and indexes grows with the model.
- Changing the core model requires a migration.
- A polymorphic query may combine several tables.
- Poorly chosen indexes can still produce a bad plan.
- Large changes require a maintenance window and phased data migration.
- Claimed performance must be demonstrated by tests, rather than by the schema alone.

## Acceptance criteria

1. Every concrete type has an unambiguous physical mapping.
2. A core attribute is read through one authoritative path.
3. Every domain reference has physical integrity where that can be expressed.
4. Product structure and where-used searches use predictable indexes.
5. Promoting an extension into a column leaves no parallel source of values.
6. Plans under load are compared with reference queries on the same data.

## Implementation status

The current code includes physical schema generation, creation of its description, a metadata catalog and a migration planner. This is not equivalent to a complete new storage model, a production-ready update executor or a finished PLM system. Revised rules for engineering revisions, safe installation, complete commands and queries, tabular families and performance evidence still require implementation and acceptance.

## Related pages

- [[Extensibility and configuration|Data-extensibility]]
- [[Performance and agents|Data-performance-and-agents]]
- [[Architecture decisions|Data-architecture-decisions]]
