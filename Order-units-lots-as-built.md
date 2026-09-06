# Instances, lots and as-built configuration

> Target process as of 6 September 2026. A planned tracking entity, production authorization, accepted installation evidence and an actually manufactured product are distinct.

## Four levels that must not be conflated

The journey from an order to a real product passes through several levels of tracking:

1. **Quantity-based demand**: for example, ten gearboxes have been ordered.
2. **Production position**: a particular product location in the exact structure and manufacturing plan.
3. **Tracked instance or lot**: a stable identifier for an individual unit or a jointly tracked group; it may be created in advance while still planned.
4. **As-built configuration**: which real parts and material lots entered the result, based on accepted manufacturing and installation evidence.

A quantity of “10 units” does not automatically mean that ten manufactured objects exist. Publishing a snapshot is not a command to create instances either. This does not prohibit creating planned tracking entities in advance: in a confirmed scenario, forming a production order creates an instance and lot structure according to the source products' tracking settings. Interlink must reproduce this workflow through a separate domain action. Such an instance can already be addressed in a plan and jobs, but cannot be treated as manufactured, tested or accepted.

```mermaid
flowchart TD
    A["Order: 10 gearboxes"] --> B["Production order preparation"]
    B -->|"according to the selected tracking profile"| C["Planned instances and lots"]
    B --> D["Official exact structure<br/>as ordered"]
    C --> E["Execution linked to planned tracking entities"]
    D --> E
    E --> F["Evidence of manufacturing, materials and installation"]
    F --> G{"Evidence checked and accepted?"}
    G -->|"yes"| H["Update actual history"]
    G -->|"no"| I["Keep under review or record rejection"]
```

The diagram shows one workflow with tracking entities created in advance. An enterprise may choose a later point for their creation. In every case, clicking “create production order” does not turn a plan into a fact, and unaccepted evidence does not enter the verified as-built configuration.

## Instance

An instance is needed when a physical unit is managed individually. It usually has a serial or factory number, test results, a product passport, repair history and an exact as-built configuration.

Examples of individual tracking include a machine tool, pumping station, motor, gearbox for a critical application and control cabinet with a product passport.

## Lot

A lot groups products or materials that can adequately be traced together. Examples include a lot of one hundred fasteners, a metal heat, a delivery of bearings or a group of identical products manufactured in one production run.

A lot need not coincide with an order. One material lot may be distributed among several orders, and one order may be manufactured in several lots. The shared model provides for this traceability; the enterprise defines specific restrictions on splitting, merging and tracking. A planned lot must not be conflated with an already received supplier lot merely because their material names match.

## “As ordered” and “as built”

**As ordered** is the exact structure authorized for a particular production issue. It provides the specified basis. Publication alone does not confirm delivery to the recipient or acceptance of the instruction.

**As built** is the actual configuration of a particular instance or lot, built from accepted information about real actions. It may include completed replacements, actual purchased-assembly numbers, material lots, rework results and deviations. Replacement authorization, selection of an alternative in an order and its actual installation are three different facts.

The as-built configuration must not rewrite the order snapshot. A comparable link is retained between them: what matched, what was replaced, under which authorization and where it was applied.

After the product enters service, another state may appear: **as maintained**. It reflects repair replacements and modernizations and must also preserve manufacturing history.

## When instances are created

No single rule can cover every enterprise. Possible creation points include:

- assigning a serial number before production starts;
- creating a production job;
- starting assembly;
- passing a test;
- acceptance by the quality department;
- shipment to the customer.

Interlink must support the selected policy, including creation of planned instances when forming a production order. The snapshot itself is not a command to “create ten serialized objects”. A planned instance may initially have a stable internal identifier and receive its factory number later. Its link to the order position and quantity is retained without searching for a “similar line” by name.

If a fact occurs before the final number is assigned, it must refer to a stable basis: a planned tracking entity, a lot, an exact publication or another declared tracking subject. Assigning the number later adds to the link but does not rewrite the fact's origin.

## From replacement authorization to an accepted fact

Before installing a different motor, the authorization, its scope and compatibility of the selected motor with the other participants are checked: flange, drive, power supply and control firmware. The exact authorization edition is retained. If the authorization applies to the motor's source engineering revision, a broader authorization from a neighboring revision cannot be used.

After selection and release of the job, the operator separately reports which actual motor was installed, where, when and under which job. Acceptance of the evidence under quality rules confirms the change to actual history. Repeating one message does not create a second installation. If another operator has already replaced the motor, the system detects a conflict in the initial state rather than unconditionally overwriting the configuration.

The installation address contains the exact source bundle, its root and the complete occurrence path, or a declared location address within the physical instance. This distinguishes identical pumps in a station's primary and standby branches. Permissions to record, validate and read history are checked separately; an old authorization does not give every participant unrestricted access.

## Product genealogy

Genealogy shows the origin of the actual product:

- which order and snapshot it came from;
- which production statement governed its manufacture;
- which assembly instances were installed;
- which material lots were used;
- which deviations and replacements were authorized;
- which tests were performed;
- which subsequent repairs changed the configuration.

This relationship is particularly valuable for customer claims and recalls of a defective lot.

## Example 1. Three pumping stations

The order contains three identically configured stations. In this example, the enterprise has chosen to create instances later: before individual tracking starts, this is one position with a quantity of three. Instances PS-24001, PS-24002 and PS-24003 then appear. Another enterprise may create their planned detail records when forming the production order, without declaring the stations manufactured.

A motor from another authorized supplier lot is installed in the second station. The operator records the actual installation, and the authorized process accepts the evidence. The order snapshot is the same for all three, while the as-built genealogy of No. 24002 contains the particular motor number, installation location and the basis for using that lot. Reserving the motor in inventory alone is insufficient for such a record.

## Example 2. One hundred bolts from one lot

Assembling a line requires one hundred special bolts. Individual serial numbers are unnecessary. The bolts are manufactured in one lot, pass a shared hardness inspection and are distributed among five assemblies.

The system retains links from the assemblies to the bolt lot and inspection report without creating one hundred elaborate instance records. If a lot defect is found, all affected products can be identified.

## Example 3. A bearing delivery for two orders

A supplier delivers a lot of fifty bearings. Thirty are used in a gearbox order and twenty in a pump order.

The accounting system reports the actual allocation. Interlink links production instances to the supplier lot but does not change the exact order structures: they continue to specify the authorized bearing revision.

## Example 4. An authorized deviation during machine assembly

A sensor from the original manufacturer is unavailable for a particular machine. The quality department authorizes an equivalent sensor for instance No. 017 only.

The authorization is linked only to instance No. 017. Until the sensor is installed and the evidence accepted, the actual configuration stays the same. After installation, it identifies the actual sensor, authorization document and inspection results. Other instances do not receive this replacement automatically. The original sensor remains in the “as ordered” state.

## Example 5. Replacing an assembly during repair

Two years later, a pumping station's motor is replaced. The “as built” history remains unchanged, while the “as maintained” state receives a new event. The user can reconstruct the configuration at release, at the repair date and at present.

The repair plan separately describes removal of the previous motor, installation of the new one and rework of the adapter plate. Removal is not a part with a negative quantity in an ordinary structure. If the evidence is entered a week later, both the date of the actual action and its registration date are retained. A correction to erroneous evidence is linked to the earlier evidence rather than erasing it.

## Tabular data and further development

A material lot may have test results by temperature, load and specimen thickness. If the program requires every declared point, a [[complete multidimensional table|Multidimensional-tables]] is used; if only individual measurements were obtained, they cannot be presented as a complete grid. An unknown result differs from a measured zero.

A [[compatibility matrix|Compatibility-matrices]] may confirm that a material lot is suitable for an environment and operating regime, but this does not prove its consumption in a particular instance. Actual use is linked through a separate accepted evidence record. This approach prepares a basis for digital twins: design data, the approved configuration, measurements and real changes are connected while retaining their different meanings. A complete digital-twin system remains a development direction, rather than an available module.

## Responsibility boundaries

Interlink must provide shared identities, revisions, positions and provenance links. Management of shop-floor operations, scanning of markings, inventory postings and service activities is normally implemented in MES, ERP or specialized modules. Their facts return as traceable events, rather than edits to the original order revision.

## Open questions

- When is a serial number assigned, and by which system?
- Which products are tracked individually and which by lot?
- Can a lot span several orders and sites?
- How are lot disassembly and subsequent regrouping tracked?
- Who authorizes an actual replacement, and what is its scope?
- Must the as-maintained state be stored in Interlink or in an external system?
- How should physical markings be linked to a stable digital identity?

## Acceptance criteria

1. Order quantity alone does not automatically create instances; a separate command may create planned tracking entities under an established profile.
2. One order may produce several instances and lots.
3. One material lot can be traced to all affected products.
4. “As ordered” and “as built” are available independently.
5. Replacing a component in one instance does not propagate to the others without a rule.
6. Genealogy leads from the physical product to the order, snapshot, production statement and component lots.
7. A repair change does not erase the configuration at manufacture.
8. Planned instances and lots can be formed before manufacture without creating false execution facts.
9. Accepted evidence of a real action changes the actual configuration; replacement authorization, publication of a job or confirmation of its delivery does not.
10. Installation retries and conflicts are handled without duplicate action; measurement, material authorization and actual material consumption remain distinct.

## Implementation status

The distinction between design, exact order, planned instance, lot and accepted fact is established by the target contract. Planned tracking entities created when forming a production order are part of the mandatory coverage of agreed scenarios. Complete genealogy, as-built configuration, measurements and service history require a production module and integration; a data description alone does not establish a ready user workflow.

## Related documents

- [[Positions and quantities|Order-lines-and-quantities]]
- [[Exact handover structure|Order-exact-publication]]
- [[Replanning and deviations|Order-replanning]]
- [[Approved replacements|Allowed-replacements]]
- [[Compatibility matrices|Compatibility-matrices]]
