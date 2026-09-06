# Snapshots, evidence and user history

## Three results that must have different names

After a change, an enterprise may obtain three different results:

1. **New published states**: the exact immutable content of engineering revisions. An authorized correction to revision 03 may create a new state of it without creating revision 04.
2. **A structure snapshot**: an immutable complete result for a particular release or handover, containing the included positions, their engineering revisions and exact states within an explicitly defined scope.
3. **An evidence bundle**: the exact significant data, files, standards and basis of a particular decision. If an independently readable external archive is needed, the application additionally prepares a self-contained delivery with the necessary materials and means of reading them.

Committing a package does not have to create a snapshot automatically. A snapshot does not have to copy every file and attribute, but the data required for its purpose must remain exactly accessible and be retained for the required period. Neither an exact reference nor a single fingerprint therefore creates a standalone legal archive by itself.

The following describes the target model as of September 2026. User screens, archival procedures and end-to-end execution still require implementation.

```mermaid
flowchart TD
    C["Commit the package"] --> R["New published states"]
    R --> S["Separately publish an exact snapshot"]
    S --> E["Standalone archive if required"]
    R --> L["Data change later"]
    L --> N["A new live structure may differ"]
    S --> Q["The earlier snapshot stays unchanged"]
```

## A commit and a snapshot answer different questions

A commit answers: **which prepared content and declared actions became official?**

A baseline snapshot or order snapshot answers: **which exact complete structure was published for a particular release or handover?** A technical view used to accelerate reading answers a different question and is not evidence of publication.

For example, a change to a bearing assembly creates new states of the selected shaft and cover revisions. An ordinary current view may later select different content. The release snapshot will continue to show exactly the set published at that time. Even a hard pin to an engineering revision does not replace such a snapshot: it prevents a move to another revision, but does not itself freeze every subsequent state of the pinned revision.

## Types of Interlink snapshots

### Baseline snapshot

A baseline snapshot records a configuration for release, exchange, reporting or audit. It is immutable and extends history through new publications without rewriting earlier ones.

In user language, this might be “the RC-250 gearbox release structure of 12 May” or “the set for certification testing”.

### Order snapshot

An order snapshot records the exact configuration of a particular release to production. The order itself remains live: its plan can change and a new exact result can be released separately. Retrying delivery of an earlier release uses the same snapshot rather than creating another. A new snapshot is needed for a new domain publication, not for every network delivery attempt.

Production reads the snapshot without selecting again under current rules. A motor revision released tomorrow therefore does not change yesterday's order.

### A technical structure projection is not a release snapshot

A technical structure projection is a prebuilt copy of the complete tree from an exact root to its leaves, used to accelerate reading. It is not a third type of published snapshot, but a supporting view for reading large structures quickly. It can be rebuilt, replaced or deleted; a baseline or order snapshot cannot be changed or deleted by an ordinary operation.

The user does not usually create it manually. An application using Interlink, such as Alvatune, requests its construction or rebuilding and must show a clear readiness status:

- **Ready**: the projection is complete for its recorded root and conditions and can accelerate viewing; this does not mean it contains the newest revisions.
- **Rebuild required**: significant dependencies of the requested live view have changed, so the earlier projection must not be presented as the result for the new conditions.
- **Rebuilding**: a new projection is being created; the application shows progress and does not substitute an old result for the new request without an explicit warning.
- **Error**: the complete tree could not be built; the user sees the reason, and the application either offers live calculation or blocks viewing until the problem is corrected. This choice must be defined by the policy of the particular product.

These four statuses belong to a named projection slot for a particular root and conditions. If a new view is needed, that slot moves to Rebuild required and then Rebuilding. Data from the earlier view may be retained temporarily, but are shown only with an explicit “Previous view” label; this is a warning, not a fifth readiness status or an answer to the new request. After success, the old data are replaced by the new ready projection. After a failure, the slot receives Error status and the application follows its previously selected policy: calculate live or block viewing. It must not silently present the previous view as the new one.

New revisions or rules do not damage the bytes of an earlier view. But if the request must account for changed dependencies, that view can no longer be considered a current answer. The system must detect this staleness and rebuild the projection, or show that the result is stale and identify the changed dependencies. A new unused rule edition does not make an earlier exact result false. A projection must not replace a baseline or order snapshot as evidence of an official release.

> **Implementation status.** The distinction between immutable snapshots and a replaceable technical projection, together with the readiness rules above, has been accepted as the target model. Complete user actions for snapshot publication, management of projection rebuilding and its operational screens do not yet form a finished end-to-end Interlink mechanism. The description below sets out the required future workflow.

## How a snapshot is published

```mermaid
flowchart TD
    A["Release purpose and scope"] --> B["Exact conditions and complete structure"]
    B --> C["Validate and obtain authorization"]
    C --> D{"All conditions met?"}
    D -->|"Yes"| E["Publish the exact snapshot"]
    D -->|"No"| F["Reject without a partial snapshot"]
```

The diagram shows publication only: the purpose and scope are declared in advance, the complete result is validated and authorized, and it is then published in full. Rejection produces no partial snapshot. Rebuilding a technical projection has a different meaning and the readiness cycle described above; it does not mean that a product has been released or an order handed over.

To the user, snapshot publication works as follows:

1. Select the root product and the result's purpose: a particular release or an order handover.
2. Specify one exact set of conditions: date, site, series, order and applicable rules.
3. The system shows the complete structure, the exact content of each revision, selected replacements, mandatory checks and decision basis.
4. If there is a missing result, ambiguity or unresolved mandatory incompatibility, correct the source data or plan; an incomplete result cannot be presented as a complete snapshot.
5. An authorized participant confirms publication of the exact result.
6. Open the completed snapshot from release or order history. A correction is made through a new publication, not by replacing the earlier snapshot.

A complete baseline or order snapshot, or a complete projection used to accelerate reading, must not secretly limit depth, skip an inaccessible branch or cut out positions through a screen filter. The result is built down to the leaves **within the explicitly declared domain scope**. For example, a machine's hydraulic power unit can be released separately as an independent part of the delivery with its own root and purpose. The control cabinet must not simply be hidden in the whole machine's tree and the remainder called a complete machine snapshot. Permissions are checked for the entire requested result; an inaccessible branch does not silently disappear from it.

A **fingerprint** is a value calculated from significant content. It can detect that the structure, revisions, rules or context changed after validation; it is not a user's signature or a replacement for approval.

Live selection may end with a clear “No eligible revision found” result. Such a gap is not allowed in a complete snapshot. Nor may missing matrix data replace evidence of compatibility: a mandatory check must have a reliable result. One release has explicit conditions and a defined set of roots; different scopes must not be silently combined under one vague “latest structure” label.

If a snapshot is approved before the commit, the final operation publishes exactly that plan. It rechecks the necessary conditions and permission, but does not select a newer motor to obtain a successful result. A change to mandatory bases requires an explicit conflict and, where necessary, new preparation.

## What a snapshot retains

A snapshot contains enough data to reconstruct the exact graph and explain the selection:

- the root and publication purpose;
- the engineering revisions and exact immutable states of every position;
- the structure and relationship directions;
- position numbers, quantities and units of measure;
- position configuration and effectivity parameters;
- the reason for selecting a revision;
- the root product, series, date and order context;
- the exact data model version, rule editions and settings;
- the author, time, publication provenance and decisions on applied replacements;
- the mandatory fingerprint of this domain core.

The same part in two places is retained as two positions with their own paths and meanings, even if the same revision was selected. With several roots, membership of the root is also distinguished: a bearing in the left drive must not be confused with the same bearing in the right drive. An approved replacement is recorded separately from actual installation in a physical instance.

## What a snapshot deliberately does not promise

A structure snapshot does not have to copy into itself:

- every attribute of every revision's object record;
- all source and derived files;
- rendered report images;
- signature certificates;
- external responses from ERP (enterprise resource planning), MES (manufacturing execution system) or an archive;
- the host product's files, signatures and software.

These data may be needed for a legally self-contained delivery. In that case, the host product creates a separate evidence bundle.

## The host product's evidence bundle

For a standalone archive or handover, Alvatune or another product may assemble:

- the structure snapshot itself;
- the required object records and files from exact published states;
- generated documents;
- the template version and generation rule edition;
- input parameters;
- decisions and signatures;
- fingerprints of all significant materials;
- external handover confirmations;
- a tool or a description of how to read the format.

The target model retains not merely a list of links but the ability to read mandatory content throughout the specified period. Each purpose defines the data to retain, the retention period, the grounds that prohibit deletion and the means of reading. For long-lived equipment, this may mean decades; a temporary calculation may have a different period. Immutability does not mean retaining everything forever.

Migration must not remove the last way to read evidence that is still required. The earlier format may be retained or transferred with demonstrated preservation of meaning; keeping and running every old program indefinitely is not required. After deletion under established rules, history must show which data are no longer available and why. A mandatory file cannot be deleted while full reproducibility of the set is still promised. Legal retention periods, signature qualifications and external archive procedures are determined by the application and operational profile, not by the name Interlink alone.

## A named iteration is not a release

An iteration retains an exact selected work variant, including unfinished content across several objects. It may be needed for restoration, comparing alternatives or reproducing what an approver or agent saw. Continuing to edit does not change the retained iteration. Saving again under the same name creates a new edition of it while preserving the earlier content.

Exactness does not increase engineering maturity: a snapshot of an experimental draft does not become a released document. During restoration, the user explicitly selects the destinations and extent of the transfer. Restoring only to working copies does not change published states. If an official release is needed, it undergoes separate ordinary preparation and validation. See [[Iterations and restoration|Selection-iterations]].

## What the agent saw when making a decision

To investigate an agent's recommendation, recording “housing drawing used” is insufficient. The exact drawing content, necessary files and reference values, input conditions, observed external-source responses and link to the specific run must be retained. Different external observations may have different timestamps; they cannot be described as one instantaneous state of the world without corresponding confirmation from the sources.

For example, an agent proposes a new machining regime based on an alloy-properties table. A month later, the table is corrected. History must show the value and unit of measure used at the time, not today's corrected row. At the same time, the agent's former read permission does not give every reviewer permanent access to those data: any new disclosure is checked against current authority.

## How the user reads history

The target history view must let the user move from a business event to exact data:

1. Open an order, release or change notice.
2. See the associated committed packages.
3. Open each package's result and decisions.
4. Go to published states and other commit results.
5. Open the published snapshot.
6. See the engineering revision, exact published state and selection reason for any position.
7. With the necessary access, open the evidence bundle and external confirmations.

History must not be merely a long technical log. The user first sees business events, then expands domain details and, when needed, technical evidence.

## Comparing then and now

The user can compare:

- two published states of one engineering revision, or different engineering revisions of an object;
- the official structure before and after a package;
- two baseline snapshots from different releases;
- two handovers of one order;
- an old snapshot with current live selection.

The last comparison is particularly important. It shows what has changed in rules and revisions since publication without rewriting the old result.

## Why a selection context alone is insufficient

Query conditions may include a date, serial number, rules and a durable context of assigned revisions. But a year later, similar conditions coexist with new states, assignments and reference data. The working context itself is not exact historical evidence. Even assigning the same engineering revision requires specifying exactly which content of that revision was used.

Reproducibility requires an exact immutable graph and retained provenance. Legal independence may additionally require an evidence bundle.

## Example 1. Releasing a gearbox

After committing the change notice, the enterprise publishes a baseline snapshot of the RC-250 for the approved configuration of series 145, the Perm site and the release date of 12 May. It records the engineering revisions and exact states of the housing, shafts, bearings and covers. Other conditions require their own explicit publication basis. A month later, an improved state of the same seal revision appears. A current view may select it, but the earlier snapshot retains the original seal even though its engineering designation has not changed.

If technical publications or the corporate archive needs a standalone set, the host product adds signed drawings, the parts specification, the change notice and file fingerprints.

## Example 2. Replanning a pumping station

A pumping station order is first handed over with a motor from supplier A. After a supply failure, the planner prepares an edit to the live order and explicitly selects motor B together with the required flange and cable. The complete set and compatibility of the exact states are checked. Simply saving this work does not replace the structure already handed over. A second snapshot is published only after separate authorization.

The first snapshot does not change. Separate confirmations show whether it was delivered and accepted, and then whether production's transition to the second snapshot was approved. Sending the second snapshot again does not create a third publication. The system must not simply “update the link” within the first result or treat authorized motor B as already physically installed.

## Example 3. Servicing an old press

A service engineer opens the press's release snapshot from eight years earlier and sees the hydraulic directional control valve specified at that time. They separately check the history of actual installations: a different unit may have been authorized during assembly or repair. The design snapshot alone does not prove that this particular part is fitted to the press.

The current reference dataset suggests a modern equivalent, but the system does not substitute it into the past configuration. The engineer prepares a repair change, checks compatibility with the actual equipment and records a newly authorized set. Removal and installation are registered after repair. If a required old file has been lost, the system explicitly reports the limitation of the evidence rather than opening a modern file with a similar name in its place.

## Access and immutability

Permission for any snapshot applies to the snapshot as a whole. A user must not receive a “complete exact structure” with positions or branches hidden because of access rights. If permission is insufficient, the system denies access to the entire snapshot. A separate restricted live view may be created for another task, but it is not this snapshot and is not presented as the source of the exact structure.

In the target model, baseline and order snapshots are immutable durable publication results. A correction creates a new publication; cancellation is recorded as a separate event. Ordinary editing does not rewrite them. Authorized disposal of retained content is a separate controlled procedure that checks retention periods, dependencies and deletion prohibitions; the earlier inventory and evidence of disposal are not replaced with new content. A technical projection, by contrast, is replaceable and has no evidential role in a release.

## Implementation status

The distinction between published states, exact snapshots, named iterations, evidence bundles and a replaceable projection has been accepted as the target model. Complete mechanisms for capture, publication, resource retention and restoration still require implementation. Signing workflows and a standalone legal archive are added by the application.

Acceptance must verify three boundaries: a new state does not change an old snapshot; an analytical iteration is not presented as a release; and authorization and handover are not presented as actual installation. Separate tests must demonstrate retention of mandatory data through migrations and failures, together with diagnostics that list unavailable materials and explain why they are unavailable.

Related documents: [[Committing changes and recovery|Change-package-commit]], [[Exact order structure|Selection-order-snapshot]], [[Order publication|Order-exact-publication]], [[Iterations and restoration|Selection-iterations]], [[Agents and traceability|Agents-and-traceability]].
