# The user's journey through the change lifecycle

## One path from intention to a confirmed result

An engineer needs more than a way to save new geometry. They need to know which work colleagues can see, exactly what has been approved, which edits are released together and what to do if the response reporting the outcome is lost. Interlink's target model makes these boundaries explicit.

A **workspace** holds ongoing work. A **selection context** determines the structure to display. A **change package** selects a specific set of edits to commit together. A **change notice** organizes the enterprise's domain process. They may be related, but completing one package does not automatically complete the entire notice or workspace.

The planned user process is described below. The host product may be an experimental Interlink PLM application, Alvatune or another application. Forms, tasks and workflows belong to that product; the Interlink foundation provides verifiable changes and their history.

## Who participates

The initiator explains the reason; the designer and manufacturing engineer prepare a solution; a configuration specialist checks structure and effectivity; approvers assess the declared subject; and the person responsible for release authorizes commitment. An agent can gather supporting information or prepare a proposal, but participation does not give it the right to release the result independently.

The host product establishes identity, checks authority and manages the process. Interlink checks that authorization applies to the current exact plan, that participants and data are admissible, and that the result respects mandatory constraints. A completed “approve” task is not sufficient authority for an arbitrary write.

## More than one generic status

| What is tracked | An example of the distinction |
|---|---|
| Work in the workspace | Dimensions have been saved but not yet published |
| Prepared package | An exact set has been selected, but authorization has not yet been obtained |
| Approval | A manager approved this exact content |
| Data publication | A new state of an engineering revision has officially appeared |
| Exact package | A structure and the required evidence data have been retained separately for a specific purpose |
| Delivery and external acceptance | Production received the task but has not yet confirmed acceptance |
| Actual execution | The new program has actually been installed on a specific machine tool |

The visible statuses depend on the scenario, but one event does not stand in for another. Publishing a program does not prove installation. Sending an order does not prove acceptance. Saving a working form does not prove approval.

## Overall sequence

```mermaid
flowchart TD
    A["Start work"] --> B["Save working edits"]
    B --> C["Select the release scope"]
    C --> D["Prepare an exact plan"]
    D --> E["Obtain the required decisions"]
    E --> F["Commit the entire plan"]
    F --> G["Confirm the result"]
```

The diagram shows the normal path. There may be many saves and revisions to the work. Approval and commitment concern an explicitly selected admissible result, rather than everything accumulated in the workspace.

## Step 1. Start with a domain task

The user opens a product, test finding, order or change-notice line. The system offers the known starting information: object, engineering revision, base published state, project and reason.

For example, a designer starts correcting pump housing revision B following a test finding. The designer must see that B and its specific content have been selected, rather than simply “the latest housing”. If a new variant C is needed, that is a separate decision. It can start from a verified historical design; the existence of other descendants of that design does not by itself prohibit another variant.

## Step 2. Organize the workspace and context

Authorized working copies are created in the workspace. Exclusive mode checks who has already checked out the selected engineering revision for editing. In parallel mode, another team may have its own copy of the same revision; a conflict is resolved before publication, without losing anyone else's work.

The selection context is configured separately. It can include working copies, published revisions and exact states of parts nobody is changing. When work follows a change notice, its lines provide independent bases for assignments. Removing a notice line must not remove a retained manual assignment of the same revision.

Combined contexts check the selected content as well as the revision identifier. “Housing B after testing” and “housing B in the manufacturing engineer's working copy” do not become the same assignment because they share a letter.

## Step 3. Edit and save

The engineer changes dimensions, structure, files and domain relationships according to the rules of their types. Saving retains working edits so work can continue tomorrow or be shown to an authorized participant. Published states are not overwritten.

A change to a structure position belongs to its owner's working content. To pin a motor in a gearbox structure, the user edits the corresponding gearbox position. The user selects the required precision: pin the motor's engineering revision, or an immutable state of that revision. These decisions are not equivalent.

Not all data requires an engineering revision. A mutable operational record is saved after checking that another user has not changed it. An immutable fact, such as a confirmed measurement, is supplemented by a new fact or a separate correction. History and authority checks are mandatory on every path, but recording a measurement does not create a fictitious part revision.

## Step 4. Save an iteration and examine alternatives

The user can name an exact iteration “After the housing test” or “Layout with a domestically sourced drive”. It retains selected content, rather than a reference to an ever-changing working copy.

Returning to an iteration prepares an explicit plan to transfer earlier content into current working destinations. The user can restore only the power section of a cabinet while preserving a new marking correction. Restoring a working copy does not itself create a published state and does not restore former authority, physical installations or completed tasks.

## Step 5. Select the package scope

The coordinator determines what should be committed now. The housing and seal must be released together because the new dimension requires the new seal. An installation note remains under discussion and stays in the workspace.

The package contains selected working copies and explicit actions: content publication, effectivity, main-revision designation, a maturity transition, a context change or another authorized domain action. Inclusion in a package does not publish data. Exclusion from a package does not itself delete a working copy.

If separate mechanical and electrical packages cannot be released independently, an atomic publication set is created. A shared view or a single change notice does not automatically create such a set.

## Step 6. Preview the future result

The preview shows before-and-after differences, the complete selected structure, the states used, effects on orders and warnings. It supports understanding, but can become outdated. A separate validation of the exact future result therefore takes place before approval.

Replacements involve several distinct actions. If an authorization belongs to the source component's revision, that revision and its content must be established first. Its authorization is then read, a replacement is selected, and the new component's content is selected through the ordinary mechanism. Compatibility of the final combination is checked afterward. A refusal must not silently start a search for another motor or revision while presenting it as the same decision.

For a set replacement, the entire selected set is checked: what is removed, what is installed and what must remain. Two decisions can require the same controller to be present without consuming it twice. But if another decision removes that controller, the combined result is invalid, even when the changes are written to different positions.

## Step 7. Prepare the exact plan and its bases

Preparation fixes the exact edits, participants, order of dependent actions, starting states, rules and mandatory check results. The result is an immutable edition of the plan. Its content fingerprint identifies significant content so that substitution can be detected.

The subject of the decision must be named explicitly. Approval may concern only the housing edits, or the exact configuration of the entire pumping station, including the unchanged motor. In the second case, an identifier for changed fields alone is insufficient: the selected graph and necessary calculation inputs are also retained.

A thermal calculation, external opinion or test file does not automatically become evidence because a link exists. The host product must tie the exact input, result and purpose of the opinion to the approval subject.

## Step 8. Approve and define whether bases must remain current

By default, the approver should understand which of two intentions they are confirming:

| Intention | What happens if a different motor revision is designated as main after approval |
|---|---|
| Release exactly the approved structure | The motor is not replaced by the newer one; previously approved content is retained |
| Release the structure only if the listed bases remain current | A change to a declared basis causes a conflict and requires new preparation |

A requirement to remain current is not inferred merely because the system once read a value. It is specified explicitly, for example “motor assignment”, “material authorization” or “absence of an open blocking finding”.

Both options still check all explicitly declared operation conditions, current permissions, mandatory prohibitions, plan integrity and the bases of data being written. Retained approval does not authorize use of a material prohibited today. Conversely, a new unused edition of a reference rule need not automatically invalidate an exact decision.

## Step 9. Rework if necessary

If the engineer changes content from which the plan was prepared, the previous plan does not update silently. A new preparation is created and the required decisions are repeated. The earlier approval remains historical evidence of what was approved before.

An edit left outside the selected release that does not change its declared dependencies need not invalidate all of the team's approvals. This is why precise package and decision boundaries matter.

## Step 10. Commit the selected result

Before final commitment, the system checks the expected working and published bases, authority, mandatory constraints and combined result again. A package or explicitly approved atomic publication set becomes official only in full.

Publishing a working copy creates a new immutable state of the corresponding engineering revision. Commitment does not necessarily create a new engineering revision, designate it as main, increase maturity or close the entire workspace. These effects must be specified as separate actions in the plan.

```mermaid
flowchart TD
    A["Final commitment"] --> B{"Is the outcome known?"}
    B -->|"Yes, success"| C["Use the confirmed result"]
    B -->|"Yes, rollback"| D["Correct the cause"]
    B -->|"No"| E["Reconcile the retained outcome"]
    E --> B
```

A confirmed rollback leaves no partially published set. A conflict with another participant's publication preserves the working edits for comparison. If a response is lost, the same intention must not be launched under a new identifier in the hope that the first attempt failed: its outcome must first be established reliably.

## Step 11. Release an exact package separately

Handover to production or an archive requires a snapshot of a specific configuration and, as appropriate to its purpose, a set of files and evidence. It is created through a separate decision. Committing edits without a snapshot is also valid when a complete package is not required.

The host product can combine data publication and a prepared snapshot in one local all-or-nothing operation. Until final confirmation, both results are prepared rather than official. External transfer does not thereby become part of the same local guarantee.

A snapshot fixes its declared scope. Having a structure tree does not automatically mean that all files, signatures and external reference datasets have been retained. Everything needed to reproduce a particular decision must be explicitly included and retained.

## Step 12. Deliver the result and check execution

Handover uses the confirmed retained result. If delivery fails after successful publication, delivery of that same result is retried under the recipient's contract, rather than repeating the engineering commitment.

When an external outcome is unknown, the retry procedure depends on the receiving system's capabilities. Where it reliably recognizes retries of one message, the same identifier is used. Without that guarantee, reconciliation is needed. Task acceptance, actual installation and measurement of the result are recorded as separate facts.

## Three practical examples

**Machine-tool electrical cabinet.** An electrical engineer saves replacement of the drive converter and cables in a workspace. The package includes the cabinet, schematic and component list; an operator instruction still under discussion remains outside the release. An exact package with the selected circuit breaker is approved. After publication, production receives a snapshot, while installation of the new converter is recorded separately.

**Pumping-station frame.** A designer and manufacturing engineer use a shared context but finish independent edits on different days. If the new frame requires new welding fixtures at the same time, that exact set is put into an atomic publication set. The shared context does not itself force all the other manufacturing engineering work to be released.

**Reverting an incorrect housing dimension.** After an unsuccessful test, an engineer restores dimensions from an earlier iteration into the working copy of revision B. An explicit subset selection preserves the current material correction. Nothing has been published yet. The new result undergoes strength analysis and engineering standards review; only then does the next state of B appear. Previous states and both analyses remain in history.

## Acceptance and implementation status

Verification must cover more than the successful path: a conflict with a parallel publication, changed approved inputs, rejection of an unsafe combination, restoration without publication and a lost response without a duplicate result.

The contracts have been accepted as the target model. The complete executable path, approval forms, user interfaces and integrations are being implemented in stages; this document does not declare them ready.

Related documents: [[working data|Change-package-visibility]], [[types of changes|Change-package-variants]], [[preview and approval|Change-package-preview]], [[commitment and recovery|Change-package-commit]], [[end-to-end examples|Change-package-examples]].
