# A coordinated future structure: work, context and change package

<a id="the-enterprise-need"></a>

## The enterprise problem

Replacing a gearbox bearing affects the shaft, cover, bill of materials, drawing and manufacturing operation. The designer and manufacturing engineer need to view the changes together while production continues to work from the approved basis. Editing contexts, including contexts linked to change notices, support this need.

In Interlink, **a workspace, a shared view and a release have different boundaries**. A change package describes specific actions; it does not replace a durable selection context.

## Three different boundaries

| Concept | Question it answers | Lifetime |
|---|---|---|
| Workspace | Where does the team keep unfinished edits? | While work continues; some edits may be published before others |
| Selection context | Which revisions, and which content of those revisions, must be viewed together? | Independent; it can remain after editing ends |
| Change package | Which specific results and domain decisions must be published in full? | One verifiable publication of a selected set |

A context can include a revision of a purchased motor that no one is editing. A workspace can hold several development directions for a housing. A package can include an approved housing and cover while experimental tooling remains in progress. A shared future structure does not require releasing absolutely everything that participants have open.

Departmental contexts can be combined for reading without requiring the departments to finish at the same time. If a shaft and cover must not become available separately, they belong in one package or a shared atomic publication set containing several packages. **A shared view and a shared publication are separate decisions.**

## Revision, working copy and published state

“Shaft revision 04” is the engineering revision familiar to the user. A permitted process can edit it while retaining the designation 04. Completion creates a new immutable published state of that same revision. Creating revision 05 is a separate action, not a consequence of every save.

Edits reside in a working copy. “Save” retains the work but does not publish it or change the production structure. For precise approval, the content being reviewed is pinned: a later edit must not silently replace what the reviewer saw.

```mermaid
flowchart TD
    A["Designers' and manufacturing engineers' workspaces"] --> B["An explicit context shows the shared future structure"]
    B --> C["Select ready results for the package"]
    C --> D["Check and approve the exact content"]
    D --> E{"Are the basis and permissions still valid?"}
    E -->|No| F["Retain the work and show the conflict"]
    E -->|Yes| G["Publish the entire selected package"]
    G --> H["Other working copies continue to exist"]
```

The diagram shows the publication path, not the full selection order for each position. Reading follows the declared binding, effectivity and context rules. In a compatible production selection profile, effectivity may precede context: opening the context does not mean “show the assigned revision regardless of all constraints”.

## How the user carries out the work

The lead opens a workspace and links it to a change notice. Participants create working copies of the required engineering revisions. The context receives explicit assignments: show the designers' working copy for the housing, the approved state of revision 03 for the motor, and the manufacturing engineer's working copy for the manufacturing route sheet.

Each assignment retains its inclusion basis: manual addition, enabled automatic population of an ordinary context, or the change notice's contents. These bases are independent. Removing a change notice line must not remove the same revision that an engineer separately added for reference.

Participants with the required permissions view the future structure through an explicitly selected context. An ordinary production view does not pick up other people's working copies. A background check receives its own launch inputs; switching windows does not change them. A reproducible report also retains the exact input content and rule editions, not just the context name.

When the work is ready, the lead selects the part to publish and starts checking and approval. The package includes working copies, position changes and the necessary decisions on effectivity, maturity and designated main revisions. Publication creates immutable content for the affected engineering revisions. Domain decisions take effect in coordination with that content.

## Example 1. Gearbox shaft and cover

The change “RC-250 bearing assembly upgrade” increases the bearing seat diameter. The designer edits shaft revision 04 and cover revision 06; the manufacturing engineer prepares machining route sheet revision 03. The context also includes an approved bearing of a different variant.

All four elements are visible together. A check finds that the new cover does not fit the old shaft. The shaft and cover cannot be published independently: they belong to one indivisible package. The enterprise process also requires the manufacturing route sheet to be included in the handover. The bearing needs no new revision: its existing exact state provides the basis.

If the cover is corrected after approval, the package is not published under the old signature. The user sees the changed content and repeats preparation and the required approval. Until then, production retains its previous basis.

## Example 2. Mechanical and electrical teams finish at different times

Designers of the ST-500 machine guard and developers of its electrical cabinet work in separate workspaces. Their contexts are combined to check cable entries and mounting dimensions.

The mechanical part is ready first. If the process permits independent publication, the designers complete their package while the electrical team continues working. In the shared context, the reference to the guard's working copy is replaced with its published state under a predefined rule. The electrical cabinet remains in progress. The context does not disappear or switch to an arbitrary main revision.

If implementation is permitted only jointly, publishing a document independently does not authorize manufacturing the whole set. An exact approved basis or an atomic publication set is created for the joint release. Domain dependencies determine the boundary; combining contexts does not.

## Example 3. Two teams correct the same housing

The service team fixes a hole defect in the current pump housing while designers develop a variant for the next series. One object can have different engineering revisions and independent working copies. There is no longer a universal prohibition stating that “an object belongs to only one open package”.

If the teams edit different revisions, they need not wait for each other. If both edit one revision and service publishes first, the second team receives a conflict: its work is based on the previous content. The edits are retained and do not overwrite the service correction. The engineer compares the results, transfers the changes to the new basis or explicitly creates another engineering revision.

An enterprise may require exclusive editing of particular objects. This restriction is a process and permissions rule, not an unavoidable feature of Interlink's design.

## Example 4. A long-running pump station check

An engineer starts a materials check on the future structure, then opens another order. The check continues to use the supplied inputs and the agreed source-data snapshot.

The report shows which document states, working materials and rule editions were checked. If the work changes later, the report remains explainable but is not presented as a check of the new content. Reassessment is started explicitly.

## Preferences are not removed by one blanket action

A persistent revision preference at a position, a durable context assignment and an explicitly temporary workspace preference must be distinguished. Closing the work can end only the last of these. It does not remove a persistent position choice or destroy the context.

If an order needs immutable content, an exact handover structure is created. A hard engineering revision choice does not replace it: the same revision may acquire new published states through a permitted process.

## Checks and error handling

Before publication, checks cover the completeness of the set, the expected source content, current permissions, mandatory constraints and the compatibility of the states actually selected. An approved replacement or a valid pair of options does not yet prove that the complete result is compatible.

If approval covers an exact retained basis, the appearance of a new, unused reference-data edition does not itself change that basis. If the process requires dependencies to be current at publication, a changed dependency triggers reassessment. In both cases, a current mandatory prohibition and a change to the content being published cannot be ignored.

The package is published in full or not at all. If the response is lost, the outcome of the previous operation is established first; a blind retry must not create a second release. Delivery to the production system and confirmation of its acceptance are tracked separately from publication.

## What the user sees

The interface explains: “Shaft, revision 04, designers' working copy”, “Bearing, revision 03, published state from the specified date”, “Machining route sheet is not included in publication”, “Conflict: another team has already changed this revision”.

Combining contexts checks not only the revision designation but also how content is selected. Two contexts pinning different immutable states of revision 04 are not consistent merely because their revision numbers match.

## Questions to validate with the customer

Real examples of linked contexts, automatic population and change notices are needed: which work can finish independently, which results must be released together, when exclusive editing is necessary, and how to display a conflict between content of the same revision. Effectivity and context priorities are checked separately in each declared profile.

## Acceptance scenarios

1. A shared future structure is obtained without exposing inaccessible working copies.
2. The context survives publication, and unfinished work does not disappear.
3. Shared reading does not impose shared publication; an indivisible release is created explicitly.
4. Parallel work does not cause lost edits or hidden overwrites.
5. Saving does not publish data or automatically increment the revision number.
6. Approval applies to exact content; a conflict leaves the work available for resolution.
7. Persistent revision preferences and durable assignments are not deleted as temporary settings.

## Implementation status

This is an accepted target model, not a finished user interface. End-to-end implementation of workspaces, contexts, publication and restoration is planned and must be tested against user scenarios. Forms, tasks and approval routes are built by the application on top of Interlink.

## Related documents

- [[Selection contexts and collaboration|Selection-contexts]]
- [[Persistent revision preferences at positions|Selection-soft-concretion]]
- [[Sequential change processing|Selection-sequential-changes]]
- [[Iterations and restoration|Selection-iterations]]
- [[The exact structure of a production order|Selection-order-snapshot]]
