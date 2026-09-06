# Preview, validation and approval

## Why this stage is separate

Knowing that five objects and twelve operations have been added to a change package is not enough. Before approval, the user needs an answer to a more practical question: **what will the product become if everything currently prepared is committed?**

Interlink's target model therefore provides a preview of the future state. It combines the published basis, selected drafts and prepared operations as they would appear after successful commitment. It is neither a separate database copy nor preliminary publication. A preview supports understanding and can become outdated. Before approval, authoritative validation creates an exact, checked plan. Commitment checks that plan, its mandatory conditions and current authorization, rather than silently substituting a new live selection for the approved result.

**The package need not cover the entire workspace.** The preview must show both the selected release portion and the remaining drafts. A selection context determines which revisions are considered, but is neither a place to store edits nor a commitment package. For example, a designer can examine a future gearbox with an experimental drive while including only an approved cover correction in the next release, provided that the release is internally consistent on its own published bases.

## Three distinct levels

### Overview of an open package

An ordinary overview shows:

- the change's purpose, type and status;
- the list of affected objects;
- owners, workspaces and editing restrictions, if enabled by the enterprise;
- the presence of working copies, warnings and decisions;
- the date of the latest activity.

This overview is useful to managers and related disciplines, but does not disclose every value that has yet to be approved.

### Exact preview

The preview shows the actual future result:

- object records after working values are applied;
- the future multilevel structure;
- added, removed and replaced positions;
- the revisions that will be selected at each position;
- future maturity and effectivity;
- effects on higher-level products, documents, manufacturing routes and orders;
- errors and warnings found at calculation time;
- the reasons for each revision selection.

This separation matters for confidentiality and usability. Not everyone who can see that a change is open needs access to its unfinished content.

### Authoritative validation

Validation does not trust a previously displayed preview. It reads the necessary basis, combines every selected part and its dependencies, applies mandatory rules and fixes the exact plan together with a content fingerprint. A file, draft or operation cannot be silently substituted in it. If approval must cover the entire package used as well as the edits, its exact structure and relevant inputs are retained too.

## How the future result is built

```mermaid
flowchart TD
    A["Selected work and bases"] --> B["Future structure"]
    B --> C["Preview and explanation"]
    C --> D["Domain validation"]
    D --> E{"Is the result admissible?"}
    E -->|"Yes"| F["Exact plan for a decision"]
    E -->|"No"| G["Reasons and corrections"]
```

The system does more than overlay changed fields. It first determines which positions are needed, which replacement alternative has been explicitly selected and which places in the structure it applies to. If authorization for an alternative belongs to a specific revision of the original part, that original revision or its exact state must be established first: authorization cannot be taken from an arbitrary revision. The shared selection mechanism then selects engineering revisions of the required objects and content within each revision, whether a published state or a draft allowed for design exploration.

Compatibility of the now-specific result is checked afterward. A position's persistent revision preference, context assignments and selection rules have different roles; their priority is defined by the selected profile, not by the order in which windows were opened. An existing snapshot is read directly: it must not be recalculated using today's preferences. Nor is an approved exact plan replaced by a new selection during commitment.

For example, a new motor may be admissible on its own, but fitting it into a drive may require a different adapter flange, cable and circuit breaker. The future structure must show that entire chain of consequences.

## What is checked

### Completeness of domain data

Checks cover the presence of mandatory identifiers, units of measurement, quantities, materials, owners, states and other data required by the enterprise model.

### Structural integrity

The system checks that relationships point to existing objects, do not create prohibited cycles and comply with allowed types. If a shaft cannot be included directly in an electrical cabinet, model rules must stop it rather than leaving it to be noticed in a later report.

### Unambiguous revision selection

In live selection, “no eligible revision found” helps identify what still needs to be prepared. But a published baseline or order snapshot must be complete within its explicitly selected scope: omission of a mandatory position blocks the entire publication. A technical projection is a separate representation for faster access, not a third kind of release. Commitment of the package itself requires a complete admissible structure only where this is a declared mandatory condition of that release. For example, a separate edit may release a missing part without publishing the whole machine at the same time.

A persistent revision preference is not treated as a “forgotten temporary choice” and is not removed automatically. Its meaning, position owner and admissibility under the process are checked. If publication completes a draft referenced by a working context, the plan must explicitly determine how that reference continues, rather than leaving it without a target.

Effectivity checks cover not only range format but also the consistency of overlaps under the declared rules. Boundaries such as “until”, “from” and “after” must have precise meanings. If a profile cannot resolve an overlap unambiguously, the system reports a conflict rather than selecting an arbitrary row.

### Compatibility of the complete selected result

Compatibility is more than asking whether part A can be replaced by part B. For example, two old pumps may be replaced by one new pump together with an adapter and new protection equipment. The plan includes all removed and added positions, quantities and required retained elements. Such a replacement cannot be applied only in part.

All mandatory constraints are checked together, including properties of specific states, material, operating conditions and applicable standards. Authorization of individual pairs does not prove the admissibility of the motor, cable and circuit breaker as a three-part combination. An empty reference-data cell or an unknown parameter does not mean permission either. The outcomes “incompatible”, “insufficient data” and “this type of check is not yet supported” must be distinguishable. A negative check does not start a hidden search for a more convenient revision.

### Consistent history

A draft retains the exact editing basis of a specific engineering revision. If another workspace has already published a new state of that revision, the system must not silently apply the prepared edit over it. Provenance history permits different engineering branches rather than only one linear chain. Designating a main revision for ordinary viewing is another separate decision: changing it is not the same as changing the target of your write.

### Enterprise process constraints

Policy may require a formal change notice for a released product, prohibit quick corrections to certain attributes, require a particular maturity level or a separate quality-department decision. The application defines corporate roles, workflow and signature admissibility. Interlink does not assign those roles, but performs the connected checks for current authorization, revocation and mandatory prohibitions at the write boundary. A previous positive authorization alone is insufficient.

Interlink also checks the exact subject of the authorization and the domain constraints. A completed process task does not replace data validation, and a matching content fingerprint does not replace current permission to perform the action.

### External consequences

Impact checks may identify affected orders, production statements, manufacturing processes, tooling and already published snapshots. An impact is not always a prohibition. It means that the person must see the consequences and perform the prescribed actions.

### Reference tables as part of the basis

If cutting parameters are selected from a reference table, approval must fix the required data edition, material, tool, condition range and units of measurement. A change to today's table must not retrospectively alter the original calculation parameters. A multidimensional table also requires attention to its shape and allowed axis values; a row with a similar name does not prove that the dataset is complete. See [[tabular data|Tabular-data]] and [[reference tables|Reference-tables]].

## Errors, warnings and notes

Users need to distinguish three outcomes:

| Level | Meaning | What the user can do |
|---|---|---|
| Error | The future state violates a mandatory rule; commitment is impossible | Correct the data, change the scope or abandon the package |
| Warning | The result is admissible but has a significant consequence | Confirm an informed decision, attach a justification or change the result |
| Note | Useful guidance that does not affect admissibility | Take it into account as needed |

Permission to “ignore a warning” must not become a general bypass of the rules. Every authorized exception records its basis, authority and the exact content to which the decision applied.

A separate outcome is that a check cannot be performed: a mandatory file is unavailable, permissions are insufficient or the required kind of calculation is not implemented. This proves neither incompatibility nor a positive conclusion. The interface must explain the uncertainty; a required but unchecked result cannot become authorized merely by acknowledging a warning.

## Content fingerprint

After authoritative validation, Interlink computes a **content fingerprint of the domain core**. This identifier binds the significant content of the checked plan:

- selected drafts in their exact states and prepared operations, including explicitly assigned transitions, effectivity, relationships and bindings;
- the exact release of the domain model;
- all applicable settings;
- all rules actually used in validation and selection.

The fingerprint is not intended for users to compare characters manually. It allows the system to prove that the domain set being committed is exactly the one that was approved.

The application adds process information: participants, workflow, signatures, authorization validity period and required reports. But significant files and calculation bases cannot remain merely “optional attachments” when they are what is being approved. For such a decision, the exact package must include the corresponding states, file contents, methods, standards and reference values used. A reference to a filename or today's material record does not prove which data was checked. All bytes need not be stored in the same database; exact addressing, availability for the required period and verifiable reference semantics are mandatory.

## Two different approval subjects

**Approval of an edit** answers: “Are these changes and listed actions authorized?” Correcting an inscription on a drawing may need precisely this kind of decision. A purchased-washer record opened alongside it does not become a signed participant merely because the approver viewed it.

**Approval of a configuration** answers: “Is this exact package authorized for the stated purpose?” The leak-tightness of a pump assembly depends on the housing, cover, seal, working fluid and test method. Their exact bases must be retained. Approval of only the differences in the housing drawing does not prove that the entire assembly passed the required check.

In both cases, the decision's scope is explicit. Retaining every possible dependency in the enterprise is unnecessary, but information on which authorization actually depended must not be silently excluded. A retained analytical draft variant does not become a released document merely by being included in an evidence bundle.

## How approval works

```mermaid
sequenceDiagram
    participant E as Engineer
    participant H as Host product
    participant I as Interlink
    participant A as Approver

    E->>H: Request an informative preview
    H->>I: Calculate the future state
    I-->>H: Structure, comparison and detected problems
    H-->>E: Show the result for further work
    E->>H: Start authoritative validation
    H->>I: Validate the entire future set
    I-->>H: Checked core and content fingerprint
    H->>H: Add calculations, reports and process evidence
    H-->>A: Show the result and exact fingerprint
    A->>H: Approve, reject or return for rework
    H->>H: Check authority, signature, validity and one-time use
    H->>I: Authorize commitment of this exact fingerprint
    I->>I: Check the exact plan and mandatory conditions
```

The host product, such as Alvatune, owns the workflow, tasks, deadlines, substitution of approvers and legally significant signature. Interlink is responsible for calculating the displayed future state unambiguously and ensuring that authorization cannot be applied to different content.

If an added calculation or report becomes a significant basis for the decision, it enters the exact subject before approval. Changing such a basis requires new preparation. Adding process information does not authorize silent expansion of an already checked or signed package.

## What happens after an edit

If cable length, fastener quantity, effectivity or another participant in the approved plan changes after approval, the old authorization cannot apply to the new content. It remains evidence of the previous decision, but does not extend to the new edit.

The user should see:

1. that the package has changed since the last decision;
2. exactly which differences appeared;
3. which checks have been rerun;
4. which decision must be repeated;
5. whether enterprise policy allows any earlier decisions to be retained.

Interlink does not decide whether the entire review board or only the manufacturing engineer must approve again. It gives the host product the exact fact that the subject has changed. Process policy determines the workflow. A new edition of an unused rule or a change to an unrelated object must not create an artificial need for reapproval.

## “The same package” and “a package whose bases are still current”

The condition for later commitment is also fixed before approval. If the task is to release exactly the tested package, later designating another motor as main does not substitute it for the original. If the task is to release only while the listed current bases remain unchanged, a change to them requires reconsideration. For example, the decision may have depended on the current motor assignment or the absence of a blocking quality finding.

| Change after the decision | Release the approved exact package | Release only while the bases remain current |
|---|---|---|
| Another motor is designated as main | Does not by itself replace the tested motor | Conflict if that assignment is a mandatory basis |
| A draft being published changes | The old plan no longer applies | The old plan no longer applies |
| Another team publishes a state of the same revision being edited | The write conflict must be resolved | The write conflict must be resolved |
| A mandatory quality prohibition appears | Commitment is blocked by the current prohibition | The same prohibition applies |
| An unused reference rule is added | The historical basis is not rewritten | Checked only for an explicitly declared dependency |

Exactness is therefore not indefinite authorization for use, and requiring current bases does not mean secretly replacing the approved package. Current authority, mandatory prohibitions and all explicitly specified conditions are checked in both cases.

## What the interface looks like

The target preview interface consists of six connected areas:

1. **Outcome:** whether the package can be committed, and why.
2. **Comparison:** what has been added, removed and changed.
3. **Future structure:** the product tree with selected revisions and reasons for selection.
4. **Impact:** where changed objects are used and which handovers are affected.
5. **Checks:** errors, warnings and confirmed exceptions.
6. **Decisions:** who approved which exact content, and when.

The route from an error to the place to correct it should be direct. “The structure is invalid” is insufficient without the position, rule and possible action.

## Example 1. Replacing a gearbox bearing

A designer replaces bearing 36210 with a reinforced alternative in an RC-250 gearbox. Everything looks correct in the bearing record. The future-structure preview shows that the outside diameter has changed and the existing cover no longer fits. The system also finds three gearbox variants using the same cover.

The user adds a draft of the required engineering revision of the cover and a new seal. The declared dimensional check or a connected engineering calculation confirms the selected fits. Purchasing analysis raises a warning: the remaining stock of the old bearing is not needed for the new series 145. Purchasing makes a separate decision to use it for repairs. Configuration authorization concerns the exact new package, rather than the bearing row alone; the stock record is not presented as an automatic physical movement of goods.

## Example 2. Changing a shaft manufacturing route

A manufacturing engineer moves shaft heat treatment to follow preliminary grinding. The preview shows the future operation sequence, new standard times, required tooling and impact on the production statement. Validation finds that hardness inspection remains tied to the former route position.

The manufacturing engineer moves the inspection operation. A subsequent warning reports a four-hour increase in cycle time. The production manager confirms acceptability and the quality department approves the inspection. The old decision cannot be used at commitment if the operation order has changed again.

## Example 3. An engineering agent's proposal

In the future, an Alvatune agent may prepare a proposal to replace a pump housing material. It acts under its own verified identity; history separately links it to the initiating engineer or an authorized autonomous task. The agent creates a working proposal and package, attaches exact calculation bases and stops before the required approval. The person sees the same domain preview as for a manual edit: future record, structure, impact, checks and provenance.

An agent does not receive the right to commit a change merely because checks passed. The host product checks authority and obtains a human decision, or a machine decision permitted by policy, for the exact subject. If the reference dataset changes the material's allowable temperature tomorrow, history must show the original characteristic used, while today's release must additionally check current mandatory prohibitions. Restarting the agent does not turn the earlier decision into authorization for a different material.

## Implementation status

The distinction between preview and validation, the exact plan, the two approval subjects and the two conditions for later commitment are part of the target contract. Full execution of selection, checks, publication and process workflows still needs to be implemented; a complete end-to-end interface is not yet available. Acceptance must demonstrate that an edit to an approved participant is detected, an unrelated new edition does not invalidate history, and a current mandatory prohibition actually blocks release.

Related documents: [[lifecycle|Change-package-lifecycle]], [[commitment and recovery|Change-package-commit]], [[snapshots and evidence|Change-package-snapshots]], [[approved replacements|Allowed-replacements]], [[compatibility matrices|Compatibility-matrices]], [[agents and traceability|Agents-and-traceability]].
