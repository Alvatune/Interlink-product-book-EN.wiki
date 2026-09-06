# Changes and evidence-backed history

## The outcome the enterprise needs

A product must evolve, but content that has been released and handed over must not be rewritten as current work changes. Several years later, it must still be possible to establish which housing was approved, which file the manufacturing engineer saw, which standards a calculation used and what the shop floor actually received.

Interlink is therefore planned as more than a store of the latest records. Its intended foundation separates unfinished work, the engineering revision identified by the user, its exact published content, the decision to apply a change and the facts of subsequent handover or execution.

This is an architectural plan, not a claim that the archive or user interface is ready. The complete operational workflow is described in the [[change package guide|Change-package-guide]].

## Ongoing work does not have to match a release in full

A workspace holds the team's unfinished edits. A selection context specifies revisions and content for a shared view. A change package selects what must be applied together. The workspace and context can continue to exist after an individual package has been applied.

This separation allows teams to correct a product in current use while developing its future variant. An enterprise may require exclusive checkout of a revision for editing or allow independent preparation. In the latter case, a competing publication detects that its basis has changed and does not overwrite another team's result. The working copy that encounters the conflict is retained.

```mermaid
flowchart TB
    A["Unfinished work"] --> B["Selected package"]
    B --> C["Exact approved plan"]
    C --> D["Confirmed application"]
    D --> E["Separate snapshot and delivery"]
```

The diagram shows distinct boundaries. Saved work is not yet approved; approval is not yet application; an applied result has not yet been received by an external system. Each stage must have its own confirmation, rather than being inferred from a single overall status of "ready".

## One engineering revision, several exact states

"Housing drawing, revision B" is a stable designation for the user. Its working copy changes when saved. Authorized completion of editing can publish a new immutable state of the same revision B. A new revision C is created through a separate domain action.

When another change is applied, the old published state is neither deleted nor updated with the new content. The earlier signature therefore remains evidence for the earlier drawing, but does not become a signature for the subsequent correction. Pinning revision B and pinning the exact content of B are different choices: only the second, by itself, prevents a move to a new published state of that revision.

An intermediate iteration is also different from a release. It preserves an exact working result so that it can be returned to later. Restoring it to a working copy does not automatically create an official state; subsequent application requires the usual checks. See [[iterations and restoration|Selection-iterations]].

## Exactly what must be approved

An approver may consider only a set of changes or the complete exact result with its relevant dependencies. For example, permission to correct a housing's mating diameter does not establish that the entire pumping station, with a particular motor and firmware, has been checked.

Configuration approval requires the exact states of the participants and the necessary supporting inputs: files, rules, standards, selected replacements and significant reference-data values. A simple reference to "motor revision B" is insufficient if B can acquire a new published state.

Preparation retains the exact approval subject. If an included working copy changes afterwards, a new plan is required. However, adding a new standard to the library that was not used in this decision does not rewrite the historical approval. A separate condition determines whether the new release must remain current with respect to the listed live dependencies.

For example, a repeat delivery may require exactly the previously approved configuration. For a new series, an additional check may be required to establish that the designated main motor revision and the applicable effectivity range have not changed. In both cases, current prohibitions on use and revocations of authority are checked again.

## An immutable structure and its evidence bundle

A structure snapshot preserves the complete selected result within its declared scope: positions, the exact content of included versioned objects and the necessary explanations of selection. It does not turn every relationship into a traversal of the entire enterprise. Handover of an individual assembly must first have its own explicitly defined release scope.

When a completed snapshot is read, revisions are not selected again. A newly designated main motor revision will not enter an old order. A missing required position, damage to mandatory content or its unavailability must not be hidden by silently reducing the structure.

A list of exact states is not always sufficient on its own. If the evidence relies on a drawing, calculation or table of standards, the exact resources, their provenance and the conditions for reading them must be retained. A file address does not guarantee that it will return the same bytes a year later. A checksum helps verify that content is unchanged, but cannot restore a lost file.

Retention periods depend on purpose and mandatory retention holds. A confirmed production package must not be deleted by simply closing a workspace. At the same time, there is no general requirement to keep every temporary view or diagnostic log forever. If mandatory material is lost, the system must identify what is missing and which parts of the historical result can no longer be verified without it.

## An action, an authorization and a physical fact

An approved replacement describes what is permitted. Replacement selection records the decision made for a particular order. An applied plan changes the relevant engineering or planning data. Installation on a physical instance is a subsequent, separate fact.

Similarly, approval of a drawing does not mean it has been issued to the shop floor; sending it does not mean acceptance of its business content; and acceptance of a work request does not mean manufacture. History links these facts without substituting one for another. This is especially important for maintaining digital twins and for agents: an automated executor's intention must not be presented as a successfully completed action.

## Example 1. A drawing signature after a correction

A standards checker signed an exact state of housing revision B. The next day, the designer obtained permission to correct an installation note and released a new state of the same revision B.

When opening the earlier signature, the user sees the earlier note and file. An ordinary read of the current content of B shows the corrected version. History records who applied the correction and why the new content is not covered by the earlier signature. If the new content requires another signature, the user interface shows that requirement.

## Example 2. Modernization with restoration from an iteration

The team saved an iteration named "Before replacing the seal" for a hydraulic cylinder's housing, cover and parts list. It then changed the seal material and installation dimensions. Testing showed that the earlier note should be restored while keeping the dimensions.

The engineer selects the exact iteration and only the content needed for restoration. The system shows the affected working copies and checks their current bases and permissions. Restoration returns the selected content to ongoing work without undoing the intervening history. After checking, a new package can publish the next result. The other objects are not rolled back along with it.

## Example 3. An agent prepares a drive replacement

An agent proposed a single-unit drive to replace a motor and coupling. To explain the decision, the object states it saw, the necessary files and standards, information about the approved replacement and the resulting compatibility are retained. If the authorization belonged to a particular source revision of the motor, that exact basis is recorded.

The engineer approves a specific prepared result. The mandatory intent to hand it over to the production system is recorded together with application; the corresponding message is sent after confirmation. If the response is lost, the system reconciles the outcome of the original operation instead of asking the agent to perform it again as a new one. Successful delivery does not yet record installation: a shop-floor supervisor later confirms installation on a particular pumping station.

## How history is protected during a failure

The domain result and its mandatory evidence must be saved together. Application cannot be considered successful if its mandatory history has not been recorded. When handover is an obligation of the operation, its durable intent is also saved in the same commit. The external call itself takes place as a separate step after confirmed success.

A lost response can leave an unknown outcome: the data has already been committed, but the user does not yet know it. The permitted approach is to find confirmation for the same operation and its original intent. A new operation identifier must not be used to bypass uncertainty. After success has been established, delivery continues; after failure has been established, an authorized new attempt can be prepared.

Detailed cases are covered in [[application and recovery|Change-package-commit]] and [[history, snapshots and evidence|Change-package-snapshots]].

## Implementation status and acceptance questions

These are the accepted architectural requirements as of 6 September 2026. The complete user workflow, file archive, signatures, integrations, recovery and agent evidence still require implementation and joint testing.

Acceptance must demonstrate that an old approved result can be opened after several new publications; that a significant decision can be reproduced from retained inputs; that historical validity can be distinguished from current authorization; and that a lost response can be handled without a duplicate effect. Logs or checksums alone do not establish this.

Related pages: [[workspaces|Workspaces-and-parallel-work]], [[preview and approval|Change-package-preview]], [[agents and traceability|Agents-and-traceability]], [[orders and production|Orders-guide]], [[questions about objects and changes|Questions-versions-and-changes]], [[questions about documents|Questions-documents]].
