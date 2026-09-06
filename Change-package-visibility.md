# Working data, visibility and parallel work

<a id="work-is-no-longer-confined-to-one-package"></a>

## One workspace, several successive releases

A designer may spend several weeks developing a pump variant, save work every day, show intermediate results to a manufacturing engineer and release completed parts on different days. Interlink therefore distinguishes a **workspace**, a **selection context** and a **change package**. These concepts are related, but answer different questions.

A workspace holds unfinished edits for a team or task. A selection context determines which revisions and which content within them to use in a shared view. A package selects only the edits that must become official together now. Completing one package does not necessarily close the workspace, stop other work or destroy the manufacturing engineer's context.

This is the target model, not a description of finished screens. It provides for exclusive checkout of a revision for processes that need it, without making that restriction the only way to work throughout the system.

## Four concepts around one part

| Concept | Example and meaning |
|---|---|
| Object | The NC-80 pump housing as one design subject |
| Engineering revision | Revision B, by which the enterprise distinguishes engineering solutions |
| Published state | The exact content of revision B after a particular completion of editing: dimensions, structure and references provided for by the model |
| Working copy | The still-editable content of revision B in the team's workspace |

An ordinary save changes the working copy. Completing editing with publication creates a new immutable state of the same revision B. A new revision C appears only through a separate engineering decision. The content of B can therefore be corrected while retaining the ability to open the earlier state of B used in an old order.

A workspace allows one active working copy of each engineering revision. Revisions B and C of the same housing can nevertheless be developed independently. Another team can have its own copy of B if the enterprise permits parallel work.

## Three viewing modes

1. **Published data.** The system selects an engineering revision and its content under explicit conditions: designated main revision, series, date, maturity and other domain rules. Published does not necessarily mean newest or suitable for every order.
2. **Working view.** Authorized working copies and prepared changes are added to the selected basis. The user can see what is still unpublished and which work it belongs to.
3. **Exact historical set.** The retained content of a snapshot is read without selecting again under today's rules. The availability of required files and their retention period depend on the set's declared purpose and retention policy.

```mermaid
flowchart TD
    A["Published basis"] --> D["Working view"]
    B["Authorized working copies"] --> D
    C["Explicit selection conditions"] --> D
    D --> E["Comparison and validation"]
```

The diagram shows only the working view. A historical snapshot is not rebuilt from these inputs: it already contains the recorded result. The object record, tree and validation must use the same explicit conditions, without a hidden switch that changes the meaning of an adjacent window.

## What a selection context specifies

For a selected housing, saying “revision B” is not enough. The request may be for its published content, a particular historical state or a specific working copy. Each assignment retains its origin: assigned manually by a designer, created on checkout for editing or taken from a change notice line.

Two important rules follow. First, a context may contain revisions that nobody is currently editing. Second, two teams selecting the same revision B have not necessarily agreed on the same content. If one specifies the state before testing and the other a working copy after recalculation, the shared view must show a conflict rather than declare the assignments identical.

Linking several contexts supports shared reading. It does not require all work to be released simultaneously. After publication, references to a working copy have an explicit continuation: for example, they move to the resulting published state. The copy must not simply be deleted and silently replaced with today's designated main revision.

## Who sees what

A **work participant** receives a working view only within the authorized scope. Knowing a package or workspace number does not grant access to restricted drawings. When directly opening their working record, they see its content; when assembling a structure, the binding rules for each position still apply.

An **ordinary user** reads published data. With the appropriate permission, they may see information about an ongoing change and its owner, but not necessarily unfinished dimensions or restricted text explaining the reason.

An **approver** receives access to the declared approval subject. Approving housing edits and approving the exact structure of the whole pumping station are different decisions. The latter must also retain the selected states of dependent components and the necessary validation basis.

An **agent** acts under its own established identity and run restrictions. Its context does not make every piece of information it finds accessible. Reproducing a decision requires retaining the authorized exact inputs, not merely a reference to a live working copy that will change tomorrow.

The host product is responsible for users, permissions and process. Interlink provides a verifiable link between authorization and a specific action, and enforces current domain restrictions. Neither an earlier approval nor a retained snapshot overrides today's prohibition on access or use.

## How parallel work remains safe

### Exclusive checkout of a revision

An enterprise may permit only one work effort to edit a selected engineering revision. Another user receives an explanation of its occupancy within their access rights. This suits controlled processes and data that are difficult to reconcile in parallel.

The restriction applies to the selected revision and the enterprise's rules. It does not mean that every comment, independent revision or all documentation associated with the object is automatically locked for a month.

### Independent working copies

In parallel mode, two teams may start from the same published state of revision B. Each saves its own edits. The first approved publication succeeds; the second discovers that its basis has changed and receives a conflict without losing its working copy.

```mermaid
flowchart TD
    A["Shared starting revision"] --> B["Service work"]
    A --> C["Upgrade work"]
    B --> D["First release"]
    C --> E["Check the basis"]
    D --> E
    E --> F["Compare and reconcile differences"]
```

The system does not make the last save the winner. The second engineer compares the original content, their own changes and their colleague's result. They can deliberately transfer their edits, prepare a joint solution or start another engineering revision. Automatic merging is allowed only where safe domain rules have been defined specifically for it; there is no universal promise to merge any product structures.

Even exclusive checkout does not remove the check of the basis at publication: an administrative action, import or another authorized process may have changed significant data.

## Revoking access and stopping work

Revoking permission to edit stops new writes, but does not itself erase completed work. A forced transfer of the right to another assignee must cut off the previous editor and retain a clear history of the reason.

Canceling a package, deleting an individual working copy and closing the entire workspace are different actions. A package selects the publication result; it does not have unconditional ownership of all the team's drafts. Before cancellation, the user sees exactly what will stop and which contexts, iterations or other work depend on those data.

A newly created unpublished object can be deleted by a simple action only in a narrow case: it has one initial work effort and no other dependent revisions, workspaces or retained evidence. If such dependencies already exist, simple cancellation is rejected. The absence of a published state does not authorize destroying somebody else's work or a retained iteration.

## Iterations and restoration

A named iteration retains the exact content of a selected workspace or set. It is a durable point for comparison and reproduction, not merely an undo button for the last edit. An ordinary application restart must not lose it.

Restoration first shows the source and destinations: which content from an earlier iteration will be transferred to which current working copy. The user can restore only a selected portion. New work performed after the plan was prepared is not overwritten: a conflict occurs and a new decision is required.

Restoring a working copy does not mean publishing it. Editing can continue after the transfer. Publication, if needed, is a separate authorized step. Already published intermediate states and earlier signatures remain in history.

## Binding is not working visibility

A structure position may pin a component's engineering revision or pin one exact immutable state of it. These restrictions take precedence over an ordinary suggestion from the working context: preparing motor revision C does not silently replace a pinned B.

A temporary preference for design exploration is separate from a **persistent revision preference at a position**: a retained domain preference with its own conditions of operation. A persistent revision preference must not have to be deleted merely because a package has ended. Nor may a temporary motor selection for the whole work effort automatically become a permanent decision at every position. See [[Persistent revision preferences|Selection-soft-concretion]].

## Example 1. Correcting a defect and reducing housing weight

The service team corrects a hole in revision B of the NC-80 housing. The team for a future series is reducing its weight at the same time. If the future series already has a separate revision C, the two efforts do not block each other merely because they share the housing object.

If both teams edit B, the enterprise chooses exclusive or parallel mode. In the latter case, service publishes first. The upgrade work receives a conflict, but its calculation and model are retained. Comparison reveals that the wall reduction intersects the corrected hole; engineering agreement is needed rather than automatic acceptance of the latest file.

## Example 2. Designers finish while manufacturing engineers continue

The designers have completed the pumping station frame, while manufacturing engineers are still checking the welding route. Their contexts are linked for shared viewing. The designer releases only the completed states of the frame and drawing; the manufacturing working copies remain open.

The manufacturing engineer's context explicitly moves to the released frame or retains the selected exact basis under the process rules. It does not jump to another revision of the station. A joint release of the frame and tooling is required only when the particular change cannot be introduced in parts.

## Example 3. Returning to a control cabinet variant

A designer saved an iteration with a domestically sourced drive converter, then tested an imported one and added a filter. The customer rejected the imported variant. The engineer chooses to restore the power section: converter, filter, cables and protection settings, but not the later correction to the door labeling.

The system shows this subset before applying it. Confirmation changes the working copy, not the published control cabinet. Earlier iterations remain available. Before a future release, the complete resulting combination is checked for compatibility and against current equipment restrictions.

## What to check with a product specialist

- Which data categories require exclusive checkout, and where do users benefit from independent working copies?
- What information about an occupied revision can be disclosed to a colleague without access to its content?
- How much must an iteration contain to repeat a calculation, and which files must be retained with it?
- How does the enterprise expect a context to move to the published state after the selected part of the work is completed?

## Implementation status and acceptance

These are accepted target boundaries. The complete workflow for workspaces, parallel copies, iterations, bindings and user screens still needs to be implemented and tested.

Acceptance must demonstrate that both work efforts survive a conflict, only the selected subset is released, historical reading is exact, hidden revision substitution is rejected and cancellation is safe when dependencies exist. A demonstration of the Save button alone is insufficient.

Related documents: [[Workspaces|Workspaces-and-parallel-work]], [[Selection contexts|Selection-contexts]], [[Iterations|Selection-iterations]], [[Committing changes and recovery|Change-package-commit]], [[Agents and traceability|Agents-and-traceability]].
