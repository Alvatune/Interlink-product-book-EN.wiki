# End-to-end mechanical engineering change examples

## How to read the examples

Each example shows the business reason, starting data, user actions, the point of publication and behavior when something goes wrong. They describe the Interlink target model, which still needs to be confirmed through implementation and end-to-end tests.

Every scenario distinguishes the workspace, selection context and change package. A workspace may outlive many publications. A context determines the revisions and content used, including parts without working copies. A package selects a specific set of edits to be committed together.

An engineering revision is also distinct from its published state. Correcting the content of revision B may create a new state of B without a new revision C. Old exact states and necessary files remain reproducible within the declared retention policy.

## The general confirmation rule

```mermaid
flowchart TD
    A["Prepare the exact result"] --> B["Authorize the commit"]
    B --> C["Commit the entire plan"]
    C --> D{"Commit outcome"}
    D -->|"Success"| E["Use the result"]
    D -->|"Rollback"| F["Correct the cause"]
    D -->|"Unknown"| G["Reconcile the previous attempt"]
```

After success, the entire agreed local result has been retained. After a confirmed rollback, no part has become official. If a response is lost, the unknown outcome must not be bypassed by using a new operation number: the system first establishes what happened to the previous intent. This rule is not repeated at every step below, but applies to every example.

## Scenario 1. Extending the service life of the RC-250 bearing assembly

### Production situation

Service statistics show wear in the output-shaft bearing. The assembly must be strengthened starting with serial number 145, while retaining the old design for gearboxes already manufactured and for repair kits. Old bearings remain in stock, and several orders are still in production.

### Participants' work

1. The lead designer opens the change notice “RC-250. Extending output assembly service life”, specifies the failure statistics and creates a workspace.
2. A new engineering revision is explicitly created for the assembly because the enterprise treats the strengthening as a separate engineering solution. Working copies of the shaft, cover, structure and documents are linked to the selected revisions.
3. The selection context includes these copies and the published states of the remaining components. Assignments from change notice lines retain their provenance; a specialist's manual choice does not become an anonymous automatic entry.
4. The manufacturing engineer checks the cover counterbore, procurement checks stock, and quality checks additional inspection. Their tasks do not give them unlimited access to the entire workspace.
5. The preview finds that the new cover requires another seal. The designer includes the seal in the solution and checks not only its designation but also its exact selected characteristics.
6. Effectivity separates the old and new designs: serial numbers 1–144 and 145 onward. For critical positions, a separate decision establishes whether an engineering revision pin is enough or an exact immutable state is required.
7. The package includes the completed assembly, documents and effectivity operations. The packaging change still under discussion remains in progress.
8. Validation prepares the exact structure and approval basis. The departments approve the transition, treatment of work in progress and use of remaining stock.
9. The commit publishes the entire selected set. A separate decision creates an exact release set for a particular configuration, such as gearbox No. 145.
10. Production receives this set. The change notice itself may remain open until subsequent implementation actions are complete.

### Result and failure

A user selecting serial number 140 continues to receive the earlier solution, while one selecting 145 receives the new solution under the applicable conditions. The old published set is not recalculated.

If required tooling is not ready yet, the validation result explicitly shows the dependency. The configured rule determines whether release is blocked or a separate admissible implementation decision is needed. A mandatory problem cannot be hidden behind Warning status merely to allow the commit.

## Scenario 2. Correcting the material of an unreleased gasket

### Production situation

A manufacturing engineer notices that unsuitable rubber has been assigned to a working hydraulic-cylinder gasket. The required grade is already permitted by the standard, but the gasket has not yet been released.

### Actions

The manufacturing engineer opens the gasket's working copy specifically, selects the correct material and saves. Units, the permitted material type and known operating-medium restrictions are checked. Saving makes it possible to continue after leaving the application; it does not create an official state.

If the correction needs to be completed, the host product applies the rules for the fast or formal workflow. In a simple authorized case, preparation and publication may appear as one confirmation. The result is a published state of the selected engineering revision, not a mandatory new revision merely because a field was corrected.

### Boundary case

If the change concerns an operational supply reference record rather than the gasket's composition, its model determines how it is written. There is no need to create an artificial engineering revision for every delivery-date clarification. The author, reason, previous values and conflicts with somebody else's edits must nevertheless remain controlled.

If the material has already been used in an exact order set, the old set must not silently acquire the corrected grade. Its necessary data must therefore have been retained in exact form beforehand, rather than referring only to today's mutable record.

## Scenario 3. An urgent program defect and a planned optimization

### Starting situation

The automation team is optimizing a machine program. Service discovers a dangerous spindle-stop defect. Both efforts concern the same current engineering revision of the program, but unverified optimization must not be mixed with the urgent correction.

### Parallel mode

The two teams have separate workspaces and working copies from the same published state. Service saves the correction, performs a bench test and publishes the selected package: the program, parameters and changed instruction.

The planned-work team continues its work. When it attempts publication, it receives a basis conflict: the program has already changed. Its optimization and files are not deleted. The engineer compares the original, their proposal and the safe published state, then deliberately transfers the optimization or creates a separate engineering revision.

### Exclusive mode

If the enterprise permits only one editor of a revision, service first receives an occupancy conflict. A manager may approve a transfer of rights or another authorized procedure. The transfer must prevent the previous assignee from continuing to write under the old authorization, but does not automatically destroy all their drafts.

Abandoning and deleting the planned work requires a separate decision accounting for iterations, dependencies and retention rules. The earlier formula “urgency cancels somebody else's entire package and erases every copy” is not a general Interlink rule.

### Physical deployment

After publication, the program is available as an engineering result. A separate process transfers it to machines and receives controller acknowledgments. A machine whose update has not been confirmed is not considered upgraded merely because the program was released.

## Scenario 4. A joint release of mechanics, electrical systems and controls

### Task

The customer needs a wider speed range for a machining center. The spindle, drive converter, cooling, protection and program all change. Releasing any fragment independently could create a dangerous combination.

### Organization

Teams prepare their packages in workspaces and save separate results. The coordinator selects exact prepared packages for an atomic publication set. A shared context helps the teams view the machine, but does not replace the decision to release together.

```mermaid
flowchart TD
    A["Spindle and cooling"] --> D["Exact shared set"]
    B["Drive converter and protection"] --> D
    C["Program and parameters"] --> D
    D --> E["Validate the resulting machine"]
    E --> F["One confirmed release"]
```

Validation checks the resulting combination itself, not merely the sum of individual green checks. If cooling is insufficient at maximum speed, the mechanical team adds a pump, the electrical team adds a starter, and the program adds flow monitoring. The changed overall plan requires corresponding new approval.

### Two important rejections

If two teams have included incompatible working copies of one engineering revision, package ordering does not resolve the conflict. One agreed result must be prepared before the commit.

If the program has not passed a mandatory test, the mechanical changes do not independently become official under the guise of a completed overall upgrade. The release boundary can be changed only through a new deliberate plan with dependency checks.

After success, an exact machine set with the necessary documents is released separately. Deployment to each physical instance remains a separate process.

## Scenario 5. Replacing a drive in a production order

### Starting situation

A pumping station has already been handed over to production with a motor from supplier A. The delivery date has slipped by two months. Two admissible proposals are available: another motor with an adapter flange, or a complete drive module. The earlier production instruction must be preserved in history.

### Selection and validation

1. The planner opens the live order and its first published configuration. A replanning work effort is created, not an edit to the old snapshot.
2. The exact original motor content for which replacement authorization is being checked is established. If alternatives are declared on its engineering revision, that revision's declaration is read; a substitute list from another revision must not be used merely because its designation matches.
3. The user compares the proposals and explicitly selects a variant. The library of approved alternatives does not thereby become one global selection for all orders.
4. For the drive module, the plan shows the complete result: the old motor and coupling are removed; the module, adapter and sensor are added; a specified controller must be retained.
5. The ordinary mechanism selects revisions and states of the new components. The resulting combination is then checked: mechanics, current, climate, cooling, program, and suitability for the manufacturing route and site.
6. If another selected change removes the mandatory controller, the system detects a conflict. If two solutions merely require its presence, that is not double consumption.
7. The approver evaluates the exact result, price, delivery time and work already started. A new order configuration is published with snapshot No. 2 and the basis for the transition.

### What remains separate

Snapshot No. 1 is retained. Handover No. 2 to production, its acceptance and actual drive installation are different events. Permission to use the new module does not prove that the previous motor has already been removed.

If validation finds an incompatibility, the system does not secretly try other revisions and present the resulting structure as the agreed variant. The user sees the problem and prepares a new decision.

If the connection to production is lost after local publication, only delivery of the same result is retried under the recipient's contract. If the external outcome is unknown and safe recognition of retries is not guaranteed, reconciliation is required first.

## Scenario 6. Returning after an unsuccessful housing upgrade

### Situation

A designer saved an iteration named “Before housing weight reduction”, then reduced the wall thickness and added a material correction. A strength calculation shows that the wall reduction is unacceptable, while the new material is beneficial. The source of the earlier geometry is specifically the retained iteration from before the experiment.

### Restoring only the required content

The engineer selects the earlier geometry and sees a restoration plan for today's working copy. The current material is retained. Before the transfer, a required backup iteration is saved if policy calls for one. If a colleague changed the same copy after the plan was prepared, restoration is rejected rather than erasing the new work.

A successful transfer changes only working data. The engineer repeats the calculation and standards review. Only a separate publication creates the next state of the required engineering revision. All already published intermediate states remain available according to their purpose and retention rules.

### Canceling a new part

A new adapter was created during the experiment. While this is its only initial work effort and there are no dependencies, it can be canceled through the provided simple action. But if another team has already started its second revision or the adapter has been included in a retained iteration, such deletion is rejected.

The user must choose a separate validated plan for ending the dependent work. The mere absence of an official release does not permit deleting somebody else's data or destroying calculation evidence.

## Scenario 7. Changing an engineering reference dataset of machining regimes

### Situation

The manufacturing engineering department introduces cutting regimes for a new group of steels. The table must quickly find a record by material, tool and diameter range. These are data for indexed reading, not merely an Excel file in an archive.

### Work

The manufacturing engineer prepares a new working edition of the dataset. The system checks units and permitted axis values. If a complete grid is declared, every mandatory combination must have a valid record. For a sparse map, an absent cell means no mapping exists unless a specific rule defines another meaning.

After saving, the dataset remains in working form. Publication permits the validated exact edition to be used within the selected scope. A tooling calculation performed before the change retains a reference to the earlier exact regimes and necessary supporting inputs, rather than being recalculated against today's reference dataset.

### Compatibility failure

A new tool is approved for the steel, but the combination of tool, machine, cooling and cutting regime is inadmissible. Pairwise authorizations do not prove that the entire combination is admissible. Validation must account for the joint constraint.

If there is not enough information to reach a conclusion, the user receives “Insufficient data”, not “Allowed”. This distinction prevents a false claim that the manufacturing process is ready.

The distinction between a complete dataset and a sparse map is discussed further in the [[Tabular data overview|Tabular-data]], [[Multidimensional tables|Multidimensional-tables]] and [[Coordinate maps|Coordinate-maps]].

## Scenario 8. An agent prepares a supplier replacement proposal

### Situation

An agent analyzes the supply risk for a drive converter needed for a batch of machines. It is authorized to read a limited set of orders, a replacement-authorization reference dataset and delivery dates, and to prepare a proposal. It has not been granted permission to release a change.

### Actions and traceability

The agent acts under its own established identity. A separate record for the specific run retains the initiator, assignment and limits of authority. Exact authorized inputs are retained: order configurations, component states, authorization editions and files used. If working data change later, the basis on which the agent proposed the replacement must remain clear.

The agent creates a proposal in the workspace and identifies the changes needed in the cabinet, protection and program. A person reviews the basis and selects a specific plan. Current commit authorization and mandatory domain checks are performed again; the agent's historical reading rights do not become a permanent right to release.

If the agent's work is interrupted after sending a command, continuation checks its retained outcome. It does not create a second order or replacement under a new number. Actual delivery and installation are still confirmed through separate events.

## What a demonstration must show

| Check | Observable result |
|---|---|
| Saving and publication | A saved copy has not yet become a published state |
| Selected subset | Unfinished work remains in the workspace but is excluded from release |
| Parallel publication | The work that loses the race is retained and receives an explainable conflict |
| Same revision, different content | A shared context does not hide differences between states or copies |
| Exact approval | An approved component is not replaced by today's designated main choice |
| Mandatory currency requirements | A change to a declared live basis triggers new preparation |
| Set replacement | The entire selected set is applied and its prerequisites are retained |
| Compatibility | The resulting combination is checked; uncertainty is not presented as permission |
| Restoration | Selected working data change; publication is separate |
| Unknown outcome | The previous intent is reconciled; the result is not created again |
| External execution | Publication, delivery, acceptance and installation are distinguished |
| Historical basis | Old exact data and required files remain available under the declared guarantee |

## Implementation status

The examples establish the target product outcome and acceptance basis: independent workspaces, controlled publications, individual and set replacements, indexed datasets and agent actions. Each example must be checked for its ordinary workflow, authority restrictions, a concurrent change and recovery after error.

Complete implementation of the mechanisms, and tests of concurrency, file retention and external integrations, are still necessary. A conceptual diagram or command name alone does not prove that a scenario is ready.

Related documents: [[Lifecycle|Change-package-lifecycle]], [[Types of change|Change-package-variants]], [[Working data|Change-package-visibility]], [[Approved replacements|Allowed-replacements]], [[Compatibility matrices|Compatibility-matrices]], [[Agents and traceability|Agents-and-traceability]], [[Acceptance|Change-package-status]].
