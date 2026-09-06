# Approved set replacements in a product structure

## What is a set replacement?

Sometimes one object can be replaced by one alternative. Engineering product structures, however, often involve a more complex situation: several positions in the original solution are replaced by a different set of positions.

For example, a separate bracket and four mounting bolts may be replaced by a single cast bracket with integrated mountings. Two separate hydraulic valves may be replaced by one combined block. A purchased geared motor may be replaced by a set comprising an electric motor, a coupling and a gearbox.

Interlink must support N:M replacements: one set of N positions is replaced by another set of M positions. This is a **set replacement**, not a family of revisions of one part: the complete set of participants and their quantities changes.

A set replacement applies to a particular location in the structure as well as to objects. The same bracket may have an approved replacement in a new machine series and none in the old series because the mounting space differs. The description of the verified set itself can be kept in a library and reused through explicit bindings to suitable positions.

## The central principle

Structure formation separates the structural decision from selection of its participants' content:

1. Identify the authorized replacement description, its exact edition and its mapping to particular positions.
2. A user or authorized procedure selects the complete option for this order and location of use.
3. For each position in the chosen option, normal rules select an engineering revision and the required content within it.
4. Check the complete result: quantities, units, compatibility of selected states, mandatory authorizations and the absence of conflicting actions.

```mermaid
flowchart TD
    A["Product assembly with several eligible options"] --> B{"Which option is selected?"}
    B -->|Original| C["Positions in the original option"]
    B -->|Replacement| D["Positions in the replacement option"]
    C --> E["Select a revision of each object"]
    D --> E
    E --> F{"Have exact content, quantities and the complete set been checked?"}
    F -->|Yes| G["Include only the selected option in the exact structure"]
    F -->|No| H["Retain the proposal and show the problem"]
```

The set-replacement description does not contain a second algorithm for selecting bolt or valve revisions. It defines the permitted structure and participant constraints, while selection uses the shared mechanism. If the authorization belongs to the original revision, that revision's basis is established before the authorization is read; this does not permit searching for a convenient rule in an arbitrary different revision.

A failed final check does not silently switch the structure to another revision or drop the problematic position. Another solution may be proposed, but it must be selected, checked and explained separately.

## Five distinct domain actions

| Action | What the enterprise obtains | What has not yet happened |
|---|---|---|
| Describe an approved set | Reusable engineering authorization with restrictions | Nothing has been replaced in an order |
| Bind roles to positions | Clarity about which motor, flange and fasteners are replaced here | The option may not yet be selected |
| Select an option for a context | A decision for a particular order, root and branch | The shared engineering structure does not necessarily change |
| Apply the decision | A verified change to a working structure or official handover | Physical installation is not yet confirmed |
| Record execution | Evidence of what was actually removed and installed | A deviation does not automatically become authorized |

For example, the library contains a set called “Locally sourced drive in place of a purchased geared motor”. In one conveyor, the “original drive” role is bound to the head-section drive; in another, to the drive of an inclined section. The binding checks particular positions and requirements, not just matching object types. Each order chooses its option independently; there is no need to toggle a single shared current-option flag before every calculation.

Interlink must support the original, current and eligible options of a group, together with corresponding structure views. If a process requires exactly one current option in an authored group, that constraint applies within that group's scope. It does not prevent different orders from choosing different approved sets from a shared library.

Application is a separate managed command. It shows the before-and-after changes and checks authority, the expected state of the positions and the complete set of mandatory constraints. A choice for an order does not rewrite the shared engineering structure without a separate intention to do so. If another engineer changes an affected position during preparation, the plan does not overwrite that edit: the user receives a conflict and retains the prepared result for comparison.

## Required scenario outcomes

Interlink must preserve:

- the ability to combine several related positions into one replaceable assembly;
- several approved options for that assembly;
- one original or preferred option;
- the conditions, period and scope in which each option is eligible;
- quantities and units for every position;
- selection of an option for a particular order;
- reproducibility of an option chosen earlier;
- an explanation of why one set of positions disappeared and another appeared.

The new system must also eliminate the ambiguity that arises when a group option is represented as an ordinary replacement of one revision with another.

## Example 1. A bracket with separate fasteners

The original design of a machine safety guard uses:

- welded bracket — 1 piece;
- M10×30 bolt — 4 pieces;
- washer 10 — 4 pieces;
- M10 nut — 4 pieces.

A cast bracket with integrated threaded inserts is approved for a new site. The replacement option uses:

- cast bracket — 1 piece;
- M10×25 bolt — 4 pieces.

The cast bracket cannot simply be called an alternative to the welded bracket. Replacing only the bracket would leave unnecessary washers and nuts in the structure, and the bolt length would be wrong. Both sets are therefore described as two complete options for one mounting solution.

After the cast option is chosen, Interlink separately selects revisions of the cast bracket and M10×25 bolt and determines the exact content for handover. The original positions are not included in the order's exact structure. If an eligible bracket exists but the mandatory bolt is not selected or authorized, the replacement is not applied halfway: the user sees an incomplete set and the missing participant.

## Example 2. Two valves or a combined hydraulic block

The original option in a press hydraulic system consists of a pressure-relief valve and an unloading valve connected by a pipe. A new supplier offers a combined hydraulic block that performs both functions.

The original option includes:

- a pressure-relief valve;
- an unloading valve;
- a tube;
- two connecting fittings;
- a mounting plate.

The replacement option includes:

- a combined hydraulic block;
- a different fastener set;
- a modified high-pressure hose.

The hydraulic-block option is authorized only from a particular press series onward because the old frame has insufficient space. Selection by serial number applies to the assembly option. After that choice, revisions effective on the order date are selected for the hydraulic block, fasteners and hose.

A later change to the hose revision does not necessarily create a third structural option. However, the set's authorization may constrain the hose's characteristics or specify particular tested content. The new revision must satisfy these constraints; belonging to the same object does not itself establish compatibility with the hydraulic block.

## Example 3. A geared motor or a complete drive set

A conveyor may be equipped with:

- a purchased geared motor as one supplied position;
- or a set comprising an electric motor, flexible coupling, gearbox, protective cover and mounting frame.

The first option is easier to assemble; the second is used when the imported geared motor is unavailable and allows locally sourced components. One position is replaced by five: a classic 1:5 case.

Choosing the locally sourced set requires checking:

- gear ratio and output torque;
- mounting-frame dimensions;
- motor voltage and variant;
- the presence of the protective cover;
- compliance with safety requirements.

Following engineering approval, the system fixes the chosen option and the exact published states of all five objects. If supplies of the imported geared motor resume, an order already issued does not automatically switch back. Stock availability helps rank options that are already authorized, but does not replace engineering authorization.

## Example 4. Replacement in a particular branch of a multilevel product

The same filter is used twice in an oil supply unit: in the bearing-lubrication line and in a separate control line. Replacing “one large filter” with “two smaller filters in parallel” is authorized for the lubrication line. The replacement is prohibited in the control line because space is limited.

A link based only on the filter designation would be insufficient: the system would propose the replacement in both branches. The set replacement is therefore bound to a particular location and path in the oil supply unit's structure.

The user sees a clear scope:

> The option with two parallel filters is authorized only in the “Bearing lubrication circuit” assembly of oil supply unit MS-40. The control circuit uses the original option.

## Example 5. A repair kit in place of individual parts

During factory assembly, a pump's mechanical seal consists of separate rings, springs and gaskets. For service repairs, the supplier authorizes a ready-made repair kit.

This does not necessarily mean changing the design structure of a new pump. The set replacement may be eligible only in the service process. The production order retains the separate parts, while the repair order selects a single kit.

The option's scope must therefore consider not only the product and date, but also the structure's purpose: production, repair, modernization or evaluation.

## How scope is determined

The following may matter to a set replacement:

- a particular assembly;
- the exact branch or occurrence of a reused assembly;
- a series or range of serial numbers;
- a production site;
- a project or order;
- the date on which the decision is effective;
- the process type: production, repair or service;
- selected configuration parameters;
- the option's approval status.

Several eligible options are a normal state of a proposal library, not an error. An exact handover requires an unambiguous decision: an explicit user choice or a declared authorized procedure. If the procedure cannot make an unambiguous choice, the system reports that the structural decision is unresolved. Missing necessary information is likewise not presented as an established prohibition.

## Overlapping proposals and shared fasteners

The library may contain two alternatives for one drive: replace it with a locally sourced set, or replace the entire drive section. While they remain proposals, the overlap does not prevent storage. An error arises if both operations in one result try independently to remove the same original position or replace it in different ways.

Another case: both a filter replacement and a pump replacement require retaining the existing mounting plate. This does not consume the plate twice; two requirements to “keep it” may be compatible. But if a third chosen replacement removes the plate, the complete set is contradictory. Verification must consider required retained participants as well as rows being changed.

Interlink checks the combined effect of the chosen decisions. Compatible independent replacements may be applied together; conflicting ones require a revised plan or an explicitly supported combination. The domain process defines constraints on repeated participation of positions. Those constraints must not, without explanation, prohibit a shared participant that is only checked and is not consumed twice.

## Why this is not ordinary revision selection

Engineering revision selection answers: “Which revision of one object should be used?” The next step determines that revision's content: an accessible working copy for development, or a published state for the relevant purpose.

A set replacement answers a different question: “Which set of positions represents this assembly?”

Mixing these questions causes errors:

- only one of several original positions disappears;
- quantities and units are lost;
- parts from two incompatible options appear in the structure at the same time;
- a local replacement begins to apply to all products;
- it becomes impossible to explain why the assembly's structure itself changed.

The structural decision and participant-content selection are therefore separated. A final check follows them: even a motor, converter and operating mode that are compatible in pairs may together exceed the power supply's capacity.

## What the user sees

In a live structure, it is useful to show the boundaries of the assembly with alternatives and the name of the selected solution. For example:

> Conveyor drive assembly: “Locally sourced complete drive” was selected in place of “Imported geared motor”. The basis is an approved decision for the East site and order KN-204. The structure includes an electric motor, coupling, gearbox, cover and frame.

The user can expand the option to see participant revisions, selected states, quantities, the authorization basis and compatibility results. An unselected option is shown as eligible but outside the current structure. A proposal, a selected decision and a confirmed installation must have different indicators.

## How this differs from a global alternative

| Global alternative | Set replacement |
|---|---|
| Usually replaces one object with another | Replaces one set of positions with another |
| Authorization applies to an object or its revision within a declared catalog | A library description is applied through an exact binding to the structure |
| One position row is retained | The number of rows, quantities and relationships change |
| The object is chosen first | A complete assembly option is chosen first |

The mechanisms may interact. One participant in a chosen option may itself have a global alternative. Each decision, however, must remain separately explainable.

## Open product questions

- What data, relationships and views does the user need for replacement groups, options and participants?
- Can one participant belong to two overlapping groups at the same time?
- How should conflicts between several suitable options be resolved?
- Which scopes are actually used: structure, branch, series, order or process?
- Should unselected options appear in the normal tree or only on request?
- Who approves an option for a production order, and at which step?
- How should historical replacements with incomplete scope definitions be migrated?

## Acceptance criteria

1. A complete option is determined for every assembly requiring a choice in an exact handover; different orders may choose different approved options.
2. All positions, quantities and units are retained with the option.
3. A revision is selected separately for each participant in the chosen option.
4. A local replacement does not appear in another branch merely because the object is the same.
5. An old order retains its chosen option after preferences or validity periods change.
6. Several proposals are not considered an error; when an exact decision is required, uncertainty or a conflict between selected actions stops application.
7. The user can understand which set was replaced, what replaced it and on what basis.
8. The final check considers selected states and participants that must remain for other replacements.
9. Authorization, its binding, selection, application and installation records do not stand in for one another.

## Implementation status

Library descriptions, participant binding, independent selection for each context and verification of the combined application are accepted as a target contract. This is not yet a finished subsystem. Implementation and migration must be tested for complete N:M sets, structure modes, changes to which option is current, common and variable parts of product variants, and confirmed constraints on repeated participation of positions.

## Related documents

- [[Approved replacements: from authorization to application|Allowed-replacements]]
- [[Global alternatives for an object|Selection-global-analog]]
- [[Compatibility matrices|Compatibility-matrices]]
- [[Position inclusion conditions and the configurator|Selection-position-presence]]
- [[The exact structure of a production order|Selection-order-snapshot]]
