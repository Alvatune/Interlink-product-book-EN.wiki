# How users work with revision selection

## What the user receives

Selection should provide more than a part designation. It should explain which position is needed, which object is used, why its engineering revision was selected, which content is shown and whether the whole set is admissible for the current task.

For example: “Discharge flange seal: revision D was selected through a retained persistent revision preference; an accessible working copy of this revision is shown; production handover is not yet permitted.” This keeps revision selection, visibility of unfinished work and release authorization distinct.

**This document records the target user workflow as of 6 September 2026.** A complete finished user interface and industrial implementation of all the mechanisms described do not yet exist.

## Where work begins

The user opens a product, change project, order, iteration or previously published snapshot. The system first distinguishes the purpose of the read.

### A live structure based on published data

It is calculated under declared conditions: for the root product, series, date, site, configuration and selected profile. On the next run, the answer may change if significant source data has legitimately changed.

“Published data” does not mean “all of it is automatically authorized for production”. Lifecycle, qualification and current prohibitions are checked separately.

### Development using working materials

The user explicitly connects a context or group and permitted workspaces. This shows a future combination of revisions, including revisions the user is not currently editing. Working copies are not selected merely because they belong to the same person or reside in an open package.

A workspace, context and package are distinct. The context is responsible for assignments, the workspace for unfinished content, and the package for applying changes together. Their differences are described in detail in [[Contexts and groups|Selection-contexts]].

### An exact retained result

A historical snapshot is read without selecting revisions again. A named iteration likewise opens the retained content of its declared scope. Type, ownership, integrity, readability and current permissions are checked first. A damaged result is not replaced with a fresh calculation.

```mermaid
flowchart TD
    A["Open a product or retained basis"] --> B{"Purpose of the read"}
    B -->|"Current combination"| C["Live selection"]
    B -->|"Development"| D["Explicit contexts and working materials"]
    B -->|"History"| E["Exact retained content"]
    C --> F["Result with an explanation"]
    D --> F
    E --> F
```

The distinctions between modes remain visible in the user interface, rather than being buried in settings. Historical reading is not replaced by live reading, nor working content by published content without a declared transition.

## Roles and their decisions

The designer creates revisions, edits structures and assigns permitted preferences. The manufacturing engineer checks manufacturability, routes, standards and the connection to the design basis. The configuration manager specifies order options and chooses admissible variants. The planner prepares the exact handover and resolves obstacles.

The methods specialist defines rule forms and test examples; domain data owners manage effectivity, authorizations and reference-data editions. Shared and personal rules can be retained as managed data. Not every parameter change requires a new enterprise model version; changing the form of permitted rules is a different level of responsibility.

The application using Interlink provides user interfaces, roles, approvals and integrations. Interlink must retain and execute the agreed semantics, exact bases, constraints and error outcomes.

## Where the inputs come from

The user should not need to fill in technical fields manually. The interface gathers data from domain sources and shows its origin.

| Input | Example source | What must be explicit |
|---|---|---|
| Root product and structure root | Object details, order, project | Exactly what is being expanded and in which structure |
| Variant and options | Customer requirements | Explicitly chosen, inherited and still-unknown values |
| Series or serial number | Production plan, physical instance | A specific value or a separately processed range |
| Effectivity date | Production, repair or analysis plan | The date's business meaning; delivery date is not substituted automatically |
| Site | Order or project | Where the decision and standards apply |
| Profile | Operation purpose and permitted setting | Production mode or an explicitly selected editing mode |
| Named rule | Shared or personal variant | Its edition and parameters |
| Contexts and workspaces | Team selection | Assignments and permitted visibility of materials |
| Content mode | Viewing, editing, exact basis | Published, working or particular retained content |

A compact line is sufficient before calculation: “Pump station, northern-climate variant, series 145, Norilsk site, effectivity date 12 May, production-preparation profile”. The details reveal sources and missing mandatory values.

A serial-number range of 501–508 is not one notional serial number. If an effectivity boundary lies within it, structures must be split into the corresponding scopes or an explicitly supported range-calculation contract must be used.

## How decisions are made

For a live structure, the required positions and candidate structural decisions are determined first. If an alternative authorization is tied to the original component's revision, that revision and the required content are established before the authorization is read. A variant is then explicitly chosen; its participants are resolved through the ordinary selection mechanism.

Hard constraints and strict precision requirements are checked for every selected object. If there is no answer from a hard binding, the profile orders the engineering revision sources. In a compatible production selection profile, the order is effectivity, context or group, active persistent revision preference, named rule, then explicitly permitted fallback. In a separate editing selection profile, context may precede effectivity.

Not all these levels have to run. A weaker source does not change an already selected revision. Explicit exclusion, conflict and denied access are not treated as a missing entry. Strict mode stops if the required kind of pin is absent, without invoking fallback selection.

Once an engineering revision is selected, its content is determined. An ordinary working mode may use a permitted copy of **that revision**, or published content if no such copy exists. However, if the context itself pins a particular working copy or exact state, that refinement is not lost. An incompatible mode causes a conflict, not a weakening of the requirement.

```mermaid
flowchart TD
    A["Position and selected object are known"] --> B["Check pins and profile"]
    B --> C["Select an engineering revision"]
    C --> D["Determine its content"]
    D --> E["Check the complete set"]
    E --> F{"Is the result proven and admissible?"}
    F -->|"Yes"| G["Show the structure and its bases"]
    F -->|"No"| H["Explain the obstacle"]
```

The diagram starts after the purpose has been determined. Checking the complete set includes constraints that depend on exact properties, files, interfaces and neighboring participants. If the selected firmware is incompatible with the controller, the system cannot silently return to an old revision. The user may separately request a search for an alternative set within declared boundaries.

## What the working tree looks like

Each position shows the object, engineering revision, content type and a brief reason. Expanding the details reveals the path, binding scope, assignment source, effectivity, selected replacement, compatibility result and permitted actions.

Useful explanations include:

- “Revision B is hard-bound; its published content after correction is shown.”
- “The preference for D is retained but temporarily suspended by the parent's lifecycle.”
- “Revision C is assigned by the manufacturing engineering context; its working copy is shown.”
- “The retained exact state is being read from the order handover.”
- “The participant set has been selected, but firmware compatibility is not yet proven.”

Color and icons are not the only means of conveying meaning. Reasons are available as text for searching and reporting. Detailed explanations do not expose restricted data.

## Errors and the next step

| Situation | What the user sees | Permitted continuation |
|---|---|---|
| Required parameter missing | The value and its expected source | Fill it in or choose another permitted mode |
| Context conflict | Incompatible revision or content assignments | Reconcile the list, rather than choosing the “last opened” context |
| No eligible revision | The mandatory position and a reason the user is permitted to see | Release a revision, correct the inputs or examine a permitted fallback |
| No content for the selected revision | A revision is selected, but there is nothing to read or the mode is incompatible | Correct the assignment or complete the required work |
| Effectivity explicitly excludes the result | The constraint in force | Change the domain basis or record a supported exception |
| Complete set incompatible | Affected participants and the rule | Explicitly reconsider the set, without hidden revision substitution |
| Insufficient evidence | Which check is unfinished | Obtain data or use a supported checking method |
| Insufficient permissions | Safe diagnostics | Obtain authorization; a restricted revision is not replaced with an older accessible one |

A preview may show incompleteness and warnings. A complete production handover cannot become a truncated tree of successfully read positions. A separate partial issue is permitted only as an independent, explicitly declared scope, not as a hidden loss of branches.

## How a useful decision is retained

If an engineer has simply tried another variant, the temporary setting must not automatically become official. The engineer chooses how to retain the result: a context assignment, a persistent revision preference at a position, a hard binding, a specific order choice or a named iteration.

The choice depends on the meaning. “Prefer this bearing at this position” is a persistent revision preference. “Read these revisions together in the project” is a context. “Hand over exactly this set” is an exact publication basis. A temporary setting does not necessarily have to become a hard pin, as the earlier model incorrectly assumed.

## Preparation, approval and publication

A live calculation does not itself release anything. Before an official action, the selected edits and exact bases on which the decision will be made are pinned. If the prepared content to publish or the plan itself changes, the result is prepared again and undergoes the required approval; the approver must not sign one thing and receive another.

Approval of **the edits themselves** is distinct from approval of **the complete configuration**. Approving a housing correction does not prove that an unaffected motor remained unchanged if a live rule continued to select it.

If the contract requires releasing precisely the approved exact set, someone else's change of a main revision does not replace it. If declared dependencies must also be current when the change is applied, a change to them causes a conflict. Current mandatory prohibitions, permissions and the absence of overwrites of other people's changes are checked in both cases.

Working copies can be included in a jointly prepared publication and acquire official content together. The production snapshot then refers to actual published results; mutable working materials are not presented as those results. The set cannot be freely recalculated between approval and publication and a new set silently released.

## Four working examples

### 1. A designer prepares a future gearbox series

Series 145 uses housing B; the experimental upgrade context assigns C. In a compatible production selection profile, effectivity retains B. For development, the designer explicitly selects an editing selection profile and an accessible workspace for C.

Different persistent revision preferences are retained at two seal positions. The designer checks which participate and which are overridden by the context assignment. After choosing the correct combination, the designer saves the iteration “Before the endurance test”. Series-production users do not receive this work without their own permitted context.

### 2. A planner configures a northern-climate pump station

The order specifies a northern-climate variant and serial numbers 501–508. Seal effectivity changes at number 505, so the planner receives two structure scopes, not one notional answer for the whole range.

An approved replacement with a plate and fasteners is selected for the motor. Participant selection succeeds, but the low-temperature lubricant test is not yet confirmed. “Not proven” does not become “compatible”. After an exact basis and approval are obtained, the corresponding complete handovers are published.

### 3. Service repairs an old press

The service specialist opens a historical snapshot and, separately, confirmed records of actual installations. The former answers “what was handed over”; the latter answers “what was installed and later changed”.

A modern directional control valve is authorized to replace the original revision only with an adapter plate. The engineer checks the authorization for that particular source revision, chooses the complete set and obtains a compatibility result for the exact content. The new repair set does not rewrite the earlier handover; installation is recorded as a separate fact.

### 4. A methods specialist changes a shared rule

The methods specialist creates a new edition of the rule “Released components for the Perm site” and tests it on reference products. An experimental branch must not win simply because it appeared later; the scope of recency is explicit.

Two windows may use different editions or parameters if this is permitted and supplied in their inputs. An already prepared exact set retains the rule it used. Changing the vocabulary of permitted operators itself requires a separate model update; an ordinary new parameter set does not.

## Acceptance and responsibility boundaries

Acceptance checks that identical inputs produce the same answer in the tree, report and background calculation; that revision and content remain distinct; that persistent revision preferences and contexts survive a package; that approval is exact; that compatibility is complete; and that errors do not cause hidden substitutions.

The application defines the business process and permissions; Interlink applies mandatory checks in operations and output. Prior authorization for an artifact is not an uncontrolled bypass of data permissions. The completeness of a production basis is checked as a whole; a personally filtered screen does not define the handover boundary.

Files, external PLM, ERP, MES and CAD systems have their own delivery and acknowledgment contracts. Their responses do not automatically change the content retained in Interlink. An unknown operation outcome requires establishing the result, not repeating the business action under a new name.

Next: [[End-to-end scenarios|Selection-end-to-end]], [[Rules and their editions|Selection-rule-lifecycle]], [[Change package|Change-package-guide]], [[Contexts|Selection-contexts]], [[Persistent revision preferences|Selection-soft-concretion]], [[Order snapshot|Selection-order-snapshot]].
