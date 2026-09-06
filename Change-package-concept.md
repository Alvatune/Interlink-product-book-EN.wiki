# What a change package is and where its boundaries lie

## The user need

An engineering change rarely affects just one record. A new bearing may require changes to a shaft, cover, assembly drawing and manufacturing process. Different people prepare these edits, and sometimes they must enter production together. An experiment may be running alongside them that is not yet ready for release and should not delay the approved result.

In Interlink's target model, **a change package defines exactly what to accept as one coordinated result now**. It consists of selected working data and domain actions, checked together. A package need not cover all of a team's work, every object in a change notice, or everything an engineer can see on screen.

“Commit the package” means apply its selected plan in full. If a mandatory condition is not met, none of the edits included in that commitment becomes official. The prepared working data is preserved: refusal does not mean lost work.

## Three different answers: where we work, what we see and what we release

In earlier Interlink descriptions, a package denoted both the workspace and the selection conditions. The current design separates these boundaries.

| Concept | Question it answers | Example |
|---|---|---|
| Workspace | Where is unfinished work saved? | A team spends a month upgrading a pump and keeps several working copies. |
| Selection context | Which revisions and content should a shared view consider? | The structure uses a tested motor and a working housing, although nobody is editing the motor. |
| Change package | Which edits must become official together? | The housing and seal are released on Friday; the new frame remains in progress. |

A workspace can outlive several commitments. A context can remain in use after individual pieces of work end. Combining contexts for a shared view does not oblige designers and manufacturing engineers to release all their results together. See [[workspaces and parallel work|Workspaces-and-parallel-work]] and [[selection contexts|Selection-contexts]].

```mermaid
flowchart TB
    A["Workspace"] --> B["Completed edits"]
    A --> C["Unfinished edits"]
    B --> D["Selected package"]
    D --> E["Validation and commitment"]
    C --> F["Continued work"]
```

The diagram shows the commitment boundary: the package selects the completed part of the work. Excluded edits neither disappear nor get published along with it. Before allowing that selection, the system checks that the work left unfinished is not a mandatory dependency of the result being released.

## What separating the mechanisms achieves

The user's domain requirements remain: unfinished edits must be separated from archived data, related work must be viewable together, iterations must be recoverable without losing history, and changes must be introduced under control. The same need does not, however, require the same internal container.

| Need | How Interlink expresses it |
|---|---|
| Working copy | Editable content of a selected engineering revision in a workspace. |
| Editing context and related contexts | Persistent assignments for reading, separate from storing and committing edits. |
| Iteration | A named, exact checkpoint of an intermediate result; restoring it to work is separate from publication. |
| Persistent revision preference | A retained preference for a revision at a specific position, with separate rules for when it is active. It does not disappear merely because a package closes. |
| Revision pin | A binding to an engineering revision. Keeping its content immutable requires a more exact choice of published state. |
| Change notice | A domain document and process with its own lines, bases and approvals; related to packages but not identical to them. |
| Logged or quick action | A simplified user path with mandatory checks, history and protection against concurrent writes. |
| Joint application | An explicitly selected package or an atomic publication set containing several packages. |

Requirements are refined through rules for mandatory change notices, permission for parallel work and events that automatically add context assignments. These settings are checked against reference examples; they do not become unconditional restrictions on every Interlink application.

## Revision, working copy and published content

An engineering revision, such as “Pump housing, revision B”, keeps its identifier until the user makes a separate decision to create revision C. B may contain several successively published content states. Each state is immutable: a new correction does not overwrite earlier dimensions, structures or associated exact files.

An ordinary save changes working copy B without making the result official. Committing a selected package can publish the next state of the same B if the lifecycle allows it. Creating a new engineering revision is a different action. Five saves and two authorized completions of editing therefore need not produce seven new revision identifiers.

Working content includes more than fields. Its owned lists, outgoing relationships and structure positions are saved with it. Other data, such as an independent operational record, a main-revision designation or a lifecycle transition, changes under its own rules. Such changes can be included in a shared package when a combined result is required, but not every change constitutes a new product revision.

## What the selected plan contains

The user should see a verifiable set of actions, rather than a promise to “upgrade the pump”:

- publish the prepared housing and seal content;
- replace specific structure positions with stated quantities;
- assign effectivity from the selected series onward;
- move the listed revisions to authorized lifecycle steps;
- explicitly change context assignments where required;
- include the exact edition of a standards table, the replacement authorizations and the compatibility check result;
- record the prescribed domain facts and bases.

Before final approval, the system retains the exact prepared plan: its selected participants, edit content, necessary starting states, applied rules and commitment conditions. Editing a working copy does not silently rewrite this plan. Different content requires new preparation and, if the process requires it, new approval.

The change record shows the reason for the work and its origin: a human action, import, automatic rule or agent task. The person responsible for the process and the actual actor are kept distinct. An agent started by an engineer does not turn its actions into the engineer's own actions.

## When part of the work can be committed

A subset may be selected if it forms an independently valid result. This is not a “skip errors” command. The system checks that the published structure does not refer to unfinished content left outside the release, that mandatory accompanying changes are included, that quantities are consistent and that the complete result is compatible.

If a new cover requires a new seal, the cover cannot be released alone under approval of their joint change. The seal must be included, an already published valid solution must be selected, or the intention must change and the plan must be prepared again. An independent marking plate being developed alongside them can remain in progress.

A phased release uses successive independent packages. Each commitment checks its own bases. An already committed first phase does not roll back automatically because the second needs further work.

## When an atomic publication set is needed

A set is needed when independently prepared parts have different owners but cannot be introduced separately. For example, a design package changes how a housing is located, while a manufacturing engineering package changes the fixture's locating elements. Their local checks do not yet establish the suitability of the combined result: final validation considers both packages together.

Once the joint set has been prepared, a single available participant cannot be committed under the earlier shared approval. Changing the set's membership or order requires new preparation. Two competing content variants for one engineering revision cannot be resolved by a rule that “the second package wins”: a single result must first be agreed explicitly.

Joint commitment is possible within a shared local data-commit boundary. A common change record does not make transfer to another PLM, ERP, MES or file store atomic. External receipt and application are recorded as separate facts, with delivery retries and outcome reconciliation.

## Replacements and tables use the same change path

An approved replacement is initially a domain rule, not an already changed structure. The user selects a solution for a particular order or structure; the package contains its full consequences. For example, switching to an integrated drive requires removing two former units, installing one new unit and retaining the existing controller as a mandatory prerequisite.

Another selected edit must not silently remove that controller. At the same time, two replacements that both require it do not consume one controller twice. Both the actions and the prerequisites that must remain are checked. After the exact participant content has been selected, a final [[compatibility check|Compatibility-matrices]] is needed, rather than a check of object names alone.

If authorization for an alternative belongs to a particular revision of the original motor, that revision and the required content of its rule must be established first. Authorization cannot be taken from an arbitrary revision of the same motor. The new target is then selected, and its revision and content are selected through the ordinary mechanism. A final compatibility failure does not authorize the system to try other revisions silently. See [[approved replacements|Allowed-replacements]].

A reference-data table can also participate in a change. For a cutting-parameter table, validation checks its declared axes, the completeness of the required grid and the presence of mandatory values. Five loaded cells out of six required can be saved as unfinished work, but cannot be presented as a complete approved dataset. New standards enter approval in exactly the edition used by the manufacturing engineer. The differences between ordinary reference datasets, complete grids and sparse maps are explained in [[tabular data|Tabular-data]].

## What remains outside the package boundary

The host application, Alvatune or another product, defines approval workflows, roles and tasks. Interlink checks the exact subject of the decision and whether the action is allowed, but does not impose a single engineering standards review process on every enterprise.

Changing the domain model itself, such as adding a type or changing a field's meaning, follows a separate controlled model release and data migration. It is not disguised as an ordinary product edit.

CAD and file services manage the bytes of drawings and models. Verifiable approval requires exact resources and confirmation that they have been retained, rather than just a file path. A complete structure snapshot is also a separately selected result. It can be included in the same local commitment as the package; if the snapshot is created later, its failure does not cancel an earlier committed change.

## Example 1. Correcting a surface-finish designation

Engineering standards review finds an error in the drawing of housing revision B. The designer opens a working copy, corrects the designation and saves it. A manufacturing engineer authorized to view working content sees the correction. The shop floor continues to receive the previously published content.

If enterprise rules allow a correction within the same engineering revision, the designer prepares a small package. Validation is followed by a new published state of B. The identifier B remains; an order handed over earlier continues to refer to its previous exact content. If this field and stage require a change notice, the simplified command directs the user into the formal process rather than bypassing it.

## Example 2. Releasing part of a gearbox upgrade

The workspace “RC-250 service-life improvement” contains edits to the housing, shaft, cover and an experimental temperature sensor. The housing, shaft and cover have been approved as a single bearing assembly. The sensor does not affect the mating interfaces, but is still undergoing tests.

The coordinator includes the first three results and their related documents in the package. Validation confirms that the released structure has no reference to the working sensor and no mandatory unfinished dependency. The package is committed in full; the experimental work remains open. If the new shaft had required a cover that was not ready, excluding that cover would have failed validation.

## Example 3. Replacing a drive and test standard together

A new drive has been selected for a pumping station. Its use is allowed only with a specific controller and a different vibration standard. The designer prepares the structure change; the manufacturing engineer prepares an edition of the test-parameter table. The departments work independently, but these results cannot be released separately.

The joint plan lists the original and new configurations, the retained controller, the exact standard edition and the test conditions. Validation considers the actual selected states of the drive and controller: matching model names do not establish firmware compatibility. On success, both packages are committed together. The MES then receives a task; delivery confirmation does not yet mean that the drive is installed in a physical instance of the station.

## What the user should see when an action is refused

A refusal explains its cause: the starting published content changed, a mandatory part of the plan is missing, a material authorization was withdrawn, two decisions conflict, or necessary data is unavailable. Insufficient data is not called incompatibility, and permission is not invented merely because no prohibition was found.

If the commitment response is lost, the interface shows an unknown outcome and reconciles the result of the same operation. The operation must not be committed again as a new one: the first attempt may already have completed. The confirmed result, mandatory history and prescribed message for subsequent handover must belong to one commitment.

## Implementation status and acceptance

The behavior described is an **accepted target contract**, not a ready industrial capability. End-to-end implementation of workspaces, publication, atomic publication sets, restoration, tabular data and replacements still requires development and validation. This description is aligned with the architecture as of 6 September 2026.

Acceptance must demonstrate three main outcomes: unpublished work is preserved; the selected approved result is applied in full or not at all; and history identifies the exact content and bases of every completed action. Detailed criteria appear in [[mechanism status and acceptance|Change-package-status]].

Related documents: [[guide|Change-package-guide]], [[the change lifecycle|Change-package-lifecycle]], [[approval|Change-package-preview]], [[commitment and recovery from failures|Change-package-commit]].
