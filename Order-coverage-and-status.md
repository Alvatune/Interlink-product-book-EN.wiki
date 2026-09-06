# Coverage, open questions and implementation status

## How to use this document

This section separates confirmed needs, accepted decisions and unresolved questions. An accepted idea is not a finished capability, and a selected architectural decision provides the current planning baseline without closing discussion. If a user example exposes a limitation or error, it must be examined and, where necessary, the decision, related requirements and acceptance scenarios must be revised.

Status labels:

- **Accepted**: the product and architectural meaning has been established.
- **Partial foundation**: basic concepts or contracts exist, but there is no complete user scenario.
- **Target capability**: subsequent implementation is required.
- **Agreement needed**: the decision depends on the enterprise or has not yet been made.

```mermaid
flowchart TD
    A["Enterprise need"] --> B{"Is there an accepted decision?"}
    B -->|"yes"| C["Check implementation completeness"]
    B -->|"no"| D["Agree product policy"]
    C --> E["Acceptance scenario"]
    D --> E
    E --> F["Implementation and validation"]
    F --> G["Demonstrated capability"]
```

## Coverage matrix

| Area | Requirement | Interlink decision | Decision status as of 6 September 2026 |
|---|---|---|---|
| Multiple products in an order | Top-level products, spare parts and separate kits | An order revision with several positions | Accepted; domain module still to come |
| Quantity | At the line and along the entire expanded path | Local and accumulated quantity without mandatory early instance creation; planned tracking entities are created by a separate action | Target capability |
| Configuration | Separate options for each position | Explicit parameters and inclusion conditions | Partial foundation |
| Exact product | Extract a repeatable order-specific configuration | An explicit operation only, with a new independent identity | Accepted; implementation still to come |
| Live order | Save work and account for evolving engineering data | Working edits, separate state publication; a new engineering revision by domain decision | Accepted; user workflow still to come |
| Working production order | Retain unresolved alternatives and warnings | Permitted preparation is separated from strict eligibility of the selected handover scope | Mandatory scenario; implementation and acceptance still to come |
| Exact handover | Keep a previously issued structure unchanged | A separate, complete, immutable snapshot for every handover | Accepted; write support and publication still to come |
| Revisions | Revision pins, persistent revision preferences, context, maturity and effectivity | A shared explainable mechanism; engineering revision is distinct from exact content | Accepted target workflow; complete execution still to come |
| Alternatives and replacements | Controlled selection of another catalog entity or a complete set | Source-revision authorization, alternative selection, selection of its content and final compatibility | Accepted target workflow; execution still to come |
| Independent order alternatives | Two orders use different sets from one library | Reusable descriptions are separated from selection and binding to order locations | Accepted extension; validation in stages |
| Multidimensional reference data | Material ranges, manufacturing norms, adhesives, coatings and test results | Indexed reference datasets, complete grids and selection maps with exact editions | Accepted target workflow; execution still to come |
| Set compatibility | Check the whole selected set, as well as pairs | Joint evaluation of all mandatory constraints after content selection | Accepted; each implementation's capabilities are checked separately |
| Routes | Dependence on revision, position and enterprise | A production overlay on the exact structure | Target capability |
| Manufacturing norms | Materials and labor with explainable calculations | Versioned supporting inputs; calculation per unit, branch and order | Target capability |
| Supply method | Manufacture, purchase or subcontract | A separate production decision | Agreement and implementation needed |
| Production statement | An independent document with revisions and a signature | A separate domain module; the enterprise determines its sequence relative to the production order, and it links to a snapshot only where applicable | Accepted boundary; implementation still to come |
| Reports and 1C | Materials, labor and data exchange | A reproducible view of the exact snapshot | Target integration |
| Instances and lots | Traceability of the physical result | Separate entities in the future production layer | Accepted distinction; implementation still to come |
| As ordered / as built | Keep the specified structure distinct from the actual configuration | Handover snapshot plus linked as-built genealogy | Target capability |
| Approval and signature | Approve exact content | A host PLM-system process | Agreement needed for each deployment |
| ERP/MES | Inventory, jobs and execution facts | Integration through exact handovers and linked responses | Target integration |

## Product decisions already accepted

1. An order is an ordinary revisioned domain object, rather than a special hidden container.
2. The order structure is expressed through positions; a line becomes an independent object only if it has its own lifecycle.
3. The core does not mandate prices, dates, payment, shipment or an order portfolio.
4. The order remains live, while a separate snapshot ensures the precision of each handover.
5. The snapshot is complete down to terminal positions within its declared scope, immutable and not trimmed by user permissions; the required files and specified supporting basis are retained separately according to purpose.
6. Publication is rejected in full if a required branch has no eligible result.
7. A production statement is an independent revisioned document.
8. An exact product is created explicitly, rather than automatically for every order.
9. Quantity-based demand, a production position, an instance, a lot and the as-built configuration are distinct.
10. Full MRP, ERP/MES, approval and signing are not built into the shared core.
11. The workspace, persistent selection context and coordinated publication package are not one container.
12. Saving a working edit does not publish a state; a revision pin does not fix that engineering revision's exact content.
13. The mandatory operation receipt, audit record and external delivery task are retained consistently with the local result, regardless of who controls the commit.
14. An unknown outcome does not free quantity or authorize creating another order by guesswork.
15. Replacement authorization is not execution; the actual configuration changes through accepted facts of installation, removal or rework.

## Main open questions

### What an order means at a particular enterprise

- Which order-process variants do different enterprises use, and which are mandatory?
- Where are the customer, contract, price, due date, delivery stage and status stored?
- Is a separate portfolio of orders and priorities required?
- How are the commercial order, production order and production statement related?

### Revisions and effectivity

- When does the live order follow a new eligible revision, and when does it retain the previous selection?
- Is the delivery date linked to the effectivity date?
- Which maturity states are eligible for calculation and for publication?
- Which manual pins survive release of a new revision?

### Configuration

- Which parameters propagate through the structure, and where does their scope end?
- How are defaults and explicit rejection of an option handled?
- Who creates a reusable configuration?
- How can an existing exact product with the same attributes be found?

### Production supply

- How does the enterprise distinguish in-house manufacture, purchasing, subcontracting and exclusion from planning?
- Can one position's quantity be divided between routes?
- Who selects the site and supplier?
- How are setup, scrap, batch size and norm rounding calculated?

### Handovers and corrections

- When is a separate snapshot created: for production, 1C, an archive or a subcontractor?
- Is a full or additional handover used when quantity changes?
- How is an already accepted external handover cancelled?
- What requires a new order revision, and what requires only a new production statement?

### Instances and lots

- Where and when is a serial number assigned?
- Which objects are tracked individually?
- Can one lot serve several orders?
- Who owns as-built genealogy and the as-maintained state?

### Permissions and procedures

- Which roles and approval workflows are needed to work with an order?
- Which changes require a new signature?
- How are restricted subcontractor packages formed?
- What are the archive and retention requirements?

## Implementation sequence and early validation

1. Before finalizing the foundation's design, test small but representative stories: a working production order with alternatives, a persistent revision preference, a complete set replacement, different selections in two orders, tabular supporting data and exact content.
2. Complete the shared facilities for writing, independent contexts, selection and multilevel expansion. Test retries after failures, concurrent-edit conflicts and quantity protection.
3. Build order types, positions, working editing and issue scope on those shared facilities. Do not create a second independent storage or selection mechanism specifically for orders.
4. Implement complete configuration and replacement validation, exact publication, evidence retention and handover comparison.
5. Complete the mandatory application scenarios: reference data, material and coating selection, routes, manufacturing norms, production statements, reports and planned tracking entities. These do not wait for a future universal solver for complex constraints.
6. Connect specific ERP/MES systems with contracts for quantities, retries, partial acceptance, cancellation and actual execution responses.
7. Develop as-built genealogy, repair and extensions for other industries. Large numerical arrays and optimization of complex alternatives receive separate load and verifiability assessments.

Each stage must conclude with an end-to-end example, rather than tests of individual technical operations alone.

## Minimum acceptance stories

### Story A. Multiple configurations

One order contains cold-climate and warm-climate pumping stations, separate spare-parts kits and different quantities. Independent options, engineering revisions and their exact published states, documents and a complete snapshot are checked.

### Story B. Replacement after production has partly started

Half a gearbox batch has been manufactured; the bearing and route change for the remainder. Checks cover the working edit, new published order state, explicit allocation of the remainder, comparison, second snapshot and immutability of the first. A new engineering revision is created only under a domain rule.

### Story C. A custom machine and subcontracting

The machine has a complex configuration, a purchased alternative, in-house and subcontracted routes, a production statement, a supplier package and explicit creation of an exact product.

### Story D. An actual deviation for an instance

A sensor replacement is authorized in one serialized product. Checks cover the scope, authorization, as-built genealogy and preservation of the specified structure of the other units.

### Story E. A shared library and different orders

Different complete drive sets are selected for two machine orders. Both use one library but their own specific structure locations. One set retains a controller that a second proposed step intends to remove. Checks cover order independence and rejection of an incompatible set of actions; half a set must not appear even after a failure.

### Story F. A reproducible manufacturing norm calculation

Material and manufacturing norms are found for a batch of shafts by size, operation and site. The reference data is updated after handover. The old report must reproduce the earlier norm and setup, while a new calculation shows the difference. A missing point in a test table is not replaced with zero, and an absent row in an incomplete map is not presented as a prohibition or an authorization.

## Conditions for considering the order workflow ready

The workflow can be considered ready as a product capability only when:

- all mandatory stories run through a user workflow;
- the result of every handover is reproducible;
- errors and decisions are explained in domain language;
- old snapshots are retained after data changes;
- roles and permissions do not create incomplete publications;
- with an explicit reconciliation and duplicate-protection contract, the external system does not create a second order from the same handover;
- actual data is linked to the specified basis;
- product specialists have confirmed coverage of critical scenarios.

## Current limitation

As of 6 September 2026, these documents describe the target workflow and the basis for implementation. The accepted concepts and plans have become more detailed, but multilevel orders, the configurator, production statements, the production layer, external handovers and user acceptance of the complete order journey are not yet finished capabilities. An accepted contract is not a tested implementation; an entity name in a model does not prove that user-facing tools are ready.

## Related documents

- [[Mandatory scenario coverage|Scenario-coverage]]
- [[Current state and roadmap|Current-state-and-roadmap]]
- [[Open questions and risks|Open-questions]]
- [[End-to-end scenarios|Order-end-to-end]]
