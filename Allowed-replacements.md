# Approved replacements: from authorization to application

## Five distinct questions behind a single “alternative” label

When a familiar part is unavailable, the enterprise needs to understand more than what can replace it: who authorized the replacement, where that authorization applies and what will change in a particular product. Repair adds another question: what was actually installed in the end.

Interlink's target model separates these facts:

| Stage | Domain meaning |
|---|---|
| Proposal | This object or set is worth considering |
| Replacement authorization | What may replace what, and under which conditions, is specified |
| Selection for a place of use | An alternative is chosen for a particular order, assembly or physical instance |
| Applied decision | The approved replacement has been incorporated into the declared working structure or issue |
| Actual execution | The parts or lots actually used have been recorded |

An ordinary list of alternatives may remain a candidate list. There is no need to turn every useful reference into a lengthy approval process. But when a reference is expected to provide demonstrable authorization for production, it must acquire the corresponding conditions and evidence.

**Status: accepted target contract; implementation and user interfaces are planned.** Required coverage includes individual and set replacements, restrictions by revision and effectivity, approval and explanation of the result. Disputed modes must be clarified with process owners and checked using acceptance examples.

## Authorization is directional and bounded

Authorization stating that “the reinforced bearing may replace the standard bearing in this pump” does not authorize the reverse. If the reinforced bearing in turn has a substitute, this does not create an automatic chain of authorized replacements for the original bearing.

Authorization must define the direction, scope of application, quantity and units, conditions, source and rule content. Revisions, tests, site, medium or series are considered where needed. A “global alternative” means the scope of the declared catalogue, not unconditional interchangeability throughout every product in the enterprise.

The authorization's validity period, the design's effectivity and the actual installation date are different information. Each process must make clear which date is checked. Cost or availability preferences apply to proposals that are already admissible; they do not make a technically unsuitable part suitable.

## One complete set replaces another, rather than independent pairs

A required scenario replaces several original participants with several new ones. For example, a motor and coupling are replaced with a geared motor, adapter plate and fastener set. Authorization applies to the complete alternative. A geared motor from one alternative and a plate from another cannot be combined and called an already approved set.

Interlink retains each alternative's complete composition, quantities, roles and mapping to the participants being replaced. If a mandatory participant is missing or no suitable revision can be found for it, the set has not been successfully resolved. Applying a complete alternative must change all declared participants together or none of them.

One process may require exactly one active alternative in an author-defined replacement group. Another needs a library of several authorized alternatives from which different orders choose independently. Interlink must support both scenarios: a restriction on a particular group does not become a general restriction on the alternatives library.

## Library, binding, selection and fact

```mermaid
flowchart TD
    A["Describe checked complete alternatives"] --> B["Bind roles to specific<br/>positions and quantities"]
    B --> C["Select an alternative for an order<br/>or a particular place of use"]
    C --> D["Check and apply<br/>the approved decision"]
    D --> E["Record actual execution later"]
```

A library pattern describes roles: “main drive”, “adapter plate”, “retained controller”. Binding shows which real participants they correspond to in this product and determines quantities. Selection identifies the required complete alternative for a particular scope. It does not rewrite the general structure of other orders.

It is especially important to distinguish the right and left pump units in one station. A matching part or revision is insufficient to address a replacement location. Before confirmation, the user must understand whether they are changing the general structure of the subassembly, only its right-hand occurrence in the order, or the actual configuration of a particular physical instance.

Several library proposals may affect one position: while they remain alternatives, this is not an error. A conflict arises when incompatible actions are to be applied together. One part cannot be removed twice, nor can one location be changed independently in two contradictory ways.

There is a subtler dependency as well: two sets may require retaining one controller. This is a valid shared prerequisite, not double consumption of the controller. However, a third plan must not remove or incompatibly change that controller. Checks therefore cover not only the rows being changed, but also the conditions that the resulting product must preserve.

## How replacement connects to revision selection

Authorization may concern an object as a whole, a particular original engineering revision, or its exact content. If the authorization belongs to a part revision, that revision must first be determined. Selecting the substitute therefore does not always precede determining the original revision.

If authorization is attached to the original revision, that specific revision must first be established and the required authorization content read. A substitute is then selected, and its revision and content are determined through the ordinary mechanism. If the original exact content is already known, it is read directly. A catalogue independent of the original revision does not require an artificial preliminary step.

```mermaid
flowchart TD
    A["Determine the original requirement"] --> B{"Does authorization belong to<br/>a particular original revision?"}
    B -->|Yes| C["Establish that revision<br/>and read its authorization"]
    B -->|No| D["Read the applicable catalogue"]
    C --> E["Explicitly select a complete alternative"]
    D --> E
    E --> F["Select revisions of new participants"]
    F --> G["Check compatibility<br/>of the actual content"]
```

This sequence reflects a data dependency. The system must not take authorization from a neighbouring original revision if the required one is missing, or follow a chain of alternatives recursively without a specific authorized rule.

After the new participants are resolved, the [[compatibility of their actual content|Compatibility-matrices]] is checked. For example, the mounting holes in a particular plate must fit the selected geared motor. Failure does not authorize the system to silently take the next plate revision. It may produce a new proposal with an explanation, which undergoes its own review.

## What happens to bindings

A revision pin and an exact-state pin are not the same. The former prohibits moving to another engineering revision; the latter fixes particular content. Neither restriction is removed automatically because an alternative exists.

When the object itself is replaced, its previously pinned revision cannot “move” to the new object. The user or process must have authority to change the binding and explicitly define the new one. Otherwise, application is rejected.

A persistent revision preference for the previous object is also not transferred by matching revision labels. If revision B was preferred for the old motor, that does not imply a preference for revision B of the new motor. The new target receives a separately agreed rule: a new selection without a preference, a new persistent revision preference, or a permitted revision pin or exact-state pin. See [[revision selection mechanisms|Version-selection-guide]].

## How users prepare and confirm a replacement

The initiator specifies the business reason, original participants, scope and purpose: preliminary development, order issue or repair of a physical instance. The system shows available proposals and complete alternative compositions, authorization conditions, source, restrictions and check result.

The selected alternative first forms a prepared decision. The user sees a before-and-after comparison, quantities, new revision bindings and retained prerequisites. The work is available to its participants; accepting a decision for one order must not silently switch the structures of other orders. If the process requires approval, precisely the displayed content is approved.

Confirmation checks current authority, authorizations and whether significant source data has remained unchanged. A changed structure or withdrawn qualification requires stopping with an explanation or preparing a new decision. The system does not replace an approved set with a current alternative without the user's knowledge. Official publication remains a separate step where content is under engineering control; saving working content does not issue it automatically.

An approved exact basis does not become invalid merely because the library gains a new edition that has not yet been used. An active mandatory prohibition or a rule requiring a current basis is different: it may block a new application. History is not rewritten, and a recorded installation is not automatically reversed.

## Example 1. A bearing for a series-production pump

Procurement reports a delay in delivery of the standard bearing. An engineer finds authorization for a reinforced bearing covering the required pump family, series and operating conditions. The authorization is directional: it does not claim that the standard bearing is suitable everywhere the reinforced bearing is used.

The authorized substitute is selected for the order. The system determines its revision and checks fits and other mandatory conditions. If the original position has a revision pin that is prohibited from changing, authorization of an alternative alone is insufficient: separate authority or a process decision is required.

After approval, the selected order's configuration changes. The replacement does not enter other products' master structures without a separate intention. Production's report of installing a particular bearing lot will arrive later; the approval does not stand in for it.

## Example 2. Replacing a drive with a complete set

A machine has two checked alternatives: a motor with coupling, or a geared motor with plate and fasteners. The first order retains the original drive; the second selects the alternative from the same library pattern. No shared switch that would change both orders is required.

In the second order, the pattern's roles are bound to a specific machine location. The system calculates fastener quantities, determines participant revisions and checks mounting interfaces. The selected plate content is found to have a different hole pitch. The alternative does not become admissible merely because revisions were found for every participant.

The engineer receives the reason and prepares a new proposal with a suitable plate or another complete alternative. The geared motor and fasteners cannot be applied while leaving the failed plate “for later” when approval concerns a complete set. Partial preparation is possible in working content, but is not presented as completed application.

## Example 3. Two repairs and a shared controller

A station contains two identical pump units. A sensor replacement is planned for the right unit, and an actuator upgrade for the left. Both library patterns require retaining the shared controller with a particular interface.

The appropriate place of use is specified when each set is selected. The system does not extend the sensor replacement to both units merely because the object is the same. The shared controller requirement is valid: the controller does not need to be installed twice.

A third plan later proposes changing the controller. Even if it edits another structure position, the prerequisites of the first two decisions must be checked. Incompatible new controller firmware stops their joint application. The solution is to approve a new combined set of actions, rather than treat non-overlapping edited positions as proof of safety.

## A food manufacturing example: replacing a set of ingredients

A formulation may permit replacing one ingredient with a complete combination of concentrate and water on a specified quantitative basis. These are not independent “ingredient to concentrate” and “ingredient to water” replacements. The complete composition, formulation requirements and authorization for the particular application are checked.

Accepting an alternative for a production task does not prove that those specific lots were actually used. Consumption facts are recorded separately. This scenario uses the shared foundation for complete sets, while a domain module defines quantitative and industry-specific constraints.

## Scenario coverage, extensions and acceptance

Required coverage includes [[global alternatives|Selection-global-analog]], [[group substitutions|Selection-group-substitution]], complete alternatives, their presentations and work with planned-order variants. The allowance of one current alternative in an original group is retained in the corresponding compatibility mode, rather than becoming a restriction on the entire Interlink library.

Migration must preserve original participants, quantities, revisions owning the authorizations, dates, priorities and mode semantics. An unclear boundary on a position's repeated participation in a group must not be “corrected” by automatic merging or deletion. Source examples and result comparisons are needed.

Acceptance will check independent selection by two orders, complete rejection when a set participant fails, prohibition of silently removing a pin, a revision as the owner of alternative authorization, preservation of shared prerequisites and separate physical installation. More complex searches for an optimal set remain a development direction; required scenarios must not wait for a general-purpose solver.

Further reading: [[compatibility|Compatibility-matrices]], [[tabular evidence|Tabular-data]], [[changes and evidence|Changes-and-evidence]], [[orders|Orders-guide]].
