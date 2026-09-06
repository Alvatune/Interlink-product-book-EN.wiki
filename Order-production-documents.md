# Production statements, documents and reports

> Target model as of 6 September 2026. A production statement is independent production content; saving, publication, signature, delivery and execution are not combined into one status.

## A production statement is an independent document

A production statement is not another name for an order and is not merely a printout of its structure. The target is an independent production document with revisions, its own record, number, structure, source document, working content and published states, checking, approval and signature.

A production statement records a representation of the task suited to production. It has its own lifecycle and may include product structures, documents, additional lines and production explanations. Its relationship to a production order and snapshot varies between enterprises: a statement may prepare the production order, develop alongside it or be generated from a handover that has already been accepted.

```mermaid
flowchart TD
    A["Engineering content of the order"] --> V{"Enterprise process"}
    V -->|"Statement prepares production order"| C["Production statement: an independent document with revisions"]
    V -->|"Statement and production order develop in parallel"| C
    V -->|"Statement is generated from handover"| B["Exact handover snapshot"]
    C --> D["Check, approve and sign the production statement"]
    D --> E["Link to the production order"]
    E -.->|"where applicable to an exact handover"| B
    B --> F["Reports, document package and ERP/MES data"]
```

## Distinguishing the results

| Result | Purpose | Can it have its own revisions? |
|---|---|---|
| Engineering order and its published states | Describes demand and order-specific decisions | Yes; a new state need not receive a new engineering revision |
| Exact snapshot | Provides evidence of the complete structure of a particular handover | No; a correction creates a new snapshot |
| Production statement | Manages a production document, its approval and presentation | Yes |
| Document package | Delivers the exact published content of selected drawing, model and instruction revisions | Generated anew according to handover rules |
| Report | Presents materials, labor or external-system data in a specified form | Usually reproducible from the source snapshot and template version |

## Production statement content

The exact form depends on the enterprise, but the product model must support:

- number, name, purpose and responsible people;
- a link to the production order and, where the process requires it, to the snapshot of a particular handover;
- the structure of production lines and quantities;
- the engineering revisions and exact published states of required documents;
- working content and published states;
- a source document or a template for filling in content;
- completeness checking;
- approval and electronic signature;
- a printed or electronic representation;
- a link to a replacement or corrective production statement.

If a production statement must include structure and documents, independent content or an evidence bundle is prepared for it. This must not be equated with the structure snapshot. If the statement relates to an exact handover, a particular published state of the statement's engineering revision is linked to its snapshot; in processes where the statement prepares the production order or develops alongside it, this link appears later or is not required. An Interlink snapshot stores positions, selected engineering revisions and their exact published states, but does not copy every file, document and attribute.

For an exact issue, “a particular revision of the production statement” means a particular published state of its content. Pinning only the engineering revision does not provide this precision. Required files, route editions, norms and calculation rules are retained in a linked supporting evidence bundle, so that a previous statement does not have to be reconstructed from today's data.

## From a source document to an independent statement

A manufacturing engineer selects a source document, checks which properties and lines to carry over and creates an independent production statement. The new statement retains its provenance: the exact state of the source document from which lines were taken, which objects were reused and which were newly created. Matching structure does not transfer the earlier statement's valid signatures, approvals, number, delivery or execution facts. The new statement follows its own process; numbering and permission rules are set by the enterprise.

During preparation, an ordinary save keeps working data in its working state. An approver examines explicitly presented content, while other users continue to see the previous published state unless they have access to a shared working view. Applying the change publishes a new state of the selected engineering revision; creating a new engineering revision is a separate decision.

For production lines, **exclusion**, **hiding excluded lines on screen** and **removing previously excluded lines from the current structure** are distinct actions. Hiding affects presentation only. Exclusion states that the demand does not belong to this result and retains the reason. Removal from a new working structure does not erase the old published statement. None of these actions requires a negative part quantity.

## Engineering and manufacturing document package

For each included position, the required documents must be determined: drawing, three-dimensional model, technical requirements, machine program, operation sheet and inspection instruction. The exact package fixes the document's published state and the necessary file content. The document state may be included in the snapshot graph, while the file and its signature are retained as separate evidence in the linked package.

Readiness checking must distinguish:

- a missing document;
- a document that exists but has not reached an authorized state;
- a required representation that has not been generated;
- a document that is not applicable to the selected variant;
- several documents whose selection is ambiguous.

## Reports are not the source of truth

A materials statement, labor calculation or export for 1C is a representation of an exact result. It should be linked to:

- the source snapshot;
- the exact state of the production statement and the form or template version;
- the generation time;
- parameters and filters, rounding rules, units, the norms used and the generation tool;
- the author or generation service.

With retained supporting data and a compatible generation tool, the report can be generated again. This is not a promise to recover a lost signed file from a template name alone: the signed representation is retained separately, and regeneration creates a new result. If the form changes, the new report does not change the historical snapshot or silently replace the earlier signed document.

A “show purchased parts only” filter is permitted for a report and is retained as a parameter. It does not authorize cutting in-house parts out of the complete source snapshot while continuing to call it the complete structure. A derived statement or report may be linked to the exact source state without changing that state; the creation of a new result is not a hidden edit to the old production statement.

## Example 1. A production statement for ten gearboxes

The order contains ten gearboxes of one variant and two spare-parts kits. In this example, the enterprise process creates the production statement after the exact structure is prepared; this is one permitted sequence, not a universal rule. The statement includes the gearbox assembly structure, in-house parts, purchased positions, routes, drawings and a separate spare-parts-kit line.

Checking finds that the mandatory output-shaft inspection sheet is still working content. Work on the production statement can be saved and continued, but official issue is blocked until eligible published content or an authorized decision provided for by the profile is available. A general “approve” button does not bypass non-waivable requirements. After checking, a new state of the production statement is published and a signature is applied to specified exact content; the enterprise determines the precise order of these steps.

## Example 2. Control cabinet data for 1C

A report for an accounting system such as 1C must be generated from the order structure, accounting for the quantity within the branch and the quantity of the entire order. For five identical cabinets, the system calculates total demand for devices, wire and labor norms.

The report retains its link to the exact snapshot and calculation rules. If the wire is later replaced with a newly approved type, the earlier report remains explainable, and a new report is generated for the next published state of the order.

Wire mass or length may be determined from an indexed reference dataset. The report metadata retains the row edition used, units and rounding. A finished total in the file does not replace the calculation's provenance. See [[Reference tables|Reference-tables]].

## Example 3. A machining center documentation package

Assembling the center requires assembly drawings, electrical diagrams, a connection table, drive setup programs and test instructions. Some documents relate to the base product; others relate only to the order-specific robotic loading system.

The system includes documents according to the applicability of the selected configuration. The standard manual-loading instruction is excluded with an explanation, while the instruction for safe robot operation becomes mandatory.

## Example 4. Correcting a pumping station statement

An error in the painting process instruction is found after the production statement is released. The original published state of the statement is not edited. Corrected document content is prepared, followed by a new state of the statement or an independent corrective statement according to enterprise rules. New engineering revisions are needed only when the corresponding business decision is made. The link shows the reason, scope and production lot that received the correction. Sending the corrected statement does not yet prove that the shop floor accepted and carried it out.

## What remains in the host system

Interlink provides exact structure, revisions, provenance and checks. Production statement records, numbers, templates, approval workflows, electronic signatures and print forms are implemented by a PLM domain module or a connected service. This allows different enterprises to retain their procedures without embedding one process in the shared core.

## Open questions

- When are several production statements created for one order?
- Is a production statement a full copy or a set of references with archived representations?
- Which documents are mandatory for different product and operation types?
- How are the production statement signature and authorization of the exact snapshot related?
- Can only part of a production statement be corrected after production starts?
- Which regulated reports must be issued without changing their familiar form?
- Who owns numbering, templates and the retention period?

## Acceptance criteria

1. The production statement exists separately from the order and snapshot.
2. The production statement has its own revisions, record and publication process.
3. All documents in a published package are fixed to exact published states of their engineering revisions.
4. A missing or insufficiently mature mandatory document is identified before handover.
5. A materials report explains quantities by branch and by order.
6. Regenerating a report does not change the source snapshot.
7. Correcting a production statement retains the link to the replaced document and affected production.
8. The enterprise process determines the sequence of the production statement and production order; linking a statement's exact published state to a snapshot is mandatory only for an applicable exact handover.
9. Copying a source document does not transfer its signatures, delivery or execution facts to the new statement.
10. Excluding a line, hiding it and removing it from new content are distinct actions; a report filter does not weaken the completeness of the source issue.
11. Regeneration does not replace an earlier signed file, and norm tables and other mandatory supporting data have exact retained editions.

## Implementation status

Production statements and reports are mandatory target capabilities. Detailed contracts have been accepted for independent production statements, copying source documents, exact report supporting data and publication. This is not yet a ready user interface: approval, signatures, forms and the full production process require domain implementation. The precise sequence of the production statement and production order, numbering and mandatory package are refined during enterprise analysis.

## Related documents

- [[Exact handover structure|Order-exact-publication]]
- [[Routes and norms|Order-routes-and-norms]]
- [[MRP, ERP/MES and long-running operations|Order-integration]]
