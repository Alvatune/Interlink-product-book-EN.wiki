# Viewing all revisions of an object

> This page describes Interlink's target workflow. The user-facing history view and its validation against user scenarios remain to be implemented; this description does not mean that the screen is ready.

## Why users need all revisions

Most selection modes must return one revision of an object: the one effective for an order, eligible by maturity or designated as main. Some tasks, however, require the history of changes to the object itself rather than a completed structure.

Portfolio and analytical views need an “All object revisions” mode. It shows all revisions available to the user, but does not replace ordinary structure formation, where a specific position requires an unambiguous choice.

**Viewing all revisions is a historical view, not a way to automatically select one revision for each structure position.**

This distinction protects users from ambiguity. If a gearbox has twenty parts and each part has five revisions, “show all revisions” must not turn one structure into hundreds of artificial combinations that never existed as a product.

## What the historical view shows

In the new model, it is important to distinguish an **engineering revision** from a **retained immutable state of its content**. For example, “RC-250 gearbox, revision 05” may undergo several publications of refined documentation without receiving a new revision number each time. Each such publication leaves a separate immutable state. Unfinished edits exist separately in a working copy in the corresponding workspace. An ordinary working-copy save does not yet create a published state.

History must therefore first show the object's engineering revisions and then allow the content history of a selected revision to be expanded. A new revision may be created from an older revision, not only from the latest one; parallel development needs relationships showing its origins, rather than one imaginary “previous–next” chain.

For the selected object, the user sees revisions and the principal characteristics needed to understand their history:

- the object's designation and name;
- the revision number or name;
- the revision's creation date and the publication dates of its states;
- engineering maturity and approval-process status;
- effectivity by product, serial number or date, if defined;
- information about the change notice or change package;
- the main-revision indicator;
- the reason for withdrawal from use or replacement;
- the revision's availability to the current user.

Working copies are shown only with explicitly authorized access to the corresponding workspace and under the applicable collaboration conditions. A change package may bring results together for publication, but it does not replace the workspace or access rules. Someone else's unfinished work does not become visible merely because the user requested “all revisions”. Access to history is also checked against current authority, not the rights of the person who once created the record.

```mermaid
flowchart LR
    A["Object selected"] --> B["Retrieve history accessible to the user"]
    B --> C["Show revisions and their origins"]
    C --> D["Expand the selected revision's states"]
    D --> E{"What should happen next?"}
    E -->|Compare| F["Select several revisions to compare"]
    E -->|Open structure| G["Select root content and expansion inputs"]
    E -->|Use| H["Explicitly create a revision pin or an exact-state pin"]
```

The diagram shows an analysis path, not an automatic product change. Viewing, comparing and selecting a row do not publish anything or reconfigure current structures. If a position's binding needs to change, the user initiates a separate managed operation.

## Example 1. Gear history after a manufacturing defect

Excessive noise has been detected in a lot of gearboxes. A quality specialist opens the “High-speed-stage gear” object and sees its history:

| Revision | Change content | Process and usage status |
|---|---|---|
| Revision 01 | Original tooth geometry | Withdrawn from use |
| Revision 02 | Changed post-heat-treatment machining allowance | Approved |
| Revision 03 | Changed grinding parameters | Approved, used in series production |
| Revision 04 | Increased gear face width | Under approval |

The specialist compares revisions 02 and 03, checks the release date of the affected lot and establishes which manufacturing process applied at that time. All revisions matter for analysis, but a specific gear position in an exact gearbox structure still selects one revision and one of its states.

Revision 03 may also have two published states: the first specifies the original grinding parameters, while the second refines the surface-inspection requirements. “Revision 03 was used” is insufficient for the investigation. The specialist opens the exact state included in the production handover for the affected lot and compares it with the next state. The revision number answers which engineering design was used; the exact state answers which data was actually handed over.

To reproduce a previously handed-over structure for a product with a particular serial number, the user opens the historically fixed structure. A new resolution by serial number is useful for checking current rules, but does not itself prove which result was issued earlier.

## Example 2. Comparing electric motor variants

Several documentation revisions have accumulated for the `AIR180M4` electric motor. One added a new bearing supplier, another changed the temperature-sensor wiring diagram, and a third was withdrawn after testing.

The pump-unit designer wants to understand which revision first supported connection to the new diagnostic system. In the historical view, they see the changes by revision and select two revisions to compare.

This is an investigative operation. It does not mean that the pump-unit tree should contain all motor revisions simultaneously. After the analysis, the designer either leaves the selection rule unchanged or initiates a change and specifies the required revision precisely.

## Example 3. Investigating a hydraulic cylinder failure

The service department receives a complaint about a leaking hydraulic cylinder. Its serial number establishes that it was manufactured during the transition to a new seal material.

The history of the “GC-180 seal kit” object shows:

- the revision with the old material;
- the transitional revision effective only for a limited number range;
- the current production revision;
- a working copy of an experimental revision whose content was never handed over to production.

The specialist compares dates and effectivity. The experimental revision may help explain the design's development, but it must not be mistakenly considered installed in the product under complaint. The fixed structure shows the assignment that was issued. “What was actually manufactured” is established by separate execution and physical-instance records, including deviations from the assignment, not by revision chronology alone.

## Example 4. Data cleanup after migration from an old system

After migration, a standard fastener is found to have seven revisions, although only two differ in content. The others arose from old administrative operations.

The data quality team uses the historical view to:

- see all migrated revisions;
- find revisions without a clear reason for creation;
- match them to change notices;
- determine which revisions should remain available only for historical purposes;
- check whether the main revision is designated correctly.

This view helps correct reference data, but does not itself change structures or merge revisions. Every correction is a separate managed operation.

## Why “all revisions” cannot be an ordinary structure rule

Consider an assembly with three positions. The first part has four revisions, the second five and the third three. Mechanically expanding all variants already produces sixty combinations. In a multilevel product, the number grows even faster.

Most such combinations:

- were never released together;
- violate effectivity by time or series;
- mix working and approved data;
- correspond to no order;
- have no independent meaning as a product.

Interlink therefore shows history locally for a selected object or an explicitly defined analysis scope. A reliable comparison of two previously issued structures uses two fixed structures. Two resolutions with explicit inputs can also be compared, but this is a comparison of resolutions, not proof of production history.

Even an exact published state of the root gearbox does not itself fix the entire tree: a bearing position stored in it may still require revision selection. When opening such a root, the system must show the expansion inputs explicitly. Immutable evidence for the entire product is obtained only by retaining its exact complete structure within a declared scope.

The enterprise's need for a **planning order with alternatives** is retained separately: during planning, it may contain approved replacements and routes not yet selected. This is neither “show all revisions of every part” mode nor a completed, unambiguous production handover.

## Moving from history to an exact structure

From the historical view, the user can select a specific revision and:

- expand the history of its published states and permitted working copies;
- open the structure of a selected state with explicitly specified expansion inputs;
- compare it with another revision;
- use it as the source for a managed change;
- if authorized, pin the engineering revision at a particular position, or apply the stronger pin to a particular immutable state;
- see where the revision was used.

The transition is always explicit. Merely highlighting a history row does not change the active selection rule or affect other windows.

The two kinds of pin serve different tasks. A designer may require “use housing revision 05 specifically”, while retaining the ability to receive further published refinements within that revision. Reproducing a completed test requires a stricter decision: “use the housing content included in the test set”. These actions must not be hidden under one ambiguous “pin” command.

## How overview and selection are separated

| Aspect | Scenario requirement | Interlink approach |
|---|---|---|
| “All revisions” | May have appeared as a special selection rule | A separate historical view |
| Result | A set of revisions in a familiar interface | Engineering revisions, their content history and their origins |
| Moving to a structure | Specific modes are checked during migration | Root content and expansion inputs are selected explicitly; an exact snapshot is opened separately |
| Multilevel expansion | The requirement to distinguish history from a specific structure is retained | Viewing all revisions is not presented as an unambiguous production structure |
| Working data | The source installation's access and context rules apply | Explicitly permitted working copies are not mixed with published history |

## Open product questions

- Which historical-view columns matter most to enterprise specialists?
- Should revisions withdrawn from use be shown by default or only through a separate action?
- Should the default view expand only published states, or also working copies accessible to the user?
- Is history across a group of objects needed for data quality work?
- How should branching changes be shown when two new revisions were developed in parallel from the same source?
- Which comparisons of attributes, structures, geometry and documents should be launched directly from history?

## Acceptance criteria

1. The user sees all engineering revisions available to them, their origins and the published states of each revision.
2. A working copy from someone else's workspace is not disclosed without the corresponding access.
3. Main-revision designation, effectivity, approval status and the presence of a working copy are not combined into one indicator.
4. “All revisions” does not create a false multilevel structure from every combination.
5. Opening a revision and choosing its content are explicit actions that do not change other views' modes; an exact root is not presented as fixing all nested references.
6. The user can understand when a revision appeared and in connection with which change.

## Implementation status

The distinction between object, engineering revision, immutable published state and working copy is established in the target model. The complete user-facing history view, comparison, branching origins and display of migrated data must be implemented and verified together. This page describes expected behavior, rather than confirming that the listed screens are ready.

## Related documents

- [[Object's designated main revision|Selection-main-version]]
- [[Latest eligible revision|Selection-latest-version]]
- [[Revision pins and exact-state pins|Selection-exact-fixation]]
- [[Exact production order structure|Selection-order-snapshot]]
