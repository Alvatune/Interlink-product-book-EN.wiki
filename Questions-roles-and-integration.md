# Roles, permissions, processes and exchange with other systems

## Why these functions cannot be tested separately from domain data

A user's outcome depends on more than the object and revision. It matters who may see or change data, on whose behalf an action is performed, who approves the result and which system is the source of truth. Interlink need not implement workflows, email or every connector itself, but its data and commands must participate safely in these processes.

## 1. How should the organizational structure affect users' work?

**Main question.** Which concepts are used: user, employee, department, organizational position, appointment to a position, temporary acting appointment and working calendar? Which system is the source of this information?

**Why we ask.** Authority to sign or receive an assignment often belongs to an organizational position rather than a particular user. A personnel move must not change the meaning of an earlier signature.

**What to ask to see.** An employee's appointment to a position, a temporary substitute during leave and viewing an old document after the employee has moved to another department.

## 2. How are conflicting permissions and prohibitions resolved?

**Main question.** Which permission levels exist: enterprise, department, project, type, object, revision, relationship, archive and role? Which takes precedence when permission and prohibition both apply, and is the result the same in the desktop client, web interface and data exchange?

**Why we ask.** The formal existence of a role model does not guarantee consistent visibility. In the target Interlink design, lack of access does not become a missing part or permission to select another accessible revision instead. This also applies to history, reports, saved results, tables and agent context. An acceptable restriction message must be defined without disclosing restricted content.

**What to ask to see.** One conflicting-permissions example for a project designer, an archive employee and an external contractor. Then revoke access and repeat the read of an old snapshot and a previously found result. Separately examine a search concluding that “there are no prohibited combinations”: the absence of visible rows must not turn an incomplete view into confirmation of compatibility.

## 3. Which approval workflows are actually used?

**Main question.** Which types of processes and assignments exist, how are participants selected, and where are there parallel branches, returns for revision, escalations, substitution and renewed approval after content changes?

**Why we ask.** Interlink separates the state of engineering data from the state of the process. We need to understand which commands a process permits and which exact content was approved.

**Example follow-up.** A manufacturing engineer and the quality department review a housing change simultaneously. Following a review comment, only the material is changed. Establish whose approvals are invalidated and why.

## 4. Which actions require a signature or an explicit human decision?

**Main question.** Where are ordinary permissions sufficient, where is confirmation by the responsible person required and where is an electronic signature needed? What may be delegated, for which scope and duration, with or without permission to delegate further? How should the actual actor, initiator and person on whose behalf the action was performed be shown, including for an automatic run with no human initiator?

**Why we ask.** Separating the actor from their authority is already an accepted decision. The question concerns organizational rules: which decisions may be delegated and how that delegation ends. Content approved yesterday does not replace a check of today's authority to perform the action. The causal link “launched by this employee or agent” is not in itself permission.

**What to ask to see.** Releasing a drawing, authorizing a fallback revision, approving a production statement and an urgent deviation from the process.

## 5. Which assignment, notification, email and calendar functions are mandatory?

**Main question.** Which assignments must users receive in the application, which deadlines are calculated using working calendars, and how do reminders, shared assignments, external email and repeated notification delivery work?

**Why we ask.** These functions may belong to Alvatune or an external service, but users must retain a unified view of their work and the link between an assignment and the exact object or change.

**Example follow-up.** An assignment to approve a change goes to a temporary substitute, the deadline moves because of a public holiday and the email is sent again after a failure. One domain outcome must be preserved without duplicating the decision.

## 6. Which external systems participate, and who owns each kind of data?

**Main question.** Which computer-aided design (CAD), enterprise resource planning (ERP), manufacturing execution (MES), accounting, archive, catalog, engineering calculation, human resources and external portal systems must Interlink interact with? For each kind of data, which system creates it, changes it and provides final confirmation?

**Why we ask.** A table of exchange directions is insufficient. A matrix of authority is needed: for example, the product lifecycle management system creates a product, the resource planning system confirms stock and the production or service system confirms actual installation.

**What to ask to see.** One complete exchange each for a product, an order, a document and the organizational structure, including the acknowledgment and correction of an error.

## 7. How are retries, delays and ambiguous exchange outcomes handled?

**Main question.** What happens if a message is sent twice, arrives out of order, is only partly processed or the connection breaks after the operation is completed but before acknowledgment?

**Why we ask.** Simply repeating a request can create a second order or a second revision. The system must recognize an operation already completed or refer it to the responsible person for investigation.

**Example follow-up.** The resource planning system has accepted a production order, but the acknowledgment is lost. How can the actual outcome be established, who is authorized to resolve the discrepancy and how can duplicate order creation be prevented?

## 8. Are there distributed sites, offline work and subsequent reconciliation?

**Main question.** Do sites exchange packages, work temporarily without connectivity and independently change the same object? How is the source of truth determined and a conflict resolved when connectivity returns?

**Why we ask.** Remote viewing, a federated reference and transfer of authority to make changes are different scenarios. They cannot be reduced to a single synchronization operation.

**What to ask to see.** Handover of a set to a branch or subcontractor, a local change and return of the result to the central system.

## 9. How are restricted packages for suppliers and subcontractors prepared?

**Main question.** Which data and files may be shared with an external organization, how are the package's exact contents, access period and recipient recorded, and what happens after the source data changes?

**Why we ask.** An ordinary export without a snapshot and permissions can accidentally disclose additional documents or leave a supplier using an old revision without notification.

**Example follow-up.** A subcontractor receives a housing, drawing, technical requirements and permitted materials, but must not see the machine tool's entire structure. A drawing change requires a clearly defined additional handover.

## 10. Which user-facing tools must preserve equivalent outcomes?

**Main question.** Which tasks are available only in the desktop client, which in the web interface and which are performed through external applications? Is complete feature parity required, or is an equivalent domain outcome sufficient?

**Why we ask.** The interface must allow each role to perform critical operations without knowing the platform's internal design. Accessibility requirements for users with disabilities also need to be agreed separately.

**What to ask to see.** A “role — task — user-facing tool” matrix and one task for which today's interfaces produce different results.

## Outcome of the discussion

The discussion should establish organizational concepts, rules for conflicting permissions, mandatory workflows, the boundaries of human decision-making, owners of external data and negative data-exchange scenarios.

## Related material

- [[Orders and production|Orders-and-production]]
- [[Changes and verifiable history|Changes-and-evidence]]
- [[Performance and agents|Performance-and-agents]]
- [[Safe agent actions|Agent-safe-actions]]
- [[How we work with sources|Trust-and-sources]]
