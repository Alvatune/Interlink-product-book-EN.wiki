# Change packages in Interlink

## What a change package is

A change package is a selected set of edits that must be checked and accepted as a whole. It can include prepared content for parts and documents, structure changes, effectivity, lifecycle transitions, replacement decisions and reference-data editions.

A package answers the question **“What should be committed together now?”** It is not the designer's entire workspace, and does not itself determine which revisions are visible in a structure. A workspace holds unfinished work; a selection context holds persistent revision assignments used when viewing data. These mechanisms are related, but have different lifetimes.

For example, a team spends several weeks upgrading a gearbox. Today it can release the housing and cover that have already been checked, leaving the temperature sensor in progress, provided that the sensor is not a mandatory dependency of the release. The selected package is committed in full or not at all. “Release the approved part of the overall work” is allowed; “skip failed rows in an already approved package” is not.

## What changed in the new architecture

Earlier descriptions treated the package as the single container for work, selection and commitment. Combining these proved too restrictive to cover all scenarios and support further development. The current plan provides for independent workspaces, contexts, engineering revisions and exact published states.

Users will be able to save a working copy repeatedly without publishing it. An authorized completion of editing will create a new immutable state of the same engineering revision; a new revision identifier will appear only through a separate domain decision. Restoring an iteration to working content will not automatically release the restored content either.

Parallel work is not prohibited across the entire object. An enterprise will be able to choose exclusive checkout of a revision for editing, or independent preparation with conflict detection at commitment. A failed commitment must preserve the edits and explain the discrepancy.

## How to read these pages

For an introduction, start with the overview and two pages about preparing a result:

1. [[What a change package is and where its boundaries lie|Change-package-concept]] — why work, reading and commitment are separate.
2. [[Workspaces and parallel work|Workspaces-and-parallel-work]] — how long edits remain available, what other participants see and how conflicts arise.
3. [[The change lifecycle|Change-package-lifecycle]] — the path from a need to an official result.

The following pages explore specific decisions:

- [[Working data, visibility and concurrency|Change-package-visibility]] — published, working and exact historical reads.
- [[Preview, validation and approval|Change-package-preview]] — exactly what is approved and what is checked again.
- [[Commitment, cancellation and recovery from failures|Change-package-commit]] — the all-or-nothing boundary, conflicts and lost responses.
- [[Quick, formal and joint changes|Change-package-variants]] — simplified actions, change notices, several independent packages and an atomic publication set.
- [[Snapshots, evidence and history|Change-package-snapshots]] — exact structures, files, iterations and decision bases.
- [[End-to-end mechanical engineering examples|Change-package-examples]] — complete user tasks worked through.
- [[Status, open questions and acceptance|Change-package-status]] — what must be implemented and which examples must demonstrate it.

## The main user journey

```mermaid
flowchart TB
    A["Prepare the work"] --> B["Select a package"]
    B --> C["Check the combined result"]
    C --> D["Approve the exact plan"]
    D --> E{"Are the commitment conditions met?"}
    E -->|"Yes"| F["Commit the entire plan"]
    E -->|"No"| G["Preserve the work and explain the refusal"]
```

The user first prepares working copies and actions, then selects what will be included in the next commitment. The system shows the combined future result, checks dependencies and retains an exact plan for approval. An authorized simplified path may dispense with a separate manual approval, but does not skip mandatory checks.

The final operation checks the plan, its starting bases, current authority and mandatory prohibitions. On success, the entire selected result is applied and the required history is recorded. If there is a conflict, working copies remain available for comparison and further editing. Commitment does not automatically close the rest of the workspace.

## Approval does not mean “always use the latest”

For a release, the subject of the decision must be understood in advance. Approval may cover only the edits, or an exact configuration with all relevant dependencies: the motor, firmware, standards, files and selected replacements. These make different claims about what has been approved.

There are also two distinct ways to commit later:

- release exactly the approved result;
- release it only if the listed live bases are still current.

In the first case, a newly designated main revision of a purchased motor does not replace the approved motor and does not, by itself, invalidate the earlier decision. In the second, a change to an explicitly monitored assignment causes a conflict. Both cases retain current prohibitions and authority checks: historical approval does not authorize the use of a withdrawn material today.

## Three practical paths

### A small drawing correction

A designer changes a note in the working copy of the drawing “Housing, revision B”. Several saves do not create new official states. After checking it, the designer completes editing through an authorized action; a new state of B becomes available to ordinary published reads. An earlier production package continues to read its previous exact content.

The [[lifecycle|Change-package-lifecycle]] and [[visibility|Change-package-visibility]] pages are useful for this path. The key question for a product specialist is which changes at this stage are allowed without a new revision identifier, and when a change notice is mandatory.

### Interdependent design and manufacturing engineering edits

A housing receives new locating datums, and its fixture receives corresponding supports. The departments prepare separate packages, but applying only one would be unsafe. They create an atomic publication set, check the combined result and obtain a decision for that exact set.

If the manufacturing engineer changes a support after approval, the previous approval of the combined content no longer applies. The departments' other experimental work is not included automatically. This path is explained in [[types of changes and atomic publication sets|Change-package-variants]].

### Replacing a drive in a production order

A different drive is authorized for a pumping station, but only with a suitable controller and test standard. An engineer selects the replacement in a specific order, selects the revisions and checks their actual content. Approval is tied to this configuration and the exact standard, rather than merely the name of the alternative.

If two decisions both remove a required position, or one removes a prerequisite of the other, the combined plan is rejected. A successful check and authorization of the change do not prove physical installation: installation is recorded separately. Related pages are [[approved replacements|Allowed-replacements]], [[compatibility|Compatibility-matrices]] and [[orders|Orders-guide]].

## How new capabilities fit in

New domain modules use the shared change mechanism without introducing bypasses.

Tabular standards are prepared as content that can be validated. A complete grid must actually cover the declared axis combinations; an unknown measurement must not be presented as known. A table change and an engineering object change may need to be committed together. See [[tabular data|Tabular-data]], [[reference tables|Reference-tables]] and [[multidimensional tables|Multidimensional-tables]].

A persistent revision preference remains an independent intention attached to a position, with its own activity history. Closing a package neither erases it nor converts it into a revision pin. See [[persistent revision preferences|Selection-soft-concretion]].

Durable iterations allow a return to an exact earlier working result, including selective restoration. Restoring content to work and subsequently releasing it are separate actions. See [[iterations and restoration|Selection-iterations]].

Agent actions use the same checks and additionally retain the actual actor, the limits of its authority and the context of the decision. See [[agents and traceability|Agents-and-traceability]].

## Readiness boundary

These pages describe **target behavior under the architecture as of 6 September 2026**. They are not instructions for an already operational industrial design interface. Interlink is developing the necessary model, storage and verifiable commands; end-to-end workspaces, publication, approvals, restoration and user interfaces still need to be implemented and tested together.

Alvatune or another host product will define roles, workflows, tasks, forms and external handovers. These plans do not mean the corresponding interface already exists. Readiness must be demonstrated through real user scenarios and negative examples, including competing edits, unsuitable revisions, lost responses and partial failure at an external recipient.

Related material: [[changes and verifiable history|Changes-and-evidence]], [[how the system will work|How-system-works]], [[revision selection|Version-selection-guide]], [[questions about objects and changes|Questions-versions-and-changes]].
