# Change package status, open questions and acceptance

## How to read the readiness map

The map has been updated against the technical documentation from September 2026. It distinguishes the accepted meaning of each mechanism, its implementation and questions for enterprise specialists. A rule documented in detail is a commitment for future implementation, not proof that it can already be carried out through a user interface.

Several statuses are also independent from the user's perspective: whether work has been saved, the exact subject of the decision has been approved, the data changes have been applied, the snapshot has been published, and the result has been delivered to and accepted by an external system. Actual manufacture or installation is another separate line of progress. Completing one does not automatically complete those that follow.

## Readiness map

| Area | What has been accepted | What exists and what is still required |
|---|---|---|
| Type definitions and physical model | The domain model defines typed storage, rather than a universal collection of unnamed values | Model-language parsing and validation, physical-schema generation and descriptions of schema changes already exist. Some parts are tested against a real database. This is not a completed user-facing change process |
| Engineering revision, state and draft | The engineering revision designation is separate from immutable published content and editable work | The target model is accepted; migration of earlier software contracts still requires implementation |
| Workspace | Holds long-running work that can continue beyond one release | Complete storage, commands and user-facing tools remain to be implemented |
| Selection context | Holds revision assignments and selection bases; it is not a package of writes | Full execution of selection, context groups and continued use of working references after publication are still needed |
| Change package | Explicitly selected drafts and actions for one coherent application | The contract is defined; complete end-to-end execution is not yet available |
| Atomic publication set | Several truly indivisible packages are checked and applied together | A target capability; separate approvals of parts do not replace the overall check |
| Parallel work | Independent workspaces are permitted; a conflict over the published basis preserves both efforts | The complete conflict mechanism and resolution workflow require implementation. Enterprise policy may enable exclusive editing |
| Named iterations | Durable, exact working alternatives, comparison and explicit restoration of selected data | A target contract; restoration to a draft only must not create a publication |
| Preview and preparation | An explanation of the future result and a separate immutable checked plan | The full computation path and interface are not yet ready |
| Approval | Authorization of an edit is distinguished from authorization of an exact configuration, with separate requirements for remaining current | The application builds the approval route and verifies signatures; Interlink must check the exact approval subject and mandatory conditions |
| Application and recovery after failure | The entire plan, mandatory history, operation receipt and mandatory handover intent are committed together | The target contract is accepted; implementation and tests of response loss, concurrency and restart are required |
| Persistent revision preference | A retained preference for an engineering revision at a particular position, whose effect is managed by the process | Full coverage is planned; this is more than a temporary package setting |
| Tabular data and compatibility | Indexed reference datasets, multidimensional tables, object maps and mandatory constraints | Architectural boundaries and stages are defined; completed execution of every form is not claimed |
| Replacements | The authorization library, attachment to a structure, selected alternative, its application and physical installation are distinct | Single and set replacements are planned; implementation, acceptance examples and acceptance checks are needed |
| Snapshots and evidence | The exact result, purpose, necessary files and retention periods are defined explicitly | Complete retention, historical reading and migration verification still require implementation |
| User-facing tools | Record views, a tree, comparison, approval, tasks and understandable diagnostics | Part of the application; no production-ready end-to-end process exists yet |

Existing work on the physical schema and migrations is substantial: it would be wrong to say that the project contains only a textual language. However, the existence of real tables, generation or interfaces does not establish the reverse claim that the workflow "an engineer changes the structure and safely releases an approved package" is already available. Planned execution mechanisms and testing still lie between these levels.

## Decisions that are no longer open

**Saving is different from publishing.** A draft can be saved many times without a new published state or a change to the engineering revision designation. Restoration from an iteration can also be limited to working data.

**Work, selection and application have different boundaries.** A workspace may contain unfinished alternatives; a context may contain object assignments without drafts; a package contains only the selected coherent part for the next release. A context group does not have to complete as one atomic publication set.

**Parallel work does not mean lost edits.** Different teams can work on the same engineering revision. If the published basis changes, a later publication encounters a conflict rather than gaining the right to overwrite someone else's content. Exclusive editing remains an additional mode.

**A revision pin is different from exact historical content.** A reference to revision 03 prevents selection of revision 04, but the particular bytes of revision 03 are determined by a separate mode. Signatures, handovers and evidence use an exact state.

**Persistent revision preferences are not removed before every release.** They are retained selection intentions at positions, with separate rules for their effect and lifecycle. Temporary exploration, a context assignment and a persistent preference must be distinguishable.

**Approval is bound to an exact subject.** Authorization of an edit does not automatically sign everything the user expanded in a tree. Authorization of a configuration additionally retains the necessary states, files, standards and other inputs.

**Exactness and remaining current are independent.** A previously checked package may be released intentionally, or the listed live bases may be required to remain unchanged. In both cases, current mandatory prohibitions and authority requirements apply. A new, unused rule edition does not rewrite earlier evidence.

**The final selected result is checked.** Replacement of several positions accounts for all removed, added and retained elements. Compatibility is also checked after exact states have been selected. Failure does not trigger hidden substitution of a more convenient revision.

**An unknown outcome is not treated as rollback.** The operation has a stable identifier and exact intent in advance; a successful outcome retains an operation receipt. After a lost response, the outcome of that same operation is established first. A new identifier must not be used to bypass reconciliation.

**Publication does not prove external execution.** Handover intent, delivery, acceptance, manufacture and installation have their own confirmations. In particular, an approved replacement must not be turned into a claim that the part has already been installed.

## What still needs to be established with enterprise specialists

### Which facts does "approved" mean at the enterprise?

Several real approval routes are needed: correcting a text note, changing part geometry, replacing a material and releasing design together with manufacturing process data. For each, it matters whether approval covers only the set of edits or an exact package with files, standards and methods. This determines the approval subject and the boundary for renewed approval, not just the appearance of buttons.

### How do users use iterations and restoration?

Exact, durable iterations are already planned. What needs clarification is practical behavior: who may select one, which data is saved together, whether only a part may be restored, where old data is transferred and whether a protective iteration is needed. For example, does the manufacturing engineer restore yesterday's route into the current part revision, or create a new independent variant from it? These actions must not be merged into a single ambiguous "revert" command.

### Where is exclusive editing truly necessary?

Examples of long-held checkouts, emergency changes and parallel work across disciplines are needed. If manufacturing engineers change independent parts of a process sheet, it matters what the enterprise regards as the unit of responsibility. The answer helps configure workspaces and restrictions, rather than introducing a universal lock on all objects in advance.

### What are the exact rules for binding, alternatives and compatibility?

Initial datasets and expected results are needed: an active and a disabled context, persistent revision preferences at positions, lifecycle transitions, the revision that owns an alternative, effectivity dates, materials and set replacements. Boundary cases with more than one possible interpretation are particularly useful. Their scope, rule priorities and expected rejections must be agreed before implementation.

### Which bases must remain current until application?

A newly designated main revision, a new quality prohibition, a supplier change and the mere appearance of an unused reference rule must be distinguished. For example, may a tested pump be released with the previous motor after the catalog changes, or does the enterprise require a new check? This concerns the condition for authorization, not the immutability of a test already retained.

### What result must survive migrations, and for how long?

A machine release, a temporary calculation, a controlled copy of a drawing and a service confirmation may have different retention periods and material requirements. The mandatory files, means of reading them, grounds for prohibiting deletion and permitted disposal must be defined. Independent reproducibility cannot be promised if only the address of a long-deleted file is retained.

### Who is responsible for a discrepancy with an external system?

If Interlink has applied an order but production has not confirmed acceptance, who reconciles the result? How is a repeated message distinguished from a new handover, and an approved replacement from actual installation? Real cases of broken connections, late responses and rejection of an already published configuration are needed.

## Mandatory acceptance scenarios

Acceptance must check the user-visible outcome on prepared data, rather than whether command names match a familiar interface. For each case, retain the initial situation, actions, expected result, negative check and explanation of the intended behavior.

| Check | What must be demonstrated |
|---|---|
| Repeated draft saves | Published content does not change, and the engineering revision number does not increase |
| Release of a completed part of the work | Other drafts remain, but no mandatory dependency is broken |
| Atomic publication set | An error in the last part does not leave the earlier parts applied; the combined result is checked separately |
| An edit after approval | The earlier authorization does not extend to the changed subject |
| An unrelated new edition | No artificial conflict arises without a relevant dependency |
| A mandatory prohibition after approval | Application is blocked even in the mode that uses the exact approved package |
| Two editors of one revision | The first result is preserved; the later attempt encounters a conflict, and its work does not disappear |
| Restoration to working content | Only the selected working content changes; published history remains as it was |
| Protective iteration | The current edits about to be overwritten are retained, rather than another copy of the old restoration source |
| Cancellation of a provisional object | A simple command does not delete someone else's work, another revision or retained bases |
| Unknown application outcome | The confirmed earlier result is returned, or the operation remains pending; there is no second hidden effect |
| An undelivered message | Delivery of the same result is retried, rather than publication of a new one |
| Incomplete structure | A supposedly complete snapshot is not published with a required branch omitted |
| Set replacement | The entire selected set is applied together and does not violate the assumptions that other decisions require to remain true |
| Compatibility of exact states | An unsuitable combination is not corrected by silently selecting another revision |
| Historical reading | A new state, rule or file does not replace the earlier basis |
| Actual installation | Authorization and sending do not create an invented installation fact |

### Example 1. Correcting a note on a shaft drawing

The engineer changes the instruction "chamfer" to "deburr". Policy permits a local correction within the current engineering revision. Several saves remain working content; after approval and application, a new published state of that revision appears.

For acceptance, the same note is then changed after approval, and an attempt is made to use the earlier authorization. The new content is expected to be rejected. At the same time, a new revision of an unrelated washer in the catalog must not by itself invalidate the local decision. The user must understand exactly what was signed and why the approval route does or does not need to be repeated.

### Example 2. Modernizing a bearing assembly for the next series

The shaft and cover are ready in the workspace, while the instruction is still under discussion. The system must allow release of the completed pair only if the published instruction being used is actually suitable. A rule that "any subset can be published" cannot be inferred without checking its dependencies.

At the same time, the service team corrects a surface-finish requirement in the same engineering revision of the cover. After service publishes first, the modernization effort must encounter an understandable conflict over the basis, with both teams' work preserved. After the changes have been explicitly carried forward, the whole result is checked: dimensions, series effectivity and the exact states of the participants. A positive assessment of the shaft alone is insufficient.

### Example 3. Replacing a pump set and losing the response

At a pumping station, two old pumps are replaced with one new unit, an adapter and updated protection. This is one selected set of actions. In the acceptance example, an additional cable replacement removes an element that the first replacement plan requires to be retained. The combined check must detect the conflict, even though each declaration is valid on its own.

After the correction, the exact package is approved and applied together with the snapshot and mandatory handover intent. The response is lost. A repeated request must find the same operation and return its result, rather than create another configuration. Production's late acceptance is recorded separately; installation of the unit is confirmed later by an installation event. This single example checks the integrity of replacements, recovery after failure and the distinction between a delivered work request, its acceptance and actual installation.

## Clarity of the future user interface

Without reading a technical log, the user must be able to answer:

- what has already been saved, what is selected for the next release and what remains in progress;
- which engineering revision and which content of that revision they are seeing;
- what basis their edit started from and whether someone else has changed it;
- exactly what has been approved and which current conditions remain mandatory;
- why a particular revision or replacement was selected;
- which error blocks the result and where the only issue is insufficient data for a check;
- whether the data changes have been applied, the snapshot published and acceptance confirmed;
- whether the operation requires reconciliation after a failure;
- which data can be restored without losing current work.

If answering requires understanding internal database identifiers, the user interface has not yet met its product goal.

## Load, risks and the decision on production readiness

Checks must cover large structures, many parallel workspaces, lengthy approval processes, bulk changes, agent requests, migration and restart. Measurements must cover not only successful read speed, but also the cost of rechecking, retaining exact bases, resolving conflicts and recovering an unknown outcome.

Flexible parallel work reduces blanket locking, but requires convenient comparison. Exact decisions improve traceability, but require meaningful boundaries for renewed approval. Complete compatibility checking must not turn into endless, uncontrolled searching. A large archive needs a retention policy, rather than a promise of free, indefinite storage. These costs should be measured and improved, rather than hidden in sales copy.

The mechanism can be considered production-ready only when four conditions have all been met:

1. The required guarantees have been implemented and checked, including negative scenarios and recovery.
2. End-to-end mechanical-engineering examples have passed at a realistic scale.
3. Enterprise specialists have confirmed the mandatory user-visible outcomes and the clarity of the distinctions.
4. Users distinguish working, approved, published, handed-over and actually executed states.

Related documents: [[preview and approval|Change-package-preview]], [[application and recovery|Change-package-commit]], [[snapshots and evidence|Change-package-snapshots]], [[end-to-end examples|Change-package-examples]], [[tabular data|Tabular-data]], [[open questions about objects and changes|Questions-versions-and-changes]], [[current state and roadmap|Current-state-and-roadmap]].
