# How users manage an order from demand to production

## Why a single end-to-end path is needed

Several related concepts are easily confused in the order domain: the customer order, product configuration, production statement, production order, exact handover structure, lot and actually manufactured instance. This makes it unclear what can be replanned, what can no longer be changed and which document production is reading.

Interlink separates these artifacts and links them through provenance. The user works in the host application; Interlink stores revisions, structure, decisions and immutable snapshots.

## Key artifacts

### Commercial or project demand

Contains customer requirements, deadlines, quantity and constraints. It may reside in a customer relationship management (CRM) system, enterprise resource planning (ERP) system or project system and does not have to be stored entirely in Interlink.

### Live order

A domain object with revisions in which the engineering and production solution evolves: lines, quantities, configuration parameters, selected fulfillment methods and preparation status.

Edits to a live order are first saved in a workspace. Saving does not publish them or create a new engineering revision for every action. A change package groups an agreed set for publication of a new immutable state of the selected revision. A new engineering revision is created through a separate business decision by the enterprise.

### Production statement

An independent production-preparation document with revisions. It has a record, structure, working and main revisions, approval and generated representations. A statement is not a synonym for an order.

### Production order

An independent result of production structure preparation. A working production order may contain unresolved alternatives, several routes and warnings: the user must be able to save an unfinished plan and continue preparation. It becomes a ready task after the selected issue scope has been checked and accepted under enterprise rules. Its process lifecycle — preparation, launch, execution, suspension and closure — belongs to the host product, usually ERP or MES. Interlink stores engineering content and exact supporting data without replacing that production process.

### Order snapshot

A durable immutable snapshot of the complete exact structure of the selected handover scope: all included positions and the exact content of their revisions. Production receives it without repeating live selection. Necessary norms, routes, files and authorizations also form part of the retained handover basis; links to present-day documents alone are insufficient.

### Lot and instance

A lot groups production records; an instance represents an individually tracked unit. They can be created in advance as planned records, including during production order preparation. Separate accepted facts subsequently confirm manufacturing, installed components, tests and acceptance. A planned serial number does not yet mean that the product physically exists.

## Participants

| Role | Primary decision |
|---|---|
| Order or project manager | Requirements, quantity, deadline and agreed configuration |
| Configuration specialist | Eligible options and the particular product |
| Planner | Demand, production statements, allocation and plan |
| Material requirements planning (MRP) subsystem | Calculation of gross and net requirements under agreed rules |
| Manufacturing engineer | Route, norms, materials, tooling and manufacturing eligibility |
| Procurement specialist | Suppliers, deadlines, alternatives and fulfillment method |
| Production dispatcher | Lots, instances, launch and actual execution |
| Quality control | Inspection operations, deviations and acceptance of the result |
| Production | Execution of the exact task handed over |
| ERP/MES | Financial, resource and operational management; handover acknowledgment |

Role names vary between enterprises. It is important not to subsume the dispatcher into the planner or confuse a planned order with an actual instance.

## The complete user journey

```mermaid
flowchart TD
    A["Customer or project demand"] --> B["Create a live order"]
    B --> C["Fill in configuration parameters"]
    C --> D["Run a trial structure calculation"]
    D --> E{"Is the structure complete and unambiguous?"}
    E -->|"No"| F["Resolve a missing result, replacement or conflict"]
    F --> C
    F -->|"Decision deferred"| S["Save a working production order with alternatives and warnings"]
    S -->|"Continue preparation later"| D
    E -->|"Yes"| G["Determine routes, norms and fulfillment"]
    G --> V{"How does the enterprise relate statements and production orders?"}
    V -->|"Statement prepares production order"| H["Prepare the statement, then the production order"]
    V -->|"Develop in parallel"| U["Coordinate the statement and production order against shared demand"]
    V -->|"Statement is generated from production order or handover"| T["Prepare the production order; generate the statement under the accepted rule"]
    H --> I["Check the future production order"]
    U --> I
    T --> I
    I --> J["Approve exact content"]
    J --> K["Publish exact order content"]
    K --> L["Publish an order snapshot"]
    L --> M["Hand over to ERP/MES"]
    M --> W{"What is the acceptance outcome?"}
    W -->|"Accepted in full"| N["Begin execution; create or link<br/>lots and instances under enterprise rules"]
    W -->|"Accepted in part"| X["Record the accepted part,<br/>rejections and next action"]
    W -->|"Rejected"| Y["Correct the reason for rejection"]
    W -->|"Unknown outcome"| Z["Reconcile or safely retry the same delivery;<br/>do not blindly create a new task"]
    X --> AA{"Is a corrected handover required?"}
    AA -->|"Yes"| D
    AA -->|"No; the accepted part may be executed"| N
    Y --> D
    Z --> AB{"What did reconciliation establish?"}
    AB -->|"Accepted"| N
    AB -->|"Not applied; retry is safe"| M
    AB -->|"Still unknown"| Z
    N --> O["Record actual execution"]
    O --> P{"Is replanning needed?"}
    P -->|"Yes"| Q["Prepare new content or<br/>a new official handover scope"]
    Q --> D
    P -->|"No"| R["Close and retain history"]
```

The journey begins with working preparation, where unresolved alternatives are permitted. A particular scope is selected for issue, its exact content is approved and a snapshot is published. Delivery and acceptance proceed separately; an unknown outcome does not become a rejection. Actual history appears after production actions are confirmed. The production statement enters this journey in the sequence adopted by the enterprise.

## Step 1. Create a live order

The user starts from confirmed demand. The application's user interface transfers the number, customer, project, quantity, deadlines and links to requirements. Each order line identifies its subject: product, kit, service or another permitted category.

If the engineering part of the order is managed in Interlink, the order itself, its first engineering revision and working content are created. The user can save an unfinished record and return to it. Only a separate checked publication creates an official immutable state. The host product creates the working production order, allocates quantity for issue and establishes the commitment to production through its own separate actions.

For example, an order for ten pumps can be saved while the seal material is still undecided. However, all ten cannot be issued to production without that mandatory decision. If the first four pumps of another variant are ready, the planner can define their scope and prepare precisely that scope, rather than cut an unclear portion from a tree already being published.

## Step 2. Configure the product

The manager selects understandable parameters: climate, voltage, variant, capacity, additional modules, applicable standards, site and customer constraints.

The system:

- supplies permitted default values;
- shows mandatory parameters;
- detects incompatible combinations;
- retains the provenance of requirements;
- does not permit hidden personal structure settings.

### Example

A pumping station is configured for a flow rate of 120 m³/h, a head of 60 m, a northern variant, 400 V and a standby pump. The configurator includes cabinet heating and insulation and excludes the ordinary cabinet.

## Step 3. Run a trial structure calculation

The live calculation processes positions, options, alternatives, effectivity and revisions. It shows:

- included and excluded positions;
- selected objects and replacements;
- engineering revisions and their selected content;
- selection reasons;
- the absence of an eligible revision;
- warnings about a fallback result;
- changes since the previous calculation.

This is not yet an official handover. The user can correct parameters and repeat the calculation.

The trial calculation uses explicitly connected [[selection contexts|Selection-contexts]], not the current settings of another window. The workspace stores edits; the context stores selections; the package determines joint publication. An edit to the shared subassembly itself is initially visible only to calculations that explicitly read its working content. After publication, live uses whose rules select the new state receive it; earlier exact bindings and snapshots do not change. A decision only for the left pump of a particular station is retained within that order and the complete occurrence scope, rather than overwriting the shared subassembly.

A pinned engineering revision does not always mean immutable content: revision B may acquire a new published state. A particular state is selected for an exact handover. A [[persistent revision preference|Selection-soft-concretion]] is a separate retained intention that may be overridden by a higher-priority source or temporarily disabled for a known reason. It does not become an incidental setting of the current package.

## Step 4. Resolve problems

### No eligible revision

The position owner receives a task: release the required revision, change the deadline or series, or propose an alternative. A one-off exception for the order is recorded by the host product as a separate justified decision and is not called automatic fallback selection.

### Incompatible options

The manager sees the particular parameters and rule. They change the configuration or send a request to the product owner.

### Fallback selection

The system shows why the normal rule produced no result, which revision is proposed and what risks exist. An authorized role approves the exception for production publication.

### An ambiguous alternative

Procurement and an engineer select from qualified alternatives for the particular order. The decision need not become a global enterprise rule.

If the authorization applies to the original motor revision, that specific engineering revision is established first and its authorization read. The substitute is then selected, its revision and content chosen, and the complete resulting set checked. Authorization for a neighboring original revision is not used “just in case”. If the selected content fails compatibility checks, the system reports the reason instead of silently taking an older revision.

### An incomplete or conflicting replacement set

The [[alternatives library|Allowed-replacements]] may propose a geared motor, plate and fasteners in place of a motor and coupling. The order selects the complete set and maps its roles to the order's positions. A missing plate blocks the entire application. Another order may select the standard set from the same library without changing the first order's choice.

Retained assemblies are also checked. If two decisions require one existing controller, this is not an order for two controllers. However, a third decision must not remove the shared controller while the others still require it. The error is shown as a conflict between selected actions, not as a prohibition on retaining several proposals in the library.

## Step 5. Route, norms and fulfillment

The manufacturing engineer determines how to manufacture each produced position: route, operations, materials, equipment, tooling, inspection and norms. Planning and procurement decide what to manufacture, purchase or subcontract.

The order retains exact references to the process content and manufacturing norm editions used, or rules for selecting them. A manufacturing-process change after the first handover must not silently rewrite the earlier snapshot.

[[Reference tables|Reference-tables]] allow size catalogs to be searched by dimensions and material; [[multidimensional tables|Multidimensional-tables]] allow a norm or test result to be read under several conditions; [[coordinate maps|Coordinate-maps]] return product or coating candidates. A table does not choose on behalf of the manufacturing engineer when the result is ambiguous. A missing point does not become a zero norm. For release, the exact data edition, values used, units, formulas and rounding rules are retained.

For example, for a lot of six shafts, the machining norm is 12 minutes per shaft and setup is 40 minutes per lot. The total is 112 minutes, not six full setups. If the lot is split between two sites, the calculation accounts for a separate setup for each selected process and explains the change.

## Step 6. Production statement

A production statement has its own number, revisions and approval. The user can compare the working statement with a selected official one, generate a report and link it to the order.

No single universal sequence is established between a production statement and a production order: different processes may require the following:

- the production statement may first collect demand and become an input to production order preparation;
- the production statement and production order may develop in parallel and be reconciled before handover;
- the production statement may be generated from an already prepared production order or an accepted handover snapshot.

In all variants, the statement addresses preparation and demand, while the production order retains the production decision — initially working, then suitable for a particular issue. Acceptance and execution of the defined task occur separately. The enterprise confirms the exact relationship between the production statement, production order and snapshot during process analysis; the Wiki does not present one variant as mandatory for everyone.

## The production order's independent lifecycle

Regardless of where the production statement fits, the host product manages the production order through the full process:

1. **Preparation.** The task is created, and quantity, deadlines and execution scope are determined.
2. **Calculation.** Configuration, demand, route, norms and fulfillment are refined.
3. **Checking and approval.** Those responsible see the same future result and resolve errors.
4. **Official production order content.** The host product records the checked result of its preparation. This is not yet an external system's response accepting the task.
5. **Snapshot and handover.** Interlink builds the exact engineering structure for one official handover; ERP/MES receives it as an external consumer.
6. **Execution.** The host product manages launch, lots, operations, stoppages and actual completion.
7. **Replanning.** After approval, a working edit is published as a new state of the selected engineering revision, or of a new revision under the domain rule. A new business handover receives a new basis and snapshot; a delivery retry of the earlier handover does not.
8. **Closure.** The production order is closed in the host product; Interlink snapshots remain immutable evidence of earlier handovers.

## Step 7. Preview the production order

Before approval, the user interface assembles the future state:

- lines and quantities;
- the exact multilevel structure;
- document and process revisions;
- routes and norms;
- fulfillment decisions;
- effects on deadlines and resources;
- warnings and exceptions;
- differences from the previous handover, when replanning.

Checking continues down to the leaves. An “almost complete” order with a missing position deep in the structure cannot be published.

## Step 8. Approve exact content

The host product shows the same future result to engineering, planning, procurement, production and quality. Decisions refer to an exact content fingerprint.

If a different fastener quantity or different route content is substituted into the approval subject, the earlier authorization no longer applies. Policy determines which roles must decide again. The mere appearance of a new, unused reference-data edition does not rewrite the earlier approval: whether authorization for its use has been revoked today is checked separately.

## Step 9. Apply the live order change package

Interlink rechecks the selected package and publishes new immutable states of all its participants together. These may be subsequent states of existing engineering revisions; new revisions arise only through an explicit decision. Unrelated working edits are not published along with them. The host product changes the production order's process status; Interlink does not assign the order a “launched into production” status.

Applying the order change package does not yet mean handover to production. It creates an official version from which a snapshot can be published.

## Step 10. Publish an order snapshot

First, the host product checks whether the user has authority over the entire artifact being published. If not, the operation is prohibited before the snapshot is built. If so, Interlink traverses the entire structure without filtering individual rows by permissions, selects engineering revisions and their exact published states and retains the complete tree. Any omission, prohibited cycle or missing mandatory revision stops the entire publication.

The snapshot retains the exact root, structure, context and provenance. The host product links it to the business handover number, recipient and purpose. It does not change. A correction creates a new basis; resending an earlier basis does not create a new snapshot.

The snapshot core does not automatically copy all documents, files and object attributes. It retains exact positions, the content of selected revisions, significant position data, context and selection reasons. For a production handover, the host product must retain all necessary supporting data: routes and norms used, quantity conditions, replacement authorizations, required files and documents. These are included in the exact structure or in a linked immutable bundle. The legal signature and archival package contents depend on the enterprise process, but a reference to the “current norm table” does not replace mandatory historical supporting data.

One published order state may have several snapshots when several independent handovers are made without changing engineering content. A snapshot does not itself split quantity. To hand over part of the quantity, the host product creates a separate scope and explicit allocation, or publishes a new state with separate scopes; only then does Interlink build a snapshot for the resulting exact scope.

## Step 11. Hand over to ERP and MES

```mermaid
sequenceDiagram
    participant P as Planner
    participant A as Host application
    participant I as Interlink
    participant M as ERP or MES

    P->>A: Publish and hand over the order
    A->>A: Check authority over the entire artifact
    A->>I: Prepare an exact snapshot within the shared operation
    I-->>A: Snapshot prepared, number awaits final commit
    A->>A: Record handover intent and complete the shared operation
    A-->>P: The snapshot is now published
    A->>M: Send the published snapshot with a stable number
    M-->>A: Accepted, rejected or unknown outcome
    A-->>P: Show publication and delivery separately
```

The diagram shows one way of making a coordinated local commit. In every supported approach, mandatory data, the operation receipt, audit and dispatch task must persist together. The snapshot cannot first be declared published in the hope of recording the mandatory delivery task afterward. If the operation is confirmed canceled, the prepared number does not become published. If confirmation of the commit itself is lost, the outcome must first be established: the absence of a response does not prove rollback.

After publication, external handover has its own outcome. If an ERP/MES response is lost, the host product reconciles the result using the stable number or retries the same delivery under a proven duplicate-prevention contract. The user sees: awaiting dispatch, sending, accepted in full, accepted in part, rejected, unknown outcome or reconciled. A new number is not used to bypass an unknown outcome.

With partial acceptance, the user sees accepted and rejected positions, the reason and the agreed next action: correct reference data, prepare a corrective handover, record an explicit quantity allocation or reconcile. A safe automatic retry is possible only under an explicitly agreed contract with the external system; Interlink alone does not guarantee that every external action can be retried without duplication.

## Step 12. Lots and instances

The order snapshot does not itself create lots and serialized instances. The host product's production process creates or links them before execution begins or during manufacturing and fact recording; the precise timing is configured under enterprise rules. The durable order snapshot remains the basis, while actual-production records capture:

- what is actually installed;
- which component serial numbers were used;
- which permitted deviations were documented;
- which operations were completed;
- inspection results;
- the provenance of materials and lots.

The actual configuration must not rewrite the planned snapshot. It changes only through accepted confirmations of real actions. Authorization to replace a motor, issue of the motor from inventory and confirmed installation are not equivalent. A difference from the normative basis becomes a separate traceable fact; a service modification distinguishes removal, installation and modification of a retained assembly.

## Step 13. Replan

The trigger may be a supply disruption, changed requirement, manufacturing defect or newly approved replacement.

The user opens working content from an explicitly selected published basis and prepares a package of the required edits. The future calculation is compared with the current handover. After approval, a new state is published; the need for a new engineering revision is determined separately. A new business handover receives a snapshot of its basis, while a retry of the earlier delivery uses the earlier snapshot.

Production receives an explicit instruction to move to the new handover. Completed operations and actual instances are accounted for separately; the system does not assume the entire order can be replaced without a remainder. A partial quantity is recorded as a business artifact in the host product, not as a hidden change to the snapshot boundary.

For repeated subassemblies, the decision identifies not only the part but also the exact handover, its top-level product and the complete path to the installation position. “Pump bearing” is insufficient when pumps occur in both tranches of the order. Carrying the decision over to a changed structure is checked explicitly. A new order state does not reset earlier allocations; a quantity whose external acceptance is unknown is not considered available.

## States visible to the user

### Live order

Working data saved; selected content under review or approved; exact state published; next edit in preparation. Closure, cancellation and production authorization are separate process terms in the host product, not states of every piece of engineering content.

### Interlink change package

Open, being applied, applied or canceled. These states are not mixed with approval tasks.

### Order snapshot

During the shared operation, the future snapshot may only be prepared and not yet visible to consumers. After final commit, it is published and immutable. “Rejected” refers to the publication attempt: a snapshot artifact is not created when that error occurs.

### External handover

Awaiting dispatch, sending, accepted in full, accepted in part, rejected, unknown outcome or reconciled. For partial acceptance, accepted and rejected positions, the reason and the next action are retained. This is integration state, not Interlink order state.

### Execution

Planned, launched, suspended, completed or closed with a deviation — these belong to the production domain.

These five stages need separate statuses: readiness of one does not confirm completion of the others.

## Target user interfaces

### Order record

Requirements, lines, quantity, current official revision, responsible people, linked statements, handovers and actual execution.

### Configuration

Parameters, constraints, defaults, incompatibilities and comparison of alternatives.

### Structure and problems

A multilevel tree, revision selection reasons, missing results, alternatives, fallback and actions by owners.

### Production preparation

Routes, norms, fulfillment, statements and effects on deadlines.

### Publications

A list of snapshots with differences, decisions, delivery status and the external system used.

### Execution

Lots, instances, actual configuration, deviations and inspection.

## Example 1. A series-production gearbox order

The order contains 50 RC-250 gearboxes in series 145–194. Effectivity selects a reinforced bearing assembly. At this enterprise, the production statement first calculates demand and becomes an input to production order preparation. Before the first publication, the planner splits execution into a tranche of 10 gearboxes and a remainder of 40. The host product creates a separate root for the first handover or an explicit quantity allocation of 10, and only then publishes snapshot No. 1 for that scope.

The first ten gearboxes are launched and manufactured using snapshot No. 1. A week later, the supplier of standard fasteners changes for the remainder that has not yet been launched. If the new object is an approved alternative, the planner prepares and publishes new order content or creates a separate task for the second tranche. The host product creates the scope and allocation for the remaining 40 and publishes snapshot No. 2 for it. The first snapshot and the actual configuration of the ten manufactured gearboxes retain the earlier fasteners. The host product owns quantity allocation — it may be ERP, MES or another enterprise production module; Interlink records a scope that has already been defined and does not itself calculate a line's remaining quantity.

## Example 2. A custom machining center

The order contains mechanical, electrical and software configurations. A trial calculation reveals a conflict between the drive voltage and the selected site. After correction, a joint package across disciplines releases compatible revisions. The durable order snapshot records not only the top-level machine but the complete exact structure down to purchased components.

MES accepts the handover and creates a production lot and serialized instance. A later sensor replacement is recorded as an instance deviation and, if the decision is to become standard, as a separate engineering change to the product model.

## Example 3. A service order

For press repair, the historical snapshot of the manufactured product is opened first. A live repair calculation then proposes a modern hydraulic directional valve and an adapter kit. After approval, a separate repair-order snapshot is published. It does not rewrite the press's original structure; actual installation updates the history of the particular instance.

The validity of the kit's authorization is checked before a new use, even if such a kit was successfully used five years ago. History can explain the earlier selection but does not grant perpetual authorization for a new repair. Required historical files and the means to read them are retained according to enterprise periods and obligations; an unavailable old file is not replaced with a modern one under the same name.

## Typical errors

| Error | What the user sees | Action |
|---|---|---|
| Incomplete configuration | Particular mandatory parameters | Fill them in or obtain a product-owner decision |
| No revision deep in the structure | Position path and the rules checked | Release a revision, change the context or approve fallback |
| Snapshot not published | Reason and absence of a partial artifact | Correct the order and retry |
| ERP/MES did not respond | Publication distinguished from the unknown delivery outcome | Reconcile using the stable number |
| Production has already started | Differences between handovers and operations actually completed | Approve the transition or record a deviation |
| Live calculation is stale | Inputs changed since the last check | Recalculate and repeat the required decisions |

## How Interlink addresses the need

Interlink preserves the enterprise's functional need for configurations, production statements, orders, exact structure, lots and instances. In doing so:

- the live order is explicitly separated from the immutable handover snapshot;
- the production statement and order are not merged; their sequence is determined by the particular enterprise process;
- structure selection is explainable and follows a shared order of evaluation;
- working edits, state publication and creation of a new engineering revision are distinct; separate handovers of unchanged content may have different snapshots;
- planned and actual states do not overwrite each other;
- business publication and external delivery have different states;
- the user interface, workflow and integration use shared typed data.

The exact boundaries between production statements, production orders, lots and instances must be checked against processes at several enterprises.

## Implementation status

The order domain is a target product model. Interlink's basic domain model is currently being developed; complete selection, effectivity, live orders, business snapshots, actual instances, MRP/MES integration and user interfaces belong to later stages. This document supports agreement on requirements and future acceptance; it does not describe a ready system.

Related documents: [[Shared model and order-domain boundaries|Order-boundaries]], [[Live order lifecycle|Order-lifecycle]], [[Exact order structure and publications|Order-exact-publication]], [[Preparing a production order|Order-production-composition]], [[Instances, lots and actual configuration|Order-units-lots-as-built]], [[MRP, ERP/MES and long-running operations|Order-integration]].
