# The lifecycle of a live order

## The central principle

An order's engineering content in Interlink is not a one-off printed form or a permanently frozen set of references. It can be a versioned domain object. The production order's process lifecycle—preparation, launch, execution and closure—belongs to the host product, usually ERP/MES.

While specialists prepare the order's next content, it can take current approved revisions of products and documents into account. Working edits are saved without publication. Four separate events then take place: an exact state of the order's engineering revision is published; an immutable snapshot is published through a separate decision; the snapshot is delivered to an external system; and the recipient reports the acceptance outcome. The order's development, evidence of a past handover and the status of external delivery therefore remain distinct.

```mermaid
flowchart TD
    A["Save working data for the order and production order"] --> B["Select the scope to issue and check it"]
    B --> C{"Have all mandatory decisions been made?"}
    C -->|"No"| A
    C -->|"Yes"| D["Approve and publish the content"]
    D --> E["Publish the exact snapshot separately"]
    E --> F["Deliver using the retained send instruction"]
    F --> G{"Reliable acceptance outcome"}
    G -->|"Accepted in full"| H["Execute the accepted scope"]
    G -->|"Partial or rejected"| I["Record the scopes and choose a correction"]
    G -->|"Unknown"| J["Reconcile the outcome or safely retry the same delivery"]
    I --> A
    J --> G
    H --> K["Confirm facts and close the assignment"]
```

This is a user journey across different objects, rather than a single list of states of one order. Working preparation is saved first, and the scope to issue is then checked; content publication, the snapshot, delivery and acceptance remain separate events. Partial acceptance permits execution only of the confirmed scope under enterprise rules. An unknown outcome does not release the quantity. Replanning returns the necessary edits to preparation without rewriting the previous handover.

## Stage 1. Creation and refinement

The author creates an order and adds positions, quantities, configurations and domain notes. Commercial data—the customer, contract, price and shipment date—may reside in an enterprise extension or ERP. The Interlink core does not require them as mandatory parts of every order.

At this stage, the order does not yet promise production readiness. Attributes may still be unspecified, several eligible revisions may remain, or a route may still need to be selected.

## Stage 2. Working changes

Changes are saved in a workspace. Quantities, structures and documents can be refined repeatedly there without publishing every intermediate correction. A change package collects exactly the edits selected for checking and publication together: for example, new content for a bracket, an instruction and an order. The package is not the entire workspace and need not include every effort started within it.

A [[selection context|Selection-contexts]] separately specifies which revisions to prefer when checking the future result. It can be used by several workspaces and outlive an individual package. A position's persistent revision preference also does not disappear merely because a package has completed.

For the product user, this means the future structure can be viewed before joint release without exposing unfinished revisions to other consumers.

A change package is not a product lifecycle state. “In progress”, “under approval” and “released for production” are states of the enterprise's process. The package defines the boundary of joint publication; the context defines selection inputs; the workspace holds unfinished edits.

## Stage 3. Building and checking the structure

The system takes the following into account in sequence:

- order positions and quantities;
- selected configurations and options;
- effectivity of products and documents;
- approved alternatives and replacements;
- revision preferences;
- the route and manufacturing data, if required for handover.

The result is accompanied by explanations. An error blocks release, a warning requires attention, and several equally eligible alternatives form a question that the user or an approved enterprise policy must resolve.

A working production order may nevertheless be formed and saved with substitutes and routes not yet selected. This is not a ready issue. Before handover, a specific quantity scope is selected and an unambiguous result is required within it. Checks cover both the option list and compatibility of the final selected revision content, routes and resources. An alternative's authorization belonging to the source revision is read after that revision has been established; it is not taken from an arbitrary general list.

## Stage 4. Releasing an order revision

After approval, an immutable state of the selected engineering revision of the order is published. If the enterprise distinguishes revisions A and B as separate stages of development, moving to B is recorded as a separate decision. Correcting the content of revision A need not create B: another state of A can be published. Release does not automatically create an exact product or turn the order into a production statement.

Two kinds of fixed record must be distinguished:

- the published state establishes the exact content of the order itself;
- the handover snapshot establishes the complete exact structure handed to a particular recipient for a particular purpose.

## Stage 5. Handover and further development

For production, ERP, an archive or another significant recipient, a snapshot of one exact handover is published through a separate decision. External delivery starts only after publication is confirmed. The host product manages delivery state: it retains the recipient, send instruction and external system response. If the send instruction is a mandatory part of issuing the result, it, the domain result and the operation receipt are saved consistently—all or nothing. This requirement applies regardless of which participant controls the local commit. The mandatory send record cannot be deferred until later: a failure in that gap would lose the handover.

One exact state of an engineering order can have several snapshots of independent handovers. Resending the same handover uses the previous snapshot; losing a response does not itself create a new one.

Acceptance outcomes cannot be reduced to one success flag:

| Outcome | Action by the host product |
|---|---|
| Accepted in full | Retain the external number and proceed to execution |
| Partially accepted | Record accepted and rejected positions, the reason and the action provided by the contract: a corrective handover, separate quantity allocation, cancellation or reconciliation |
| Rejected | Do not proceed to execution; correct the data or authority and create a new or corrective handover |
| Unknown outcome | Reconcile the result using a stable number, or retry the same operation under a verified duplicate-protection contract; do not blindly create a new assignment |

A retry without duplicate risk is permitted only under an explicit ERP/MES contract for repeat processing. A stable number alone provides no such guarantee. An unknown outcome does not mean rollback and does not release the allocated quantity: ERP may already have accepted it even if the response was lost.

A change to quantity, configuration, an approved replacement or the supply structure goes through a working edit and publication of a new state, or a separate business allocation in the host product. A new engineering revision is required only under the accepted domain rule. A new result to be handed over receives a new snapshot, while the previous one remains available without recalculation for the specified retention period and under archive obligations. Closing or cancelling an assignment is not an instruction to delete its history.

## What a “live” order means

A live order can read current engineering data under explicitly specified conditions: as of a date, for a series, for an enterprise or in another agreed context. This does not mean uncontrolled structure changes every time it is opened.

The user must be able to see:

- the conditions on which the result was built;
- what changed since the previous calculation;
- which decisions were explicitly retained;
- which new revisions have appeared;
- whether confirmation is required before another handover.

Current data support planning; the snapshot supports reproducibility.

## Delivery date and effectivity date

The date promised to the customer is not automatically the effectivity date of a design revision. The first belongs to the commercial or production plan. The second answers which product revision is eligible under the specified conditions.

An enterprise can define a rule connecting them, but that connection must be explicit. Otherwise, rescheduling a delivery could silently replace the product structure.

## Example 1. Increasing a gearbox order

The first released revision contains 10 gearboxes and has been handed over to production. A week later, the customer increases the quantity to 12.

The specialist opens the order's working content, changes the quantity and checks requirements again. After approval, a new state is published; the enterprise's rule determines whether a new engineering revision is also needed. The first snapshot remains evidence of the handover of ten gearboxes. A handover of the complete plan for twelve must explicitly replace the previous plan, rather than add twelve to ten. An additional handover of two units is possible only after the host product has established a separate scope and quantity basis; the snapshot does not calculate the order's “remainder” itself.

## Example 2. A new revision of a purchased bearing

While a pump order was being planned, procurement approved a new bearing revision with a changed supplier. The live order discovers a new eligible alternative and shows the difference.

If nothing has yet been handed over to production, the specialist can accept the new bearing revision in the current preparation. If the first lot has already been handed over, the old snapshot remains unchanged. For the remaining portion, a new published order state or a separate allocation in the host product is established first; a new snapshot is then created through a separate decision. A new engineering revision of the order is not mandatory for every such edit.

## Example 3. Changing a product and order together

For a machining center, the designer adds a reinforced bracket, the manufacturing engineer changes the welding route, and the manager refines the number of tooling kits. All changes are prepared in one workspace.

Before release, the participants see a coordinated future result. If the design content has not received the necessary authorization, the order must not present it as an approved production basis. After joint approval, the selected states of the participants are published. A separate explicitly authorized operation creates the exact handover snapshot; both records can be created through one user action without mixing their meanings.

## Example 4. Rescheduling without changing the product

Delivery of two machines moves from March to May. If the delivery date is stored in ERP and does not participate in effectivity, the engineering structure stays unchanged. If the enterprise uses the manufacturing month to select assembly revisions, the system shows the possible change and requires another check. Hidden automatic recalculation is not allowed.

## Open questions

- Which order states are mandatory for the selected enterprise process?
- Where are the customer, contract, dates, price, shipment and payment status held?
- Which event creates a new order revision?
- Is the complete new structure handed over, or only the difference from the previous handover?
- Which changes require renewed approval and signature?
- When does the live order prefer a current revision, and when does it retain a previously selected one?

## Acceptance criteria

1. Unfinished changes can be checked together before release.
2. The user distinguishes the change workspace from the approval state.
3. A new engineering revision does not silently change a structure already handed over.
4. Each significant handover is linked to a particular published state of an order's engineering revision.
5. Recalculation shows differences and their reasons.
6. Rescheduling does not change the engineering structure without an explicit effectivity rule.
7. The history shows who released a new revision, when and why.
8. Full, partial, rejected and unknown external acceptance outcomes have different visible actions.
9. External delivery state belongs to the host product, and a safe retry is allowed only under an explicit integration contract.

## Implementation status

A versioned order, independent workspaces and contexts, joint publication and a separate handover snapshot are established in the target architecture. The complete order release process, comparisons between recalculations and links to the enterprise approval workflow belong to later stages and to the host PLM system.

## Related documents

- [[Revisions, changes and snapshots|Changes-and-evidence]]
- [[Exact structures and order publications|Order-exact-publication]]
- [[Replanning and deviations|Order-replanning]]
