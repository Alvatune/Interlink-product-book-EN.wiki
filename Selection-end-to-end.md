# Building a multilevel structure end to end

## Why a shared scenario is needed

In a real product, bindings, contexts, effectivity, rules, options and replacements occur together. The user opens a machine or pump station, not an individual mechanism. They expect a coordinated tree and an explanation of why each position was selected.

Interlink must apply the same selection semantics when viewing a position, expanding a tree, searching “where used”, running a background calculation and preparing an order. This does not mean one fixed order for every task. Identical inputs and the same profile produce the same answer; another explicitly selected profile may produce a justified different answer.

**Status:** target end-to-end architectural scenarios as of 6 September 2026. They define future acceptance, not a claim that an industrial module is ready.

## First the mode, then the inputs

A completed handover is read from its retained snapshot: revisions, alternatives and effectivity are not selected again. If the snapshot is damaged or belongs to the wrong order, reading fails rather than calculating a modern structure.

A live structure needs the root and structure scope, purpose, profile, a named rule with parameters, contexts, permitted workspaces, content mode, options, effectivity and the scope of replacement decisions. Not every parameter is always mandatory; the task determines which are required.

“Coordinates” here means domain conditions such as series, serial number and effectivity date. They are not CAD geometry coordinates. Site or climate may be other explicit conditions; their meaning is not guessed from the field name. The order date does not automatically become the effectivity date.

## Dependency order for a live structure

```mermaid
flowchart TD
    A["Declared inputs"] --> B["Required positions and variants"]
    B --> C["Revisions of the selected objects"]
    C --> D["Content of those revisions"]
    D --> E["Full check of the set"]
    E --> F{"Suitable for the purpose?"}
    F -->|"Yes"| G["Structure and selection bases"]
    F -->|"No or not proven"| H["Problem and next step"]
```

The diagram separates responsibilities. It must not be interpreted as a prohibition on reading the source revision before selecting an alternative: some authorizations belong specifically to a revision. In that case, the source revision and required content are established first, its authorization is then read, a replacement is explicitly chosen, and the ordinary mechanism selects the replacement's revision and content.

```mermaid
flowchart TD
    A["Original component"] --> B["Establish the revision that owns the authorization"]
    B --> C["Read its approved replacements"]
    C --> D["Explicitly choose a replacement"]
    D --> E["Select its revision and content"]
    E --> F["Check the whole set"]
```

This additional dependency is needed only when the authorization is tied to the source revision or exact state. An object-level replacement catalog does not require an artificial preliminary revision choice. Neither path permits taking an authorization from a neighboring revision, bypassing a hard binding or silently following a chain of alternatives.

## How revision and content are selected

The specified hard constraints and required precision are checked first. A binding to revision B prohibits moving to C but allows permitted content of B to be read according to the mode. An exact reference to a published state pins the content completely. A revision pin alone does not satisfy “exact states only”.

Ordinary production selection uses the sequence: **effectivity → context or group → active persistent revision preference → rule → explicitly permitted fallback**. A separate editing selection profile may place context before effectivity. This distinction is declared in advance; it does not arise simply because a working package exists.

A source can select a revision, leave the choice unconstrained, explicitly exclude it or report a conflict. Arrows between sources therefore do not mean “try the next one after any failure”. A hard binding, prohibition or access error cannot be bypassed through fallback selection.

Content is then determined for the selected engineering revision: published, permitted working or a particular exact state. If the context has already pinned content, that refinement is retained. If the content is unavailable or incompatible with the mode, the system does not return to choosing another engineering revision.

The properties of the whole set are then checked: interfaces, geometry, quantities, qualifications, files and other mandatory constraints. Matching admissible objects does not prove compatibility of their new states. A failed check does not start a hidden search through revisions.

## Scenario 1. An ordinary view of a production gearbox

A specialist opens gearbox RC-250 for serial number 1240. No experimental change context is connected; the content mode is published and the profile is production.

| Position | Condition | Selection |
|---|---|---|
| High-speed shaft | Revision C applies from serial number 1200 | C by effectivity |
| Housing | No special assignment | Designated main revision B |
| Discharge flange seal | An active preference for D is retained | D by persistent revision preference |
| Protective cover | The exact state of the signed-off variant is specified | The retained content itself |
| Vertical lubrication assembly | The horizontal variant is selected | Position not needed |

After shaft revision C is selected, published content of C is read. For the housing, main revision B does not turn into the latest experimental revision C. The seal result may change if a higher-priority context explicitly assigns another revision to it; the retained preference does not disappear.

If the serial number is missing, the system does not insert 1240 from another window. It requires the mandatory input or uses a separately supported overview mode. The user sees the difference between “the branch is not needed” and “the required revision cannot be determined”.

## Scenario 2. Designers and manufacturing engineers prepare an upgrade

Designers are developing a new engineering revision C of the housing and a working copy of cover revision B. Manufacturing engineers check the manufacturing route against the published content of cover revision B. Their contexts are combined for joint analysis, but their change packages remain separate.

In the editing selection profile, the design context may prioritize experimental revisions over production effectivity. This helps show the future structure. However, two incompatible content bindings for cover revision B cause a group conflict: the matching designation B is not enough.

The teams agree which content is the shared basis and save the iteration “Before testing the reinforced housing”. The designer completes the package while the manufacturing engineer continues working. The context is retained, and the reference to the completed working copy moves to the published result under an explicit policy, not to an arbitrary main revision.

The new investigation does not appear automatically in a production read. The next series needs separately approved effectivity, structure and a complete exact handover result.

## Scenario 3. A custom machine with a drive set alternative

A 60-tool magazine, full guard and automatic chip removal are selected for machine ST-500. Configuration conditions exclude the manual tray and the 30-tool magazine.

An approved set consisting of “motor, gearbox, coupling and adapter plate” is selected instead of the purchased geared motor. This decision applies to the particular order configuration; it does not change the authorization library for every machine.

The system checks the completeness of the set and preservation of participants that must remain for other selected decisions within that set. Unselected library proposals do not themselves prohibit overlapping alternatives. Engineering revisions and their content are then selected. The selected motor's shaft height has changed, but the plate still matches its earlier content. The motor's identity and the existence of an authorization do not cancel the incompatibility.

The user receives a set-level problem and chooses a new admissible decision. The system does not silently remove the plate or choose an old motor. If a search for alternatives is separately requested, it considers the declared candidates and returns a proposal with its basis; applying the decision is a separate action.

## Scenario 4. Northern-climate pump stations numbered 501–508

The order contains eight stations. A different seal is introduced from serial number 505, and the cabinet must meet a new condensation-protection requirement. The range crosses an effectivity boundary, so planning distinguishes stations 501–504 from 505–508.

The future cabinet is first checked using working materials. During handover preparation, its publication may be included in a coordinated set with other changes. The snapshot receives actual published states, not references to working copies that continue to change.

The complete result includes the required branches, standards and check bases within the declared scope. If one cable entry has no admissible content, ordinary production publication is blocked in full. A separate issue of an independent part is possible only after its scope has been explicitly defined, not by cutting off the problematic branch.

A month later, a new cabinet and different supplier priorities appear. The next live calculation may change. Earlier handovers remain exact; delivery and acceptance status are also tracked separately from content.

## Scenario 5. Repairing an old press and identifying the revision that owns an authorization

Service opens the press's earlier handover snapshot and confirmed installation events. These are different bases: the configuration handed over is not always identical to the actual configuration after repairs.

The press contains directional control valve revision B. An approved alternative for B requires an adapter plate. Revision C of the same original valve has a different authorization without the plate. Alternatives cannot be searched only by object name to take the more convenient rule from C.

The correct original subject is established first, and then its authorization is read. The engineer selects the complete replacement set. Selection of the new participants and a check of their exact content provide the repair basis. The replacement authorization itself does not change the installation facts; a separate event is recorded after installation.

## Scenario 6. One pump module in two locations

A standard module is installed in hot and ordinary zones of a rolling mill. Its internal bearing is one local position in the module's content. Changing the persistent revision preference of that local position affects every read of the same content.

To use different decisions in the two installations, the scope of a particular configuration must be explicitly defined by installation location, or different engineering variants must be created. Two tree paths identify different occurrences of one position. Until separate selection conditions are assigned to them, changing the shared position affects both occurrences; the paths themselves do not create independent settings.

In a bulk local command, two incompatible requests cause a conflict. Once the correct scope is selected, each branch receives its own explanation. A path-specific configuration choice and a local position assignment have different scopes and must not be mixed.

## From calculation to an official result

A successful view is not a release. The user chooses what to retain: a context, position preferences, an order variant, an iteration or an exact handover set.

The exact approval subject is pinned before approval. Approving housing edits is not equivalent to approving the entire configuration. The complete set takes account of unchanged participants, exact rules and relevant supporting inputs.

If the chosen contract is “release the approved exact content”, a new unused rule edition or someone else's change of a main revision does not rewrite it. If the process also requires the declared dependencies to remain current, a change to them causes a conflict. Current mandatory prohibitions, permissions and protection of the materials being written are checked in both cases.

The snapshot retains exact states and the reasons for their original selection. Reproducible files need more than a name or address: the required content is retained under the established retention policy. Later permitted disposal of historical data does not authorize substituting modern data for it.

## Errors do not become convenient answers

The absence of a position because of configuration, the absence of an eligible revision, assignment conflicts, incompatibility, an unproven result and denied access must be distinguished. They are different problems for different responsible people.

A local authorizing row does not override a general mandatory prohibition. A missing entry in an incomplete matrix does not prove compatibility. Each pair being admissible does not always prove that three or more participants are compatible together. The whole set is therefore checked jointly against every mandatory basis.

In ordinary viewing, a permitted incomplete picture can be useful. However, a screen filter, limited depth and a hidden branch do not determine the completeness of a production handover. If permissions and data do not allow the required complete result, the operation stops.

## End-to-end acceptance criteria

1. Identical inputs and the same profile produce identical revisions, content and reasons in a position view, tree and background calculation.
2. A revision and its exact content are distinguished; a hard binding to B does not become a reference to C.
3. A durable context and persistent revision preferences survive completion of a package.
4. Working materials are visible only within the declared permitted scope.
5. Production and editing selection profiles do not silently replace each other.
6. Exclusion, conflict and denied access do not turn into fallback selection.
7. A replacement authorization is read from the correct source revision if that revision owns it.
8. A set replacement preserves the full set, quantities and mandatory neighboring participants.
9. Compatibility is checked after content selection; there is no hidden rollback to another revision.
10. A repeated subassembly distinguishes a local decision from the scope of a particular occurrence.
11. An approved exact set is not silently recalculated before publication.
12. A completed snapshot does not change with a new publication or rule; a damaged snapshot is not replaced with a live calculation.
13. A complete production issue is not reduced to the visible or successfully processed part.
14. Handover history, replacement authorization and actual installation remain distinguishable.

Acceptance needs real data and expected results: source priority, effectivity ranges, linked contexts, synchronized completion, automatic binding and replacements. Unresolved details remain explicit in the profile and questions, rather than becoming hidden algorithm exceptions.

## Further reading

- [[The overall picture of changes|Selection-overview]]
- [[How users work|Selection-user-work]]
- [[Hard binding and exact state|Selection-exact-fixation]]
- [[Persistent revision preferences|Selection-soft-concretion]]
- [[Contexts and groups|Selection-contexts]]
- [[Iterations and restoration|Selection-iterations]]
- [[Effectivity|Selection-effectivity]]
- [[Approved replacements|Allowed-replacements]]
- [[Compatibility|Compatibility-matrices]]
- [[The exact order structure|Selection-order-snapshot]]
