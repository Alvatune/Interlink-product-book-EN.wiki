# Domain capabilities of the type system

## The building blocks of the model

The Interlink type system is intended for more than product records. It must express persistent objects, engineering revisions and working content, relationships in their own right, structure positions, object combinations, reference datasets, tabular data and facts about the physical world. PLM uses this shared foundation, but a logistics or laboratory application need not imitate engineering work where none exists.

As of the documentation snapshot of 6 September 2026, model description and validation, stable definitions and some application representations work. The current code also includes physical schema generation and change planning. This does not mean the entire revised architecture is ready: complete commands and queries, new tabular forms and runtime extensions still require implementation and acceptance.

```mermaid
flowchart TD
    A["Object type"] --> B["Persistent identity"]
    A --> C["Data change method"]
    C --> M["Engineering revisions and working copies"]
    C --> N["Operational records or immutable facts"]
    A --> D["Attributes and constraints"]
    A --> E["Inheritance"]
    F["Relationship type"] --> G["Ordinary domain relationship"]
    F --> H["Structure position"]
    I["Tuple"] --> J["Unique combination of objects"]
    K["Reference datasets, tags and classification"] --> D
    L["Enterprise modules"] --> A
    L --> F
    L --> I
```

## Object and engineering revision

For a type that uses engineering revisions, Interlink distinguishes:

- The persistent object, such as Gearbox RC-250.
- A designated engineering revision, such as revision B.
- A working copy of that revision, still being changed within a particular design effort.
- The published, immutable content of that revision, such as the state after approval of a new housing material.

An attribute declares its scope in advance. The designation may belong to the object and need not be repeated in every state. Mass and material belong to content. If the process permits editing revision B without assigning a new designation, another published state can appear within it; the previous state remains immutable. Saving a working copy and publishing are different actions.

Types without engineering revisions can already be expressed in the logical model. The target foundation distinguishes mutable operational records and append-only facts in greater detail. For example, a contact number in a warehouse record can be corrected while checking for concurrent changes to that record. A registered measurement result remains immutable; an error is corrected by a new linked fact that states the reason. A report document may have its own revision and approval rules and should not be confused with an individual measurement result. Neither the warehouse record nor the measurement fact necessarily needs engineering revisions.

The physical world also requires validity periods and a history of corrections: where a pump was installed, who owned an instance, when an event occurred and when it became known. These are domain semantics on top of shared record and fact storage, rather than a mandatory engineering revision for every event. See [[Digital twins|Data-digital-twins]] for the development path.

## Type inheritance

Types can form a single-inheritance hierarchy. Common properties are defined once, and a specialized type adds its own. For example:

- Engineering object defines a number and display representation.
- Product adds mass and material.
- Gearbox adds a gear ratio.
- Planetary gearbox adds the number of planet gears.

The physical schema allows a coordinated choice of hierarchy storage: separate levels or one shared table for closely related types. The domain meaning remains the same: a planetary gearbox must have all mandatory common and specific properties, rather than merely appear in a common registry. The current schema-generation tools still need to be aligned with the revised storage model and safe updates.

## Relationships as domain facts in their own right

A relationship already has its own type, attributes and endpoint constraints in the logical model. In the target physical schema, it will have a separate table with enforceable constraints. A relationship can connect persistent objects, specific engineering revisions or a combination of these levels.

A product structure uses a special relationship: the structure position. It belongs to the parent's working or published content and usually points to a persistent child object. The engineering revision and its content are then selected. An engineering revision can be pinned, or strictly specified immutable content can be required: these are different levels of binding. The essential domain principle is that a particular place of use has its own meaning and cannot be reduced to a reference in a part record.

Each relationship receives two human-readable descriptions: “gearbox contains shaft” and “shaft is part of gearbox”. This lets the tree, where-used search, report and agent explanation use domain language.

## Attributes and constraints

The model provides for the following main data classes; completeness of their execution and reading is verified separately:

- Strings, numbers, dates, Boolean values and identifiers.
- Long text and binary references.
- Lists of permitted values.
- References to an object or a specific engineering revision.
- Ordered lists of values and references.
- Measured quantities with a unit and normalized value.
- Date or numeric intervals.
- Localized strings.
- Computed values.
- References from data to type definitions.

In the target system, required-value, uniqueness, length, range, permitted-list and reference-membership constraints must do more than provide interface hints. Where possible, they will materialize as database rules and also be checked by the future command layer.

## Tuples

A tuple represents a unique combination of several objects with attributes of its own. One example is part × plant: the same part can have different manufacturing routes, purchasing codes and standard stock levels at different sites.

The planned structural uniqueness guarantee must prevent the same combination from being created twice accidentally. For example, production information for one part at one plant does not require a second instance of the part itself or separate manual numbering of the pair.

The existing object-combination mechanism does not provide ready-made support for arbitrary axes. A combination of material, temperature and variant requires new rules for types, quantity comparison and the domain of permitted values. This is part of further development, rather than an implicit capability of the already implemented object combination.

## Reference rows, complete grids and coordinate maps

The plan includes three forms with different promises to the user.

| Form | Application example | Main rule |
|---|---|---|
| Row-based reference dataset | Standard combinations of screw diameter and length | Stores the specified records; not every mathematical combination is required |
| Complete multidimensional grid | Material and temperature in an approved test program | Every cell of the declared finite domain must be represented |
| Sparse coordinate map | Valve design selected by medium, nominal diameter and variant | Stores defined correspondences; an empty location is not by itself a prohibition |

Form and content are separate. Adding a row under an already accepted form is data work. Adding a new axis changes the form and requires an impact assessment. For an exact calculation, the content edition, axis values used and interpretation rules are retained.

A complete grid does not mean every result is known: a cell can exist even though its measurement has not yet been obtained. Nor does a record of a permitted combination automatically create a separate commercial variant or prove compatibility of the entire product. See [[Tabular data|Tabular-data]] and [[Compatibility matrices|Compatibility-matrices]].

## Reference lists, tags and classification

In the already implemented model, a list element contains a minimal set: a stable machine code, localized label and default-value flag. Order follows the list declaration. Active/inactive status, validity period, the owner of a local element and the history of changes during operation are outside this minimal contract: these belong to a planned managed catalog in the host product. An enterprise will be able to add entries only to lists that the model explicitly permits it to configure.

Tags are intended for lightweight grouping. They do not replace attributes, states or classification.

Classification with characteristic sets is planned as a composition of a class tree, a shared pool of typed attributes and a value-attachment mechanism. This avoids a second, parallel property system.

## Three attribute modes

| Mode | Domain meaning | Target physical approach |
|---|---|---|
| Core | The field is a standard part of the type | A column or specialized value table |
| Attached as needed | The model knows the field, but not every instance needs it | A typed extension container |
| Open | Definitions from an approved pool may be attached to an instance | The same container, with a mandatory definition for each value |

The target open mode must not allow anonymous key-value pairs. Each value requires a definition, type, domain and authorship.

## Example 1. A gearbox and its structure

The gearbox number belongs to the persistent object; the housing material belongs to its content. The Output shaft position has a quantity, order and chosen binding method. A designer can pin the shaft's engineering revision; a verification test uses the exact checked content. Constraints must distinguish these requirements and prevent the state of another shaft from being passed off as the required one. A new working edit does not change a test configuration that has already been fixed.

## Example 2. A manufacturing document

An instruction is connected to an operation by a governs relationship. The relationship has a scope of application and a mandatory flag. This is a fact in its own right, so a simple reference field in the operation record cannot represent it correctly.

## Example 3. A pump parameter required by a customer

The abrasive content field is required for only some pumps. In the target system it is attached as needed, while remaining a numeric quantity with a unit and permitted range. Controlled writes must reject an erroneous text value. An additional field is not automatically promised every physical constraint of core storage; the chosen profile defines the validation boundary.

## Example 4. Plant-specific part data

For the Pump housing part, plant A uses its own manufacturing route and batch size, while plant B uses different ones. In the target schema, the part × plant tuple will store these differences without copying the part itself.

## Enterprise needs addressed

The target Interlink architecture combines a rich domain model with an explicit physical structure: known types and constraints should be visible to the database management system, and the application should use a consistent contract. This is intended to reduce the number of errors discovered only during late application validation. The result still needs to be confirmed through an end-to-end demonstrator.

## Acceptance criteria for the target mechanism

1. The model expresses types with and without engineering revisions without parallel cores.
2. Object-level and revision-level attributes are physically distinct.
3. A relationship has attributes, endpoint constraints and understandable descriptions.
4. A structure position preserves the semantics “parent revision → child object”.
5. A reference list and a tuple are protected by real integrity constraints.
6. An extension value cannot be saved without a definition and type validation.

## Implementation status

The core model and a substantial part of its definitions have implementations, as do the building blocks of physical schema generation and change planning. The revised write methods, exact historical reading, complete tabular forms, runtime extensions and application processes still need to be carried through an executable system. Classification, industry-specific facts and digital twins are developing in stages; suitable types alone do not demonstrate a complete user scenario.

## Related pages

- [[The DSL as the model language|Data-model-language]]
- [[Database materialization|Data-database-materialization]]
- [[Digital twins|Data-digital-twins]]
