# Routes, norms and fulfillment decisions

> Target process as of 6 September 2026. Saving manufacturing data, authorizing it for production, assigning resources and actual execution are distinct actions.

## Why the engineering structure alone is insufficient

The engineering structure explains what a product consists of. Production needs additional answers:

- where and in what sequence to manufacture a part;
- which materials are required and in what quantities;
- how much labor and machine time to plan;
- what to manufacture in-house, purchase or subcontract;
- whether the quantity can be split across several fulfillment methods.

These answers depend on more than the part designation. They are affected by the revision, material, enterprise, series, quantity, occurrence and particular order. Interlink therefore treats routes and norms as manufacturing data applied to an already determined exact engineering structure.

```mermaid
flowchart LR
    A["Part revision and selected content<br/>at a particular position"] --> B["Eligible fulfillment methods"]
    B --> C["Manufacture"]
    B --> D["Purchase"]
    B --> E["Subcontract"]
    B --> F["Do not plan manufacturing"]
    C --> G["Route, operations and norms"]
    D --> H["Purchase demand"]
    E --> I["Subcontracting route"]
    G --> J["Order production result"]
    H --> J
    I --> J
```

## A route belongs to a use, not only to a part

One shaft revision may be manufactured at two sites using different routes. The same bushing is machined on a general-purpose machine in an experimental unit and on an automated line in series production. A purchased assembly is supplied ready for use in one order, but undergoes incoming inspection and modification in another.

The route must therefore be selected for a particular position in the production structure, taking the conditions into account. A simple permanent “part → route” link does not cover order-specific manufacturing.

A working production order may retain several eligible routes at the same time. This is a necessary preparation stage, not an error in itself. Before the selected scope is officially issued, the route for each allocated share of quantity must be determined and its particular published content fixed. A pin to the route's engineering revision does not yet freeze subsequent states of that revision.

## What must happen when the route changes

When another route is selected, the new route's manufacturing revisions are added to the production order's context. Earlier revisions are not removed from it automatically; where necessary, assignments for the same objects are replaced with new revisions. This is an important scenario requirement: changing the route does not mean clearing the context down to only the new route's list.

For example, the previous route used the “Shaft machining” process, a grinding fixture and an inspection sheet. The new route uses another revision of the process and a new measurement sheet. The system shows which process assignment will be replaced and what will be added. The old fixture may remain in the context, but this does not make it an operation or consumption requirement of the new route. The route itself and the intended context changes are applied together; if a conflict occurs, the system must not retain only one half of the decision.

Here, the context is an independent set of selection assignments, not another name for a change package. See [[Selection contexts|Selection-contexts]].

## How norms are represented

A manufacturing norm defines standard material consumption, labor or machine time through an explainable calculation, not just a final number. It is important to retain:

- the part, operation and position it relates to;
- the input value: blank mass, cutting length or setup time;
- the calculation rule;
- the adjustment for quantity, lot, waste or setup;
- the unit of measurement;
- the result per unit, per branch and for the whole order;
- the version of the normative data.

For example, setup time should not be multiplied by every part, while sheet consumption may be calculated using the cutting layout for a lot. The product report must therefore show the provenance of the results, not only the total.

A norm of “30 minutes of machine work” is not the same as 30 minutes of elapsed time for the whole lot. Two machines running in parallel for 30 minutes each give 60 machine-minutes; half an hour of elapsed time is achieved only when parallel execution is actually planned. A requirement for “a grinding machine of the required class” also does not reserve a particular machine for Tuesday. Resource suitability, specific assignment and calendar reservation are different decisions.

## Norm tables and reference data

Interlink plans to work with indexed tabular data, not only statement files. For a manufacturing engineer, this means searching for and selecting particular reference rows with verifiable units and provenance. An Excel file may remain an import source or report format, but need not be the only means of access.

Three application forms are distinguished:

- **A reference list of rows.** A pipe size catalog contains only the diameters and wall thicknesses actually provided for. A missing combination does not make the table an incomplete rectangular grid.
- **A complete multidimensional table.** A material test declares two thicknesses, three temperatures and two loading modes in advance: all twelve points are expected. An unfilled point is identified separately from a measured zero; structural completeness does not yet prove the suitability of all measurements.
- **A coordinate map.** A “material × operating medium × temperature” combination may map to one or several coatings. An empty cell primarily means that no mapping has been defined. The conclusion “this coating is prohibited” requires a separate explicit rule and sufficient data.

These are described in [[Reference tables|Reference-tables]], [[Multidimensional tables|Multidimensional-tables]] and [[Coordinate maps|Coordinate-maps]]. Row order, unit conversion and rearranging axes on screen must not change the meaning of the norm found.

### How a calculation becomes reproducible

The manufacturing engineer selects a reference row, specifies quantity and conditions, then receives a calculation with an explanation: base norm, coefficients, units, rounding and result. For a production issue, exact editions of the tables, formulas and source information actually used are retained. If a map cell merely refers to a material, retaining the map alone is insufficient: the material content used in the calculation is also required.

A manual adjustment retains a separate justification. For example, the manufacturing engineer adds an approved adjustment for the housing's complex surface to the standard paint consumption. The engineer sees the original result and the correction, not just an overwritten new number. When the route or norm edition changes, the system checks whether the adjustment can be carried over. Reading an updated reference dataset does not trigger mass synchronization of records or automatically publish norms.

## Fulfillment decisions

Four business decisions matter to the target model:

- **manufacture** at the enterprise's own site;
- **purchase** a finished product or material;
- **subcontract** a separate operation or the entire manufacturing process;
- **do not plan manufacturing** within this scope, for example for a reference element or one already available.

Manufacturing routes, controlled replacements, fulfillment methods and quantity splitting are part of Interlink's target requirements. Their combinations must be checked with process owners: one department may manufacture part of the quantity, while another purchases or subcontracts the remainder. Each share must have a defined route, selection basis and responsibility.

## Splitting quantity

An order may require one hundred brackets, but fulfillment can be mixed: sixty are manufactured in-house and forty purchased because of insufficient capacity. This must not create the impression that there are two different engineering parts.

The split concerns production fulfillment of the quantity. It must retain:

- the original position and total required quantity;
- the share assigned to each method;
- the basis of the decision;
- links to routes, purchases and actual lots;
- a check that the sum of the shares matches demand.

This check accounts for accepted handovers and those not yet reconciled, including handovers from earlier order states. A new edition of the plan does not make the same quantity available again. A remaining quantity provisionally shown in a dialog is not a reservation: a concurrent assignment by another planner must be detected when the decision is applied.

## Example 1. A gearbox shaft at two sites

A lot of twenty gearboxes requires twenty output shafts. Plant A has a route with turning and grinding; plant B has a route using a machining center followed by subcontracted heat treatment.

The shaft's engineering revision is the same, but production conditions differ. The planner assigns eight shafts to plant A and twelve to plant B. The system checks the eligibility of both routes for the material and drawing revision, then calculates norms and documents separately.

## Example 2. Brackets: manufacture and purchase

An assembly-line order requires one hundred identical brackets. Because of shop-floor workload, the enterprise manufactures sixty and purchases forty from an approved supplier.

Interlink retains a single demand for one hundred units, but two fulfillment decisions. Operations and metal consumption norms are prepared for the in-house share; an exact specification of the purchased variant is prepared for the purchased share. The check shows that 60 + 40 cover demand in full.

## Example 3. A pump housing made from a casting

The housing is manufactured from a purchased casting. The material norm depends on casting mass and the permitted reject percentage for the lot; labor requirements depend on the selected machine and the number of setups.

After the machining allowance changes, a new revision of the blank is released. The live order shows the change in the norm and machining time. The previously handed-over production snapshot retains the earlier norm, because that was the basis on which the first lot was launched.

More precisely, the norm itself may be retained in a linked production package rather than copied into the snapshot tree. What matters is that a repeat report for the first lot uses the earlier norm, units and calculation rule. A missing norm must not be replaced with zero to produce a seemingly complete report.

## Example 4. Subcontracted coating

Machine frames are manufactured in-house, but an external organization applies the protective coating. The manufacturing route includes in-house operations before and after subcontracting, requirements for the documentation handed over and inspection on return.

If the northern variant needs a different coating system, the route is selected for the particular order position, not only by the frame designation.

The check accounts for the combination of frame material, surface preparation, coating and operating medium. Separate approval of each pair may be insufficient: the required process must be confirmed for the whole selected combination. If it fails, the system explains the constraint and does not silently select an old route revision. See [[Compatibility matrices|Compatibility-matrices]].

## What the user should see

For each significant position, the user interface should show:

- the selected fulfillment method;
- the route and its applicability conditions;
- alternatives and the reason for the selection;
- norms per unit and for the total required volume;
- where quantity is split;
- warnings about uncovered demand;
- differences from the previous handover.

## Responsibility boundaries

Interlink stores the links, revisions, applicability and provenance of production decisions. Capacity scheduling itself, inventory balances, supplier orders and dispatching usually belong to ERP/MES. They may return actual data, but must not overwrite the original exact snapshot.

## Open questions

- How does the enterprise distinguish manufacturing, purchasing and subcontracting?
- May one position be split across routes and suppliers?
- Where is the manufacturing-site decision stored?
- Which norms are engineering, manufacturing or calculated norms?
- How are setup, waste, group processing and the reject percentage accounted for?
- Who may change the fulfillment method after a production statement is released?

## Acceptance criteria

1. Route selection accounts for the revision, position and enterprise context.
2. One engineering structure can receive different eligible manufacturing routes.
3. A norm is explained from its source data through to the order total.
4. Quantity can be split without creating fictitious engineering products.
5. Uncovered or overallocated demand is detected before handover.
6. A norm change does not overwrite the previous snapshot.
7. ERP/MES functions are not presented as Interlink core functions.
8. Changing a route explainably adds and replaces the intended context assignments without automatically clearing the remaining assignments.
9. A calculation is reproduced from exact table and formula editions; a manual adjustment does not erase the base norm.
10. Checking route and resource suitability is not considered equipment reservation or evidence of execution.

## Implementation status

Routes and norms are confirmed as part of the target order and production scope, but are not yet implemented. The general model for fulfillment methods, quantity splitting and calculated norms requires product agreement and a separate domain module.

## Related documents

- [[Preparing a production order|Order-production-composition]]
- [[Production statements and reports|Order-production-documents]]
- [[MRP and external systems|Order-integration]]
