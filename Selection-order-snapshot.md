# The exact structure of a production order

> This page describes the planned process for officially handing a product structure over to production. The complete process still needs to be implemented and verified; finished order and publication interfaces have not yet been delivered.

## Why a live structure is not enough

While a product is being designed or an order refined, its structure may legitimately change. New part revisions are issued, change notices are approved, authorized suppliers change, configuration parameters are refined and replacement options are chosen.

A **live structure** is useful for current work: when opened, it is calculated using explicitly selected inputs and a consistent view of the data. Rules may use current assignments or specified historical conditions; “live” does not mean “always take everything newest”. Production, however, cannot rely on a moving result. Once an instruction has been handed over to the shop floor, it must be unambiguously clear:

- which exact published state of the root product was used;
- which positions were included in the order;
- which engineering revision and which exact published content within it were selected for each position;
- which configuration and set-replacement options were accepted;
- which quantities and units apply;
- which conditions produced the result;
- why a later design change does not rewrite an instruction already issued.

Interlink must retain the exact tree for a particular order handover. The mutable order and immutable handover evidence serve different purposes and do not replace one another.

## Two related but distinct objects

### The live production order

A live order exists throughout planning. Product quantity, dates, serial numbers, site, climatic variant, additional options and chosen replacement options can be refined within it. Changes are first saved in a working copy. An order revision and its published state are not the same thing: a separate, approved commit may create a new immutable state of the same revision. A new order revision is created when the established process requires it, not on every save.

A live order does not need to contain the exact state of every part immediately. While planning is unfinished, rules may determine part of its structure; a planned order with alternatives may also retain replacement objects and manufacturing routes that have not yet been chosen. These are useful planning results, but not an unambiguous instruction to production.

### The fixed handover structure

Before issuing an agreed instruction, Interlink publishes a **durable, immutable snapshot of the complete exact structure**. External delivery uses the snapshot already published and separately records whether the recipient accepted it.

The snapshot contains the complete selected tree from the root product to the required terminal objects for **one explicitly defined handover scope**. It is not recalculated automatically. One published state of an order may have several official handovers, each with its own basis and scope. Redelivering an existing handover after a communication failure does not create a new order or a new business intention.

If engineering content, configuration or quantity allocation changes, the result is handled as a managed change. The relevant new basis, such as a new published state of the order, and a new snapshot are fixed for the new handover. The old snapshot is not rewritten. The enterprise process determines whether a new order revision number must also be assigned.

```mermaid
flowchart TD
    A["Live order"] --> P{"Has the host product authorized the operation on the entire artifact?"}
    P -->|"No"| Q["Reject the entire operation before traversal"]
    P -->|"Yes"| B["Configuration parameters, series, date and site"]
    B --> C["Build the complete structure without filtering branches by permissions"]
    C --> D{"Are exact states, compatibility and required authorizations established?"}
    D -->|No| E["Stop the handover and show the problems"]
    D -->|Yes| G["Publish the immutable handover basis"]
    G --> H["Deliver to the recipient and record acceptance separately"]
    I["Later design change"] -.->|does not change| G
    I --> J["If needed, a new handover basis and a new snapshot"]
```

The diagram separates calculation, official publication and external delivery. Clicking “Save order” replaces neither publication nor confirmation of acceptance by the recipient. An unknown delivery outcome is resolved for the same delivered result; it does not justify silently creating a different structure.

## What the snapshot must retain

From a product perspective, the snapshot must answer the following questions.

### What was handed over?

- The root product's engineering revision and exact published state.
- The complete list of included positions.
- The engineering revision and exact published state of every selected object.
- Quantity, unit of measure and position number.
- The selected configuration option.
- The accepted alternative or set replacement.
- Significant relationship data, such as a product variant or a reference to a kit.

### Under which conditions?

- The order number, revision and exact published state.
- The exact root and scope of one handover: a serial number, an unambiguously defined lot or an explicitly recorded allocation.
- The date, production site and project.
- Configuration parameters.
- The purpose of the handover.
- Exact editions of the selection and compatibility rules used.
- Relevant standards, units, files and domain information without which the handed-over solution cannot be read correctly.

### Why was this particular result obtained?

For every position, the **basis for selecting the engineering revision** and the **basis for selecting its content** are retained separately. For example: “bearing revision 03 was selected through effectivity for this series; the published state effective when the handover was formed was used”. If an alternative or replacement set was selected, the decision itself, the exact edition of its authorization and the result of checking the complete set are also retained.

Mandatory production roles in the snapshot contain actually published immutable states with the required authorization for use. A working copy may participate in a preliminary calculation, but does not replace such a state. The required content must be published through a separate managed operation or an approved commit of the prepared set; simply saving a working copy does not do this. Preparation and publication check that the exact complete result matches the agreed intention, without silently substituting newer data.

This requirement follows from the purpose of the evidence. A research set for analysis may retain an immutable copy of unfinished work. The immutability of that copy, however, does not mean it may be issued to production as published and authorized documentation. Different set purposes must not bypass production requirements through nested references.

### Who fixed the result, and when?

The snapshot contains its author, time, operation basis and link to the approval process. Regulated processes may additionally require electronic signatures and a separate evidence bundle.

## Example 1. A serial-production order for gearboxes

A factory plans to manufacture ten `RC-250` gearboxes with serial numbers 1201–1210. The order specifies a production start date, serial-number range and standard horizontal variant.

When building the structure, the system obtains:

- housing revision 04 under the “latest approved” rule;
- high-speed shaft revision 03 through effectivity for serial numbers from 1200 onward;
- bearing revision 02 through effectivity within this gearbox's structure;
- the standard lubrication system under the conditions for the horizontal variant;
- the original bracket option, because the cast replacement is authorized only at another site.

Effectivity is checked for every included serial number; in this example, the result is the same for all ten gearboxes. A serial-number range is not treated as one arbitrary “coordinate”: if the structure changes within it, explicit scopes and a corresponding allocation are required.

After verification, a snapshot is created for one official order handover. The following week, housing revision 05 and a new bearing revision 03 are approved. A live view of a future order may select the new revisions if they satisfy its rules, but the published structure of the earlier handover remains the same.

If production has not begun and the planner decides to replan the order, the planner opens a working copy, changes the intention and compares the new calculation with the earlier handover. Following approval, the necessary content is published separately and a new handover with a new snapshot is created. The order revision number may remain the same. The first snapshot is not edited: cancellation of the earlier handover is recorded separately in the process, while its original content remains historical evidence.

## Example 2. A custom-configured machining center

A machining center is manufactured to an individual configuration. The customer chose:

- a 60-tool magazine;
- through-tool coolant;
- a measuring probe;
- a chip conveyor;
- 400 V supply voltage;
- a full safety enclosure.

The configurator excludes positions belonging to the 30-tool magazine and manual chip removal. Revisions are selected for the remaining positions. The magazine drive has two eligible options; a set comprising a motor, coupling and gearbox is chosen for this site.

The snapshot must retain the option choice itself as well as the components' exact published states. Otherwise, six months later, when a purchased geared motor becomes the preferred option, it will be impossible to explain why the order contains three separate positions.

Before publication, it emerges that the measuring probe has no approved revision for the chosen control system. The order cannot be considered exact. The system retains the working planning result and shows the problem, but does not create a production snapshot until it is resolved.

## Example 3. A lot of pump units and a supplier change

An order includes twenty pump units. Two global alternatives are authorized for the electric motor revision in use. After checking authorization and compatibility, the planner selects manufacturer A's motor, taking the established priority and confirmed delivery date into account. Priority alone does not replace permission to use the motor in this order.

After five units are manufactured, the supplier reports a delay. The enterprise decides to switch the remaining fifteen units to manufacturer B's motor.

The snapshot does not itself “cut off” part of the live order's quantity. A valid history may look like this:

- The original handover for twenty units with motor A and its snapshot are retained unchanged.
- Execution records document manufacture of units 001–005, referring to the original instruction.
- For units 006–020, which have not yet been manufactured, an explicit allocation and a decision to replace the earlier instruction with a new handover are recorded.
- The new snapshot contains motor B and the exact published state of the transition documentation for this scope.
- A link between the handover canceled for the relevant portion and the new handover shows which instruction remains in force. Business records define the scopes and decision sequence, rather than hidden division of quantity inside the snapshot.

Simply replacing the motor in an already published snapshot would destroy the link between the products actually assembled and the instruction issued.

## Example 4. Repair and the distinction from actual execution

An exact service set is formed for a press repair: seals, fasteners, a new sensor and an adapter bracket. This configuration is **ordered and handed over** to the repair team.

During the repair, it turns out that the adapter bracket is unnecessary and an additional cable has to be made on site. The actual post-repair configuration differs from the original order.

The order snapshot must not be rewritten to match what happened. It answers “what was prescribed and issued”. The actual equipment configuration must be captured separately in execution, physical-instance and completed-work records. This distinction matters when analyzing deviations and process quality.

## Example 5. An assembly reused in two places

The same pump module is installed in two process lines of a rolling mill. In the first line it operates at high temperature; in the second, under normal conditions. Because the parameters differ, the same reused object may receive different selected seal revisions in the two branches.

The snapshot must retain a part's location along a particular structure path as well as its designation. Otherwise, two identical rows will merge, making it unclear which seal belongs to which line.

## Hard conditions for creating an exact snapshot

A partially expanded tree is insufficient as production evidence. Before creation, the system must verify that:

1. The root product is specified by an exact published state of an engineering revision.
2. The entire applicable configuration within the declared scope is expanded to its terminal participants; a screen-depth limit does not truncate this scope.
3. One exact published state with the necessary production authorization is selected for every mandatory position.
4. Compatibility of the complete selected set is confirmed, including constraints dependent on the selected states' content; an unknown result is not treated as positive.
5. All set replacements are selected in full, and their application is authorized within this scope.
6. There are no hidden fallback results prohibited by the production process.
7. Before traversal, the host product has authorized the operation on the complete business artifact and handover root.
8. The write is all-or-nothing: either the complete snapshot is saved or nothing is saved.

After authorization, Interlink expands the entire graph without row-by-row permission filtering. A view limited by depth or truncated by permissions cannot be presented as an exact production structure. If authority over the entire artifact is absent, the operation is rejected in full rather than creating a partial snapshot.

For example, selecting a controller and converter individually may satisfy every revision rule, while the selected states of their software use incompatible protocols. That set cannot be published. The system explains the violation instead of silently returning to an old controller state. Similarly, a local replacement authorization does not override a mandatory prohibition for the operating environment concerned.

## What happens if a snapshot is damaged?

When reading a published snapshot, Interlink checks its kind, root and integrity. If a check fails, the user receives a refusal and a reason. The system does not recalculate a live structure in its place: today's result is not a substitute for historical evidence. A comparison with a fresh structure is started only as a separate operation alongside the original snapshot.

A snapshot retains content, not old authority. Today's permissions are checked when it is viewed or handed over. Denial of access does not permit presenting a truncated structure as complete or disclosing restricted information in the explanation. A new use of a historical solution also requires current authorization for the intended purpose: withdrawing authorization does not rewrite a past handover, but may prohibit using the same set again.

Long-term reproduction requires more than references to revisions. If a drawing, machining program or material-consumption standards were handed over, the required bytes, values and means of reading them must be retained within the corresponding evidence bundle. A current file with the same name does not replace the old one. Retention periods are set by enterprise policy and mandatory requirements; when materials are removed under established rules, the record identifies what was removed and which parts of the set can no longer be reproduced.

```mermaid
flowchart TD
    A["Open an earlier handover"] --> B{"Is access to the evidence permitted today?"}
    B -->|No| C["Refuse without disclosing restricted data"]
    B -->|Yes| D{"Are intact data and a means of reading them retained?"}
    D -->|No| E["Report that reproduction is not possible"]
    D -->|Yes| F["Show the earlier result without new selection"]
```

Historical reading follows the retained result. Neither insufficient access nor loss of a required file switches it to today's structure. If a new calculation is needed, it is performed separately and explicitly labeled as new.

## What happens to excluded positions?

The production tree itself contains only positions in the chosen configuration. The system does not have to send every rejected alternative to the shop floor. However, the original parameters, rule edition and information about chosen options are retained to explain the result.

If needed, a separate analytical report may show which positions in the full structure were excluded and why. This is supporting information, not part of the issued bill of materials.

## What an order snapshot is not

- It is not a live tree that changes automatically whenever it is opened.
- It does not replace a production statement, if that statement has its own approval, signatures and lifecycle.
- It is not a record of the product actually manufactured.
- It is not a temporary system cache for faster access.
- It does not have to duplicate every document, file and attribute of the selected objects. Its core is the exact graph and significant position data; a linked evidence bundle retains the necessary source data and files. Without this, reproduction of the content required by the handover's purpose cannot be promised.
- It is not a legal archive of files and signatures. The host product forms a separate evidence bundle and links it to Interlink's immutable snapshot.
- It does not divide an order's quantity by itself. A partial handover requires a separate handover root, an explicit allocation or a new official order basis.

## Requirements and decisions

| Aspect | User need | Interlink decision |
|---|---|---|
| Planned order | Is refined during work | Retained as a live order object with revision history |
| Exact structure | Is formed for handover to production | Created as a separate immutable snapshot |
| Subsequent changes | Must not change an order already formed | Kept technically separate by creating a new snapshot |
| Selection explanation | Depends on the available order information | A business explanation of selection is retained for each position |
| Incomplete result | Must be detected by the process | Any mandatory unresolved position prevents publication |
| Replanning | Behavior is verified against the target deployment's process | A working change, separate publication of necessary content and a new handover; a new order revision number is not required for every change |

## Open product questions

- Which expansion level counts as terminal for different kinds of production handover?
- Which warnings are acceptable in a snapshot, and which always block publication?
- Should excluded positions be retained in the evidence portion of the result?
- How does the snapshot relate to a production statement, manufacturing routes, an enterprise resource planning system and a manufacturing execution system?
- Which electronic signatures are mandatory for different enterprises?
- How is cancellation of a published snapshot recorded without physically deleting history?
- How should one order be divided into several serial-number ranges during partial replanning?

## Acceptance criteria

1. Every included position retains its engineering revision, one exact published state and its location in the structure.
2. Changes to source data after publication do not change the old snapshot.
3. Saving working replanning changes does not publish them automatically; a new official handover uses an explicitly fixed basis and does not overwrite its predecessor.
4. Even one mandatory position without a revision stops publication in full.
5. A tree truncated by depth or permissions cannot be presented as an exact structure.
6. Selected parameters, alternatives and set replacements remain explainable.
7. The order snapshot is distinct from records of the product actually manufactured or repaired.
8. Compatibility of the selected states and necessary authorizations are checked; successful revision selection alone does not authorize a handover.
9. Historical reading respects current permissions and uses retained data, not today's replacements for files or rules.

## Implementation status

An immutable production-order snapshot is established as a target product contract. Its complete implementation depends on readiness of end-to-end structure formation, the configurator, replacements and revision-selection rules.

## Related documents

- [[Effectivity by root product, series and date|Selection-effectivity]]
- [[Position inclusion conditions and the configurator|Selection-position-presence]]
- [[Approved set replacements|Selection-group-substitution]]
- [[End-to-end formation of a multilevel structure|Selection-end-to-end]]
