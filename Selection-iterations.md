# Named iterations, comparison and restoration

## The engineering need an iteration addresses

Before a calculation, experiment or major rework, an engineer wants to retain an understandable checkpoint: “Before reinforcing the frame”, “After the initial layout”, or “Cold-weather test alternative”. Later, they need to compare the result with that point and, if the direction proved unsuccessful, return selected material to work.

An iteration must bring together several revisions and remain available after editing finishes. It therefore cannot be replaced by an undo button for recent actions or a temporary rollback point inside a package.

Interlink provides for a durable named iteration with exact retained content. **Status as of 6 September 2026: an accepted target workflow; the complete user cycle and migration have not yet been implemented or accepted through testing.**

## What an iteration stores

The engineer selects the objects and revisions needed for the stated purpose. The iteration retains their exact attributes, structure, required files and other declared inputs. Already published content can be retained by reference to a preserved exact state. Unfinished material receives an immutable saved copy.

The latter case matters: retaining working design content for comparison **does not publish it for production** or create a fictitious official state of an engineering revision. An iteration proves exactly what was saved, but does not by itself prove approval, qualification or authorization for use.

If the enterprise saves new content under an existing iteration name, a new edition of its contents is created. Earlier data are not overwritten. The user sees the checkpoint's name, edition history, author, purpose and scope of completeness.

## How an iteration differs from similar tools

| Tool | What it is for | What it does not promise |
|---|---|---|
| Saving a working copy | Avoid losing current work | Does not by itself create a named historical checkpoint |
| Local undo | Quickly reverse a recent action | Does not replace durable history spanning several revisions |
| Selection context | Retain engineering revision assignments | Does not permanently fix their content without an exact basis |
| Named iteration | Compare and restore a particular stage of work | Does not declare it released for production |
| Production handover snapshot | Prove the exact set handed over | Does not authorize freely restoring it into any current revision |
| New engineering revision | Start an independent line of development | Is not automatically required whenever an iteration is saved |

## How an engineer creates and uses a checkpoint

The purpose and boundary are defined first: only the frame and brackets, or also the hydraulics, calculation and files. The interface shows the included material and what remains outside the checkpoint. The system then checks that the data have been saved consistently and will remain available for the required retention period.

Viewing an iteration reads its exact content, rather than selecting again by today's rule. If a required file has been lost or a retained format can no longer be read, the system reports that limitation. A modern file with the same name is not substituted as a historical file.

```mermaid
flowchart TD
    A["Choose the purpose and material"] --> B["Retain exact content"]
    B --> C["Continue development"]
    C --> D["Compare with the iteration"]
    D --> E{"Is restoration needed?"}
    E -->|"No"| F["Continue with the current alternative"]
    E -->|"Yes"| G["Prepare a restoration plan"]
```

Saving a checkpoint and deciding to restore it are separate actions. Finding a suitable earlier alternative does not waive checks of the current destinations and permissions.

## How restoration destinations are selected

The source and destination are not always the same engineering revision. An iteration may contain frame B and bracket C, while the current development context assigns frame D and bracket E. The user must see in advance **which retained content will be transferred to which working revision**.

The plan fixes the selected subset, exact sources, destinations, their current content, required permissions and lifecycle transitions. Once approved, execution does not silently select the destinations again. If someone has changed a working copy that will be written to, an outdated plan must not overwrite that work.

A change to an unrelated context assignment need not by itself invalidate an exact mapping already fixed in the plan. If the process requires the plan still to match the current context, that condition is stated explicitly and checked during execution.

## Restoring to work does not publish

The normal safe path returns material to working copies. The engineering revisions' published content stays as it was. The user can refine, recalculate and obtain approval for the restored alternative.

If the user subsequently chooses publication explicitly, new published states of the corresponding engineering revisions are created. The system does not move a pointer backward as if the intervening publications never existed. History retains published and explicitly captured content, including an unsuccessful alternative if it was saved. There is no promise of automatic recovery for unsaved working material that has been overwritten.

```mermaid
flowchart TD
    A["Validated restoration plan"] --> B["Return material to working copies"]
    B --> C["Check and refine"]
    C --> D{"Has publication been decided?"}
    D -->|"No"| E["Keep the result in work"]
    D -->|"Yes"| F["Prepare and approve publication"]
    F --> G["Create new official states"]
```

The diagram does not authorize bypassing the lifecycle. If restoration requires returning to an initial step, changing authority or obtaining a new signature, those actions are included in the plan in advance.

## A safety iteration and a partial result

Before working material is overwritten, the process may require a safety checkpoint. It retains **the current content about to be replaced**, rather than repeating the old restoration source. The engineer can then also return to the state immediately before the operation.

If some destinations are inaccessible or cannot be changed, there are two explicit options: abandon the whole operation, or confirm an admissible subset if the process allows it. Silently following “restore whatever succeeds” is unacceptable.

Repeating a command after a lost response must not create a second restoration or additional publications. When the outcome is unknown, the result of the earlier action must be established first. This is the execution mechanism's responsibility; the engineer must not be required to guess manually what happened.

## Three practical examples

### 1. A gearbox cover before an oil-channel change

A design engineer saves the iteration “Before relocating the oil channel”: cover B, its structure and drawing. They then change the channel, but a calculation shows poorer lubrication. The engineer compares the geometry, saves the unsuccessful working alternative in a safety iteration and chooses to restore cover B into the working copy.

This action does not change the published drawing. The engineer adjusts only the sensor mounting and completes approval separately. The new content remains revision B if the process allows B to be edited; the earlier iteration and intermediate alternative remain available to explain the decision.

### 2. A frame and brackets after an unsuccessful test

The iteration “Before reducing frame weight” retains frame B and two brackets. Current development is already taking place in frame C. The user specifies that the retained frame geometry should be transferred into C's working material, while one bracket is kept in its newer form because its test succeeded.

A safety iteration of the current lightweight design is saved before application. The plan explicitly shows the subset, destinations and bracket that will remain unchanged. Interfaces must be checked again after restoration: transferring good earlier content does not guarantee compatibility with the newer participant retained in the set.

### 3. A control cabinet and a manufacturing engineer's parallel work

The team saves an iteration of the cabinet, wiring diagram and drive settings. After the first package closes, it becomes clear that the tested alternative was more reliable. A month later, the engineer opens the same iteration and prepares restoration into the current working copies.

Meanwhile, a manufacturing engineer has corrected the wiring diagram. Execution detects the changed destination; the system does not overwrite it with a restored copy of the older material. The teams compare the differences, approve an updated plan and apply the restoration. The old signature on the test set remains a signature on the old content and does not become a signature on the new issue.

## History for integrations and agents

Future automated actors need the same basis. To understand why a calculation tool or agent proposed a change, knowing an engineering revision by its designation is insufficient: the content it actually received is required, including authorized working material and files.

An iteration helps retain a stage of domain work, but does not replace the entire history of context delivered to an agent. The purpose, retention scope and required external inputs must be declared. The agent management system is responsible for organizing the cycle; Interlink must provide usable exact evidence without substituting today's data for the past.

## What to check at acceptance

An iteration must open after the workspace has closed; saving again under the same name must retain earlier editions. Restoration to work alone must not create official content. Destinations must match the approved plan, other people's edits must be preserved when a conflict arises, and a partial set must require explicit confirmation.

Separate checks cover the safety checkpoint, required lifecycle transitions, retry after failure, access to files and faithful migration of old named iterations. Importing an unfinished iteration must not retrospectively declare it a published engineering revision.

Questions for a particular installation include which material is included by default, how destinations are selected, when a subset is allowed, and which transitions and safety checkpoints are mandatory. The answers refine the profile without waiving basic durability or preservation of history.

See [[contexts|Selection-contexts]], [[work and publication|Selection-change-package]], [[persistent revision preferences|Selection-soft-concretion]], [[the exact structure of an order|Selection-order-snapshot]], and [[the guide|Version-selection-guide]].
