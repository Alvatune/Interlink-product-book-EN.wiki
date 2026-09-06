# Committing changes, cancellation and recovery from errors

## What it means to commit a change

Committing makes a previously selected and validated result official. Before that, drafts are saved in the workspace, while the package determines which of them and which additional operations to apply now. The selection context determines which revisions to see during development. These are three different purposes: committing a package does not necessarily close the workspace or destroy the remaining work.

The central requirement is that the selected plan is committed **in full or not at all**. It may nevertheless include only the completed part of a workspace. A shaft cannot be released with a reference to an unpublished cover draft while leaving the cover outside that release: the dependent part must be included, an admissible published basis selected or the release postponed. Several truly inseparable packages are combined into an atomic publication set; sharing an author, context or change notice does not itself require such a set.

Committing a draft creates a new **published state of an engineering revision**. After an authorized correction, “Shaft drawing, revision 03” may remain revision 03 but acquire new exact content. The old content is retained for earlier signatures and handovers. Creating revision 04 is a separate action, not the automatic result of every save. Whether the revision may be corrected at its current lifecycle stage is checked separately.

The following describes the target workflow refined in September 2026, not an already completed user interface.

## The complete commit workflow

```mermaid
flowchart TD
    A["Exact selected plan"] --> B["Check authorization and basis"]
    B --> C{"Checks passed?"}
    C -->|"No"| D["Publish nothing"]
    C -->|"Yes"| E["Commit the plan atomically"]
    E --> F{"Outcome confirmed?"}
    F -->|"Success"| G["Show the committed result"]
    F -->|"Rollback"| D
    F -->|"Unknown"| H["Reconcile the same operation"]
    H --> F
```

The diagram shows the boundary of one commit. A separately authorized snapshot may be included in the overall plan, but does not arise automatically. External delivery begins from an already confirmed result and has its own status.

### 1. Checking authorization

The application establishes the user's identity, corporate roles, signature eligibility and the meaning of authorization. Interlink does not assign these roles itself, but at the write boundary it performs the connected mandatory checks of current permission, revoked authority and prohibitions. An old authorization is insufficient if the action is no longer allowed today.

The exact subject is checked at the same time: the selected drafts and operations, the model versions and rule editions used, and significant data and conditions. Authorization cannot be applied to different content. Authority checks, an unchanged plan and domain admissibility complement one another; none replaces the others.

### 2. Rereading the official basis

The system checks the expected published state of every engineering revision being changed. If another engineer has already published an edit, the old draft must not be applied over it. A basis conflict occurs; the draft is retained for comparison and deliberate transfer of changes. The enterprise may additionally enable exclusive checkout for editing, but a universal lock on the entire object for days at a time is not a required feature of Interlink.

### 3. Repeating domain checks

Checks cover mandatory data, permitted relationships, uniqueness, the absence of prohibited cycles, effectivity, bindings and mandatory process conditions. A persistent revision preference at a particular position does not have to be removed before release. Temporary development settings must not silently become a permanent decision: the plan must explicitly define what is published, what remains in the context and how its working references will continue after release.

### 4. Validating the complete future structure

Some errors become visible only when all parts are combined: two admissible replacements together create a conflict; a new assembly revision makes a position inapplicable; a multipart package leaves a required dependency unresolved. The resulting graph is checked, not each command in isolation. A set replacement accounts for all removed, added and retained positions and quantities. Two alternatives may be stored in the library yet be incompatible when applied together to the same order.

Validation continues after exact revision states have been selected: a suitable motor model does not yet prove that its terminal box is compatible with the selected cable. Rejection does not authorize the system to secretly choose an old state or another motor. The user receives an explanation and prepares a new explicit decision. Complex geometric calculations may require connected CAD software; Interlink does not infer every such constraint from a part name alone.

### 5. Atomic commit

If everything is admissible, the system simultaneously:

- creates new immutable states of the selected engineering revisions;
- applies changes to object records, relationships and lists;
- assigns engineering maturity and effectivity only through explicit package operations;
- selects a revision as the designated main or preferred revision only through a separate explicit operation, if the enterprise's configurable policy permits it;
- records provenance, the mandatory action history and confirmation of the exact result;
- retains the required intent to make an external handover, if it is part of the operation's contract;
- updates supporting views or marks them stale; a replaceable technical projection may lag and is not the source of truth;
- completes the selected package and participating drafts according to the plan;
- continues the contexts' working references under an explicit rule and leaves unpublished drafts in progress.

An intermediate state must not become available to ordinary readers. If the application controls the overall commit, it completes the entire prepared set as one local outcome or rolls it back in full. While the operation remains unfinished, prepared states and the snapshot are not official. If the completion response is lost, however, they may already have become durable: neither confirmed success nor the absence of publication may be declared before reconciliation. A confirmed rollback leaves no results from that attempt.

## What the user sees after success

The user interface shows:

- the commit number and time;
- new published states where revisioned content changed, and separately the committed operations on object records, relationships and statuses;
- the final comparison;
- the decisions on which the package was committed;
- warnings and confirmed exceptions;
- separately requested and published snapshots, together with the status of external handovers;
- the next process tasks.

A live view after the commit selects content under its own conditions: it may show a new published state, a retained draft or a previously selected exact basis. A historical snapshot does not update along with it. The interface must distinguish these modes and warn about a changed basis rather than silently alter the agreed result.

## What the user sees after rejection

After a confirmed validation rejection or rollback, this attempt has not changed official data. In a conflict, those data may have been changed by another successfully committed operation; the other party's result is not undone. The working package remains available for correction. If the outcome is unknown, the system shows “Awaiting reconciliation” and does not permit a new commit under another number until the previous result has been established. A supported automatic protocol may reconcile the same operation and continue it under the same intent; if there is insufficient evidence for a reliable decision, reconciliation is assigned to a responsible person. Until it is complete, the system claims neither success nor failure.

Diagnostics must answer four questions:

1. What exactly was not committed?
2. Which rule or external condition was violated?
3. Is it confirmed that official data did not change, or is the outcome still unknown?
4. What can the user do: correct the issue, update the basis, obtain a new approval, retry later or cancel the package?

## Typical reasons for rejection

| Reason | What happened | User action |
|---|---|---|
| Content changed after approval | The fingerprint no longer matches the authorized one | Review the differences and obtain approval again |
| The official basis changed | The published state of the engineering revision being changed no longer matches the expected state | Resolve the conflict and prepare a new change from an explicitly selected admissible basis |
| The continuation of a working selection is undefined | The plan leaves a reference to a draft being completed without a valid continuation | Explicitly define the context's new basis; do not automatically remove a persistent revision preference |
| The structure has no eligible revision | A complete snapshot is prohibited; committing the package itself checks all mandatory conditions of the selected profile and dependency integrity | Resolve the cause, or commit without a snapshot only if the selected plan itself is admissible; mandatory checks cannot be bypassed |
| A prohibited cycle appeared | New relationships created a cycle in the structure | Correct the structure |
| A significant basis changed | A declared currency requirement or a current mandatory permission was violated | Examine the specific dependency; a new unused rule edition does not itself invalidate the earlier approval of exact content |
| The overall commit outcome is unknown | The connection was lost before success or rollback was confirmed | Do not start a new commit under another number; establish the previous operation's outcome and use the prescribed recovery protocol |

## The approved set and mandatory currency requirements

Before approval, the meaning of the commit is defined. Authorization may cover release of exactly the set that was tested: a later designation of another motor as the main choice does not replace it. There may also be a requirement that specified current bases remain unchanged. If the decision depends on the current motor assignment, changing that assignment requires a new review.

In both cases, destinations being changed, current authority and mandatory prohibitions are checked again. A new quality prohibition can stop the commit even for an earlier approved set. A new unused edition of a reference rule, by contrast, does not itself invalidate the exact historical basis. See [[Approval subject and currency requirements|Change-package-preview]].

## Four different failures and the right recovery

Before the first attempt, the target mechanism binds a stable operation identifier to its exact intent. Confirmation is retained with a successful result so that the same commit can be recognized after a lost response. Matching the number is not enough: a different set of edits must not be committed under it. This contract has been accepted, but its complete execution still requires implementation. Four situations must be distinguished.

1. **Confirmed rollback.** It is established that the overall commit did not take place. A verifiable retry is allowed for the same intent; changing the content itself creates a new subject for preparation and, where necessary, approval.
2. **Concurrent write conflict.** A changed draft basis must be distinguished from a collision between simultaneous operations. In the former case, the edit is deliberately transferred and prepared again. In the latter, an authorized retry covers the entire necessary operation, including reading and validation, not merely the last failed write. The approved plan must not be silently changed to make a retry succeed.
3. **Unknown outcome of the overall commit.** The response was lost before confirmation. The interface shows “Awaiting reconciliation”. The system checks the same operation and its exact result against an authoritative source. A timeout, lack of access or empty response from a lagging data replica does not prove the absence of an effect. A new operation identifier must not be used to bypass the wait.
4. **Commit confirmed, but the outgoing message was not delivered.** The domain result is not repeated. The host product retries only delivery of the same message referring to the same result or snapshot.

```mermaid
sequenceDiagram
    participant U as User
    participant H as Host product
    participant I as Interlink
    U->>H: Commit the package
    H->>I: Prepare and commit the exact content
    I--xH: Connection lost before overall commit confirmation
    H-->>U: Outcome unknown: reconcile the previous operation first
    H->>I: Reconcile the same operation and intent
    alt Success confirmed
        H-->>U: Package Committed
        H->>H: Deliver the same message if needed
    else Rollback confirmed
        H-->>U: Nothing published, a verifiable retry is allowed
    else Reconciliation is not yet complete
        H-->>U: Awaiting reconciliation, commit is not repeated
    end
```

## The boundary of a joint operation with the host product

Interlink may participate in an overall final commit controlled by the host product. The domain decisions to “commit the package” and “publish the snapshot” remain distinct: each must be explicitly requested, separately prepared and validated, even if both results then receive one shared confirmation or one shared rollback.

The exact joint plan is prepared first. If snapshot publication has been separately authorized, its complete structure is also prepared and validated. Execution materializes the already approved set without hidden reselection. Until the overall operation is complete, both results await commit. One shared success makes them official; one shared rollback leaves neither. A lost response means an unknown outcome for both, not proof that nothing was published.

An external enterprise resource planning (ERP) system or manufacturing execution system (MES), however, usually does not participate in the same database commit. The correct behavior is therefore:

1. One confirmation of the overall operation commits the domain change and the separately authorized snapshot. The mandatory action history, result confirmation and handover intent are committed with them, not later.
2. If the required handover intent cannot be saved, the overall operation does not complete. This also applies to a standalone Interlink operation if handover is declared mandatory for it.
3. If delivery fails, only the same outgoing message referring to the same confirmed result is retried; the commit and snapshot creation are not repeated.
4. If the delivery outcome is unknown, the same message may be retried under a proven contract that protects the recipient from duplicate effects. If no such contract exists or it cannot establish the outcome, separate reconciliation with the external system is needed.

“Committed” must not mean “ERP has definitely accepted it” when no acknowledgment has arrived. Production acceptance, manufacturing and actual installation are also recorded separately: authorization of a replacement is not evidence of an installed motor.

## Ordinary cancellation before committing

The author or an authorized user selects cancellation and first receives a list of consequences:

- which drafts will remain in progress and which are separately proposed for abandonment;
- which new objects may be deleted and which are protected by dependencies;
- which prepared relationships and statuses will not take effect;
- which objects will be released from editing;
- which tasks and external expectations need to be closed.

Canceling the commit plan does not have to delete the workspace's drafts. The user separately chooses which materials to keep for other development and which to discard. If deletion is requested, the integrity of the entire selected set and retention obligations are checked. Official history and retained evidence are not destroyed; the reason for cancellation is saved.

## The difference between removing a working copy and canceling a package

A working copy of an existing object can be removed from an open package if the remaining operations retain their integrity. The object itself and its official history are preserved.

A new object can be removed with a simple command only in a narrow case: its preliminary record and first draft have no other engineering revision, somebody else's work, retained iteration or mandatory retention basis. If such dependencies exist, the command rejects the request. It does not automatically broaden the deletion; a broader action requires a separately validated plan and authority.

Canceling the entire package cancels its future commit. Discarding drafts and closing the workspace are separate actions with explicitly displayed consequences.

## Superseding editing rights for an urgent change

If the enterprise has chosen exclusive editing, urgent work may require reconsidering an earlier permission. In general, Interlink permits independent workspaces with subsequent conflict detection and does not require displacement whenever a second edit of an object is needed.

The user first sees the owner, purpose and consequences of changing permission. Revoking editing rights does not destroy the previous team's materials. The new work receives an explicitly selected basis, while retaining, transferring or deleting earlier drafts is handled through separate actions. Automatic cancellation of somebody else's entire package is not a universal rule.

Retaining some unfinished edits in a new package is possible only as a separate deliberate action with provenance checked again.

## Recovery after user error

If an error was made in the workspace, a participant can restore selected data from a named iteration. The source, current destinations and edits to be overwritten are shown first; a backup iteration retains the current content before replacement. Restoring only to a draft creates no published state and does not alter official history. Any subsequent release is a separate action.

If the erroneous package has already been committed, the database cannot simply be “rolled back in time”. A new corrective change is created that:

- explicitly refers to the erroneous result;
- first prepares working data and, when explicitly committed, creates a new published state of the required engineering revision;
- undergoes applicable validation and approval;
- retains both parts of the history.

This approach matters for manufacturing traceability: the system cannot pretend that a released revision never existed.

## Example 1. A coordinated gearbox change

The workspace contains a shaft, cover, parts specification and an instruction under discussion. The first three parts and their effectivity are ready for the series starting with serial number 145. The current published instruction remains admissible, so its unfinished edit can be excluded. Validation shows that the shaft and cover cannot be separated: the changed shoulder requires a new counterbore.

The final check discovers that the cover designation is already in use. No part of the plan becomes official. The designer corrects the designation, obtains the required decision for the new content and commits the entire selected set together. The instruction draft remains in the workspace. If the new instruction had been mandatory for the new pair, validation would have required its inclusion in the release or postponement of the release.

## Example 2. Connection loss during order handover

The planner separately authorizes committing new order content and publishing an exact snapshot. The overall operation is confirmed as completed together with the mandatory handover intent. The connection to the manufacturing execution system (MES) then fails. The user sees that the result is published but the external handover outcome is unknown. The operator reconciles the outcome and, if necessary, the application continues delivery of the same message referring to the same snapshot. Neither the commit nor publication is started again. Protection against a second external order also requires a retry contract or reconciliation with the receiving system; a local Interlink receipt alone is insufficient.

## Example 3. Correcting an already released instruction

An incorrect tightening torque is discovered after an assembly instruction has been released. The old published content is not deleted. The engineer restores the required fragment from a verified iteration into a draft and separately corrects the condition of use. Until the commit, the shop floor continues to see the earlier official document.

Lifecycle rules determine whether a new state of the existing engineering revision is allowed or a new revision of the instruction is required. After impact assessment and approval, the selected result is published. Old signatures remain evidence for the earlier content, and open handovers receive an explicit corrective notification. History does not pretend that the erroneous instruction never existed.

## Implementation status

The plan provides for an indivisible commit of selected actions, retention of the remaining work, the ability to establish an operation's result after a lost response and separate tracking of publication and delivery. Complete execution mechanisms and user screens still need to be implemented. Acceptance requires conflict, connection-loss and restart tests, as well as verification that restoring materials to work does not become a hidden publication.

Related documents: [[Working state and parallel work|Change-package-visibility]], [[Preview and approval|Change-package-preview]], [[Snapshots and evidence|Change-package-snapshots]], [[Iterations and restoration|Selection-iterations]], [[Persistent revision preferences|Selection-soft-concretion]].
