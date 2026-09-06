# The DSL as the language of the enterprise model

## What a DSL is

DSL stands for domain-specific language. In Interlink, it is a textual description of types, attributes, relationships and rules for working with data. The model may concern mechanical engineering, a laboratory, logistics or another domain. Its purpose is not to make product specialists program, but to provide one unambiguous, verifiable form for information that a conventional configurable system distributes across configuration screens, installation packages and application logic.

The DSL defines the supplied model and its configuration boundaries. Before use, the model is validated and assembled into an exact release package with dependencies and data interpretation rules. A running application must be authorized for that particular installed release. The model text itself, matching table names or a catalog entry do not prove that a production database has been updated correctly.

The database stores the installation result and permitted local enterprise changes, but cannot silently redefine the meaning of supplied types. A separate, consistent description is prepared for the user interface: labels, fields, units and available actions. It is a representation of the installed model, rather than a second independent source of rules.

```mermaid
flowchart LR
    A["Model files"] --> B["Language and reference validation"]
    B --> C["Domain constraint validation"]
    C --> D["Validated model and exact release package"]
    D --> E["Storage plan, update and installation verification"]
    D --> F["Typed application contracts"]
    D --> G["Catalog for the interface and administration"]
    D --> H["Verifiable queries and commands"]
```

## What the language describes

The language covers:

- The model, its stable identifier and version.
- Domain modules and their dependencies.
- Object types, inheritance and change method: engineering revisions, operational records or appended facts.
- Relationship types, permitted endpoints, cardinality and descriptions.
- Structure positions and cycle policy.
- Object combinations with properties of their own, such as a part at a plant.
- Attribute definitions and bindings.
- Lists of permitted values.
- Computed representations and instance display rules.
- Physical storage strategies, columns and indexes.
- Ownership levels and permitted extensions.
- Initial system instances.
- Named queries and traversal patterns.
- Transitions between model versions and specialized data-processing steps.

This list combines the existing foundation with accepted directions for development. Not every construct is executable yet, and the supported description of new change methods and tabular forms is still being refined. An unknown or unsupported form must be explicitly rejected, rather than silently stored without the required checks.

It is especially important to distinguish the older object-combination mechanism from new [[tabular data|Tabular-data]]. The part × plant combination can already be expressed as an object structure. A complete temperature × material grid, a size reference table and a sparse medium × nominal diameter × variant map have additional requirements for keys, axis composition, completeness and historical reading. They cannot be considered ready merely because the language already supports object combinations.

## Why a language offers more than configuration screens

A screen is convenient for entry, but by itself does little to answer what changed, who checked a dependency, how to repeat the change in another environment and which model version corresponds to the data.

A textual model provides:

- A comparable change history.
- Joint review of domain and technical meaning.
- Automatic validation of references, inheritance and constraints.
- Reproducible builds for multiple environments.
- An exact fingerprint of the active model.
- The possibility of a convenient visual editor on top of the language, without making that editor a second source of truth.

A future administrative interface should produce a verifiable model change, show its consequences and only then start a managed release process. Configuration screens remain a useful way for people to work. The advantage comes from a verifiable and reproducible result that does not depend on whether it was entered in an editor or a form, rather than from text alone.

## Stable identifiers and renaming

A type name is convenient for people, but must not determine historical identity. Every public definition therefore has a stable identifier. If Purchased product is renamed to Procured component, migration recognizes the rename, preserves the data and changes the representations. A new identifier would mean a different type.

When migrating existing data, a portable identifier of the source definition is mapped to the target definition and its owner. The mapping table is retained as evidence of the transition. The same name in two installations does not yet mean the same thing: Pressure may refer to operating, test or maximum pressure.

## Modules and product assembly

The model is divided into domain modules. For example:

- The engineering object foundation.
- Design documentation.
- Manufacturing process planning.
- Orders.
- Alvatune requirements.
- An enterprise's industry-specific extension.

A module has a release, dependencies and its own namespace. The host application selects exact compatible releases, and Interlink checks their consistency and assembles one model. A quality module need not recreate the concepts of part and document if a consistent foundation already supplies them.

This lets several teams deliver domain areas independently without creating separate object cores or conflicting tables.

## Five levels of validation

From a product perspective, the checks can be described as follows:

1. The language text can be read unambiguously.
2. Every named type, attribute and module exists.
3. Inheritance, attribute scopes and relationship endpoints are compatible.
4. The physical mapping creates no table, column or index collisions.
5. The model can safely be transformed into the artifacts required by the current toolchain version.

An error at an earlier level prevents dependent conclusions. An invalid model must not publish partially updated results.

## Exact meaning matters more than matching form

Two models can have the same fields but different units, rounding, value lists or reading rules. A fingerprint of their form alone is therefore insufficient to prove compatibility. The exact release composition is checked and, at installation, so is the resulting physical storage structure.

For example, a new model displays pump flow with a different precision. A new record view can use the new rule, but a saved order calculation must be reproduced under the earlier rule. The target process retains the old definitions and reading tools that are needed; they are not deleted merely because the current screen no longer uses them. The purpose of the historical result determines what is retained and for how long.

## Seed data

The language can supply not only definitions but also system instances: required stages, standard reference datasets, base tags or domain templates. These receive the same portable identifiers in every installation.

The protection level determines whether the enterprise can modify such an instance. An update compares the vendor's previous value, new value and the local edit. The user's change is preserved or becomes an explicit conflict; it never disappears silently.

## Example 1. A new gearbox subtype

A product team adds Planetary gearbox as a subtype of Gearbox, defining the gear ratio, number of planet gears and permitted relationships. Before tables appear, the compiler checks inheritance, names, ranges and physical mapping.

After review, the new type passes model validation, storage generation, a trial transition and consumer checks. Only successful installation makes it available to the production application. Physical schema generation already has an implementation; the safe end-to-end release process for the revised architecture still needs to be completed.

## Example 2. Renaming a manufacturing operation

The type Machining op receives the more precise name Machining operation. Its meaning and stable definition do not change. The responsible person explicitly records a rename; model comparison must not mistake it for deleting an entity and creating a different one. The manufacturing engineer continues to see the existing operations under the new name, while a historically approved document preserves the original representation where needed.

## Example 3. A pump equipment domain module

A PLM vendor releases the core product module, and an enterprise releases a pump-characteristics module. The enterprise pins a compatible foundation release. If a new foundation changes the meaning of a material reference, it cannot simply be connected to the old module. The consequences for records, search and previously prepared changes must first be assessed; incompatibility must be detected before the production switch.

## Example 4. An enterprise material reference dataset

A vendor adds a new standard material, while the enterprise has previously added its own grade and changed the Russian label of an existing material. On the next delivery, the new material appears, the local grade remains, and the label conflict is shown to the responsible person.

## Limitations

The DSL is not a language for arbitrary programs, interface scripts or hidden handlers. It is intentionally declarative. Complex domain processing is performed by typed modules of the host product, while specialized data conversion during migration is a verifiable transition step.

## Acceptance criteria

1. Changing file order does not change model semantics.
2. The same complete input and toolchain version produce the same result.
3. Renaming by stable identifier does not lose data.
4. An invalid model does not publish partial artifacts.
5. An incompatible module dependency is detected before deployment.
6. Local settings and seed data are reconciled without silent overwriting.

## Implementation status

Parsing, binding, normalization, modules and some application representations are implemented. The current code includes physical schema generation, its description and a migration plan. The complete revised model release, safe installer, commands and queries have not yet been accepted as one working system. New tabular forms, runtime extensions and the full path for reading old data remain planned capabilities. A definition in the language does not prove a complete user feature.

## Related pages

- [[Type system capabilities|Data-type-system-capabilities]]
- [[Extensibility and configuration|Data-extensibility]]
- [[Migrating the source system database|Data-migration-strategy]]
