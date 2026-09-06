# Orders in Interlink

<a id="section-purpose"></a>

## About this section

This section is intended for product specialists and enterprise experts, product configuration specialists, production planners, manufacturing engineers and leaders implementing product lifecycle management (PLM) systems. It explains how orders are handled, from customer demand to the handover of an exact structure to production and its subsequent links to lots, physical instances and external business systems.

The section's main question is:

> How can live planning, the exact structure handed over, production documents and actual execution be connected so that every state is reproducible and explainable?

These documents describe accepted requirements and future user actions, rather than a finished Interlink module. Core order scenarios must be tested while the experimental foundation is being developed: for example, saving a production order with unresolved alternatives, handing over part of a quantity, and replacing an entire set of components. This makes it possible to discover selection and storage limitations before building complete user interfaces and production integrations.

## The short answer

In Interlink, **an order remains a live, versioned domain object of the enterprise**. It contains positions describing what must be manufactured or supplied, in what quantity and in which configuration. While the order is being planned, it can read current design and manufacturing documentation, adopt new revisions and receive controlled replacements.

A working production order can be formed before substitutes and routes have been selected conclusively. Specialists save it, see unresolved issues and continue preparation. Support for this scenario is mandatory; saving a working order does not mean production has already accepted the assignment.

For an official handover, a specific scope is defined first: for example, the first tranche of ten pumps. That scope must have an unambiguous, admissible result. After approval, the order's engineering content is published and, through a separate decision, **an immutable snapshot of the exact structure** is published. The host product then delivers it to an external system and separately records the acceptance outcome. Content publication, snapshot publication, delivery and acceptance are four different events. One published state of an order can have several snapshots, and a new snapshot does not rewrite its predecessor.

A production statement is also an independent, versioned document. Depending on the enterprise's process, it may prepare a production order, develop alongside it or be formed from an accepted handover. A particular published state of the production statement's engineering revision is linked to a snapshot only where that link is actually needed.

```mermaid
flowchart LR
    A["Customer demand"] --> B["Live, versioned order"]
    B --> C["Configuration, revisions, replacements and routes"]
    C --> D["Check completeness and resolve ambiguities"]
    D --> E["Checked production order content published"]
    E --> F["Snapshot of a specific handover published"]
    F --> G["Delivery by the host product"]
    G --> H["Acceptance: full, partial,<br/>rejected or unknown outcome"]
    C -.-> P["Production statement: independent release<br/>before, alongside or after handover"]
    P -.->|"link where applicable"| F
    H --> I["Lots, physical instances and actual execution"]
    C -->|replanning| B
    I -.->|actual deviations do not change| F
```

This approach preserves an important expected behavior: an order can evolve while the production result previously handed over remains fixed and available for historical examination.

## Concepts that must remain distinct

| Concept | What it is | What it is not |
|---|---|---|
| Configuration | A reusable set of partially specified product parameters | Not an exact order or a physical instance |
| Order | A live domain object with positions, quantities and selected conditions | Not an immutable snapshot or a complete ERP process |
| Working production order | A production structure being prepared, including alternatives not yet selected | Not an already accepted assignment; permitted incompleteness does not mean readiness for handover |
| Exact handover structure | An unambiguous structure published for a specific official handover | Not the current live view of the order, and not yet confirmation of delivery |
| Exact product | An independent product created from a configurable base product and given its own history | Not a mandatory by-product of every order |
| Production statement | An independent, versioned production document with its own record, structure, checks and signature | Not a synonym for an order or merely a printed form |
| Physical instance | A specific physical unit tracked individually | Not a design revision or an order line quantity |
| Lot | A group of products or materials tracked together | Not one object revision or a structure snapshot |
| As-ordered | The exact authoritative result intended for production | Not confirmation of delivery or evidence of what was actually manufactured |
| As-built | A structure confirmed by accepted manufacturing and installation facts | Not a rewritten design structure or merely authorization for a future replacement |

## Mandatory order scenarios

Interlink must support the following needs:

- an order can include several top-level products and spare parts kits;
- quantity is stored on an order position;
- option values can be specified separately for different positions;
- a production order is formed with revisions, contexts, effectivity, alternatives, replacements and routes taken into account;
- the selection trace shows errors and ambiguous decisions;
- controlled replacements of a product, revision or route are possible after the order has been formed;
- production statements have their own revisions, structure, approval and signature;
- materials, labor requirements and data for 1C can be calculated from the order structure, taking quantities into account;
- physical instances and lots are distinct from the standard design product;
- a subsequent change to the authoritative product definition must not silently change a result already handed over.

An order may express sales demand, but that does not mean the engineering module must own prices, dates, warehouses and the commercial order portfolio. Those data may remain in ERP or another application. An implementation defines the owner of each kind of data and the required links: this division must preserve the end-to-end process users need.

## Accepted Interlink decisions

The key decisions are:

- an order is an ordinary versioned object type in the enterprise model;
- its lines are positions in the order structure and can include products, separately supplied kits and spare parts, tools and accessories;
- prices, dates, statuses, shipment and the order portfolio are not built-in core concepts;
- order options and conditions form part of the explicit inputs for building the structure;
- the workspace holds unfinished edits; an independent selection context holds accepted preferences; a change package determines what is published together;
- saving a working edit does not publish it; a new published state can belong to the same engineering revision of the order, while a new engineering revision is created through a separate domain decision;
- publishing production order content is different from publishing the snapshot of a specific handover;
- each significant handover receives its own immutable snapshot of the complete exact structure;
- the host product manages snapshot delivery and its acceptance outcome as separate integration state;
- an old snapshot is not recalculated after new revisions, rules or configurations are released;
- a production statement is released independently and linked to a snapshot only where applicable; the approval workflow, signature, material requirements planning (MRP) and ERP/MES exchange remain functions of domain modules and the host system;
- physical instances, lots and actual history belong to a future shared production layer, rather than the current Interlink core.

## What the new model adds

An order gains its own selection from a reusable library of approved component sets. For example, one gearbox order uses a standard drive, while another uses a reinforced drive with a different plate and fasteners. The second order's choice does not switch the shared structure for the first. The entire set is checked, including retained assemblies, rather than just the interchangeability of individual pairs of parts.

Tabular engineering reference data become searchable and available for calculation as data, rather than only as document attachments. An order can look up standard stock by dimensions, a manufacturing norm by material and operation, and an approved coating by surface material and operating conditions. The handover result retains the reference dataset edition used and the selection basis. Updating the reference dataset does not recalculate yesterday's handover.

More complex checks can consider several participants together: the drive, controller, firmware and operating mode. Compatibility of every pair is insufficient if the entire set exceeds the power supply's capacity. The check uses the actual selected content of revisions; an error is not hidden by automatically substituting another revision.

Continue with [[Approved replacements|Allowed-replacements]], [[Compatibility matrices|Compatibility-matrices]], [[Reference tables|Reference-tables]], [[Multidimensional tables|Multidimensional-tables]] and [[Coordinate maps for selection|Coordinate-maps]].

<a id="section-contents"></a>

## Section contents

### Order foundations

- [[The shared model and order boundaries|Order-boundaries]]
- [[Order positions, quantities and multiple products|Order-lines-and-quantities]]
- [[Configurations, options and exact products|Order-configuration]]
- [[The lifecycle of a live order|Order-lifecycle]]
- [[Exact structures and order publications|Order-exact-publication]]

### Production preparation

- [[Building a production order|Order-production-composition]]
- [[Routes, norms and sourcing decisions|Order-routes-and-norms]]
- [[Production statements, documents and reports|Order-production-documents]]

### Execution and changes

- [[Physical instances, lots and the actual configuration|Order-units-lots-as-built]]
- [[Replanning, replacements and change history|Order-replanning]]
- [[MRP, ERP/MES and long-running operations|Order-integration]]
- [[Roles, approval and permissions|Order-roles-and-approval]]

### End-to-end validation

- [[End-to-end mechanical engineering scenarios|Order-end-to-end]]
- [[Coverage, open questions and implementation status|Order-coverage-and-status]]
- [[How users take an order from demand to production|Order-user-operating-model]]

<a id="discussing-orders-at-a-product-meeting"></a>

## Discussing orders at a product meeting

The recommended sequence is:

1. Start with the [[complete user journey|Order-user-operating-model]] and agree on the distinction between a live order, an exact snapshot, a production statement, a production order and the actual product.
2. Take a real enterprise order and list its positions, quantities, configurations and required output documents.
3. Determine which decisions are automatic and which require a specialist.
4. Identify PLM data and data owned by the external production or business system separately.
5. Check replanning: what changes in the live order and what must remain immutable.
6. Agree when serialized units and lots are created.
7. Record the answers in the implementation profile and acceptance scenarios.

## Implementation status

As of the design decisions of 6 September 2026, order handling is a target product model. Its main architectural constraints and small end-to-end checks are part of developing the foundation; the complete application module will be built in stages.

Interlink has already accepted the foundational concepts of the object, revision, structure position, explicit selection inputs, position address and immutable snapshot. Work is currently progressing on the model foundation and typed application interfaces. Writing domain data, multilevel resolution, effectivity, the configurator, business order snapshots, production documents, physical instances and lots belong to later stages.

These documents therefore describe requirements, accepted decisions and the basis for future acceptance. They do not establish that a user-facing order module is ready.

## Main sources

- [[User scenarios and solutions|User-scenarios-and-solutions]]
- [[Building structures in Interlink|Versions-and-composition]]
- [[Revisions, changes and snapshots|Changes-and-evidence]]
- [[Mandatory scenario map|Scenario-coverage]]
- [[Current state and roadmap|Current-state-and-roadmap]]
- [[Glossary|Glossary]]
- [[Sources, status and trust|Trust-and-sources]]

The public book expresses conclusions from working materials in its own words. Verification principles and publication limits are described in [[the section on sources and trust|Trust-and-sources]].
