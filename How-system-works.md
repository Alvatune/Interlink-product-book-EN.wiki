# How users will work in a system based on Interlink

This chapter connects the book's individual mechanisms through the working day of a designer, manufacturing engineer, and order specialist. It describes **target behavior** consistent with the architecture updated on 6 September 2026. It does not describe a finished interface.

Interlink provides the domain foundation. The host product creates record views, the structure tree, tasks, approvals, and integrations. Alvatune is envisaged as a future system for managing agent work, not as a PLM user interface whose design is already final.

## Where the data source resides

When Interlink maintains its own domain database, it is responsible for objects, their content, and verifiable changes. Applying a change can publish a new state of an existing engineering revision; creating a new engineering revision is a separate, explicit decision. An exact release set is also created separately.

When working with an external PLM system, the authoritative object remains there. The application shows the source, precision, and freshness of the observation. It can prepare a proposal and send an authorized operation to the external system, but must not silently create a second, independently editable source of truth.

This is particularly important for Alvatune: the main intended scenario includes integration with external PLM systems. Interlink's own experimental PLM application also serves as a proving ground for the foundation, rather than the only possible mode of operation.

## What users see

| User interface | Main question |
|---|---|
| Search and object record | Which object, engineering revision, and content are open now? |
| Product structure tree | Why is a position present, which component was selected, and on what basis? |
| Workspace | What remains unfinished, who is working, and from which initial data? |
| Context for a shared view | Which alternatives and working data are included in the shared view now? |
| Change package | What exactly is proposed for application, and which dependencies are needed? |
| Comparison and approval | Which exact result has been checked and approved? |
| Order and handover | What is planned, published, delivered, and actually completed? |
| History and oversight | Who acted, on the basis of which data, and what outcome is confirmed? |

These are different views of a consistent domain meaning. Users do not need to know the database structure, but they must understand the current mode and the consequences of an action.

## 1. Find and open a product

A designer searches for a gearbox by designation and variant. The record view shows more than “gearbox found”: it identifies the selected engineering revision and the mode used to read its content.

A new order may require released data for a specified series. A repair may require the configuration of a particular old physical instance. Design work may require working content in a selected context. An archive may require the exact state of an earlier issue.

The user interface passes explicit conditions: root, purpose, context, series or date, rules, and required precision. “Official revision” is not a synonym for “newest revision”. Even with unchanged conditions, a live result may change when new data appear; earlier exact evidence is not recalculated.

For more, see [[How users build a product structure|Selection-user-work]].

## 2. Obtain a structure with an explanation

Two modes are distinguished first. An exact retained set is read from its recorded basis without selecting the “latest” content again. A live structure is calculated from the current inputs.

In a live calculation, separate decisions determine whether a position is present, which object or structural alternative is used, which engineering revision is eligible, and what content within it must be read. For an alternative authorized for a particular source revision, that revision may need to be established before the authorization is read. This is an explicit dependency, not an incidental fallback selection.

```mermaid
flowchart TD
    A["Purpose and viewing conditions"] --> B{"Has an exact set already been selected?"}
    B -->|"Yes"| C["Read the retained content"]
    B -->|"No"| D["Determine positions, objects, and revisions"]
    D --> E["Check content and overall compatibility"]
    E --> F{"Is the supporting basis sufficient?"}
    F -->|"Yes"| G["Show the result and reasons"]
    F -->|"No"| H["Show the precise problem and permitted actions"]
```

The diagram shows the boundaries between stages; it does not replace the complete order of binding and selection. The detailed sequence and exceptions are described in [[The end-to-end selection scenario|Selection-end-to-end]].

For every position, the user sees the basis: a pinned revision, exact content, a persistent revision preference, a context choice, effectivity, or an authorized rule. A temporary preference is displayed separately. A complete structural alternative is checked as a whole; compatible individual component pairs do not prove that the entire product is compatible.

If a required position cannot be resolved, a working view helps investigate the problem. But a complete official set cannot be declared ready. Insufficient permissions or an unavailable source must likewise not be disguised as an absent component.

## 3. Start design work

A designer receives a task to modernize a bearing assembly. They open or create a workspace and take the required content into work from an explicit starting basis.

The gearbox keeps its earlier published states. A working edit does not rewrite them. If a new engineering revision is needed, that is a separate domain action, not a side effect of the “Save” button.

Existing work and permitted concurrency are checked under the accepted working model. Neither an unconditional ban on any two edits to the same object nor automatic safe merging of arbitrary drafts can be promised. When a conflict occurs, the system shows the scope, starting basis, owner, and permitted ways forward within the user's permissions.

A participant may receive a warning that the content is already being worked on without disclosure of the restricted content of someone else's work.

## 4. Assemble a shared view

A mechanical engineer prepares a housing, a manufacturing engineer prepares its machining, and an automation specialist prepares a sensor. Their contexts can be used to view the future assembly together.

The workspace, context, and package are distinct. A context can retain choices of required revisions and content-reading modes. Viewing two design efforts together does not prescribe a joint release.

Even the same engineering revision in two contexts does not always mean agreement: one participant has selected an exact old state, while the other has selected a working edit. That difference must be resolved explicitly, not hidden by giving priority to whichever window was opened last.

For more, see [[Selection contexts|Selection-contexts]] and [[Workspaces|Workspaces-and-parallel-work]].

## 5. Save, compare, and return

An intermediate save retains unfinished changes. A named iteration allows a return to an exact checkpoint in design work. If an engineer wants to restore the state before an unsuccessful experiment, the system first protects the current working content and then prepares a verifiable restoration.

Returning to an iteration does not mean that an official release has been revoked. It changes only the designated workspace and shows which data have been restored, which external resources are available, and which relationships need attention. Publishing the restored result is a separate decision.

This applies to more than geometry: positions, parameters, files, selected norms, and other dependencies within the restoration scope also matter. For more, see [[Iterations and restoration|Selection-iterations]].

## 6. Select the scope of a particular change

During a long modernization project, the guard is ready before the control system. The package includes the prepared guard actions and necessary dependencies, rather than automatically including the entire workspace.

A package can change object content, positions, quantities, relationships, effectivity, and other authorized domain data. The set of actions must make sense as a whole. If two parts can be completed independently, they do not have to be combined. If a housing change is inadmissible without its mating cover, that dependency must be visible and checked.

For domain-neutral data, the process can be simpler: correcting a contact number in a supplier record can be performed as an attribute update without an engineering change notice. Authority, constraints, protection against losing someone else's edit, and mandatory history remain common requirements.

## 7. Check the future result

A preview shows more than changed fields. It must show the resulting structure, added and removed positions, impact on products that use them, effectivity, documents, related orders, and detected conflicts.

If one drive is replaced by a set, the system checks the entire selected alternative, including required and retained components. Two decisions can conflict even when they add different positions: one removes something that the other needs to retain.

If a calculation depends on an allowable-load table, it uses an exact edition and specific input values. A complete grid does not guarantee a verified measurement in every cell; an unknown value is not treated as zero. For more, see [[Tables|Tabular-data]] and [[Approved replacements|Allowed-replacements]].

## 8. Approve exact content

The approver receives the prepared result and its exact supporting basis. The decision applies to that content, not merely to a change-notice number.

A change in bolt quantity, selected material, or the input edition of a norm requires new preparation and the prescribed repeat decision. But the appearance of a new unrelated revision or library rule need not automatically change an already prepared exact plan. Current mandatory prohibitions, current authority, and any explicitly established freshness requirement are checked separately.

Interlink maintains the link between checked content and the domain action. The application is responsible for approver roles, routing, signatures, and organizational rules. A process signature cannot authorize a breach of mandatory data integrity.

## 9. Apply the change

```mermaid
flowchart TD
    A["Prepared exact change"] --> B["Check authority, supporting basis, and mandatory conditions"]
    B --> C{"Have the checks passed?"}
    C -->|"No"| D["Show rejection without a partial release"]
    C -->|"Yes"| E["Perform the agreed set of actions"]
    E --> F{"Is the outcome confirmed?"}
    F -->|"Success"| G["Show the committed result"]
    F -->|"Rollback"| H["Retain the previous official data"]
    F -->|"Unknown"| I["Reconcile the earlier operation before retrying"]
```

Atomicity applies to the selected, prepared set. The system cannot report that the entire package was successfully applied after publishing only some of its actions. If Interlink participates in a wider operation of the host product, final success depends on confirmed completion of that entire operation.

The mandatory domain journal, operation receipt, and records for subsequent delivery must be consistent with the result. Ordinary service telemetry does not replace that journal.

A lost response means an unknown outcome. The user must not release the change again under a new number in the hope of working around the problem. The outcome of the earlier operation must be established first.

After success, new official content exists; a new engineering revision appears only where it was an explicit part of the plan. The ability to continue the workspace or retain work depends on the selected mode, rather than on unconditional deletion of every draft.

## 10. Publish and hand over an exact set

Applying a domain change and publishing a complete structure are different actions. An exact set is created for a particular issue, with a defined root, content, resources, and supporting basis. The depth displayed in a window or the unavailability of part of the structure must not produce a shortened set presented as complete.

The order itself can remain in progress, contain alternatives, and be replanned later. A particular publication is immutable, not every view of the order record.

Delivery, acceptance, and execution are then tracked separately. If an external system has not confirmed receipt, a publication that has already occurred is not revoked. A retry or reconciliation follows the exchange agreement for the same handover, without applying the engineering change again.

For more, see [[Working with an order|Order-user-operating-model]] and [[Exact publication|Order-exact-publication]].

## Three practical scenarios

### Replacing a gearbox bearing

A supplier stops producing a bearing. The library contains an approved alternative, but it requires a different cover and inspection tool. The designer prepares changes to the gearbox and cover; the manufacturing engineer adds the future machining operation.

A shared view helps check the mating parts. The preview shows two affected variants. After approval, it becomes clear that eight bolts are needed instead of six: the content has changed, so new preparation and a new decision are required.

After the change is applied, a set is published for a particular release. Old service sets are not recalculated. Authorization to use the new bearing is not yet proof that it has been installed in physical instances already manufactured.

### An urgent program correction during a long modernization project

Revision B of the control program is part of a long design effort. An urgent error is discovered for a machine currently in operation. The user sees the permitted information about someone else's ongoing work and chooses an authorized mode: coordinate the work with its owner, use the supported parallel design process, or move the urgent action into a jointly managed plan.

The system must not silently displace someone else's work or automatically merge incompatible programs. Starting states and differences are checked explicitly. If the urgent result can be released independently, it is applied separately, while the long modernization effort continues after its starting basis has been reconciled.

If a new, as-yet-unpublished object needs to be abandoned, deletion is not unconditional either: other people's work, other revisions, checkpoints, and retained evidence can prevent a cancellation limited to that object.

### A pump station for a northern site

A specialist specifies the station variant, medium, temperature range, and scope of supply. A coordinate map proposes a seal; an exact reference row specifies the material, and a test table specifies allowable loads.

A set of two smaller pumps is selected for one order. This does not change the library alternative for other orders. The full structure, connections, quantity, power supply, and compatibility of the entire solution are checked. If a required test value is unknown, the system does not present a preliminary calculation as a confirmed set.

After approval, a separate handover is published. Production later reports the actual serial numbers and installed components. If an installation message is lost, missing confirmation does not prove that the physical action did not take place: reconciliation is needed.

## What changes when an agent participates

An agent can search for data, analyze impact, and propose edits, but it cannot bypass domain commands or current authority. Its own identity, the specific run, and the source of delegated permissions must be distinguished: a person, an autonomous workflow, or another agent.

The system retains not only source references but also the context actually shown. If the agent saw an excerpt from a report and part of a table, it must not later be claimed that it analyzed the entire source. A mandatory evidence mode is rejected if the required supporting material cannot lawfully be retained; it must not be silently replaced by a weaker mode.

Workflow planning, process memory, and interaction with the person remain the host product's responsibility. [[Traceability|Agents-and-traceability]] and [[Safe actions|Agent-safe-actions]] are described separately.

## How the entire path is verified

Acceptance must confirm the distinction between saving and publication; the independence of workspaces, contexts, and packages; full coverage of persistent revision preferences and revision pins; compatibility of the complete structure; and the precision of supporting evidence for approval and handover.

Negative cases are also mandatory: a concurrent-edit conflict, a missing revision, an unknown table value, an unavailable source, revoked authority, a lost response, and repeated delivery. A successful normal example does not replace these checks.

The complete user journey has not yet been implemented. [[Current state and roadmap|Current-state-and-roadmap]] show which parts already exist and which boundaries are being demonstrated early. For deeper reading, see [[Changes|Change-package-guide]], [[Revision selection|Version-selection-guide]], [[Orders|Orders-guide]], and [[The data system|Data-guide]].
