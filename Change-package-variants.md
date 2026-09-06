# Quick, formal and joint changes

## Shared guarantees do not require identical ways of working

Correcting an attribute, upgrading an engineering design, issuing a change notice and recording a measurement result require different actions. Interlink should not force users to open a change notice for every fact, nor deprive quick actions of history.

The shared rules remain: a clear intention, current authority, validation of admissibility, protection against overwriting another participant's edits, a confirmed result and traceable provenance. Storage behavior, however, depends on what the data means. Engineering content has a working copy and published states; an operational record may be updated after checking its previous state; a confirmed fact is supplemented by a new fact rather than rewritten like a drawing.

Not every record requires an engineering revision. **A change package is needed where a selected set of actions must be prepared and committed together.** An application can hide preparation of a small package behind one clear button, but must not create fictitious revisions for data that does not use revisions.

## Which decisions the enterprise makes

The nature of the process and the release boundary must be defined separately. A quick action, ordinary work, a formal change notice, import or system maintenance explains why a change occurs. An independent package or atomic publication set explains which results must become official together.

For example, an electrical engineer may use a formal change notice for a cabinet while a designer makes an ordinary refinement to an experimental spindle. If only their combination is safe, the selected results enter an atomic publication set regardless of their different approval workflows.

```mermaid
flowchart TD
    A["Data needs to change"] --> B["Check meaning and authority"]
    B --> C{"Which process is needed?"}
    C -->|"Local correction"| D["Quick action"]
    C -->|"Development"| E["Workspace"]
    C -->|"Formal procedure"| F["Change notice"]
    D --> G["Verifiable result"]
    E --> G
    F --> G
```

The diagram distinguishes user processes, rather than three ways to bypass write controls. The rules for the domain type and selected result apply on every path. A corporate policy matrix is the enterprise's configured rules about roles, object states, fields or relationships, and impact; the user need not see it as a separate table.

## Quick action

The quick path suits a small, understandable change with limited impact. The interface shows the old and new values, the reason and the consequences. If policy requires a change notice, the interface explains why and carries the entered proposal into the formal process.

### Example: the mass of a purchased washer

A standards specialist finds an error: 0.12 kg instead of 0.012 kg. First, it matters where the mass is stored. If it is managed engineering content of a washer revision, a working copy is created or reused and a new state of the same engineering revision is published. If the model defines the relevant record as an operational reference record, its authorized update method is used, with history and a concurrent-edit check.

A common button must not conceal this distinction. The user must understand whether the result of a future live calculation will change and why an earlier exact package will remain reproducible from its previously retained data.

### Example: a main revision and an inspection result

Designating the main revision of a motor is a separate controlled decision. It changes the ordinary revision-selection rule; the geometry and content of the motor revisions themselves remain as they were. The system checks whether the designation is allowed in the required scope and retains who changed the ordinary selection.

Recording a diameter measured after machining is a different case. A confirmed measurement is not corrected without a trace. An instrument error is documented through a new linked report or an authorized correction with provenance. Each measurement record does not create another engineering revision of the housing.

## Ordinary engineering work

An engineer creates a workspace, starts the required engineering revisions, and saves copies and named iterations. A selection context allows the future structure to be viewed with manufacturing engineers. There may be no formal change notice, but history, domain checks and access control remain.

When part of the solution is ready, the user assembles a package specifically for it. The other copies continue to exist. This matters in large projects: releasing a completed frame must not force completion of a cable-route layout that is still under discussion.

**Example — a pumping station.** The designer increases frame thickness and changes fasteners; the manufacturing engineer refines the welding process. The frame and welding route must be released together for testing. A painting recommendation is still being discussed and is not in the package. Validation shows the exact selected result; saving a later idea about painting does not silently include it in an already approved release.

## Formal change notice

The formal path adds an identifier, reasons, notice lines, implementation dates, departmental decisions and follow-up control. Interlink retains domain data and the verifiable result; the host product organizes the notice form, workflow, signatures, tasks and distribution.

A change notice is not a package and need not correspond to a single publication. It can have several implementation phases. Its lines can automatically create revision assignments in a selection context. Such an assignment retains its source: the specific notice line. A manual assignment of the same revision is an independent basis and does not disappear merely because the line is removed.

**Example — the RC-250 gearbox.** A change notice calls for a reinforced bearing assembly from serial number 145 onward. Designers prepare the housing, cover and documents; purchasing assesses stock, while production considers work in progress. The first release includes the completed assembly and its effectivity; a later release may cover a separately approved manufacturing engineering portion if the rules allow independent introduction. If partial introduction is unsafe, the relevant parts are combined into one atomic publication set in advance.

Migrating change-notice lines from an existing system must preserve the domain meaning and provenance of assignments. Unclear rules of a particular installation are checked against its examples; automatically deleting every “similar” assignment is not allowed.

## Imports and large reference datasets

An import uses a controlled source, retains mappings between source and new data, and shows diagnostics. It has no authority to bypass model constraints. Independent portions may be processed separately, but a connected set cannot be declared complete after only its convenient half has been loaded.

For indexed reference datasets and multidimensional tables, units, value domains, key membership and completeness where required need separate checks. Adding one possible size to a reference dataset does not mean that every combination using that size is automatically admissible, or that the new table has already been published.

**Example — a cutting-parameter table.** An enterprise migrates parameters for combinations of material, tool and diameter range. Several records have an unconfirmed feed unit. The operator sees specific errors. If the dataset is declared to be a complete grid for calculation, release of an incomplete dataset is blocked. If it is a sparse reference dataset, a missing row remains missing data rather than an automatically authorized cutting condition.

If a response is lost, the system checks whether the specific portion was already applied. Retrying the same intention must not create additional duplicate materials or parameter records.

Further reading: [[reference tables|Reference-tables]], [[complete multidimensional tables|Multidimensional-tables]] and [[sparse coordinate maps|Coordinate-maps]].

## System maintenance and agent work

An automated action has an established actor, a basis, a limited scope and history. An agent may propose changing a supplier or updating a reference dataset, but it does not receive universal publication authority. Long-running agent work uses a workspace and exact retained inputs; a package selects the authorized result of that work.

Domain changes must be distinguished from maintenance of the system's structure. Installing a new model and migrating the database schema belong to a separate process. Rebuilding a search projection for faster queries is not a new engineering release. A new measurement or supplier confirmation uses the contract for a fact or record, rather than an artificial copy of a product.

## When an atomic publication set is needed

A set is required if several packages must become official as one result. Each package retains a clear contribution and owner; the set fixes the exact membership, the order of relevant dependencies and the shared authorization.

```mermaid
flowchart TD
    A["Mechanical package"] --> D["Joint exact plan"]
    B["Electrical package"] --> D
    C["Control-system package"] --> D
    D --> E["Validate the complete combination"]
    E --> F["One release"]
```

The key part of the diagram is validation of the combination. Three individually admissible packages can together create an error. Discipline-specific approvals do not replace a decision about the joint subject.

A package whose plan depends on joint release cannot be committed separately under the same authorization. If the boundary changes, the scope must be prepared again and dependencies rechecked. This does not imply the earlier restriction that every future package must be created together with one lifelong controlling container. The specific ways to edit a set still need to be detailed; arbitrary nesting is not assumed to be supported.

The all-or-nothing guarantee applies within a compatible local data boundary. Two independent external PLM systems do not become one atomic system because they share a project record. Transfer, confirmation, recovery and possible compensation must be planned separately for them.

## What is checked in the combined result

- There are no two incompatible publications of the same engineering revision. Package order does not choose a winner.
- References between the states being published point to a result actually included in the set.
- Mandatory prerequisites of all selected actions are preserved.
- Quantity changes and set replacements are accounted for in full.
- The final component states are compatible, rather than merely their names.
- A change to membership or order after approval requires a new exact plan.

An empty matrix cell is not permission by itself. An inference from absence requires an explicitly defined, complete and authoritative rule set. If necessary data is missing, the system reports uncertainty or an unsupported calculation rather than inventing admissibility.

## Example: machine-tool modernization and a set replacement

Mechanical engineers replace an old drive and coupling with a direct drive and adapter. Electrical engineers change the power section. The program receives new limits. Two old elements are replaced by several new ones, so checking only the pair “old motor — new motor” is insufficient.

The plan separately states which positions are removed, which are added and which sensor must remain. The electrical and software portions may both require the retained controller; this does not consume the controller twice. But another selected replacement that removes this controller makes the combined result invalid.

After the final states have been selected, checks cover the mechanical interface, current, cooling and program version. An incompatible set is rejected. The system does not silently select a different converter to obtain a green status. After an authorized release, actual installation on the machine tool still requires separate confirmation through the installation work.

## Result confirmation and failures

Every path must distinguish confirmed success, confirmed rollback and an unknown outcome. Success allows the retained result to be used. Rollback leaves no partial official edits. A lost response requires reconciliation of the intention already executed, rather than restarting it under a new identifier.

If domain data has already been committed but delivery to production failed, delivery of that same result is retried as specified by the contract. Engineering content must not be published again merely to send a message.

## What the user sees and how to accept the mechanism

A simple action shows the reason, comparison and result. A package shows selected participants, work remaining outside the release, errors and the approval subject. An atomic publication set additionally shows each discipline's contribution, dependencies, the joint plan and one confirmed outcome.

A demonstration must test three distinct cases: a quick edit without a fictitious revision, release of a completed subset of a larger body of work, and rejection of an incompatible atomic publication set. Separate checks cover provenance of change-notice assignments, a conflict between two copies of the same revision, and an unknown outcome without duplicates.

## Implementation status

The distinction between engineering revisions, mutable records and immutable facts, and between a selected package and ongoing work, is the accepted target foundation. Complete user processes, interfaces for atomic publication sets, automation and integrations are being developed in stages. The examples are requirements for future behavior, not a claim that the product is ready.

Related documents: [[package boundaries|Change-package-concept]], [[the user journey|Change-package-lifecycle]], [[workspaces|Workspaces-and-parallel-work]], [[approved replacements|Allowed-replacements]], [[compatibility matrices|Compatibility-matrices]], [[end-to-end examples|Change-package-examples]].
