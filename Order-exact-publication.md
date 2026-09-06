# Exact order structure and publications

> Target contract refined on 6 September 2026. Publication, delivery, acceptance and actual execution have independent bases and states.

## Why a separate handover snapshot is needed

The live order answers: “What does the enterprise currently intend to manufacture or supply?” A published, durable order snapshot answers a different question: “What complete, exact structure was fixed for this official handover?” It is published **before** external delivery and becomes that delivery's immutable content. The host product, rather than Interlink, separately tracks delivery status: whether the structure has been sent, accepted in full, accepted in part, rejected or has an unknown outcome.

These answers cannot be retained solely in one mutable view. After new product revisions, configuration rules or routes are released, today's result may differ from yesterday's. Production, the accounting system and the auditor need the previous result to be reproducible.

For every independent official publication, Interlink therefore creates a **durable snapshot of the complete, exact structure of the selected order scope**, on an explicit command from the host product. Retrying delivery of the same publication does not recreate the snapshot. The snapshot fixes what is intended for sending; a separate host-product record confirms what actually happened at the recipient.

```mermaid
flowchart TD
    A["Live order<br/>selected state"] --> B["Validation: structure is unambiguous, complete and eligible"]
    B --> C["Production snapshot published<br/>15 May"]
    C --> C1["Delivery and production acknowledgement"]
    B --> D["Snapshot for 1C published<br/>16 May"]
    D --> D1["Delivery and 1C acknowledgement"]
    A --> E["New published state<br/>after bearing replacement"]
    E --> F["New production snapshot published<br/>22 May"]
    C -.->|"not recalculated"| F
```

## Types of snapshot

| Type | Purpose | Can it be replaced or deleted? |
|---|---|---|
| Structure baseline snapshot | An approved configuration for a release or another engineering basis | Ordinary changes are prohibited; a correction creates a new snapshot, and retention is governed by obligations |
| Order snapshot | A durable, exact handover of one official order scope | Ordinary changes are prohibited; a new business publication gets a new snapshot, while delivery retries use the existing one |
| Technical projection | A view that accelerates reading | Yes; it can become stale, be rebuilt and be deleted |

A report, archive export or file package that the host product generates from a snapshot does not form a fourth snapshot **type** in Interlink. Each independent official publication gets its own snapshot even if its content matches another. The enterprise explicitly defines what constitutes a new business publication: another delivery stage, purpose, quantity scope or recipient. Identical files or a new network-attempt number cannot establish this alone. The earlier snapshot is used to regenerate a view and redeliver the same intent under confirmed duplicate-prevention rules.

## What the snapshot includes

The snapshot and related publication data must make the fixed result understandable without repeating selection:

- the exact published order state and handover purpose;
- calculation conditions: effectivity date, series, enterprise and other relevant attributes;
- the root of one official handover and its explicitly defined quantity;
- the entire tree of included positions down to the required terminal objects;
- specific published states of engineering objects, rather than revision numbers alone;
- significant position data: number, quantity and unit;
- accepted alternatives, substitutes and replacements;
- brief selection reasons and warnings;
- creation time, author and recipient;
- a link to the production statement, if applicable to this handover, and to a report or message to an external system.

The snapshot fixes the exact graph, but does not copy every document, file, route and attribute of the selected objects. A production issue adds an **exact evidence bundle**: the route states, manufacturing norm editions, compatibility rules, replacement decisions, documents, files, units and calculation rules used. Each mandatory supporting input either already belongs to the exact graph or is retained as a separate immutable dependency of the bundle.

A link to “the manufacturing norm table on a network drive” is therefore insufficient. The actual content read and the ability to interpret it must be retained. A checksum helps verify a file, but does not replace its bytes. If mandatory material is lost, the system must report incomplete evidence rather than substitute today's file under an old date.

A detail view may show this information together, although the recipient, production order, production statement, message format and delivery status belong to the application-level order module, rather than the snapshot tree itself. For historical reproduction, the future implementation also retains the means needed to read earlier models. This is a mandatory target requirement, not an existing capability.

## Precision requirements

### Completeness down to terminal positions

Pinning only the top-level product is insufficient. If a link below it still says “select the current revision”, the earlier result will cease to be reproducible. Moreover, a hard binding to engineering revision “05” does not itself retain that revision's content: new published states may appear within it. In the snapshot, every required occurrence leads to a particular published state. Working material may be retained for analysis, but does not replace the required released content of the official order.

### No ambiguity

If two equally eligible bearing alternatives remain, the handover is not exact. The user, an enterprise rule or a separate authorized operation must select one alternative before publication.

This does not prevent saving a working production order with two alternatives. The strict gate applies to the selected issue scope. After content selection, the system additionally checks mandatory compatibility: individually eligible parts, firmware and routes must work together. “Revision found” does not yet mean “set authorized for production”.

### Integrity of the entire handover

If even one required branch has no eligible result, the snapshot is not created. Publishing “almost all” of an order while silently omitting the faulty branch is prohibited.

### Immutability

Once created, a snapshot cannot be edited or deleted through an ordinary operation. Correcting engineering content requires a working change, a new published state and a new business publication. A new engineering revision is created only through a separate domain decision. Links between publications show exactly what was replaced or handed over additionally.

Immutability does not mean indefinite retention of every copy. Retention periods depend on the bundle's purpose, enterprise requirements, customer obligations and active deletion holds. Controlled completion of retention must not destroy the basis of handovers, investigations or warranties that remain in force. Users must be able to distinguish “the content was changed”, which is prohibited, from “the retention period has lawfully ended”, which requires a separate procedure.

### Completeness independent of viewing permissions

Permissions determine who may create or read a snapshot, but must not remove branches inaccessible to its creator from its content. If the user lacks permission to form a complete result, the operation must be prohibited or performed by a dedicated trusted service. A partial snapshot creates a dangerous illusion of completeness.

A separately authorized data-disclosure projection with its own purpose and scope may be prepared for a supplier. It must not be presented as the complete original order. A historical signature and access to a snapshot also do not automatically grant permission to download every related confidential file today.

## What the user actually does

The planner first saves working changes and examines the calculation result. They then choose the delivery stage and quantity to issue, check differences from the previous handover and obtain the required approvals. Approval applies to the exact bundle, rather than a promise to “use whatever is current when the button is pressed”.

The enterprise chooses one of two explicit modes. In the first, the already approved exact bundle is published: a new, unused manufacturing norm edition does not change it by itself. In the second, publication additionally requires confirmation that selected live supporting inputs remain current; a change to them sends the result back for review. Both modes retain current mandatory prohibitions, such as a material withdrawal or a production-site ban. An earlier approval cannot bypass them.

At official release, the agreed domain changes, snapshot, required quantity allocations, operation receipt, mandatory audit record and delivery task are retained as one local action within the defined boundary. Failure of a mandatory part does not leave half a release. External sending takes place after a confirmed commit and may fail independently: the snapshot then already exists, while delivery still needs reconciliation.

## What a snapshot is not

| Concept | Difference from a handover snapshot |
|---|---|
| Order revision | Stores order positions and decisions, but not necessarily the full expanded structure down to terminal parts |
| Production statement | Has its own number, detail record, revisions, validation and signature |
| Report for 1C | Presents data in the recipient's required format; it can be regenerated from the snapshot |
| Archive file | Only one physical carrier, not a complete domain record |
| Exact product | An independent catalog entity with its own subsequent history, rather than evidence of one handover |
| As-built configuration | Shows what was actually manufactured, including authorized deviations |

## Why one order may have several snapshots

One published order state may have several official publications for different explicitly defined scopes or business purposes. Each independent publication gets a separate durable order snapshot. It remains the same “order snapshot” type, rather than a new artifact type. The host product generates the report for 1C and archive package from the corresponding snapshot. The production statement remains an independent document: it may exist before or alongside the snapshot and is linked to a particular handover only where applicable.

Changing only the report format does not require a new snapshot. A delivery retry uses the earlier immutable snapshot and a separate attempt record, rather than a new order obligation. Automatic retry is permitted only with demonstrated duplicate protection or reliable confirmation that the earlier effect did not occur. A new purpose or quantity scope requires a new business decision; changing the recipient is assessed under the enterprise's definition of an independent handover, rather than a universal hidden rule.

A new order state allows subsequent handovers to be prepared, but is not distributed automatically on save. Old snapshots are retained for the prescribed period to investigate production already started, customer claims and document reissues.

## Example 1. Handing a pumping station over to production

The order includes three cold-climate and two warm-climate stations. Before publication, two eligible seal materials are discovered for the warm-climate station. The snapshot is not created until the manufacturing engineer selects a material.

After selection, the host product defines the exact handover scope, and Interlink fixes both configurations and the engineering revisions and exact published states of all assemblies. Documents and routes are included in a separate production bundle. A month later, a new motor revision is released. It may enter a new order, but does not change the May snapshot.

## Example 2. A separate data handover to 1C

A production handover snapshot is first published for a batch of ten gearboxes. The following day, the enterprise establishes a separate official handover to 1C, so Interlink publishes a separate order snapshot for it even if the complete exact structure matches the production snapshot.

The 1C handover gets its own order snapshot and a host-product record identifying the report format used and when the system accepted the message. This is not a new snapshot **type**, but a second instance of the same order type for another official handover. If the report format changes later, regenerating the report for the same logical handover uses its previous snapshot; the production snapshot also remains unchanged.

## Example 3. Bearing replacement after production starts for five products

Five of ten gearboxes have already entered production with the old bearing. A replacement is authorized for the remainder because supply has ceased.

The first handover retains the original configuration. The host product creates a separate root for the additional handover or an explicit quantity allocation with no overlap with the first five. Where engineering content changes, the specialist also prepares and publishes a new order state. The new snapshot fixes the already defined root for the remaining five; the snapshot itself does not split an order line. History shows two different production handovers, rather than one rewritten order.

## Example 4. Archiving a machine package

At final handover of a machining center, the enterprise establishes an archive handover. If this is an independent official handover, its own order snapshot is published. The host product adds approved drawings, operating documents and the signed production statement. This export is an evidence package, rather than a separate “archive type” of Interlink snapshot. Regenerating the same export uses the archive handover's already published snapshot.

## User-facing result

The snapshot detail view should answer in plain language:

- which order, engineering revision and exact published state were fixed for handover;
- to whom and for what purpose;
- which structure and quantities were included;
- which conditions and decisions were used;
- whether there is a preceding handover;
- how the new handover differs from it;
- which documents, manufacturing norms, replacement authorizations and reports were used;
- the separate outcome of delivery and acceptance at the recipient.

## Open questions

- Which enterprise events count as a significant handover?
- Does the snapshot require a separate electronic signature, or is the related document's signature sufficient?
- How long are the referenced files and views retained?
- In which cases does the external contract accept a full plan, an addition, a replacement or a cancellation, and how are these commands linked to the complete snapshot of the selected scope?
- How should partial delivery and cancellation of part of an order be represented?
- Can one snapshot provide the basis for several production statements?

## Acceptance criteria

1. The snapshot contains specific published states throughout the mandatory tree.
2. Ambiguity or a missing result blocks the entire publication.
3. Access permissions do not turn the snapshot into an incomplete structure.
4. Changes to source data do not change the created snapshot.
5. One order revision may have several explicitly distinguishable handovers, and each independent official handover has its own snapshot.
6. A historical report can be linked to the exact source snapshot.
7. Users can see differences between two handovers without analyzing internal identifiers.
8. Regeneration uses the earlier snapshot; safe redelivery is possible only under a demonstrated external-system contract, while an independent business publication creates a new snapshot under the enterprise's declared rules.
9. A hard binding to an engineering revision is not presented as an exact state; mandatory manufacturing norms, routes, rules and files are retained with the production basis.
10. Saving a working edit does not publish the order; failure of a mandatory part of official release leaves no partial local result.

## Implementation status

The immutable order snapshot is established by an architectural decision. The basic snapshot model exists in Interlink's contracts, but full write support, multilevel structure expansion, business publication of orders, archive models and compatible readers belong to subsequent stages. External reports, archive packages, their delivery status and retention periods belong to the host product.

## Related documents

- [[Live order lifecycle|Order-lifecycle]]
- [[Production statements and reports|Order-production-documents]]
- [[MRP, ERP/MES and long-running operations|Order-integration]]
- [[Approved replacements|Allowed-replacements]]
- [[Compatibility matrices|Compatibility-matrices]]
- [[Reference tables|Reference-tables]]
