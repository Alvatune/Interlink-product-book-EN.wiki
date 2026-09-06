# One foundation, different domains

Engineering systems are well suited to validating revisions, structures and changes, but related-data problems extend beyond this domain. Apparel places particular importance on season, size and supplier conditions. Food manufacturing depends on formulation bases, lots and measurement results. Logistics distinguishes commitments, reservations, movements and receipts. A long-lived structure needs installation locations, replaceable physical instances and knowledge of events spanning decades.

These domains are used in the design of Interlink to test the architecture for assumptions that are too narrow. They **do not represent finished industry applications** or a promise of regulatory suitability for medical devices, food manufacturing or the nuclear industry. First, the shared model must demonstrate that it can express the distinctions while preserving common guarantees. The full set of mandatory scenarios remains in scope.

## What stays common and what must differ

Typed objects and relationships, change rules, access, exact supporting evidence, history, consistent commands and managed exchange remain shared. The meaning of a revision, the roles of quantities, domain-specific authorization for use, approval procedures, calculations and industry constraints remain specialized.

| Domain | What must not be conflated | What uses the shared foundation |
|---|---|---|
| Mechanical engineering | The design, the issued package and the physical instance actually built | Managed revisions, structure relationships, exact packages and facts |
| Logistics | Plans, forecasts, reservations, issues and receipts | Operational records, participation relationships and immutable observations |
| Apparel | Design, size variant, season and supplier quotation | Contextual data, tables and separate selection decisions |
| Food products | The formulation, plant instruction and actual batch | Quantities with a stated basis, lot transformations and evidence |
| Construction | The design model, functional location and installed equipment | Typed networks, exact packages from different disciplines and history |
| Medical devices | Testing, risk assessment and authorization for a particular use | Traceability of the exact subject, procedure, decision and its scope |

This table does not assume that the same “approved” label confers the same right in every industry. The meaning of a decision must be explicit: “checked for prototype manufacture”, “authorized for installation” and “accepted after testing” are different assertions.

## Mechanical engineering: the shared foundation does not weaken engineering rules

A designer changes a pumping-station seal for a cold climate. The design revision, effectivity conditions, selected replacement material and exact published content retain their engineering rules. If compatibility with the operating medium and temperature must be checked, that check evaluates the exact selected set, not merely two matching designations.

A production order then fixes the package for a particular batch. The shop may report that a different physical pump was actually installed under an approved deviation. This is new manufacturing evidence, not an unnoticed correction of design intent. One foundation provides related answers to “what was specified” and “what was done”, rather than one list that substitutes for both answers.

In a second example, an engineer corrects a gearbox repair instruction while procurement changes the delivery address for spare parts. The instruction has a controlled revision; the address may be an operational record. The historical repair package retains the earlier instruction and the address as observed. The user does not have to issue engineering revisions for every organizational correction.

## Logistics: promising, reserving and receiving are three different outcomes

A dispatcher prepares a shipment of ten bearings to a repair site. The plan specifies delivery by 14:00. The carrier later forecasts 16:00, and actual arrival is recorded at 16:20. The system must retain all three assertions and their sources. Otherwise, the history will suggest that the enterprise promised 16:20 from the outset.

A reservation is created before dispatch. If the warehouse has ten parts available, two simultaneous requests for seven cannot both successfully reserve their full requested quantities. The rules of a consistent command must protect the shared stock, not just each individual reservation row. When there is insufficient stock, the second user receives a clear rejection or a separate proposal for partial fulfillment under an authorized policy.

Issuing six parts from a reservation of seven leaves one part reserved. Cancelling the remainder releases one, but does not return the six already issued. The recipient's acceptance of five parts likewise does not retrospectively reduce the order to five: it creates a receipt fact and a discrepancy investigation. If an external warehouse system manages actual stock, its confirmation retains its independent significance; a local Interlink record is not automatically declared an external reservation.

## Apparel: a new seasonal price does not change the design

The “North” jacket has one design, two colors and several sizes. The autumn collection permits blue M, blue L and orange L. Orange M may not yet be defined. A tabular view can show that combination as unspecified, but the mere presence of a row and column on screen does not create a product variant.

Here it is important to distinguish a general sparse map from a specific list of permitted combinations. In an ordinary map, an empty cell means no assignment exists. Concluding that “this combination is not allowed by this assortment edition” requires an explicitly closed list, known boundaries and a complete authoritative read. A selection limited by permissions or to its first page does not establish a prohibition.

A measurement table stores the garment width at a particular point for a particular size. A measured value, a calculation using a grading rule, a manual adjustment and an unmeasured value have different bases. Updating a shared rule must not rewrite a technical package already issued to the supplier.

Finally, a price of EUR 42 for one supplier's autumn batch is not a property of the design in general. A new quotation at EUR 45 has its own history. The buyer selects a quotation for a particular requirement; the old calculation and the package already handed over retain the conditions they used. Confirmation of a successful sample fitting does not automatically authorize series production in every size.

## Food products: a formulation is more than a structure counted in units

A formulation test example specifies 100 kg of flour, 60 kg of water and 2 kg of salt. If percentages are expressed relative to the flour's mass, they are 100%, 60% and 2%. A total of 162% is not an error here. Expressing shares of the total mixture mass uses a different calculation basis. The platform must not impose a universal requirement that “all percentages must always add up to one hundred”.

A process engineer selects the exact formulation, plant instruction and batch scale. The calculation retains units, the calculation basis and rounding rules. Production records the actual input lots, product output, returns and losses. Splitting one lot into two or mixing two lots into one creates relationships describing an actual transformation; it is not the derivation of engineering revisions of the formulation.

If the supplier has not provided composition data for an ingredient, the result remains unknown. “Not investigated”, “not detected by this method” and “absent” are not interchangeable. A separate domain decision assesses whether the exact information set supports a particular packaging claim and market. The example illustrates requirements for retaining evidence; it does not establish a manufacturing standard or legal authorization.

## Construction: several disciplines and a long-lived location

A coordination meeting receives specific issues of architectural, structural and ventilation models. A comment that “the duct intersects the beam” refers to particular elements in those issues and their spatial positioning. Tomorrow's model must not silently replace the comment's original basis, even if the element names are unchanged.

An update covering only the third floor is considered within its declared scope. The absence of the first and second floors from that delivery does not mean they have been deleted. Before accepting the update, the designer sees the proposed difference, the baseline model version and local conflicts. A coordination package also does not automatically become a package authorized for installation.

After construction, the functional location “secondary-loop cooling pump” may outlast several installed pumps. The location, room, design definition and serialized unit have different identities. A query by location shows the sequence of installations; a query by physical instance shows its movements and repairs. [[The digital twin|Digital-twins]] connects these histories, rather than replacing everything with one record whose serial number changes.

## Medical devices and critical long-lived assets

For a firmware change in an example medical device, it is important to link the exact device, software, instruction, intended use and assessment procedure. A successful software test establishes its own result, but does not by itself establish suitability for every user group and use. The decision must retain what was assessed and which boundaries its conclusion does not cover.

Similar rigor is needed when modernizing a critical industrial installation. A program of work spanning many months connects the design, tasks, execution results and acceptance evidence. It is not one endlessly open change operation. Historical evidence is retained, and every subsequent step checks current authorizations and mandatory constraints.

Medical, nuclear and other regulated domains will require specialized procedures, installation qualification, signature rules and independent legal and domain assessment. An immutable record or traceable reference does not constitute certification. Interlink must not promise certification as an automatic consequence of its architecture.

## How a new application is assessed

```mermaid
flowchart TD
    A[Analyze real entities and actions] --> B[Separate shared guarantees from industry rules]
    B --> C[Build a small end-to-end scenario]
    C --> D[Test success, conflicts, failures and history]
    D --> E[Assess the limits and cost of a complete application]
```

The starting point is a small but meaningful case: a reservation with contention, a seasonal quotation with exact history or a formulation with different percentage bases. The checks cover not just the ability to store fields, but also behavior during errors, recovery and historical reading. An industry product can then be planned. The reverse approach, declaring industry support on the strength of a demonstration record, does not count as evidence.

In the near-term plan, these small checks are needed before dependent parts of the model are fixed. Production applications for logistics, apparel and food manufacturing, geometry tools and computational solvers are developed separately. Meanwhile, mandatory engineering scenarios are accepted against their complete body of requirements: they cannot be postponed along with extended industry capabilities.

Continue with [[the object foundation|Object-foundation]], [[tabular forms|Tabular-data]], [[digital twins|Digital-twins]], [[safe agent actions|Agent-safe-actions]] and [[the roadmap|Current-state-and-roadmap]].
