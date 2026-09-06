# Configurations, options and exact products

## Why three concepts must be distinguished

In make-to-order manufacturing, people often say “a specific product was ordered”. This phrase may refer to three different states:

1. **Configuration** — a saved set of preselected attributes that can be reused many times.
2. **Configured order position** — a choice made for a particular line of a particular order.
3. **Exact product** — an independent product with its own designation, revisions and subsequent history.

If these states are confused, every order will generate unnecessary products in the catalog, or an important custom variant will remain merely a temporary set of parameters. Interlink must allow the enterprise to choose the appropriate level of permanence.

```mermaid
flowchart LR
    A["Configurable product<br/>all approved alternatives"] --> B["Configuration<br/>some attributes specified in advance"]
    B --> C["Order position<br/>attributes completed for the customer"]
    C --> D["Exact handover structure<br/>all decisions unambiguous"]
    C -->|"separate enterprise decision"| E["Exact product<br/>its own designation and history"]
    E --> D
```

## How the product structure is specified

The source configurable product can describe more alternatives than will be included in one delivery. For example, a pumping station family contains several motors, cabinet variants, climate kits and seal types. Conditions determine which assemblies are present for the selected parameter values.

When working on an order, the user:

- selects an existing configuration or starts from the source product;
- specifies mandatory attributes for a particular position;
- sees missing decisions and incompatible combinations;
- receives an explanation of why an assembly is included, excluded or requires a choice;
- confirms the exact result before release and handover.

A parameter can be specified explicitly, obtained from an approved default or left unspecified. These situations must not be treated as identical. If the customer explicitly selected “without heater”, the system must not later replace that decision with a new default.

<a id="independent-configuration-of-order-positions"></a>

## Independent configuration of order positions

Option values must be specified separately at different order positions. The same base product can therefore yield several variants within one order. Configuration rules, effectivity and approved replacements work together to form the exact structure.

Interlink must show the reasons for configuration choices at each position. A decision concerns not only the product in general, but also the particular place where it is used. If the same subassembly appears in two branches, a choice in one need not automatically change the other.

The first version of order handling adopts a cautious rule: values specified at a position affect that position and its subordinate structure only where the model explicitly provides for it. Automatic parameter propagation between neighboring or reused branches requires separate agreement.

## Distinguish domain decisions first

Configuration answers which positions are needed and which complete product alternative is selected. Revision selection answers which engineering revision and which content of that revision to use for the participants already identified. Compatibility checking answers whether all these participants can work together. The result of one step does not replace the others: finding a drive revision does not yet mean the selected controller suits it.

A revision pin prohibits moving to another engineering revision, but does not always freeze its content. For example, different states of valve revision B are published in the morning and evening after a tolerance is refined. An order pinned to revision B may read the newly published content of B. An order pinned to the exact checked morning state remains on it. A reproducible handover fixes the content itself, rather than only the revision designation.

A [[persistent revision preference|Selection-soft-concretion]] retains a preference for a particular revision at a position. It is not necessarily a temporary package setting: the preference can survive several publications and be temporarily inactive for a specific reason. An [[order context|Selection-contexts]] retains separate assignments and applies only where it has been explicitly connected. Saving such a choice does not make it a shared setting for all orders.

### When an alternative is selected

An authorization can apply to the whole product or only to a particular source revision. In the latter case, the required source revision and the content of its authorization are established first. Authorization for revision B cannot be used when the order requires revision C. A specialist or an explicit rule then chooses the substitute, the ordinary mechanism selects its revision and content, and the final check assesses the complete set.

If the selected substitute content is incompatible with neighboring assemblies, the user receives a rejection with an explanation. The system does not remove a hard pin, silently select an old revision or omit the problematic position to make the calculation succeed. A separate search may propose a correction, but that remains a new, visible decision.

### When an entire set is replaced

A [[reusable library|Allowed-replacements]] can describe replacing “motor and coupling” with “geared motor, plate and fasteners”. The order binds the roles in that set to particular places in its structure and selects an alternative. Another order can select a different alternative from the same library without switching the shared structure. The entire set is checked: a geared motor cannot be accepted without its mandatory plate.

Prerequisites that must remain in place are also checked. Two assemblies being upgraded can use one existing controller, without requiring the purchase of two controllers. But a third set that removes this controller cannot be applied at the same time. Checking only added parts would not discover that contradiction.

## Tabular selection and configuration completeness

Some choices are conveniently displayed as a table: climate variants in rows, voltages in columns, and cooling type as a separately selected slice. But the screen remains a view of [[multidimensional data|Multidimensional-tables]] or [[compatibility constraints|Compatibility-matrices]]. An absent cell can mean “mapping not yet specified”, rather than a prohibition; the table's rule establishes the exact meaning.

A partially completed order can have different outcomes. The system may prove that at least one complete admissible continuation exists, determine that no such continuation is possible, or report that the data or checking capabilities are insufficient. “No errors found so far” is not the same as proven admissibility. An official handover requires a complete selection that has passed every mandatory check.

For example, a table permits a drive and a controller individually for 400 V. But the combination of drive, controller, cooling and operating mode may exceed the cabinet's total current limit. This constraint is checked for the combination as a whole, using the selected component states. A local approval in a supplier catalog does not override the cabinet's mandatory limit.

## When to create an exact product

An exact product is created only through an explicit action by an authorized user. It is justified when the result needs to:

- be ordered again and used as an independent catalog product;
- be maintained with separate revisions of design documentation;
- be certified, serviced or tracked independently of the original order;
- receive its own designation;
- serve as the basis for future production or service orders.

An ordinary order configuration need not become a new product. For a one-off delivery, retaining the choice on the order position and in the exact handover snapshot is sufficient.

## Example 1. Pumping stations for two climate zones

The order contains three stations for a northern site and two for a southern site. Both positions refer to the same NS-400 family.

For the northern position, the selected features are a variant rated down to −50 °C, cabinet heating, low-temperature oil and an enclosed housing. For the southern position, they are a variant rated up to +45 °C, enhanced ventilation and a different seal material. The system builds two different exact structures even though the source product is the same.

If the northern configuration is used regularly at several extraction sites, it can be saved as the reusable configuration “NS-400 North”. An independent exact product is not yet required.

The manufacturing engineer also selects a seal by operating medium, temperature and pressure. A [[selection map|Coordinate-maps]] returns eligible candidates but does not silently assign one of them. The exact handover retains the map edition used and the final selected seal content. Changing the map a month later will not retrospectively change the northern tranche.

## Example 2. A machining center to customer requirements

A rotary table, enlarged tool magazine, workpiece measuring system and preparation for robotic loading are added to the base center. Some features are compatible only with a reinforced bed and a different control cabinet.

Interlink must show more than the final list of assemblies: it must show the chain of reasons. The reinforced bed is included because of the rotary table; the cabinet is selected because of the drives' combined power; the standard enclosure is excluded because of robotic loading. All mandatory questions must be resolved before handover to production.

If this modification becomes a standard offering from the enterprise, the specialist explicitly creates an exact product with its own designation. Its future revisions then develop as revisions of an independent product.

## Example 3. A gearbox for a repeat customer

The first order includes a gearbox with a nonstandard output shaft and a temperature sensor. It is a one-off delivery, so the selected attributes remain on the order position.

Six months later, the customer repeats the order and requests a separate set of documentation and spare parts. The enterprise decides to establish the result as the exact product “RC-250 gearbox, Customer-A variant”. The new product receives its own revisions, while both orders retain their link to the source configurable base product and to the decision under which the new product was created.

## Example 4. The same cabinet at different places on a line

On one production line, two control cabinets are based on the same base product. The cabinet by the furnace needs heat-resistant cable entries, while the packaging station cabinet needs additional safety modules.

Despite the shared base product, these are different positions. The choice for the cabinet by the furnace does not propagate to the other branch without an explicit rule. This prevents hidden structure changes caused by the source product being the same.

## What the product user will see

Each position needs clear areas showing:

- the source product and selected configuration;
- attributes that are specified and those still unspecified;
- detected contradictions;
- the structure that is included or excluded;
- the explanation of each significant decision;
- an explicit action to create an exact product, if the user has permission.

Technical parameter names are acceptable only as supplementary reference information. The main interface must use the enterprise's domain terms: “climate variant”, “motor type” and “seal material”.

## Boundaries and open questions

- Which attributes belong to the order, and which always belong to the product?
- Can a saved configuration be changed after it has been used in a released order?
- Which values can propagate down the structure, and where must their scope end?
- Who may create an exact product and assign a designation?
- Which documents are carried over from the base product, and which are created anew?
- Is a duplicate check needed before creating a new exact product?

## Acceptance criteria

1. Two positions of the same base product can have different configurations.
2. An explicit decision against an option is different from an unspecified value.
3. An incompatible combination cannot be handed over as an exact structure.
4. A domain explanation is available for every inclusion and exclusion.
5. An ordinary order does not automatically create a new product.
6. An explicitly created exact product receives its own identity and revision history.
7. A snapshot of a previously handed-over order does not depend on subsequent changes to the configuration or exact product.
8. Two orders independently select complete alternatives from one library; the shared design is not switched.
9. Authorization for a source revision does not transfer to an adjacent revision, and incompatibility of selected content does not trigger hidden substitution.
10. An incomplete reference dataset and compatibility not yet proven are not presented as an approved production configuration.

## Implementation status

The target model is an accepted Interlink decision. Basic structure conditions and the distinction between absent, empty and specified values are part of the architecture. The complete user-facing configurator, parameter propagation and the operation for creating an exact product belong to later stages.

## Related documents

- [[Revision selection scenarios|Version-selection-guide]]
- [[Order positions and quantities|Order-lines-and-quantities]]
- [[The exact handover structure|Order-exact-publication]]
