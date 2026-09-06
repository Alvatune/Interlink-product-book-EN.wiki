# Workspaces and parallel work

## Why the workspace is separate from the change package

Developing an assembly does not fit into a single sequence of "open, correct, release". The designer saves several alternatives, the manufacturing engineer checks individual parts, testing delays some changes, and production already needs a small approved correction.

In Interlink's target model, a workspace holds **unfinished work and the bases it relies on**. It lasts as long as the task requires: a few hours, weeks or cycles of automated exploration. Exiting the application does not end it, and applying one completed package does not close the remaining work.

This separates three decisions: to start or continue editing; to choose the conditions for a shared view; and to release a particular result. The third decision uses a [[change package|Change-package-concept]], and the second a [[selection context|Selection-contexts]].

## What is retained here

A workspace contains working copies of particular engineering revisions, the original published content from which editing began and the saved domain edits. Participants can prepare several revisions of one object: for example, correcting cast housing B while developing welded housing C.

A working copy belongs to one engineering revision and contains its editable fields, lists, relationships and structure. A single workspace does not contain two independent active copies of the same revision: participants either work on a shared copy or create another workspace for an independent solution. Multiple windows showing a shared copy must also detect competing saves.

Membership in a workspace does not grant permission to access every object placed there. Permissions are checked for the particular revision and action. Revoking access stops further authorized work, but does not erase data already prepared.

## How an engineer starts work

The engineer first chooses the object, engineering revision and exact starting content. After a conflict, the command "correct housing B" must not silently open housing C merely because it has become the designated main revision.

The system then checks editing permission, lifecycle and the selected checkout mode. The working copy receives an understandable basis: "started from the state of B after standards checking". The previous published content remains unchanged.

If a new engineering revision is required, it is created with a separate command. It can start from a historical source revision even if other later revisions already derive from that source. Provenance must show the actual source. A development branch does not arise merely from the number assigned to the most recent record.

## Saving, saving an iteration and publishing are different actions

| Action | What the user gets | What does not happen automatically |
|---|---|---|
| Save a working copy | Unfinished edits survive closing the application. | No official state is created, and the engineering revision number does not increase. |
| Save a named iteration | An exact intermediate result can be opened and used for restoration. | Editing is not completed, and no production release is created. |
| Apply the selected package | The prepared result becomes official if the checks pass. | The remaining work in the workspace is not released, and no new engineering revision is created without a separate decision. |
| Create a new engineering revision | A separate revision is created with its own provenance. | The source revision is not rewritten, and other branches are not cancelled. |

An ordinary reference to a working copy that continues to change does not preserve yesterday's content. An iteration requires an exact retained copy of the intermediate result. If new content is saved under an existing iteration name, the earlier record must remain in history.

## Two permitted modes of parallel work

An enterprise may choose exclusive checkout of a revision for editing. A second participant then receives an explanation of why that revision is occupied and the permitted actions: wait, request a transfer or work on another revision. This restriction is set by the enterprise's process, rather than built in as a ban on all parallel work on an object.

The other mode permits independent workspaces for the same engineering revision. Teams save their copies independently. When a change is applied, the system checks that the published basis is still the one the plan expected. If another team has already changed it, the later result encounters a conflict. It neither overwrites the first publication nor disappears.

```mermaid
flowchart TB
    A["Shared starting state"] --> B["Service team's work"]
    A --> C["Modernization team's work"]
    B --> D["First publication"]
    C --> E["Check the second publication"]
    D --> E
    E --> F["Conflict: the basis has changed"]
    F --> G["Compare and agree on the changes"]
```

The diagram's purpose is not to prevent the second team from saving its work, but to prevent it from losing a correction that has already been published. A conflict must lead to an explicit comparison and decision, rather than an automatic win for whoever writes last.

Exclusive checkout does not remove the need for final checks either: an authorized administrative or other operation may have changed the starting state. In addition, two windows belonging to the same user may save the same working copy concurrently. The stale window must encounter a conflict rather than write old values over the new ones.

## What the designer, manufacturing engineer and shop floor see

The author sees their working copy in an explicitly selected working mode. The manufacturing engineer can see it if authorized to use that view and if the context directs them to this work. Ordinary published reading continues to return the previous official content.

A completed order or another exact historical result reads retained states directly. New working copies and a change of designated main revision do not enter its structure. Permission to see a work record must also not expose files or details from another restricted area.

If two contexts assign housing B, that alone does not make them compatible. One may require B in its earlier exact state, while the other requires an editable B from another workspace. The user must see the difference in selected content. The system must not hide it behind matching revision designations.

## How a context is populated automatically

Ordinary automatic context population and assignments derived from a change notice are distinct. When the ordinary mode is enabled, checkout for editing, creation of a new engineering revision and creation of a new object within a structure update the specified assignments. Merely attaching an existing object is not declared a general trigger for this population. Disabling the ordinary mode does not disable independent synchronization with the change notice.

The context retains the reason a revision was added. For example, a drawing may have been added both manually for checking and through a change-notice line. Deleting the line removes only the reason it supplied; the manual assignment remains. If a new line requires an incompatible revision or different content, an explainable conflict is needed, rather than silent replacement of the assignment.

The derived part of a change-notice context changes through the notice's lines. Manually editing an automatically derived assignment must not make the notice and context inconsistent. Specific events and permitted responses are checked against agreed enterprise scenarios.

## What happens after application

Only the selected and checked participants in the package are published. Other working copies remain active. If the user selected "complete the change but keep the revision checked out", further work must start from the content just published, rather than silently continue from the old basis.

Contexts are not closed automatically either. If an assignment referred directly to the working copy being completed, an explicit policy is required: replace it with the exact published result, continue selection by engineering revision in an authorized way, or reject the operation if the conditions are incompatible. The disappearance of a working copy does not authorize switching to the designated main revision.

Reading design and manufacturing-engineering work together does not require a joint release. A separate atomic publication set is created for a result that is truly indivisible. The user must see this choice before approval.

## Cancellation, restoration and transfer of work

Deciding not to apply a particular edition of a package is different from deleting all working copies. Cancelling a selected copy of an existing revision does not delete the object, engineering revision or published history.

A new object that has never been published can sometimes be cancelled together with its only initial working copy. However, the absence of publication does not yet prove that deletion is safe: another revision, another participant's work, an iteration or a mandatory retention hold may already exist. A simple cancellation must fail rather than extend deletion to all these dependencies. A broader termination of work requires a separate explicit decision about dependencies and history retention.

Restoration from an iteration first shows what will be restored and to which working copy. An authorized subset can be restored if this is declared and checked. A last-moment loss of permission for one participant must not silently turn the agreed restoration of the whole into restoration of what remains. Where necessary, a protective iteration is created from the current data about to be overwritten.

## Example 1. A correction without closing the workspace

The designer corrects a surface-finish requirement on housing B and saves the working copy. The manufacturing engineer reviews it and confirms the change. The designer applies a small package while retaining the right to edit.

A new published state of B appears, and the continuing copy takes it as its basis. Tomorrow, the engineer corrects a note on top of today's result. An old window opened before application cannot save the earlier data without a conflict being detected. A previously released lot remains linked to the earlier exact drawing.

## Example 2. An urgent repair and a future modernization

The service team corrects a mounting hole on pump B. In another workspace, the modernization team increases the wall thickness of the same revision B. The enterprise has authorized independent preparation, so both teams save their results.

Service releases its correction first. When the second application is attempted, the system shows that the basis has changed and that the new publication could lose the corrected hole. The modernization copy and its files are retained. The engineer compares the starting content, their own edits and the service result, then explicitly combines them or creates a separate engineering revision. Neither option is chosen automatically.

## Example 3. A cold-climate variant and a partial release

A cold-climate pumping-station variant is developed from a tested historical variant, even though a newer revision is already used in a warm climate. The team creates a separate engineering revision and retains its exact provenance. The housing, seals, frame and heater are prepared in the workspace.

The housing and seals are ready first. They can be released in a separate package if the set is self-contained and does not refer to the unfinished heater. The frame and heater remain in progress. The context for the cold-climate variant continues to exist, and assignments to the published results are updated under the selected policy. Completing this package does not switch the structure to the warm-climate variant.

## What to check with the product specialist

The agreement needs to cover observable rules, not button names: which revisions may be edited in parallel; where the enterprise requires exclusive checkout; what content the manufacturing engineer sees; when the context is populated automatically; and what remains after completion and cancellation.

Acceptance examples must include two independent efforts on one revision, a conflict between two windows, completion while retaining checkout, release of a subset, deletion of a change-notice line when a manual reason remains, restoration to working content only, and rejection of unsafe cancellation of a new object.

## Implementation status

Workspaces, the separation of revisions and states, context rules and conflicts are described as the target architectural contract as of 6 September 2026. End-to-end implementation and user screens still require development and testing. Future agent cycles use these same work boundaries, but do not prescribe a mandatory interface for an ordinary designer.

Related pages: [[change package|Change-package-guide]], [[working visibility|Change-package-visibility]], [[contexts|Selection-contexts]], [[iterations|Selection-iterations]], [[persistent revision preferences|Selection-soft-concretion]], [[agents and traceability|Agents-and-traceability]].
