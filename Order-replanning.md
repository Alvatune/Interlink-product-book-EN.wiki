# Replanning, replacements and change history

> Target process as of 6 September 2026. Replanning changes future obligations but does not rewrite earlier publications, external-system responses or manufacturing facts.

## Why replanning must be explicit

An order rarely stays unchanged after the first handover. The customer increases the quantity, a supplier discontinues a component, the designer releases an improved revision, the manufacturing engineer changes a route, or the shop floor reports an actual deviation.

Two extremes are dangerous: freezing the live order forever, or silently recalculating a result already handed over. In Interlink, a new requirement is first recorded as a working change. The system shows the difference, the user makes decisions, and a new immutable state is then published, followed where necessary by a separate business handover. A new engineering revision of the order is created only under the enterprise's domain rules, rather than after every save.

```mermaid
flowchart TD
    A["Previous published state"] --> B["Previous exact snapshot"]
    A --> C["Working order change"]
    D["New revisions, rules, availability and requirements"] --> C
    C --> E["Rebuild the proposed result"]
    B --> F["Comparison"]
    E --> F
    F --> G{"Decisions checked and confirmed?"}
    G -->|"yes"| P["Publish the approved state"]
    G -->|"changes needed"| C
    G -->|"rejected"| X["Do not create a new issue"]
    P --> H["New exact snapshot of a separate issue"]
    B -.->|"remains unchanged"| H
```

## Types of change

- Adding or removing an order position.
- Changing quantity.
- Changing a configuration or an individual option.
- A new revision of the same product or document.
- Selecting an alternative or replacing with another catalog entity.
- Changing the route, site or supply method.
- Changing a material or labor norm.
- Dividing delivery into stages.
- An authorized actual deviation for an instance.

The system must distinguish these reasons. “The structure changed” tells a specialist too little.

## Recalculation and comparison

Rebuilding the result must not immediately create a new handover. The user first receives a comparison showing:

- which positions were added and removed;
- where the engineering revision or its selected content changed;
- where a domain alternative or route changed;
- how quantities, materials and labor requirements changed;
- which previously accepted decisions are no longer eligible;
- which manual positions have lost an unambiguous connection to the new structure.

Saving working content leaves the previous published data visible to other users; shared viewing of the future structure is enabled explicitly. A new state is published only after the required checks. Creating an issue snapshot is a separate authorized action that may take place together with publication, but must not arise as a hidden effect of saving.

## Stable matching of positions

Old and new structures cannot be matched solely by line sequence number or part designation. The same part can occur in several places. To explain differences, Interlink uses position lineage and the complete occurrence path.

The user sees a domain address, for example: “Second delivery-stage package → machine No. 3 → tool magazine → drive → coupling”. It includes the exact bundle, root and complete path: a coupling name alone, or an identical chain in another order, does not identify the same location. The system retains a link between the old and new addresses where the structure of the change proves that relationship.

If a design restructuring destroys the old path, the system must not silently attach a manual decision to a similar part. The decision is marked as having lost its basis and requires confirmation.

## A change for one order only

Sometimes an order requires a one-off deviation: a special nameplate, an additional test or a temporary material replacement. Such a decision may apply only to a particular order or instance and must not automatically change the standard product definition.

If the deviation needs to be repeated, the enterprise decides whether to define a configuration, a new revision of the source product or an independent exact product.

A replacement authorization in a library does not switch every order. One order may retain the standard bearing, while another selects a set consisting of “a different bearing type and a retaining ring”. Each selection identifies its own quantity scope, exact authorization edition and application locations. Before application, the complete set and mandatory constraints are checked, including the properties of participants' already selected content. A negative result does not cause a hidden fallback to another engineering revision.

## Example 1. Gearbox quantity increases from 10 to 12

The first handover contains ten gearboxes. The customer adds two more. A working order change shows the quantity difference and recalculates material requirements. After validation, a new state is published without erasing the earlier obligation.

The host product chooses the handover method. For a complete new result, it creates a handover root for 12 units. For an additional instruction, it creates a separate root or explicit allocation for 2 units and verifies that it does not overlap the previous handover of ten. Only then does Interlink fix that root in a snapshot. The snapshot does not itself split an order line or calculate the remainder. The previous snapshot is retained.

## Example 2. A bearing is discontinued

Five of ten gearboxes have already been assembled. The primary bearing is unavailable for the remainder, but an alternative with a different retaining ring is authorized.

The system shows the replacement catalog entity, the affected child part and the change to the document package. The manufacturing engineer confirms the new assembly route. The host product creates a separate handover or allocation for the remaining five and demonstrates that it does not overlap the first five. The new snapshot fixes the already defined root of this handover; it does not itself carve out the quantity. The physical instances of the first five retain their original genealogy.

## Example 3. A route moves to another site

Pump housings were to be machined at plant A, but its equipment has stopped. Plant B uses another route and different fixtures.

The housing's engineering revision does not change. Rebuilding the result shows changes to operations, documents, labor requirements and tooling preparation time. After approval, a new production handover is created and linked to the original reason.

## Example 4. A cabinet design is restructured

The designer combines two mounting panels into one. In the old order revision, one panel had a manual instruction to “manufacture at the subcontractor”.

The new structure has no corresponding old position. Interlink marks the decision as having lost its unambiguous location and asks the planner to determine the supply method for the new combined panel. The decision must not be carried over automatically just because the material matches.

## Example 5. A one-off installation hole at the customer's site

The customer requests an additional mounting hole for one machine. If this is an authorized one-off deviation, it is retained in the order position and production documents for that particular instance. The standard machine bed does not change.

If the requirement becomes standard, the designer creates a new revision or configuration. History shows the transition from a one-off order decision to a standard design decision.

## Example 6. An unknown handover does not become unallocated quantity

Of ten pumps, six have already been accepted by the enterprise's own plant, and two more have been handed to a subcontractor, but the response was lost. The order is reduced to eight. Those eight are already allocated: six are confirmed, and two require reconciliation. Replanning does not create eight unallocated pumps afresh or send the two with unknown outcomes to a second subcontractor.

If two planners change allocations concurrently, the system checks the combined total across all related states and handovers. Success of one change requires the other to recheck its basis. Reducing the quantity to seven requires an authorized cancellation or another resolution; a negative remainder is not a valid solution.

## Example 7. A manufacturing norm table and coating authorization change

Cold-climate frames used an approved edition of coating-consumption norms and a compatibility check for “frame material × environment × coating system”. The reference norm is later corrected. The earlier production bundle remains explainable using its own edition. For a new issue, the user sees the consumption change and checks the manufacturing engineer's carried-over manual adjustment: it must not be attached unconditionally to a new row solely because the name is the same.

If, however, the quality department withdraws the coating's authorization for that environment, this is more than a new reference-data edition. A new application must check the current prohibition. The system identifies affected orders and instances, but does not change the old snapshot or declare the physical coating already replaced. A separate decision is made for frames already manufactured.

## Rework means actions, rather than negative parts

A modernization program may require removal of the old drive, installation of a new drive together with a plate, and reworking holes in the frame. These actions have different roles and verifiable preconditions. A record of “minus one drive” is insufficient: it does not explain which installed instance to remove, where to install the new one or what to change in the retained frame.

Publishing the program does not mean it has been executed. The operator records actual actions, quality accepts the facts under enterprise rules, and only then does the actual configuration change. Repeated registration does not remove the same drive twice; a conflict with an already changed instance requires investigation.

## Managing deviations

For each deviation, retain:

- the initiator and reason;
- the scope: order, part of the quantity, lot or instance;
- affected positions;
- the authorizing document and approvers;
- the validity period;
- the impact on documents, routes and manufacturing norms;
- a link to the subsequent as-built configuration.

## Open questions

- When does a change require a new order revision, and when is a new production statement sufficient?
- How does the enterprise define an additional handover?
- Can only the remaining quantity of one position be changed?
- How long does a manual decision survive the appearance of new revisions?
- Which deviations are permitted after manufacturing starts?
- Who confirms manual positions that have lost their connection?
- Should the impact on already created ERP/MES jobs be assessed automatically?

## Acceptance criteria

1. Recalculation does not change the previous snapshot.
2. The comparison distinguishes quantity, revision, catalog entity, route and manufacturing norms.
3. The user sees the reason and domain path of every change.
4. A decision for a vanished position is not transferred by guesswork.
5. An order-specific deviation does not automatically change the standard product definition.
6. Replacement for part of a quantity is represented by a separate handover root or explicit non-overlapping allocation; the snapshot only fixes this scope.
7. An actual deviation is linked to its authorization and specific instances or lots.
8. A new state continues to account for earlier obligations, including unknown acceptance; concurrent allocations do not double the quantity.
9. Carrying over a manufacturing norm, manual adjustment or replacement checks its original basis; withdrawal of an authorization does not automatically rewrite history or remove installed equipment.

## Implementation status

Order revisioning and immutability of past handovers are accepted target contracts. Detailed comparison, transfer of decisions, replacement scope and deviation management still require domain implementation and acceptance scenarios.

## Related documents

- [[Order lifecycle|Order-lifecycle]]
- [[Instances and as-built configuration|Order-units-lots-as-built]]
- [[End-to-end scenarios|Order-end-to-end]]
- [[Approved replacements|Allowed-replacements]]
- [[Compatibility matrices|Compatibility-matrices]]
- [[Reference tables|Reference-tables]]
