# Orders and production

## Why an order needs more than a single record

In mechanical engineering, the word “order” can mean several different things:

- a customer's commercial demand;
- a set of parameters for a future product;
- a live engineering configuration;
- an exact product with its own designation;
- an approved assignment for production;
- a handover to an enterprise resource planning (ERP) system or manufacturing execution system (MES);
- a lot or a set of physical instances.

Interlink must distinguish these meanings and retain the links between them.

## The live order and official handover

While an order is being developed, it can follow new eligible revisions, receive refined parameters and incorporate manual decisions. It is a live domain object with a history of engineering revisions and published states within each revision. Working edits can be saved many times before publication; another save means neither a new revision designation nor a new assignment for production.

A working production order may be formed with alternatives still unresolved: for example, two approved motors and two routes can remain for later selection. An unspecified quantity or unresolved alternative is visible as a preparation issue. Strict validation of an unambiguous result applies to the selected scope of an official handover; it does not prohibit saving an intermediate result of this kind.

After approval, the checked production order content is published. An immutable snapshot of the exact structure for one official handover is published through a separate decision. The host product then delivers it to the recipient and separately manages the acceptance outcome: full, partial, rejected or unknown. These four events must not be combined into a single “published” state.

```mermaid
flowchart LR
    A["Customer parameters"] --> B["Live order"]
    B --> C["Build the configuration"]
    C --> D["Check completeness"]
    D --> E["Checked production order content published"]
    E --> F["Handover snapshot published"]
    F --> G["Delivery to ERP or MES"]
    G --> H["Separate acceptance outcome"]
    C -.-> P["Production statement: an independent document;<br/>the enterprise sets its place in the process"]
    P -.->|"link where applicable"| F
    H --> I["Lots, physical instances and facts"]
```

The diagram shows the progression from demand to an exact handover and confirmed execution. The production statement remains a separate document; the enterprise determines its place in the process. Successful publication does not prove ERP/MES acceptance, and acceptance of an assignment does not prove that the product has already been assembled.

## Lines and quantities

The quantity on an order line is not always the same as the quantity at a structure position. An order may include ten gearboxes, one shared spare parts kit and two delivery dates. Each gearbox uses its own component quantities internally.

The following must therefore be defined separately:

- the order line number and continuity of its identity;
- the unit of measure;
- quantity and rounding rules;
- partial cancellation;
- splitting a delivery;
- kit positions;
- the link to a particular configuration.

## Configuration and an exact product

A set of customer parameters can remain specific to one order or become a reusable exact product. For example, the same pumping station with a particular climate variant may be supplied to several customers.

Before creating a new exact product, it is useful to search for an equivalent configuration that already exists. Assigning a new designation remains a domain decision by the responsible specialist.

## Building the production structure

The production result combines:

- selected revisions of parts and assemblies;
- final position inclusion decisions;
- expanded quantities;
- sourcing methods: manufacture, purchase or subcontracting;
- the site and route;
- material and labor norms;
- approved deviations;
- warnings and unresolved issues.

A position excluded by the configurator is different from a required position with no eligible revision. The former is not needed in the selected variant; the latter blocks readiness or requires a decision.

## Routes, norms and rules

Manufacturing rules can select a route, equipment, trade and manufacturing norm. The resulting numbers matter, but so does their origin:

- which rule edition was used;
- which source inputs were supplied;
- which manual exception the manufacturing engineer made;
- how setup, waste, lot size and rejects were accounted for.

Interlink provides the object and versioning foundation. The manufacturing domain module owns the calculations and the explanation of the result.

## The production statement

A production statement is an independent, versioned document and does not have to appear after the snapshot. It may prepare the production order, develop alongside it or be based on an accepted handover. A particular published state of the production statement's engineering revision is linked to a snapshot only where the enterprise's process calls for it. The following need to be clarified:

- whether it is a complete set or a collection of references;
- how many statements are created for one order;
- who signs it;
- which documents are mandatory;
- how an additional handover is documented;
- whether corrections can apply only to the remaining quantity.

Interlink must retain the exact basis of the statement, but its document form and approval workflow belong to the application product.

## The boundary with enterprise resource planning and manufacturing execution

Each fact is assigned one owner. One possible arrangement is:

- Interlink owns the engineering configuration and exact snapshot;
- ERP owns the commercial order, inventory balances and high-level plan;
- MES owns assignments, manufacturing progress and part of the actual genealogy.

This is not a universal rule: the boundary is refined for each enterprise. When there is a delay, out-of-order processing, partial rejection or an unknown outcome, the host product performs reconciliation. Duplicate protection and automatic retries can be promised only under an explicitly agreed ERP/MES contract; without it, blind retries are prohibited.

## Physical instances, lots and the actual configuration

Physical units and lots can be created before production starts or during manufacturing, at the point defined by the enterprise's process. The design structure answers “as designed”; the production snapshot answers “what was planned for manufacture”; actual genealogy answers “what was really installed”.

Replacing a motor during installation does not rewrite the design revision. It becomes a fact with an effective period, a basis and a responsible person.

Authorization to replace a motor and confirmation of its installation are recorded separately. Until the operator reports that a particular motor has been installed and that fact has been accepted under the enterprise's rules, the actual configuration remains unchanged. Planned lots and physical instances can be created in advance, including when a production order is formed, but they do not yet prove manufacture.

## New tools for order preparation

For a standard shaft, the manufacturing engineer selects a standard stock row by diameter and material. For a series of shafts, the engineer obtains norms by material, operation and lot size. For a critical valve, the engineer checks a test table by medium, temperature and pressure. These are different forms of [[tabular data|Reference-tables]], rather than a single attached file. The exact handover includes the edition used and the necessary results, so a later correction to a manufacturing norm does not change the earlier basis.

An [[approved replacements library|Allowed-replacements]] allows a checked set to be applied independently in different orders. Replacing a motor may also require a different plate and fasteners while retaining the existing controller. The system checks both the parts being added and whether the required controller is being removed by another selected replacement. [[Compatibility|Compatibility-matrices]] is assessed for the whole set and the selected revision content, rather than just the product names.

For example, a cold-resistant set is selected for the northern tranche of pumping stations and a standard set for the southern tranche. Both decisions can rely on one library without switching a shared “current alternative”. If an alternative's authorization applies only to a particular source revision of the motor, that revision must first be established and its authorization read; the substitute and its revision are then selected, and the resulting set is checked.

Open questions are collected on the [[Manufacturing engineering, orders and production|Questions-orders]] page.

<a id="detailed-order-materials"></a>

## Detailed materials on orders

This chapter provides an overview. The [[detailed guide to orders|Orders-guide]] covers lines and quantities, the lifecycle of a live order, exact publication, production structures, routes and norms, statements, physical instances, replanning, exchange with other systems, roles and end-to-end scenarios separately.

For the complete user journey, start with [[How an order moves from demand to production|Order-user-operating-model]]. It distinguishes the live order, production statement, production order, handover snapshot, external delivery, lots and actual execution.

## Implementation status

Order handling is a target product model. Live orders, complete resolution, business snapshots, production statements, lots, physical instances and ERP/MES integration do not yet constitute a ready Interlink module. These documents record requirements, boundaries and future acceptance scenarios.
