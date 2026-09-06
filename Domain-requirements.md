# Industry needs and requirements for the Interlink foundation

Interlink is being designed to work with objects, relationships, attributes, history and managed changes. Mechanical engineering supplies the principal set of validation scenarios. Other industries help establish the boundaries of the shared foundation: not every record is an engineering revision, not every structure is a product structure and not every fact may be edited.

**Status: requirements and development directions as of 6 September 2026.** These examples do not imply finished industry applications, certification or compliance with any particular regulation.

## Mechanical engineering: from design to installed equipment

A designer develops a pumping station. A series-production order needs a structure that accounts for the variant, date, serial number and replacement authorizations. In experimental work, colleagues must be able to see an unpublished design while production continues to receive the approved basis.

The foundation must distinguish the object, engineering revision, exact published content and working copy. A context for viewing work together must not force all that work to be published together. Moving to a new revision, saving edits, restoring an iteration and changing selection conditions are different actions.

If a motor is replaced by a gearmotor, adapter plate and fasteners, the entire set is checked. Replacement authorization, selection for an order, a structure change and actual installation are separate information. A replacement in one order does not switch other orders. See [[Scenarios and solutions|User-scenarios-and-solutions]] and [[Approved replacements|Allowed-replacements]].

## Enterprise reference data: values must be searchable

A manufacturing engineer selects a profile size from a standard, a designer selects a coefficient for a calculation and a buyer selects a supplier's catalog variant. They need search by values and units, composite keys, calculated fields, managed updates and clear provenance for the result.

Interlink provides for three different forms:

- a dataset of rows that actually exist: not every combination of diameter and length is necessarily manufactured;
- a complete multidimensional grid: every declared point in a test program must be accounted for;
- a sparse map: only specific recommendations are defined for combinations of materials, medium and temperature.

Updating reference data must not rewrite the basis of an earlier calculation. A record created from a catalog retains a link to its source, and synchronization shows the differences and checks permissions. See [[Tabular data|Tabular-data]].

## Apparel: collections, sizes, materials and supplier quotations

A collection includes garment designs, a season, color variants, size ranges and materials. A technical package may evolve alongside samples, cost assessments and supplier quotations. A separate engineering revision should not be created for every numeric measurement.

A measurement table must check that the required sizes and measurement points are complete. A “color × size × market” map may remain sparse: the separate existence of a color and a size does not establish a permitted product combination. A supplier quotation has its own validity periods and conditions; selecting a quotation is not the same as a confirmed delivery.

The shared foundation must allow a domain module to describe these types and processes without restructuring the core around mechanical-engineering terminology. See [[Other industries|Multidomain-scenarios]].

## Food manufacturing: formulation, batch and actual composition

A formulation defines ingredients, proportions, tolerances and processing conditions. A finished-product batch must be linked to the raw-material lots actually used and the inspection results. Recalculating a formulation for a new batch size does not alter a past production fact.

Replacing an ingredient requires checks not only on proportions, but also on allergens, product properties, market restrictions and current authorizations. An empty cell in a replacement table does not imply consent to a replacement. Shelf-life conditions, units, rounding rules and the provenance of standards must be explicit.

Interlink can retain the relationships and evidence supporting these decisions. The complete manufacturing process, labeling and proof of compliance with industry requirements need a separate application and acceptance process.

## Medical devices: evidence and the scope of authorized use

A device needs links between requirements, design decisions, tests, changes, the manufacturing package and information about a physical instance or lot. Approval applies to specific content. A new document version must not silently acquire the coverage of an earlier signature.

Authorization conditions may depend on the device's intended use, market and approved process. A component's technical compatibility does not replace permission to use it in this device. An exception requires an explicit basis and authority, and an ordinary user selection cannot override a mandatory prohibition.

Shared history and signature storage is only part of the solution. Process validation, the evidence package and retention periods are defined for a particular deployment.

## Construction and the nuclear industry: locations, equipment and a long service life

Within a structure, a functional location, such as a pump position in a cooling system, exists longer than any particular installed unit. Its design purpose, requirements, installation documents and maintenance history must remain connected when equipment is replaced.

The design decision, the installation package handed over and the actual installation must not be conflated. For a long-lived asset, both the time when a fact takes effect and the time when it is recorded matter: a report received late must not appear as though the system knew about it earlier.

Requirements for authorizations, archival reading and file retention are checked separately for each industry. A universal object model does not by itself justify declaring the system suitable for a critical asset. See [[Digital twins|Digital-twins]].

## Logistics: a mutable request and an immutable event

The delivery address in a request may be corrected under the process rules, with a concurrent-write check and retained history. A container handover event records something that has happened; correcting an erroneous record must leave a visible link to the previous assertion.

An external system may remain the owner of the shipment. Interlink stores the observation, its source and receipt time without creating a second independently mutable original. Losing the response after sending a command means an unknown outcome, not permission to send a new command without checking.

These data need typing, permissions, relationships and traceability, but not necessarily engineering revisions or design change notices. See [[The object foundation|Object-foundation]] and [[Safe actions|Agent-safe-actions]].

## What is shared and what remains domain-specific

Stable identifiers, typed relationships, authority checks, change rules, history, exact supporting evidence and safe recovery are shared. The meaning of quantity, approval workflow, scope of authorization, validity period, completeness criteria and reporting requirements remain domain-specific.

One convenient table view does not require every industry's data to be stored in the same way. The ability to configure a field does not grant permission to change the live schema freely. A graphical view of relationships does not determine the choice of database.

## How an industry scenario enters the plan

1. Identify the user, their purpose and the initial data.
2. State the required result and unacceptable side effects.
3. Identify data owners and external-system boundaries.
4. Show normal, conflicting and recovery examples.
5. Separate the shared mechanism from the domain module and interface.
6. Add an acceptance check and state the implementation status honestly.

Expansion into new industries must not postpone scenarios that are already mandatory. A new capability is first tested through a small end-to-end example. See [[Current state and roadmap|Current-state-and-roadmap]] and [[Open questions|Open-questions]].
