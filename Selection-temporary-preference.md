# A temporary preference for exploration is not the whole of soft binding

## The corrected understanding of the mechanism

A persistent revision preference retains the user's choice, can temporarily stop taking effect at a particular lifecycle step, and can be restored later. A temporary preference supports a bounded investigation. Their different lifetimes and completion rules mean that they cannot be combined into one package setting.

Interlink therefore provides separate [[full support for persistent revision preferences|Selection-soft-concretion]]. This page describes a narrower capability: temporarily preferring an engineering revision to test a variant without declaring it a permanent decision.

## Three similar actions with different lifetimes

| Action | Where it applies and why |
|---|---|
| Persistent revision preference at a position | Retains the intention to use an engineering revision on a particular relationship; it can outlive publications and workspaces |
| Durable context assignment | Defines a choice for collaborative work or a project; it has its own editions, bases and conflicts |
| Temporary working preference | Supports a bounded investigation; its scope and expiry are explicit |

Neither closing a package nor completing a workspace should delete a durable context or a published position-level intention under the guise of “cleaning up temporary settings”.

Exact content is another separate question. Preferring engineering revision 03 does not mean pinning its current files forever. A reproducible calculation retains its exact calculation basis.

## How temporary work will be organized

An engineer opens a workspace or exploratory context and chooses the purpose of the comparison. The engineer specifies the object, the preferred engineering revision and the supported scope. If a particular position or only one occurrence of a repeated subassembly is needed, that must be explicit: a setting “for the object throughout the context” is not the same as choosing “only the left pump”.

The system shows which decision applies to the ordinary structure and which will be used for the investigation. Access depends on permissions and the selected context, not just membership of a change package.

```mermaid
flowchart TD
    A["Set the purpose, scope and lifetime of the preference"] --> B["Calculate the working variant"]
    B --> C["Check the result and retain the calculation basis"]
    C --> D{"What decision has been made?"}
    D -->|Variant rejected| E["End the temporary preference"]
    D -->|Needed for further work| F["Explicitly create a durable context assignment or soft binding"]
    D -->|Needed for official use| G["Record effectivity, a binding or an order decision"]
    F --> E
    G --> E
```

The diagram does not promise automatic conversion of a temporary setting into an official one. Each subsequent form of retained decision has its own scope, permissions and checks. The temporary setting closes under a declared rule, not accidentally because of a lifecycle transition.

## Priority must not be hidden

A temporary preference does not remove a hard binding. If engineering revision 02 is pinned, a preference for 03 cannot replace it. An exact content reference is stricter still.

The interaction of a temporary choice, a durable context, a persistent revision preference and effectivity depends on the explicitly selected profile. An editing mode may put context before effectivity, while a production mode may give priority to conditions of use.

If the context already specifies incompatible exact content or two working copies of one revision, the system must show a conflict. “The last tab opened wins” is not a resolution rule.

```mermaid
flowchart TD
    A["Obtain the ordinary decision and temporary preference"] --> B{"Is the preference permitted in this scope and profile?"}
    B -->|No| C["Show the reason: stronger binding or conflict"]
    B -->|Yes| D["Select an engineering revision for investigation"]
    D --> E["Read permitted content of this revision"]
    E --> F["Retain the exact calculation basis and its assumptions"]
```

Checking a preference and retaining calculation evidence are separate actions. Even a permitted temporary choice does not automatically fix all data for future repeat calculations.

## Example 1. A bearing with a new lubricant

A gearbox uses bearing revision 02 in series production. The supplier provides revision 03 with a different lubricant. The designer wants to check clearances, installation and thermal conditions.

The designer creates a bounded investigation and temporarily selects 03. The ordinary series-production view continues to use the current decision. Before the calculation, the exact bearing and gearbox content used is retained.

If the variant is rejected, the preference ends. If it is needed from series 201, effectivity is recorded. If it must be retained at a particular position for further engineering work, an appropriate persistent revision preference is created. History must distinguish the original temporary preference from the subsequent decision: reject it, define effectivity or retain a persistent revision preference.

## Example 2. The motor of a prototype pump station

The motor has production revision 06 and experimental revision 07 with a different insulation class. The manufacturing engineer evaluates changes to cable entries and the test conditions.

The engineer temporarily prefers 07 in the prototype station's preparation context. If a working copy of 07 is available, the viewing mode must separately permit reading those working materials. Choosing the number 07 does not itself grant access to them.

After testing, the decision may remain a durable project assignment. It is then retained in the context and does not disappear when the current edit package ends. A permitted exact set is pinned separately for a particular production handover. A working copy is not presented as a published state.

## Example 3. Comparing two frames without changing the production machine

The analysis department compares revisions 04 and 05 of a welded frame. Revision 05 adds gussets, so mass, stiffness and natural frequencies need to be compared.

The two calculations use two explicitly specified configurations and exact bases. Switching a preference in one window does not change another calculation that has already started. A later frame edit does not rewrite the result of an earlier test.

If 05 provides no benefit, the temporary setting ends. The series-production structure does not change, but the comparison results and reason for rejection remain in the project history.

## Example 4. Only the left pump

The same pump subassembly is used on the left and right of a test rig. A new seal needs to be tested only on the left. Choosing a revision “for the seal object throughout the context” would affect both installations.

An explicitly scoped configuration decision is therefore used for the left installation's path. It does not change the standard subassembly's local structure in every use. This path-specific extension in Interlink is useful in its own right, but must not be presented as a proven internal storage mechanism for persistent revision preferences.

## What to do before an official release

The application using Interlink must show temporary assumptions and require the prescribed decision for each of them. Possible outcomes are cancellation, a durable assignment for further work, an effectivity change, an explicit binding or an approved order decision.

Approval of a temporary calculation does not mean approval of a new structure. Release checks the exact data and all mandatory constraints. A non-waivable safety prohibition cannot be bypassed by turning a preference into an “order decision”.

## What the user sees

The explanation should show the ordinary and working results, the preference's scope and lifetime, and the source of any stronger decision. If the choice is inactive because of a hard binding or a context conflict, this is stated directly.

A useful message is: “Revision 03 is selected only for the thermal investigation. The production assignment has not changed. The calculation uses the retained state from 18 April.”

## Acceptance and questions for specialists

The source workflows need to be checked to determine which commands create a temporary decision and which create a persistent revision preference. Bulk choices, automatic suspension and restoration through the lifecycle are especially important.

Criteria:

1. A temporary preference is not presented as full support for persistent revision preferences.
2. Its scope and lifetime are visible before it is applied.
3. It does not override a hard binding.
4. Completing work does not delete durable assignments.
5. Saving a working copy does not mean publication.
6. The comparison remains reproducible after later changes.
7. The official result receives its own verified basis.

## Implementation status

The separation of temporary investigations, durable contexts and persistent revision preferences is accepted in the target architecture. Specific user interfaces, completion commands and enterprise profiles still require implementation and testing.

## Related documents

- [[Full support for persistent revision preferences|Selection-soft-concretion]]
- [[Contexts and collaboration|Selection-contexts]]
- [[Hard and exact bindings|Selection-exact-fixation]]
- [[Effectivity|Selection-effectivity]]
