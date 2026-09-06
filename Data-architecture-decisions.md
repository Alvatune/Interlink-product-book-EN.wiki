# Data architecture decisions

## Domain requirements determine the physical model

Interlink must describe objects and engineering revisions, relationships in their own right, structure positions, different levels of reference precision, portable identifiers, effectivity and enterprise settings. Requirements are expressed through user tasks and invariants, rather than the internal design of a particular existing product.

Domain semantics are expressed in a compilable model, consistent commands and real PostgreSQL constraints. This is intended to make the data extensible, verifiable and suitable for intensive collaborative work.

```mermaid
flowchart LR
    A["Enterprise tasks<br/>and domain invariants"] --> B["Model of types and scenarios"]
    B --> C["Interlink DSL"]
    C --> D["Typed tables and relationships"]
    C --> E["Managed enterprise extensions"]
    D --> F["Scenario acceptance checks"]
    E --> F
```

## Main decisions

| Aspect | Risk to control | Target Interlink approach | Product effect |
|---|---|---|---|
| Core attribute storage | Expensive reconstruction of a record from scattered values | Columns and tables for a concrete type | Predictable reading of domain data |
| Frequently used attributes | Two inconsistent paths to one value | Promotion of an extension into the core path | No choice between two sources |
| Object and engineering revision | An ambiguous reference to mutable content | Separate object, engineering revision, published content and working content | A revision designation is not presented as exact content |
| Integrity | Incorrect membership and missing reference targets | Foreign keys, uniqueness, database checks and command checks | Errors are detected during writes |
| Value type | A string is accepted as a number or as a value in another unit | Explicit domain and physical types | Value validation and meaningful statistics |
| Core model | Differences between test and production environments | Versioned DSL and migration | Reproducible delivery |
| Enterprise settings | An update overwrites a local decision | Declared configurable layer and three-way reconciliation | Conflicts are resolved explicitly |
| Extensions | Free-form fields bypass types and permissions | A typed container with promotion | Flexibility with controlled evolution |
| Identifier | One object acquires inconsistent keys in different environments | A portable globally unique identifier | Stable addressing and verifiable external mappings |
| Search and traversal | Unpredictable cost of large queries | Type-specific indexes and measurable PostgreSQL plans | Targeted optimization is possible |
| State | A process step is treated as permission for every use | Maturity is separate from process and qualification | Drawing approval does not authorize use of a product in every environment |
| Historical configurations | Today's selection replaces yesterday's decision | An exact expanded result and relevant supporting evidence | The saved structure can be reproduced |

## Main domain invariants

### Structural occurrence

A product structure belongs to the parent's content, while an ordinary position points to a persistent child object with an explicit selection method. A new component revision does not rewrite every parent structure. The parent's engineering revision and the particular published content to which historical positions belong are addressed separately.

### References to an object and an engineering revision

An object reference, a revision pin and an exact reference to published content have different meanings. Interlink preserves the enterprise's user requirement “do not switch to another revision”, without presenting it as the stronger guarantee “read immutable bytes and values”. A historical configuration needs the latter guarantee. See [[Versions and composition|Versions-and-composition]].

### Portable metadata identifiers

Types, modules and seed data receive stable globally unique identifiers. Renaming does not create a new definition, and matching display names do not prove identity. This matters when reconciling releases, migrations and external mappings.

### Effectivity as data

The conditions under which a revision applies are not hard-coded into a separate handler. They remain explicit data and selection context.

## Why the core model is not reduced to EAV

EAV stands for entity-attribute-value: values of different fields are stored as separate rows in generic tables. This allows attributes to be added without a separate column for each one. It is one possible storage approach, rather than a description of a particular product.

The approach has costs that are especially important to assess at large data volumes:

- One typed column is insufficient to express every constraint on an individual domain attribute.
- Required values, ranges and relationships between fields may need additional checks or specialized structures.
- A record with many properties is assembled from many rows.
- Indexes on generic tables need to accommodate different kinds of queries.
- An acceleration view needs explicit refresh and currency checks.
- Actual speed depends on data, indexes, queries and concurrent operations, rather than the storage model's name alone.

Interlink retains flexible storage within a bounded, typed extension mechanism. The core model receives a real schema. A common object registry supports reference validation: it connects an object's identifier to its type and membership. Domain values remain in the structures of their respective types. For example, mass and material belong to part data, and a contact number belongs to a supplier record; they are not moved into the common registry as an arbitrary collection of properties.

<a id="data-without-engineering-revisions"></a>

## Which data do not require engineering revisions

An immutable measurement record, a container handover record and a warehouse's current address can be typed objects without design revisions. An address needs safe editing; a measurement record needs a new corrective assertion; a design needs an engineering revision with separate working and published content. This expands the scope of use without weakening PLM rules where those rules are needed.

The same applies to tabular reference data. An edition of a value table is retained as an exact whole, but each number does not become a separate engineering revision. A measurement grid must cover specified points; a selection map stores only defined correspondences. Replacement authorization and compatibility checks add their own domain rules, rather than arising automatically from any table. See [[Tabular data|Tabular-data]] and [[Compatibility|Compatibility-matrices]].

## Example 1. A unique part designation

In a generic model, enforcing uniqueness of a domain designation requires knowledge of the type and metadata rules. In the target Interlink system, the model owner declares the required uniqueness scope, such as the part type and enterprise catalog. The check also applies to concurrent writes. This does not mean the same factory code is forbidden for any two suppliers worldwide: such scopes must be distinguished explicitly.

## Example 2. A material reference attribute

A material reference must declare whether it needs the persistent object, engineering revision or exact content. A foreign key checks that the target exists and belongs to an allowed scope; the application command also checks authorization and domain constraints.

## Example 3. Optimizing product mass

A frequently used product mass is defined as a numeric field with specified units. If the property began as a local extension, a migration promotes it to a core column and closes the old path. Search and reports must not obtain different values depending on the read path.

## Example 4. A new enterprise model version

A change first exists as a comparable model version. Before installation, dependencies, conversion of existing values, permissions and local settings are checked. The production database adopts the new structure through a transition plan and validation, rather than an undocumented manual edit.

## Example 5. An exact production structure

A mirrored copy of rows alone does not explain which revisions the algorithm selected. In the target Interlink system, an exact package is formed for a particular approval or an individual order handover: the expanded structure, reasons and relevant conditions. The live order itself does not become one permanently frozen snapshot. For a pump, the package may include the selected content of the motor revision, the replacement rule edition and the compatibility table used.

If a new motor revision or a new table that has not yet been applied appears later, the previously handed-over package is not recalculated and its approval is not automatically invalidated. New work on the live order and the next handover are checked under their own current conditions. If a qualification is withdrawn or a new mandatory constraint is declared, it is evaluated explicitly for the new action; this must not be confused with the mere appearance of a new edition.

## Limitations of the chosen approach

- The core model cannot be changed arbitrarily in the production database without validation and migration.
- Supporting multiple database dialects is outside the first stage.
- Domain structures require consistent generation and dependency management.
- User interfaces, forms and industry documents need separate implementation.

These costs are balanced by manageability, integrity and scaling potential, but must remain visible when planning a migration.

## Acceptance criteria

1. Every domain type has a defined module, data owner and permitted change methods.
2. Object, engineering revision, relationship and attribute retain their domain meaning.
3. Product structures and revision selection produce the expected result in agreed acceptance examples.
4. Enterprise settings are either migrated or explicitly rejected with a reason.
5. Performance is compared using the same profile.
6. A scenario is assessed by its user outcome, rather than the name of a table or command.
7. A target capability is not considered ready merely because a type has been created for it.

## Implementation status

The architecture decisions are established in target contracts. Parts of model compilation, generation and physical schema preparation exist. The complete path for domain writes, selection, publication, installation and migration still requires implementation and end-to-end tests.

## Related pages

- [[Existing data migration strategy|Data-migration-strategy]]
- [[Database materialization|Data-database-materialization]]
- [[Migration verification|Data-migration-execution]]
