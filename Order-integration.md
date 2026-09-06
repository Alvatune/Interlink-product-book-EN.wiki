# MRP, ERP/MES and long-running operations

> This describes the target integration process as of 6 September 2026. The capabilities of each ERP/MES system and connector must be demonstrated by testing.

## Where Interlink's order responsibilities end

Interlink determines an exact, revision-aware and explainable order structure. It should not become a second ERP or MES.

- **MRP** is material requirements planning: calculating material and component demand while accounting for dates, inventory and supply rules.
- **ERP** is an enterprise resource planning and accounting system, such as 1C.
- **MES** is a manufacturing execution system that manages production on the shop floor.

These abbreviations are used because industry specialists are familiar with them. What matters in the product model is responsibility for data, rather than the system's name.

```mermaid
flowchart LR
    A["Interlink<br/>exact structure, revisions, effectivity"] --> B["Immutable handover snapshot"]
    B --> C["ERP / 1C<br/>orders, purchasing, inventory, cost"]
    B --> D["MES<br/>jobs, operations, execution"]
    B --> E["Archive and document package"]
    C --> F["Actual purchases and lots"]
    D --> G["Actual manufacturing and deviations"]
    F --> H["Traceable execution facts"]
    G --> H
    H -.->|"link without rewriting"| B
```

## Gross and net requirements

Interlink can derive **gross requirements** from the exact structure: how many parts and how much material are needed before accounting for inventory and purchase orders already placed. For example, ten gearboxes require twenty bearings of a particular configuration.

**Net requirements** answer the next question: how much must be ordered or manufactured after accounting for stock, reservations, work in progress, dates and other orders. This is normally the responsibility of ERP/MRP.

The documents must not promise that Interlink independently performs complete inventory netting or scheduling. It supplies exact initial requirements and receives linked facts in return.

## Quantity calculation

For an external handover, quantity must be explainable along the structure path:

- the quantity at the immediate position;
- the accumulated quantity within the branch;
- the quantity of the top-level product in the order;
- the total requirement for the whole order;
- the unit of measure and rounding rules.

If one bearing assembly contains two bearings, one gearbox contains two assemblies, and the order requires ten gearboxes, gross demand is 2 × 2 × 10 = 40 bearings. The report must make this calculation reconstructable.

## External handover

A consequential integration starts from an exact snapshot, rather than reading the “current order” on every retry. The outgoing message contains:

- the purpose and recipient;
- the source snapshot;
- positions, quantities, engineering revisions and their exact published states;
- required routes, manufacturing norms and documents;
- a stable handover identifier for outcome reconciliation and, where provided by the integration contract, duplicate protection;
- the data-format version;
- the time and author of initiation.

If the network connection fails, the host application retains the original intent and establishes its outcome. A retry without duplicate risk is allowed with demonstrated protection against repeat execution at the recipient or reliable confirmation that the previous effect did not occur. If the recipient's contract already guarantees repeatable processing of one command, a retry can rely on that guarantee; a separate preliminary lookup is not an end in itself. The handover identifier alone guarantees none of this.

A new attempt to send an existing instruction must be distinguished from a new business instruction. “Send the order for four pumps a second time” does not mean “manufacture four more”. A full handover, additional demand, replacement of an earlier instruction and its cancellation have different agreements with the recipient; they cannot be inferred from the sign of a quantity or a filename.

## How release is protected against a lost handover

When an official action must publish a bundle, allocate quantity and queue it for sending together, these local results are retained alongside the operation receipt and mandatory audit record. This applies regardless of whether Interlink or the host product controls the write. The system cannot first report “order released” and then hope that a later, separate write of the delivery task will complete in time.

After the local commit succeeds, a separate worker sends the already defined content externally. A lengthy send does not block editing of the entire order. If the response is lost, the user sees “handover outcome unknown”, rather than a false rollback of the published order. A timeout or a change of worker does not prove that the external instruction does not exist. Creating a new intent with a new identifier to bypass the uncertainty is prohibited.

## External-system response

ERP/MES may return:

- an external order or job number;
- acceptance status: accepted in full, accepted in part, rejected or outcome unknown;
- rejected records and understandable reasons;
- assigned production lots;
- actual quantities and dates;
- serial numbers;
- material lots used;
- authorized deviations and operation results.

The host product links the response to the original handover and tracks delivery and acceptance status; this is a separate domain history, rather than a change-package or snapshot status. It may be stored in the enterprise model on top of Interlink. The response supplements execution history but does not edit the “as ordered” snapshot. With partial acceptance, users see accepted and rejected positions, the reason and the next action: correct reference data, prepare a corrective handover, agree a separate quantity allocation or reconcile the outcome. The integration contract determines the action, rather than a hidden automatic retry.

A partial response may also differ within one line. Of four pumps, three are accepted, while the fourth is definitively rejected, awaiting clarification or has an unknown outcome. These are different states. Waiting and uncertainty do not free quantity for another plant. Repeating an acknowledgement of “three accepted” does not turn it into acceptance of six; a corrected response of “two accepted” is retained as a linked correction with a reason, without erasing the earlier message.

If a reliable response reports five pumps against an instruction for four, that fact must not be lost merely because it does not fit the plan. The system retains the evidence and shows the excess, but does not automatically increase the authorized quantity. Resolving this discrepancy requires a separate domain decision.

## Long-running operations

A large order may contain hundreds of thousands of positions and documents. Structure expansion, file-package preparation and external handover should not look like a frozen window.

If the host application implements dedicated user-facing tools for long-running operations, the target design should offer:

- a visible stage: structure analysis, document validation, report generation or handover;
- an available measure of processed volume, where it can be calculated reliably;
- intermediate warnings;
- the ability to stop waiting locally or cancel work not yet published, with a clear consequence;
- a final execution report;
- reconciliation of an unknown outcome and retries only under an explicitly agreed external-system contract.

Cancellation before completion must not leave a half-published snapshot. If the external system has already accepted the message, cancelling local waiting does not cancel the external order: a separate agreed operation is required.

## Example 1. A report for 1C for control cabinets

The order contains five cabinets. Interlink expands the exact structure and calculates gross requirements: devices, terminals, cable and labor norms. A message for 1C is generated from the snapshot.

1C accounts for stock and purchase orders already placed, creates internal orders and returns their numbers. After a failure, the connector follows its tested contract: it either safely repeats the same command with guaranteed duplicate protection or first reliably establishes the outcome. Without such a basis, automatic retry is prohibited because one identifier alone does not prevent a second order.

## Example 2. MES and actual gearbox manufacturing

MES receives the exact structure of ten gearboxes, their routes and the exact published states of document revisions. During assembly, it assigns factory serial numbers and reports the actual bearing lots.

A sensor replacement is authorized for one instance. Authorization alone does not yet change its genealogy: after confirmed installation, MES reports the actual sensor, position, time and inspection result. Only the accepted installation fact affects the “as built” configuration. The original order snapshot remains unchanged.

## Example 3. A large assembly line

The line package includes several stations, guards, robots, cable routes and thousands of documents. Preparation takes tens of minutes.

The host application shows the current operation and available intermediate information; an exact percentage is shown only where the total volume is actually known. An error found in a mandatory diagram stops the entire publication. After correction, a new attempt creates a snapshot only from a fully approved result; reuse of intermediate calculations depends on the implementation and is not a core guarantee.

## Example 4. Partial rejection by an external system

ERP accepts the product and materials, but rejects one position because of an unknown unit of measure. The host product retains “accepted in part” status rather than marking the handover fully successful. The execution report shows accepted and rejected parts, the reason and the required action.

If reference data is corrected in ERP and the original message is unchanged, the contract may permit a retry of the same intent. If message content must change, a separate corrective command is prepared with an explicit link to the earlier handover and its accepted scope. The old identifier cannot be used for a silently changed instruction. In both cases, already accepted positions are not counted again; until resolution, the user sees “accepted in part” and the specific next action.

## Example 5. A lost response when the order quantity is reduced

An order for ten pumps is divided as follows: six are confirmed accepted by plant A, two have been sent to a subcontractor without a reliable response, and two remain unallocated. The customer reduces demand to eight. After the change is approved, the unallocated remainder is zero: the two with an unknown outcome continue to occupy their scope. A newly published order does not clear handover history. Only confirmed rejection or authorized cancellation can provide a basis for reallocation.

## Manufacturing norms and reference data in exchange

Message content includes more than final numbers. To verify the calculation, the system retains which material-range reference edition, manufacturing norm table, formula and rounding rule were used. For example, ERP receives pipe consumption for twenty frames, while the manufacturing engineer can explain it using the exact mass per meter from the reference table. Correcting the reference table tomorrow does not recalculate yesterday's handover.

The exchange file remains a delivery format. [[Reference tables|Reference-tables]] and [[coordinate maps|Coordinate-maps]] support searching source data within the system, but reading a new row does not automatically update detail records or external jobs. Such synchronization is a separate, verifiable operation.

## Data ownership

| Data | Usual owner |
|---|---|
| Product revisions, structure, effectivity, exact snapshot | Interlink and the host PLM system |
| Commercial order, price, payment, shipment | ERP or sales system |
| Inventory, reservations, purchasing, time-phased requirements | ERP/MRP |
| Shop-floor jobs, operation execution, downtime | MES |
| Serial numbers and as-built genealogy | Shared production domain; ownership must be agreed |
| Signatures and approval workflows | Host PLM system or corporate service |
| Sending queue, delivery status, acceptance and reconciliation | Host product and its integration module |

## Open questions

- Which system owns the production order number?
- Does Interlink send gross requirements or an already aggregated production structure?
- Where are inventory netting and time-phased calculations performed?
- Which system creates instances and lots?
- How is partial message acceptance handled?
- How is an already accepted external order cancelled?
- Which 1C, ERP and MES formats are mandatory for the first integration?

## Acceptance criteria

1. Every external handover is linked to an exact snapshot.
2. If an integration claims safe retries, its contract explicitly defines the stable identifier, reconciliation of unknown outcomes and duplicate protection at the recipient.
3. Gross requirements are explained through the structure path and order quantity.
4. Inventory and scheduling capabilities are not attributed to the core without a separate module.
5. Partial rejection is visible and is not treated as full success.
6. Where user-facing tools are provided for a long-running operation, they show confirmed stages, the current operation and known reasons for delay; snapshot publication remains atomic and leaves no partial result.
7. ERP/MES facts supplement history without rewriting “as ordered”.
8. The mandatory delivery task, audit record and local release receipt are retained together; an unknown outcome cannot be bypassed by using a new command identifier.
9. Partial acceptance is accounted for by exact scope and quantity; a repeated response does not double the result, and a correction preserves earlier evidence.
10. Unknown acceptance does not free quantity, and replacement authorization is not presented as installation.

## Implementation status

Interlink's architecture places long-running operations and integration processes in the host system. Full requirements planning, exchange with 1C, ERP and MES, reliable delivery and return of execution facts are not implemented in the current prototype and require separate integration contracts.

## Related documents

- [[Exact handover structure|Order-exact-publication]]
- [[Production statements and reports|Order-production-documents]]
- [[Instances and as-built configuration|Order-units-lots-as-built]]
