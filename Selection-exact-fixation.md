# Pinning an engineering revision and fixing exact content

<a id="why-two-distinct-concepts-are-needed"></a>

## Two different binding requirements

An engineer may say: “This gearbox must keep specification revision 05”. Or they may require: “For the test, use exactly the set of revision 05 files signed on 14 March”. These are different requirements.

In the first case, substituting another engineering revision is prohibited, but revision 05 itself may receive corrected content through an authorized process. In the second, even the content of **the same revision** cannot be substituted. Interlink explicitly provides for both cases: pinning a revision and fixing exact content serve different user needs.

## What a revision pin must guarantee

A revision pin fixes the selected child engineering revision and prevents an ordinary rule from replacing it with the latest or designated main revision. This is an independent, mandatory requirement for Interlink.

During migration, however, the meaning of the source reference must be established. A reference to an engineering revision and an archival reference to particular content have different levels of precision. Historical references that are already exact must not be weakened into a selection of the revision's current content.

## Two forms of binding

| Form | What remains fixed during selection | What still needs to be determined |
|---|---|---|
| Revision pin, hard binding to an engineering revision | For example, always “Gearbox specification, revision 05” | Which content of that revision to read: published content or explicitly accessible working content |
| Exact-state pin | Particular immutable content of revision 05, with exact files and values | No new content selection takes place; access and the admissibility of the operation are checked |

A revision pin does not permit a working copy of another revision to be used. If 05 is pinned, working revision 06 cannot override it. An authorized editing mode may, however, read the working content of 05 itself.

An exact-state pin permits neither a working copy nor a later published state of 05. This is the appropriate form for a signed document, the basis of an engineering calculation or archival evidence.

## How the user will work

The assignment method depends on the process. In a controlled process, a revision pin is set by a defined system or process command; ordinary authorized user selection of a revision creates a persistent revision preference. Unrestricted manual assignment of hard bindings must not appear in such a process without a separate decision on authority.

An application built on Interlink may separately allow an authorized design engineer to assign a hard binding manually. The engineer then opens a particular position in the parent's structure and specifies the requirement being fixed: an engineering revision or exact content. The interface must explain the distinction in words, rather than relying on a single lock icon. Permission to use that command does not waive approval or release constraints.

The change is recorded in the parent's working material. Simply saving it does not rewrite the published structure. After checking and authorized publication, a new parent state appears with the new binding; the earlier state retains the earlier decision.

```mermaid
flowchart TD
    A["A binding is set for the position"] --> B{"What precision does it require?"}
    B -->|"Engineering revision"| C["Keep the selected revision"]
    C --> D["Read only its content in an authorized mode"]
    B -->|"Exact state"| E["Read precisely the retained content"]
    D --> F["Check admissibility and compatibility"]
    E --> F
    F --> G{"Are the mandatory conditions met?"}
    G -->|"Yes"| H["Use the result"]
    G -->|"No"| I["Show a refusal without hidden substitution"]
```

The key distinction is that the binding governs selection precision, while admissibility checks determine whether the selection may be used for the current operation. A prohibited state is not silently replaced with another.

## Example 1. An assembly specification

Gearbox revision 05 is linked to engineering revision 05 of its specification. Development of specification 06 has begun with new fasteners. The revision pin retains 05 even in “Latest revision” mode.

An authorized correction to a technical note is then made within specification 05 itself, without creating a new engineering revision. After the new content is published, a live view of the current state of 05 may show the correction. This does not violate the pin: the engineering revision is unchanged.

If the enterprise requires the approved set itself to remain immutable, the link must pin an exact state or use a snapshot of the set. A matching revision number “05” alone is insufficient for that requirement.

## Example 2. Source documents for a change notice

The change notice “Bearing assembly upgrade” changes shaft revision 02, cover revision 04 and assembly drawing revision 05. The reviewer must see the particular source content on which the decision was based.

Exact states of the documents are selected here. A parallel correction to cover 04 or the release of cover 05 does not substitute the material in the old notice. The retained answer identifies both “which revision” and “exactly what was reviewed”.

When a future joint release is being prepared, some material may still be working content. Until publication, these are explicitly working references. If the process releases them together, the system consistently maps them to the new published states. The official result must not retain a reference to a working copy that will disappear.

## Example 3. A certified brake module

A lifting mechanism uses brake module revision 03. The supplier releases 04 with a different friction material. A revision pin to 03 prevents the shared rule from substituting 04.

The test report, however, applies to a particular state of revision 03. If the supplier corrects parameters or files within the same revision, the earlier report does not prove the safety of the new content. The exact state and test scope are fixed for the certified set.

If revision 03 is later withdrawn from new installations, the historical report remains readable by those with access, but a new release may be blocked. Retained evidence is not an indefinite authorization for use.

## Example 4. Two incompatible revision pins

A standard pump installation has a revision pin to motor 02. A special order's configuration requires motor revision 03 at the same occurrence.

The system does not automatically select the “more local” decision: two mandatory requirements contradict each other. An authorized source decision must be changed, or the order must be reconsidered.

If one requirement specifies revision 02 and another specifies an exact state of that same revision 02, they may be compatible: the more precise reference satisfies both. Two different exact states of the same occurrence do not automatically become compatible.

## Two strict modes instead of an ambiguous “pins only”

To check engineering bindings, a mode may require every necessary position to have a revision pin or exact-state pin. This does not yet guarantee immutable content: an engineering revision pin allows the prescribed method of reading its states.

Truly exact reading requires a stricter mode: **exact states only**. If a position contains only an engineering revision number, the check ends with a failure to meet the required precision. Context, effectivity and fallback do not silently supply what is missing.

Both modes differ from a completed snapshot. A snapshot already stores a consistent result and opens without repeating live selection.

## How to change a binding

An authorized user prepares a working edit of the parent, displays a comparison of the old and new bindings, and checks compatibility and the effect on dependencies. A formal change package is initiated if required. Saving the edit, approval and publication remain separate actions.

Not every edit of this kind requires a new **engineering revision** of the parent: enterprise rules may allow a new state of the same revision. Earlier published content is nevertheless not rewritten. If the process requires a new engineering revision, it is created through an explicit command.

```mermaid
flowchart TD
    A["Open the parent's working material"] --> B["Change the binding and save the edit"]
    B --> C["Compare the result and obtain required approval"]
    C --> D{"Are publication conditions met?"}
    D -->|"No"| E["Keep the edit as working content and explain why"]
    D -->|"Yes"| F["Create a new published state of the parent"]
    F --> G["Retain the earlier state and its old binding"]
```

This diagram shows the change workflow, whereas the first diagram shows reading. Neither saving nor selecting another number in a form rewrites the official past.

## What matters when migrating existing data

Relationship types, system and user commands, working-copy rules and archival references must be examined. One question is particularly important: can a source “specific revision” change its content without changing its user-facing revision number?

Acceptance checks:

1. A new engineering revision does not override a revision pin.
2. A working copy of another revision cannot pass through it.
3. An exact reference does not change after new content is published within the same revision.
4. Two incompatible hard requirements produce a conflict.
5. Strict exact reading rejects a binding to an engineering revision alone.
6. An admissibility check does not silently substitute the selection.
7. Changing a binding creates a new official result without changing the old one.
8. In a controlled process, the defined command assigns the hard binding; separate permission for manual assignment is not automatically granted to every user.

## Implementation status

Both forms are accepted in the target model. Complete relationship writing, joint publication, strict modes and user-facing explanations are being implemented in stages. This document does not claim that these user interfaces are already ready.

## Related documents

- [[Persistent revision preferences|Selection-soft-concretion]]
- [[Temporary exploration|Selection-temporary-preference]]
- [[Revisions and states|Versions-and-composition]]
- [[The exact structure of an order|Selection-order-snapshot]]
