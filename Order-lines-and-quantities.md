# Order positions, quantities and multiple products

> This page describes the target model as of 6 September 2026. It is a plan for the order module, not a list of functions already available.

## Why an order is a structure

One order can include several different products, several variants of one product, separate tooling, installation kits and spare parts, tools and accessories. An engineering order is therefore naturally represented as a versioned structure: its working data or published state contains separate demand positions. This does not require every commercial request to be managed as a design document; its commercial history can remain in ERP.

A structure position is a particular place where a product is included in an order. For a product specialist, the important details are the position number, product, quantity, unit and configuration conditions, rather than the line's technical identifier. The position retains its connection to earlier order states even when the line is moved elsewhere on the screen.

## What an order position stores

At minimum, a position must contain:

- a meaningful line number or sequence;
- the required product or supply kit;
- quantity and unit of measure;
- the selected configuration or option values;
- where needed, a revision pin or an exact reference to a published state of that engineering revision;
- order-specific data, such as a note or purpose;
- a stable link to the same position across order revisions.

Price, date and commercial status can be added by the enterprise model, but they are not mandatory Interlink fields.

The two kinds of pin are different. A record saying “gearbox, engineering revision 05” leaves room to read a later published state of that same revision under the specified rule. A record saying “gearbox, revision 05, state approved on 12 August” fixes the content itself. Holding only the engineering revision number is insufficient for an official handover.

```mermaid
flowchart TD
    A["Selected order content"] --> B["Position: northern pumping station, 3 units"]
    A --> C["Position: southern pumping station, 2 units"]
    A --> D["Position: spare parts kit, 5 kits"]
    B --> E["Exact structure of one northern station"]
    C --> F["Exact structure of one southern station"]
    D --> G["Exact structure of one spare parts kit"]
```

A position quantity does not require the same tree to be duplicated three or five times. The exact structure describes one unit of the supply result; the quantity states how many such results are needed.

## Several top-level products

The user must be able to add several different products to an order without artificially creating a design assembly called “Order”. The root is the actual order domain object, and its positions lead to products.

This approach makes it possible to order a machine, a set of interchangeable tooling and two spare spindles together. They need not form one engineering product, but they do form one contractual or production demand.

## Example 1. Excavators in different variants

The order includes:

- mining excavator, tropical variant — 3 units;
- the same excavator, northern variant — 2 units;
- reinforced bucket — 3 units;
- spare parts kit — 5 kits.

The two excavator variants cannot be combined into one line with quantity 5: their structures differ. The three tropical machines can remain one position with quantity 3 until serial numbers and individual deviations need to be recorded.

The bucket and spare parts kits are independent positions. They can have their own structures, revision selection rules and packaging.

## Example 2. A machine and separately supplied tooling

A customer purchases one machining center, two rotary tables and ten sets of clamping jaws. The rotary tables will be installed later and are supplied separately.

If they are included as ordinary child parts of the machine, a production statement may incorrectly count them as installed in it. The order therefore retains separate supply positions, and the “supplied separately” relationship has its own domain meaning.

The exact handover must retain the engineering revisions and exact published states of the machine, tables and jaws, while the supply topology remains distinct from the machine's design structure.

## Example 3. Quantity along a gearbox branch

The order contains 10 gearboxes. Each gearbox has two identical bearing assemblies, and each assembly uses 4 bolts.

The calculation must distinguish:

- the bolt quantity at one assembly position — 4;
- the bolt quantity along one gearbox branch — 8;
- the bolt quantity for the order — 80.

Showing only the total of 80 units is insufficient. Checking and handover to manufacturing engineering require the path that produced the quantity: order → gearbox → two assemblies → four bolts.

## Example 4. The same subassembly in two places

In a pumping station, one standard cabinet design is used for the main and standby pumps. The operating conditions of the two branches differ, so one heater can be selected inside the first cabinet and another inside the second.

A reference to the cabinet designation alone does not distinguish the places. Interlink uses the complete path of positions from the selected root to the particular cabinet. For an exact handover, the fixed set itself and its root are also included: “First-tranche handover → station No. 2 → standby pump → cabinet → heater”. This retains different decisions and allows the quantity of each heater to be calculated correctly. An identical path in another handover is not the same historical occurrence.

## When a position should become an independent object

By default, an order position remains part of the order revision. A separate versioned line object is needed only when it has a demonstrated independent life, for example if the line:

- has a number that exists independently of the order;
- moves between orders as one entity;
- undergoes separate approval and has its own permissions;
- must retain history after being removed from all order revisions.

Partial execution or cancellation does not itself require making the line a separate object: both can be recorded against the exact position in a published handover.

## Changing a position

Quantity, product and configuration are changed in the workspace. An ordinary save does not publish the order: others continue to see the previous published state unless shared working access has been explicitly enabled for them. After checking, a separate commit publishes a new immutable state. A new engineering revision of the order is created only when the enterprise's domain decision requires it, rather than after every quantity edit.

For example, increasing the gearbox quantity from 10 to 12 is first saved as a working proposal. After commit, the next handover may contain the complete plan for 12 or a separate addition of 2; this meaning is specified explicitly. The first handover continues to prove that 10 were handed over at that time.

## Why a new state does not release the quantity again

Demand accounting continues across order states. If six out of ten pumps have already been accepted by the factory and the response for another two has not yet arrived, reducing the order to eight leaves no free quantity. An unknown outcome for two pumps does not mean they can be assigned to another factory. The previous handover's outcome must first be established.

Two planners can simultaneously see a remaining quantity of four. When an allocation is saved, the system checks the overall total: the first planner assigns four to a subcontractor, while the second receives a conflict and an updated remainder, rather than a second authorization for another four. When a line is split between tranches, an explicit link between the old and new accounting is retained; renaming a line does not reset the obligation.

## A tabular view of order variants

For a lot of cabinets, it is convenient to show quantities along the axes “drive power × voltage × climate variant”. This is a view of order lines, rather than a promise that the enterprise manufactures every combination. A [[coordinate map|Coordinate-maps]] can map a populated combination to an eligible product, and [[compatibility rules|Compatibility-matrices]] separately check its applicability. An empty cell does not become a zero order or an automatic prohibition: the user must distinguish “not ordered”, “mapping not specified” and “combination prohibited”.

## Open questions

- Which units of measure are allowed on positions at the particular enterprise?
- Can a position contain a quantity range, or only an exact value?
- How is supply in kits represented when internal quantities depend on the variant?
- Which lines have an independent lifecycle?
- How are partial cancellation, split delivery and movement between delivery dates represented?
- Must a separate position number be retained across order revisions?

## Acceptance criteria

1. One order contains several different products and several variants of one product.
2. The quantity of one configuration does not automatically create extra tree copies or physical instances; planned instances can be created through a separate action under the enterprise profile.
3. Cumulative quantity is explained along the path to the position.
4. The same subassembly in different branches receives independent decisions.
5. Removing a line from a new state does not remove it from an old handover.
6. A separately supplied kit is not confused with the product's installed configuration.
7. A new order state retains prior obligations; concurrent allocation and unknown acceptance do not create extra free quantity.
8. Rearranging rows and axes in a table does not change a position's meaning, and a mapping error is not replaced by the first matching product.

## Implementation status

An order position as an ordinary occurrence is accepted in the Interlink target model. Stable position lineage and position paths are established in the contracts, but the order model, quantity calculations and user operations belong to later domain stages.

## Related documents

- [[Configurations and exact products|Order-configuration]]
- [[The exact handover structure|Order-exact-publication]]
- [[Physical instances and lots|Order-units-lots-as-built]]
- [[Independent selection contexts|Selection-contexts]]
- [[Multidimensional tables|Multidimensional-tables]]
