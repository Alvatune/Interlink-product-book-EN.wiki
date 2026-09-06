# End-to-end mechanical engineering scenarios

## Purpose

The three complete stories below show the whole journey, from demand to an exact handover, replanning and actual execution, rather than an isolated function. They can be used in a product discussion and then turned into acceptance tests.

In all these stories, “publish an order” means to retain the checked content of the selected engineering revision. Working edits may be saved before publication, and a new engineering revision is created only by a domain decision. A working production order may still contain unresolved alternatives; unambiguous selection is required within the particular scope of an official issue.

```mermaid
flowchart LR
    A["Demand"] --> B["Positions and configurations"]
    B --> C["Exact engineering structure"]
    C --> D["Routes, manufacturing norms and documents"]
    D --> E["Approval"]
    E --> V["Production statement and production order are separate artifacts;<br/>the enterprise determines their sequence"]
    V --> F["Checked production order content published"]
    F --> G["Handover snapshot published"]
    G --> H["Delivery by the host product"]
    H --> J["Acceptance: full, partial,<br/>rejection or unknown outcome"]
    J --> K["Instances, lots and facts"]
    K --> I["Replanning or service"]
    I -.-> B
```

The diagram separates preparation from the official basis, external acceptance and actual execution. Repeating preparation does not rewrite an earlier snapshot. In the stories below, every handover has an explicit quantity and scope, while the production statement follows its own release sequence.

## Scenario 1. Supplying excavators and spare-parts kits

### Demand

A mining enterprise orders:

- three excavators in a cold-climate configuration;
- two excavators in the standard configuration;
- three rock buckets as a separate supply;
- five spare-parts kits.

All excavators are based on one configurable family, but the cold-climate and standard positions have different operating conditions.

### Preparing the order

The author creates four positions, rather than an artificial “whole order” assembly. The cold-climate position selects a preheater, arctic hoses, low-temperature oil and an enclosed battery compartment. The standard position selects the standard kit. Buckets and spare-parts kits remain separate supply positions and are not treated as installed in every machine.

The specialist sees the local quantity of each line and the total quantities of nested parts. Three cold-climate machines do not create three physical instances at this stage: they are one quantity-based demand.

### Forming the production structure

Configuration conditions exclude standard hoses from the cold-climate branch and include arctic hoses. Two eligible revisions are found for the preheater, but one has not yet been released. Normal publication selects the released revision; the future one can be evaluated only in the workspace for a coordinated change.

A separate hardfacing route is selected for the rock bucket. The spare-parts kit expands as a supply kit with its own quantities, but does not become part of each machine's as-built configuration.

The manufacturing engineer searches for the hardfacing material and manufacturing norm by base-metal type, thickness and bucket duty. The [[reference table|Reference-tables]] retains the edition used and calculation results, including the adjustment for batch size. If test data is missing for a combination of conditions, that remains a separate open issue; an empty cell does not mean zero consumption and does not establish that the material is authorized.

### Documents and approval

Validation requires assembly drawings, hydraulic diagrams, a spare-parts list and cold-climate starting instructions. Standard starting instructions remain applicable to standard machines, while cold-climate instructions apply only to the first position.

The designer confirms the revisions, the manufacturing engineer confirms the routes and manufacturing norms, and the configuration specialist confirms that there are no contradictions. Following approval, the order revision is released.

### Handover and execution

Following approval, the enterprise prepares the production statement and production order in its established sequence, releases the production order revision, separately publishes the official handover snapshot, then delivers it to the enterprise resource planning (ERP) system and records the acceptance outcome. At this enterprise, the five serialized excavator instances are created when production starts; another process could create them before production starts or during manufacture. Buckets may receive separate numbers, and spare-parts kits may receive kit or lot numbers according to enterprise rules.

A month later, the supplier changes the arctic hose. Before a partial handover, the host product creates a separate scope for the two cold-climate machines not yet assembled and an explicit quantity allocation that does not overlap the machine already manufactured. New content is published for the affected scope, followed by a separate decision to publish its new snapshot; the snapshot itself does not calculate the remainder. The first snapshot and the manufactured machine's as-built configuration retain the previous hose.

### Why the domain requirement is covered

The scenario preserves multiple top-level products, quantities, options for each position, engineering revisions and their exact published states, traceable reasons and controlled replacement after formation. Interlink also explicitly distinguishes spare-parts kits, the live order, the exact handover and serialized instances.

### Verifiable outcome

- Four order lines form independent branches.
- The cold-climate decision does not carry over to standard machines.
- Buckets and spare-parts kits do not become installed configuration without a basis.
- The first handover does not change after the hose replacement.
- Actual serialized machines are linked to the correct handover.

## Scenario 2. A custom machining center with robotic loading

### Demand

A mechanical engineering plant orders one machining center for large workpieces. It requires:

- a rotary table;
- a 120-tool magazine;
- a measuring probe;
- provisions for the customer's robot;
- a separate set of jaws and tooling;
- a documentation package for subsequent certification.

### Configuration

The rotary table requires a reinforced machine bed. The larger magazine changes the guarding and cable routing. Provisions for the robot exclude the standard manual-loading door and include a safety interface.

Interlink explains dependent decisions. If the drives' combined power exceeds the standard cabinet's limit, a larger cabinet is included. The user sees the reason, as well as the changed structure line.

The set of jaws is recorded as a separate supply position. It is associated with the machine by purpose, but is not treated as a permanently installed assembly.

### Exact revision content and replacement of a purchased assembly

The primary supplier cannot meet the deadline for the rotary table. The enterprise selects an approved alternative. The alternative requires a different adapter flange and a new wiring diagram.

If the alternative's authorization applies to a particular source revision of the table, that revision is identified first and its exact authorization is read. The other table is then selected, followed by an eligible revision with specific content. The complete replacement alternative includes the flange and diagram; the system checks all new and retained participants before accepting the change as a whole. The replacement is not disguised as an ordinary selection of a “newer revision”.

Another order may use the original table while referring to the same alternatives library: its selection remains unchanged. If the new table and existing controller each meet the voltage requirement, but the controller's particular firmware does not understand the table's interface, the [[final compatibility check|Compatibility-matrices]] rejects the set. The system does not silently substitute other firmware. Specialists see the exact reason and approve a separate, complete correction plan.

### Manufacturing process and supply

The frame is manufactured in-house, coating is subcontracted, and the rotary table is purchased. Two routes are considered for the adapter flange; the manufacturing engineer selects machining at the enterprise's own site.

Manufacturing norms show material and labor per flange, setup per batch and the order total. ERP will account for material inventory later, but gross demand can already be explained from the exact structure.

A [[selection map by material and operating conditions|Coordinate-maps]] is used for the frame coating. Finding a set of coatings does not mean that any of them has been selected: the manufacturing engineer checks the authorized process, the subcontractor's capabilities and customer requirements. The order retains the chosen coating and exact supporting basis; a new supplier proposal does not change the package already sent.

### Production statement and documents

In this example, the enterprise prepares the production statement before the handover snapshot. The production statement includes a reference-based view of the exact structure, assembly drawings, electrical diagrams, the drive setup program, robot integration instructions and a test plan. Validation blocks release of the production statement while the safety diagram remains a draft.

Once the document is released, a signed production statement, a production snapshot and a restricted package for the subcontractor are created. The subcontractor receives only the frame drawings and coating requirements, while the internal Interlink snapshot retains the complete tree of included positions, engineering revisions and their exact published states. The restricted subcontractor package is not that snapshot.

### Creating an exact product

After the successful project, the enterprise decides to add this configuration to its catalog as a repeatable offering. An authorized specialist explicitly creates an exact product with its own designation and history. This is a separate decision, not an automatic result of the order.

### Why the domain requirement is covered

The scenario preserves configuration, alternatives, approved substitutes, document applicability, the manufacturing route, production statement, approval and reporting. Interlink adds an explainable selection sequence and distinguishes a one-off order configuration from a new independent product.

### Verifiable outcome

- All dependent configuration changes are explained.
- The alternative rotary table is distinguished from a new revision of the original table.
- The subcontractor package is not presented as a complete snapshot.
- The insufficiently mature diagram blocks the production statement.
- The exact product appears only after an explicit decision.

## Scenario 3. A batch of pumping stations with replanning

### Demand

A petrochemical enterprise orders ten pumping stations in one configuration. Delivery is divided into two stages of five units each. The customer requires traceability of motors, mechanical seals and housing material lots.

### First delivery stage

The order contains one position with a quantity of ten and a two-stage delivery condition. The host product creates two handover roots or an explicit quantity allocation in advance. Only then are the exact structure, snapshot, production statement and manufacturing execution system (MES) jobs formed for the first five stations. The snapshot itself does not split the quantity.

Five serialized instances appear when production starts. MES returns motor numbers and housing casting lots. The as-built configuration is linked to the first snapshot.

### Supplier change

Before the second stage, the supplier discontinues the seal. An approved alternative requires another sleeve and a small adjustment to the assembly operation. The live order detects the change but does not affect the first five stations.

The specialist prepares a working edit for the explicitly allocated remaining quantity. Selecting the alternative leads to a sleeve replacement, new instruction content and a changed labor norm. The comparison shows all four effects. After approval, a new order state is published; enterprise rules determine whether a new engineering revision is required, rather than the mere fact of editing.

### New housing route

At the same time, plant A becomes temporarily unavailable. Housing machining is moved to plant B. The housing's engineering revision stays the same, but the route, fixture and inspection sheet change.

The manufacturing engineer and quality department approve the changes. A new production statement and new snapshot refer to the separately defined second delivery stage. History shows that the first and second halves of the order were manufactured using different production decisions.

### Handover to ERP and MES

ERP receives new demand only for the remaining five stations and accounts separately for remaining stock of the old seals. MES receives the exact new documents. After a network failure, the host product first reconciles the outcome using a stable identifier; a retry without risking a second production order is allowed only where ERP/MES explicitly supports reconciliation and repeatable processing. Without that contract, a blind retry is prohibited.

### Actual deviation

During assembly of station No. 009, a sensor is damaged. The quality department authorizes another equivalent sensor for this instance only. The authorization is retained first. The operator then confirms removal of the damaged sensor and installation of the specific new sensor; the as-built genealogy of No. 009 changes only after these facts are accepted. The specified structure of the other stations remains unchanged.

The authorization identifies the exact location: the second delivery stage, station No. 009, its pump unit and the sensor position. The name “station sensor” is insufficient when there are two identical units. If a controller replacement is proposed at the same time, the check determines whether it would remove the interface required by the installed sensor; non-overlapping structure lines do not by themselves guarantee compatible actions.

### Why the domain requirement is covered

The scenario supports controlled replacement of a product, revision and route after the order is formed, as well as traceability and production documents. The additional distinction between “as ordered” and “as built” makes it possible to explain precisely what happened to each delivery stage and each instance.

### Verifiable outcome

- The two delivery stages have separate snapshots and production statements.
- The seal change does not rewrite the first stage.
- The comparison shows the dependent sleeve, document and manufacturing norm.
- The route at plant B applies only to the second stage.
- The sensor deviation is limited to instance No. 009.
- ERP/MES link their responses to the correct handover.

## Shared questions for a product discussion

For every real example, clarify:

1. When does the enterprise create a full handover, and when an additional handover?
2. Who decides on an ambiguous alternative, substitute and route?
3. Which documents block production?
4. Where do instances and lots appear?
5. Which system owns dates, inventory and the external order number?
6. Which changes require a new signature?
7. How is the replacement scope limited: the whole order, a delivery stage, a lot or an instance?

## Implementation status

These scenarios are target acceptance stories. They build on accepted architectural decisions and confirmed enterprise needs, but the complete end-to-end order and production workflow has not yet been implemented. Detailed validation must proceed in stages using the matrix in the following document.

## Related documents

- [[Coverage, questions and status|Order-coverage-and-status]]
- [[Forming the production order|Order-production-composition]]
- [[Replanning and deviations|Order-replanning]]
