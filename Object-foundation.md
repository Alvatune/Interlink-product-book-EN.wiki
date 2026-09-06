# Objects, relationships and properties: a foundation beyond PLM

Interlink is being designed with engineering systems as an important application, but not its only one. Its shared foundation must describe entities, their properties and relationships, permitted changes and history. Product structures, engineering revisions and revision selection add specialized meaning to this foundation. Designers need these concepts, but they should not appear in a shipment record simply because its application uses the same platform.

This is an **accepted target architecture**, not an announcement of a finished universal application. Type definitions and their mapping to real database tables are already being developed. The complete path from a domain-neutral model to safe commands, historical reading and a domain-specific user interface still needs to be demonstrated through end-to-end tests. Mandatory scenarios, including persistent revision preferences, remain requirements of the engineering application.

## What “object, relationship and attribute” means

An object is an entity with its own identity: a pump, drawing, warehouse, shipment, raw-material lot or instruction. Its name and designation may change while it remains the same entity. Conversely, two pumps of the same model with different serial numbers remain two physical instances.

An attribute is a declared property of a particular owner. Rated flow belongs to the pump's design definition. A warehouse receipt date belongs to a particular receipt. A quantity of “four units” belongs to a position in a particular kit, rather than to the bearing in all its uses. This distinction alone helps avoid records where one shared parameter inadvertently changes several independent processes.

A relationship also has meaning and rules. “Owned by the enterprise”, “located in a warehouse”, “installed at a functional location” and “included in the design structure” are not four names for the same relationship. They have different participants, validity periods, authority requirements and consequences of change. A relationship may need properties of its own: quantity, role, sequence, installation period or decision basis.

Ownership of an item, responsibility for its safekeeping and permission to edit its data are also distinct. Handing a container to a carrier must not automatically give that carrier permission to change the container model. Relationships may contribute to access rules, but permission arises only under a declared policy.

The same place may appear twice on a route; these are two participations even when the address is identical. Moving a stop must change its order, not its identity. A pipeline loop, in turn, may be a valid network, although an assembly containment cycle in which an assembly contains itself is invalid. The shared model preserves these distinctions without imposing the rules of a single product-structure tree on every relationship.

Physically, this flexibility does not require collecting all enterprise values in one unbounded table. Declared types are materialized as typed database tables and columns, and relationships as checkable references and participation records. This lets the system validate data and construct targeted queries. The user-facing implications are explained in [[the data model|Object-model-and-data]] and [[performance|Performance-and-agents]].

## How the shared foundation becomes a domain-specific system

```mermaid
flowchart TD
    A[Shared types, relationships, access and history] --> B[Rules of the selected domain]
    B --> C[Enterprise model and permitted actions]
    C --> D[User interfaces and integrations]
```

The diagram shows a division of responsibilities, not the sequential installation of four finished products. The shared foundation makes validation possible. A domain module defines what constitutes a structure, reservation or test result. The application organizes the person's work. When engineering semantics are enabled, their mandatory checks cannot be disabled by an arbitrary option in a window or an import that bypasses them.

For example, a warehouse application can work with storage locations, shipping units and observations without an engineering maturity scale. When a shipment is actually associated with an issued pump specification, it receives an exact reference to that engineering package. The shared foundation connects the processes without forcing a shipment to be called a “part revision”.

## Three ways for data to exist and change

Not every history should look like a sequence of engineering revisions. The target model provides three different change contracts.

| Data form | When it is appropriate | What must remain after a change |
|---|---|---|
| Mutable operational record | A contact address, task status or planned dispatch date | The new current value, protection against losing someone else's edit and the required history; an exact basis requires separately retained content as observed |
| Immutable fact | A measurement, acceptance report or recorded installation | The original assertion and, if corrected, a new linked record with a reason |
| Managed engineering revision | A drawing, design or instruction subject to approval | A user-visible engineering revision, a separate working copy and exact published states |

An operational record does not become uncontrolled: it cannot be changed arbitrarily without permissions and checks. An immutable fact does not make an error uncorrectable forever: a correction is possible, but does not erase the original assertion. A managed revision does not mean that every save of working content is already a publication. These contracts are chosen according to the meaning of the data, not the convenience of an on-screen form.

### Example 1. A delivery address and an issued instruction

A procurement specialist corrects the gate number of the warehouse where a pumping station is to be delivered. This does not require a new engineering revision of the station. The operational delivery-location record changes. If the dispatcher has already issued a shipping package, it continues to show the address used to prepare it; the corrected address will appear in a new package or a separate notice.

Alongside it is an instruction for removing storage preservation. Changing the sequence of seal checks in that instruction must go through work on a managed revision and the required approval process. An identical “Edit” button must not hide the different consequences: the address updates current organizational information, while the instruction changes controlled content.

### Example 2. A shaft measurement and a corrected report

An inspector recorded a shaft diameter of 49.98 mm. It later emerged that the result of another measurement had been copied into the record. The correction is retained as a new assertion referring to the erroneous record, the reason and the actual supporting evidence. The user sees the currently accepted result and can reconstruct what was previously known when investigating the deviation.

It is not permissible simply to replace the number and leave the earlier signed report as though it had always contained the corrected result. Nor should a new engineering revision of the shaft itself be created merely to record a measurement: the design requirement, physical instance and observation about it are different entities.

### Example 3. A bearing in three independent roles

A gearbox design structure requires two bearings. A repair kit provides four spares. Seven bearings are reserved in the warehouse for several orders. These are not three competing values of one “Bearing quantity” field.

The first two quantities belong to different kit or structure positions. The reservation is a separate commitment between stock and demand. Cancelling it releases the remaining reservation, but does not change the design structure or return parts that have already been issued. In this way, the shared object model preserves links between processes without mixing up their facts.

## Participation and context: a property does not always belong to the main record

A quotation for a hydraulic cylinder contains a price and the conditions under which it applies: supplier, production site, order volume and delivery time. Changing the quotation does not change the cylinder's design or require a new design revision. An order already accepted retains the agreed price and the basis for choosing it.

This context consists of specific business conditions, not a hidden setting in a working window. The quotation has its own content and history. The decision to “choose this quotation for this order” is stored separately. Several alternative quotations may coexist even if only one selected supplier is ultimately allowed for a particular requirement.

A similar principle applies to a coating material on a particular surface, an employee's role in a particular inspection or the price of a fabric for a winter collection. In each case, the owner of the value and its scope are defined first. [[Tabular forms|Tabular-data]] are planned for multidimensional reference data and mappings, but a table cell does not itself replace a purchasing decision or an authorization for use.

## A number means more than its numeric value

A quantity has a unit, a domain role and sometimes a calculation basis. Four units, four kilograms and four percent of the base mass are different data. Converting liters of oil to kilograms requires density and conditions, rather than an eternal conversion factor between two units.

In the target calculation process, the input values, units, conversion rules and rounding rules must be known. A historical calculation retains the precise basis it used. If the supplier updates a material's density, the old calculation is not rewritten: a new calculation receives new inputs and a separate result.

An unknown value also has meaning. “Not measured”, “not applicable”, a measured zero and “below the method's detection limit” must not be collapsed into an empty cell. A preliminary assessment may contain unknown values if their status and effect on the conclusion are stated; an issue for which the value is mandatory must be stopped with a clear explanation.

## How a user carries out a change

```mermaid
sequenceDiagram
    participant U as Specialist
    participant A as Application
    participant F as Shared foundation
    U->>A: Specifies the entity, purpose and change
    A->>F: Sends an authorized domain command
    F->>F: Checks permissions, initial state and constraints
    alt Checks pass
        F-->>A: Commits a consistent result and its basis
        A-->>U: Shows the result and available history
    else A conflict is found
        F-->>A: Returns the reason without partial success
        A-->>U: Proposes reconsidering the initial data
    end
```

Users act through a domain-specific interface: they reserve parts, correct a measurement or publish an instruction. The shared foundation checks the contract declared for that action. Success means a consistent result within the declared local boundary, not a promise of simultaneous success in an arbitrary external system. Delivery to a supplier or a write to an external PLM system has its own confirmation.

## What this gives an enterprise specialist

Shared data-storage and change mechanisms preserve the special requirements of engineering scenarios. Structures, bindings, effectivity and official packages retain their specific rules. What changes is the boundary: operational data, facts, quotations and evidence can be stored alongside them without artificial engineering revisions.

This allows the solution to expand gradually. An enterprise does not need to adopt every domain module in advance. But a new domain cannot be considered supported simply because the model allows a type with the right name to be created. Every application needs domain commands, negative scenarios, permissions and result validation.

## What must be demonstrated and discussed

The next checks must show that a logistics model describes shipments, carriers and events without requiring engineering products and revisions; that imports cannot overwrite a fact; that a historical package survives changes to operational sources; and that competing reservations cannot consume the same stock twice. At the same time, the checks must establish that engineering scenarios have retained their rules.

Product specialists need to determine which information requires user-visible revisions, where a history of operational edits is sufficient and which records are immutable assertions. This is a domain decision: the platform cannot reliably infer it from the name of a record.

Continue with [[cross-domain scenarios|Multidomain-scenarios]], [[digital twins|Digital-twins]], [[agents and traceability|Agents-and-traceability]] and [[current state and roadmap|Current-state-and-roadmap]].
