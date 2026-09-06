# Persistent revision preferences: retaining a revision choice at a position

## Why they are needed

A persistent revision preference answers a practical question: “Which engineering revision did I prefer at this particular place in the structure?” The decision must remain after the work finishes, without turning the position into an unconditional hard binding or interfering with defined selection modes.

The scenario extends beyond manually specifying a revision. It requires selecting the displayed revision, bulk commands, automatic preference assignment for new relationships, and lifecycle-based suspension and restoration. Interlink must provide this complete set of outcomes; a temporary package parameter cannot replace it.

**Implementation status:** the target workflow as of 6 September 2026 is recorded below. The full commands, storage, collaboration and interface still require implementation and acceptance testing.

## Exactly what is retained

The preference belongs to a position in the content of the parent engineering revision. It identifies an engineering revision of the child object, for example: “Prefer seal revision D at the pump's discharge flange”.

The selected revision is retained together with the decision's provenance: an engineer assigned it, it was captured from the displayed structure, it arose when a relationship was created, or it was carried over when copying. After the parent's content is published, this intention remains in the structure and its history.

A persistent revision preference selects a **revision**, rather than immutable bytes. Published mode shows the selected revision's published content. An authorized working mode may show its working copy. A working copy of another revision is not suitable. Fixing particular content for signature or handover requires an [[exact reference or snapshot|Selection-exact-fixation]].

## Why “soft” does not mean “unreliable”

A preference need not win in every selection run. A revision pin, effectivity or a context assignment can take precedence under the selected profile. The lifecycle can temporarily suspend the preference's participation. This does not permit a reference to the wrong object or a nonexistent revision, or allow the choice to disappear silently when a package closes.

In the production profile, an active persistent revision preference is considered after effectivity and context, but before the shared rule. If the context has no assignment for this target, the preference may participate. Installation-specific settings are checked separately; merely having some context open must not silently change the meaning.

The user sees two things: **which intention is retained** and **which source determined the result now**. Otherwise, a temporarily overridden choice may be mistaken for a deleted one.

## Manual selection and capturing the displayed revision

The engineer selects a position and the “Select revision” command. The interface shows the object, available engineering revisions, current choice and the parent that will be changed. Confirmation edits the parent's working structure; an ordinary save does not yet change the published structure.

The “Use displayed revision” command serves a different convenience: the engineer already sees a suitable result and wants to retain precisely that choice. If the designated main revision changes while they are considering it, the command must not silently save the new revision. It retains the displayed engineering revision and checks whether the position being edited has itself changed.

The accepted precondition for “Use displayed revision” is that the source relationship does not already have a binding or preference. An existing binding or preference does not disappear because a context or viewing mode takes precedence over it. Replacing an existing preference requires an explicit selection command, rather than bypassing this condition.

```mermaid
flowchart TD
    A["Select a position and revision"] --> B["Check the owner and permission to edit"]
    B --> C{"Are the starting data unchanged?"}
    C -->|"No"| D["Show a conflict and update the plan"]
    C -->|"Yes"| E["Save the edit in the working structure"]
    E --> F["Prepare a separate publication"]
    F --> G["Retain the preference in the official structure"]
```

The diagram distinguishes preparation from the official action. An engineer must not lose a choice because someone else published, nor may they silently overwrite another person's edit.

## Four different actions on a preference

| Action | What happens | What will happen later |
|---|---|---|
| Temporarily suspend through the lifecycle | The intention is retained but does not participate in selection | A defined transition can restore it |
| Restore an automatically suspended preference | Applicable reasons for suspension are removed | An admissible previous intention returns, rather than an arbitrary old choice |
| Remove manually | The new parent content no longer contains this preference | Later automatic restoration does not bring it back |
| Ignore when viewing | Only the current read inputs change | Nothing is deleted from the retained data |

Suspension applies to the parent's engineering revision and does not reset merely because new content is published within that revision. Otherwise, an ordinary attribute correction could bypass lifecycle constraints.

If there are several reasons for suspension, removing one does not cancel the others. If the engineer replaced B with E, a later event concerning the earlier B does not change the new decision. This matters for operation retries and lengthy approvals.

```mermaid
flowchart TD
    A["Preference retained"] -->|"Lifecycle transition"| B["Temporarily not participating"]
    B -->|"Authorized restoration"| A
    A -->|"Manual removal"| C["Choice canceled in new content"]
    B -->|"Manual removal"| C
```

There is no automatic arrow back from a canceled decision. To prefer the same revision again after manual removal, the user makes a new explicit decision.

## What restoration means

The accepted default is to restore the previously selected **engineering revision**. Its content is read in the currently declared mode. If revision D has received authorized corrected content since suspension, restoring the choice of D does not mean returning the old file.

If an installation requires selecting a revision again according to a rule, that is a separate reselection operation with a new basis. It must not be hidden as restoration of an old intention.

Reading old parent content in today's live mode also does not mean “as it was shown then”: the lifecycle and selected child states may have changed. Reproducing the past result requires a snapshot or explicitly supported historical reading with all temporal conditions kept consistent.

## Automatic preference assignment

The enterprise defines which relationship types allow user and automatic selection. A mode can be enabled for a particular structure: whenever an eligible new position is created, remember the revision selected under the declared inputs.

The setting applies to future relationships and is accompanied by a separate plan for capturing choices at the existing first level. It must not silently open every nested assembly for editing. An extended “Entire structure” command shows the affected owners, the accessible subset and skipped occurrences.

The process may provide a command that disables automatic preference assignment and removes soft preferences at a specified level, including manual ones. The user must see the consequences before confirmation. “Stop remembering revisions for new relationships but keep existing decisions” has a different result and must be a separate, explicitly named command.

The owner's disabled mode is retained even for an empty structure. If there are no positions today, the first relationship created tomorrow must still follow the saved setting.

## Bulk commands and repeated use

“Select a revision throughout the structure” means building a list of specific local relationships and their owners. It is not a hidden rule to “always use B for this object everywhere”. Subassemblies that cannot be edited are explicitly skipped or require a separate decision. A report saying “12 changed, 3 skipped” does not mean that preferences were fully assigned to all 15.

If a subassembly is used twice, its internal local position may be the same position. One bulk command must not write B there from the left-hand path, then D from the right-hand path, and treat the last value as the winner.

For a choice that applies to only one occurrence of a reused subassembly, Interlink provides for a separate decision in a particular configuration: “in the left pump module of this station”. This extends the model, rather than redefining a local preference. The path and root product are part of that decision's scope; another installation of the module is unchanged.

## Copying and related processes

When new content is published within the same engineering revision, an unchanged preference retains its suspension history. Creating a new engineering revision or a new object from a prototype creates its own decisions with recorded provenance. Another owner's lifecycle state is not carried over as an active constraint on the new owner.

The copying policy must explicitly specify whether to carry over preferences, omit them or select again by a rule. Changing the child object itself requires a new admissible choice; a revision of the old object does not become a revision of its replacement.

The presence of soft references alone does not cause related revisions to be completed or released together. The process configuration determines the relationships and actions, after which the user receives a complete plan of affected revisions, permissions and conflicts.

## Three detailed examples

### 1. Two seals in one pump

For pump NS-80, seal B is admissible at the suction flange, while D is preferred at the discharge flange after testing. The engineer assigns both choices and publishes the pump's content. The enterprise's shared rule later starts selecting E, but in ordinary mode without higher-priority sources, the positions still show B and D.

If a context explicitly assigns D to the seal object as a whole, the production selection profile may show D in both positions. The interface explains that the context took precedence over the local choice of B without deleting it. Disabling that context allows B to participate again.

### 2. Releasing a gearbox and returning it for further work

The gearbox structure retains preferences for bearings and covers. A configured lifecycle transition suspends these preferences for ordinary production-series reading. The engineer then corrects a designation in the same parent and publishes new content; the suspension remains active.

On returning to the restoration step, admissible previous choices participate again. Before that, however, the engineer had explicitly removed the preference from one cover position and published that removal. It does not return automatically. The user sees the distinction between an intention that remains suspended and a canceled decision.

### 3. Two pump modules in a rolling mill

The same standard module is installed in a hot zone and a normal zone. The bearing's internal local preference belongs to the module itself and affects both uses of its content. To use different bearings in the two zones, the engineer creates separate configuration decisions for the installation occurrences or separate engineering variants, as the task requires.

A bulk local command reports a conflict when the requested choices are incompatible. It does not give the impression of two independent settings where only one relationship is stored. After the correct scope has been selected, every participant in the set is checked and exact handover evidence is formed.

## Acceptance and questions for an enterprise specialist

Tests must cover retaining a choice after work finishes, two preferences for the same part, capturing precisely the displayed revision, preventing an existing binding or preference from being bypassed, the accessible subset of a bulk operation, disabling the mode on an empty structure, restoration after several publications and ensuring that manual removal is not “resurrected”.

For a particular installation, clarify lifecycle-step settings, permitted relationship types, copying behavior and the interaction between context and preferences. These refinements do not remove the requirement for the complete mechanism.

Next: [[revision pins|Selection-exact-fixation]], [[contexts|Selection-contexts]], [[temporary exploration|Selection-temporary-preference]], [[iterations|Selection-iterations]], [[approved replacements|Allowed-replacements]], and [[the guide|Version-selection-guide]].
