# Selection contexts and collaborative work

## Why a context is retained separately from a change

An engineering project rarely consists only of objects that one team is editing right now. Checking a new gearbox may require a working revision of its housing, an already published shaft revision, an exact supplier drawing and a manufacturing route from another department.

A selection context retains these assignments and lets the same design intent be opened after an individual package finishes. It answers “Which revisions are we considering together?” rather than “Which files are being edited now?” or “What must be published in a single operation?”

Interlink must support ordinary contexts, change notice contexts, their combination and automatic additions. Their lifetime is not tied to a temporary container for applying changes: completing publication must not automatically destroy a context still needed for reading.

**Implementation status:** the accepted target workflow as of 6 September 2026. The complete cycle of reading, commands, migration and user-facing tools still needs to be verified through execution.

## Four concepts that are easy to confuse

| Concept | What it contains | How it ends |
|---|---|---|
| Workspace | A team's or task's unfinished material | Explicit closure, or continued work after individual publications |
| Selection context | Assigned engineering revisions and, where needed, a mode for reading their content | Follows its own process, retaining context editions and the basis for assignments |
| Change package | Edits and actions that must become official together | Application, rejection or reconsideration of that particular package |
| Complete read and selection inputs | Purpose, profile, contexts, date, series, content mode and other inputs | Apply to one selection run; the necessary exact evidence is retained for proof |

Not every view must create a separate durable context. Inputs for a one-off check can be supplied explicitly. Conversely, selecting a saved context does not automatically determine the production date, permissions, every option or the required precision.

## What assigning a revision to a context means

An ordinary assignment says: “Use engineering revision B for the housing”. An additional qualification can say: “Read particular published content of B” or “Use the specified working copy of B”.

These records are not interchangeable. If a context pins exact content, selection must not retain only the letter B and then take its latest correction. If it explicitly requires a working copy, production mode cannot silently replace it with archived content. The assignment must first be explicitly changed, or the defined transition to a published result must be performed.

Every assignment has provenance: an engineer added it manually, an enabled mode updated an ordinary context, or the record arose from the contents of a change notice. If one revision is included on two grounds, removing one need not remove the other.

## How a context group works

A group combines assignments for reading. For example, “Upgrade mechanics” and “Upgrade manufacturing engineering” provide a shared view of a project.

```mermaid
flowchart TD
    A["Design context"] --> C["Combine assignments"]
    B["Manufacturing engineering context"] --> C
    C --> D{"Are the assignments consistent?"}
    D -->|"Yes"| E["Read the combined structure"]
    D -->|"No"| F["Show an assignment conflict"]
```

Combining contexts does not pick a winner according to which context was opened last. Housing B in one context and housing C in another is a conflict. Two identical assignments of B can be combined. But if they also pin **different exact states of B**, a matching revision designation is insufficient: the content requirements must also be compatible.

An unambiguous assignment to an object in a group does not prohibit different revisions of one part at individual positions. [[Position-level persistent revision preferences|Selection-soft-concretion]] have a different scope; an explicit profile governs how they interact with the overall assignment.

## Reading together does not mean releasing simultaneously

A design engineer can finish their part while a manufacturing engineer continues editing. The group remains useful and readable. References to working material must not become dangling references after completion or silently switch to the global designated main revision.

An engineering revision assignment uses the retained content mode. An explicit working-copy reference follows a policy declared in advance: replace it with the published result of that work, or require separate confirmation. The change must not happen accidentally.

```mermaid
flowchart TD
    A["Joint design work"] --> B["Design engineer prepares a package"]
    A --> C["Manufacturing engineer continues work"]
    B --> D["Publish design material"]
    D --> E["Explicitly update working assignments"]
    E --> F["The group remains available"]
    C --> F
```

If two parts really must become official at the same time, a separate atomic publication set is created. Merely combining contexts does not create that requirement.

## Automatic additions to an ordinary context

Automatic updating is a managed setting. When enabled, starting to edit a revision, creating a new engineering revision and creating a new object in the structure must update the ordinary context's assignments according to the declared rules. When the mode is disabled, these events do not change the list by themselves.

An assignment does not overwrite another person's unnoticed change. The starting context edition and group consistency are checked before the action. If the revision being added conflicts with one already assigned in a linked context, the operation requires the conflict to be resolved.

The event list must not be expanded by analogy. Adding an **existing** object to the structure is not the same automatic trigger for an ordinary context; special change notice logic is considered separately.

## A change notice context and its manual portion

The contents of a change notice independently provide grounds for assignments. If a drawing is included in a notice, its assignment is synchronized with the corresponding part of the context. Disabling ordinary automatic additions does not disable this relationship.

An engineer can add reference material manually. If the notice row is later removed, the system removes that derived basis but retains the independent manual assignment of the same revision. The derived portion cannot be edited manually as though the notice's contents had stayed unchanged.

If a group conflict arises, the change to the notice row and its assignment must be rejected together. Partial execution must not leave the user with one revision in the notice and another in the context.

Authorized deletion of an archived revision removes its assignments from active contexts. Historical context editions and retained evidence are not rewritten. Whether the content can be physically deleted is determined by separate retention obligations.

## Visibility and parallel working copies

A context is not permission to view someone else's work. The application defines participants, authority and workspace visibility. Restricted material is not replaced with an older accessible revision just to complete a tree; the user receives an explanation of the refusal that does not disclose restricted information.

One workspace may contain different engineering revisions of the same object. Different workspaces may have working copies of the same revision. If a group explicitly refers to two incompatible copies, a reading conflict arises. If two engineers try to publish changes to the same revision, that is a **publication conflict**: the second result does not overwrite the first, and its working material is retained.

These are different situations. A selection conflict is resolved by reconciling assignments; a publication conflict is resolved by comparing and integrating content, or by creating a separate engineering revision.

## Three practical examples

### 1. The housing and shaft of an experimental gearbox

A design engineer creates the context “Reinforced housing test”. It assigns housing C, shaft B and a published bearing assembly drawing. Only the housing has a working copy. The other assignments do not automatically become working copies.

The housing is published after the test. The context continues to describe the engineering combination that was checked. If an exact repeat of the test itself is needed, an exact basis containing the content and inputs must also be retained: a durable list of revisions alone is insufficient.

### 2. A change notice with independent reference material

Cover drawing B is included in a pump station change notice. It automatically appears in the context. A manufacturing engineer also adds the same drawing manually to check machining and attaches a leak-tightness standard.

The cover is later excluded from the notice. The derived basis disappears, while the manual one remains; the standard is unaffected as well. The interface shows why the drawing is still present. This must not be explained as an “undeletable record”, nor may a useful manual decision be silently removed.

### 3. Design and manufacturing engineers change the same machine

The design context uses machine bed B with corrected published content. The manufacturing engineering context pins the earlier exact content of the same B, which was used to calculate machining datums. Combining the contexts cannot treat them as consistent merely because both say B.

The teams compare the difference, recalculate the route and explicitly update the manufacturing engineering basis. The design engineer then publishes their part while the manufacturing engineer continues working. The group neither becomes a mandatory joint release nor disappears after the first completion.

## What the interface must show

Every assignment needs its object, engineering revision, content qualification, source of inclusion and access status. A group needs a list of participants and the reason for each conflict. Before an automatic update, its consequences matter: what will be added, what will be replaced and which independent grounds for inclusion will remain.

The user must be able to distinguish “no assignment for the object” from “assignments contradict each other”. In the first case, the profile may proceed to a persistent revision preference or shared rule. In the second, it has no authority to silently choose the first convenient value.

## How to test the scenario and what to clarify with a specialist

Mandatory checks cover retaining a context after application, independent completion within a group, two grounds for one record, the distinction between ordinary automatic updating and a change notice, conflicts between engineering revisions and between their content, and the correct transition from working copy to publication.

Migration requires clarification of actual automatic-addition settings, special change notice and production order operations, permissions for linked contexts and the consequences of deleting archived revisions. The target architecture provides for these distinctions; tests demonstrate actual correspondence with an installation, rather than the names of entities.

Next: [[persistent revision preferences|Selection-soft-concretion]], [[change packages|Selection-change-package]], [[sequential application|Selection-sequential-changes]], [[iterations|Selection-iterations]], and [[the overall guide|Version-selection-guide]].
