# The shared model and order boundaries

## The problem an order solves

An order connects a customer's requirements or a production plan to the enterprise's engineering data. It must answer not only “what is required?” but also “in which variant, in what quantity and under which documentation can it be handed over?”.

In mechanical engineering, a single line containing a product designation is insufficient. A pumping station may have a northern or tropical variant, a machine tool may use different tool magazines and cooling systems, and a gearbox may have several current revisions of its assemblies. Separate spare parts, installation kits and documentation may be added to an order.

Interlink must support these needs in a connected order process while maintaining the distinction between customer requirements, the manufacturing plan, the exact released structure and actual execution.

## Map of domain states

```mermaid
flowchart TD
    A["Standard configurable product"] --> B["Configuration"]
    B --> C["Live order with positions and quantities"]
    C --> D["Durable snapshot of the complete exact handover structure"]
    C --> E["Exact product, if a decision is made to create one"]
    C -.->|"option 1"| F["Production statement prepares the production order"]
    C -.->|"option 2"| J["Production statement and production order develop in parallel"]
    D -.->|"option 3"| K["Production statement is formed from the production order or accepted snapshot"]
    D --> G["Planning and handover to an external system"]
    G --> H["Physical instances and lots"]
    H --> I["Actual configuration and deviations"]
```

Each block answers its own question:

- the standard product describes all approved possibilities;
- the configuration retains reusable values for some options;
- the live order describes current demand;
- a durable order snapshot fixes the complete exact structure of an official handover;
- an exact product establishes an independent reusable product;
- a production statement goes through its own release;
- a physical instance or lot represents physical execution.

## Data an order must include

An order must contain the positions required by the customer or production plan: particular product configurations, separate products and spare parts kits. Quantity belongs to the position. Manufacturing processes, materials, labor requirements and data for handover to a business system can be taken into account on top of the design structure.

Building a production order must account for revision selection rules, contexts, the root product, series, date, options, approved replacements, alternatives and routes. The explanation of the result reports missing values and ambiguous decisions.

Enterprise processes can differ. In particular, the relationship between the production statement, production order and snapshot must be agreed during discovery. Three possible arrangements are supported: the production statement prepares the production order; the two develop in parallel; or the production statement is formed from a prepared production order or an accepted snapshot. None is declared universal in advance.

## The Interlink decision

Interlink does not introduce a universal built-in “Order” type for all enterprises. An order is declared in the enterprise model as an ordinary versioned object. This allows different enterprises to have their own fields and order types without making dates, prices or industry-specific states mandatory core concepts.

The core gives an order shared building blocks:

- stable identity and revisions;
- structure positions with quantities and other domain data;
- work on changes;
- revision selection and effectivity;
- position inclusion conditions;
- precise addressing of a place of use;
- a durable snapshot of the complete exact structure for each handover.

The host system and domain modules add the order record interface, approval workflow, roles, dates, prices, statuses, capacity calculations, customer links and integrations.

### What is saved and published

An engineering revision of an order is a stage of its development recognized by the enterprise, such as “Pump order, revision B”. It has working content and a sequence of immutable published states. When correcting a quantity or comment, the user first saves a working edit. Publication creates a new state of the selected revision; a new engineering revision is created only when the enterprise's domain rule requires one. Saving a working edit, publishing its result and creating a new engineering revision are therefore separate operations.

The workspace is responsible for unfinished work. A [[selection context|Selection-contexts]] is responsible for saved revision choices and the conditions under which they are used. A change package is responsible for publishing an agreed set of edits together. An order context can outlive a single package, and a trial calculation need not create a package just to view the result.

### A working production order and a scope ready for handover

A prepared production order may still contain several replacement and route alternatives. This lets a manufacturing engineer save the result, pass supplier selection to procurement and continue working later. It is neither a storage error nor a promise of production readiness. For an official issue, a specific scope is selected—a tranche, kit or range of products—and uncertainty is resolved within that scope.

Planned lots and physical instances may be created through a separate production-order formation action under the rules of the production profile. Their existence means preparation for tracking, rather than physical manufacture. Neither a line quantity nor snapshot publication is itself a confirmed component installation.

## Example 1. An order for gearboxes and spare parts

A customer requests ten standard `RC-250` gearboxes and two spare parts kits. The order contains two positions:

- “RC-250 gearbox, standard horizontal variant” — 10 units;
- “Spare parts, tools and accessories kit for two years of RC-250 operation” — 2 kits.

The spare parts kit is a separate supply position. It cannot be treated as an invisible part of every gearbox: its quantity, packaging and contents are defined separately.

While the order is being refined, new approved revisions of standard parts can enter the live structure. Before external delivery to production, a durable order snapshot is published, fixing the engineering revisions and exact published states of all parts and the contents of both spare parts kits.

## Example 2. A custom machining center

An order for the `MC-800` machine includes a full enclosure, a 60-tool magazine, through-tool cooling and a measuring probe. These values do not create four new revisions of the standard machine. They are conditions for a particular order position.

If the enterprise expects repeat sales of this configuration, it can save the configuration “MC-800 for housing machining”. If the variant needs its own designation, history and documentation, an exact product is created separately. The order itself need not generate it automatically.

## Example 3. A lot of pumping stations for two sites

One contract includes three pumping stations for a northern site and two for a southern site. In the order, these are two positions of the same standard product with different sets of conditions. The northern position includes cabinet heating and cold-resistant seals; the southern position includes enhanced ventilation and a different material for external cables.

The positions cannot be combined solely by designation: their exact structures differ. In this process, individual numbers are assigned later, so two positions with quantities of 3 and 2 and two unambiguous configurations are sufficient at the order stage.

In this example, the enterprise chooses to assign individual numbers later. Another enterprise may create five planned physical instances in advance. The distinction concerns whether manufacture or testing has actually taken place: creating instances early does not allow either to be attributed to them as completed.

## Tables, replacements and compatibility are shared tools, not hidden order fields

An order uses [[reference tables|Reference-tables]] for standard stock and norms, [[coordinate maps|Coordinate-maps]] to find a product by several attributes, and [[compatibility rules|Compatibility-matrices]] to check a set. Storage provides the exact edition, search and history; the manufacturing module defines the meaning of norms and whether their use is permissible. Import from an external reference dataset retains provenance and does not change order records without a separate decision.

Similarly, an approved replacement set is held in an [[alternatives library|Allowed-replacements]], while an order holds its own choice and scope. An enterprise can offer several overlapping sets. A conflict arises when selected actions remove the same part twice or remove an assembly that must remain for another set, rather than merely because the proposals exist.

## What is outside the Interlink core

The following functions can be part of a finished product built on Interlink, but they are not universal core semantics:

- quotations, prices, discounts and taxes;
- contracts, delivery schedules and shipment;
- inventory balances and reservations;
- capacity and calendar planning;
- cost calculation;
- shop-floor execution status;
- payment and logistics documents;
- the order creation wizard interface;
- signatures and approval tasks.

This division does not reject these functions. It assigns their ownership to the application system, ERP/MES or a separate domain module.

## How responsibility is divided

| Process need | Interlink decision |
|---|---|
| The order and its production views could appear to be one large area of functionality | The order, handover snapshot, production statement and actual product are explicitly distinguished |
| Behavior could depend on module settings and the user's window | Relevant conditions belong to a specific calculation or handover |
| Production data could be copied into the order | The exact result is retained as separate evidence, and derived documents have their own owners |
| Boundaries with the business system depended on the implementation | The core explicitly does not claim ownership of prices, warehouses, capacity or execution |

## Questions for a particular implementation

- Which order types are actually used, and how do they differ?
- Does the order contain prices, dates, states and customer details, or do these come from outside?
- Is the order both a sales order and a production order?
- Which separately supplied kits are included in the order?
- Which data are copied into the order, and which are calculated when it is opened?
- What counts as an official handover, and how many handovers take place?

## Acceptance criteria

1. The user distinguishes the live order, exact snapshot, production statement and physical instance.
2. Several variants of one product are represented by separate positions with their own conditions and quantities.
3. Adding a spare parts kit does not require making it a hidden branch of the root product.
4. Enterprise-specific product fields can be added without changing the universal core.
5. A previously handed-over result remains unchanged as the source product evolves.

## Implementation status

The boundary “the order belongs to the enterprise model; the process belongs to the host system” and a snapshot for each handover are accepted Interlink decisions. The current state does not include a finished order module, configurator, business snapshot or production process.

## Related documents

- [[Order positions and quantities|Order-lines-and-quantities]]
- [[The lifecycle of a live order|Order-lifecycle]]
- [[Exact structures and publications|Order-exact-publication]]
