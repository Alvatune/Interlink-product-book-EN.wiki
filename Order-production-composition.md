# Preparing a production order

> This describes the target process as of 6 September 2026. A prepared working production order, an authorized issue and a task accepted by production are different outcomes.

## Product meaning

A commercial requirement to “supply two machines in this configuration” is not yet a sufficient task for the shop floor. Starting production requires an exact, explainable structure: which assembly and document revisions and published states to use, which alternatives to select, which manufacturing routes to follow and where a specialist must make a decision.

Preparing a production order must account for product structure, revisions, contexts, effectivity, alternatives, replacements and manufacturing routes. Interlink divides this process into explicit, sequential decisions and separates live planning from an exact handover.

```mermaid
flowchart TD
    A["Order lines and quantities"] --> B["Configuration and inclusion conditions"]
    B --> C["Eligible products, options and alternatives"]
    C --> D["Select engineering revisions and their content"]
    D --> E["Routes, norms and exact supporting data"]
    E --> F["Final compatibility and completeness of the selected issue"]
    F -->|"error found"| G["Correct data or make a manual decision"]
    G --> B
    F -->|"result is unambiguous and authorized"| H["Publish a new state"]
    H --> I["Separate decision to publish an exact snapshot"]
    I --> J["External handover and acknowledgment of acceptance"]
```

The diagram shows the path to an official issue; it does not prohibit saving an intermediate production order. In a confirmed scenario, a user can prepare a production order without automatically resolving all alternatives: retain several substitutes and routes, receive a warning about an unspecified quantity and continue preparation. Interlink must preserve this working path. Unambiguous alternatives and exact quantities are required for the selected issue scope, not for every save or view.

## Input data

Preparation requires more than the top-level products. The system accounts for:

- the order revision, lines and quantity;
- the selected configuration of each line;
- date, series, organization, site and other agreed conditions;
- permitted engineering maturity levels of revisions;
- an independent revision selection context and, where required, participants' accessible working data;
- rules for applicability, options, alternatives and replacements;
- manufacturing routes, norms and required documents;
- previously accepted manual decisions, if they remain admissible.

The conditions must be visible to the user and retained with the result. “The system selected the current version” is insufficient without specifying the context.

A context does not have to exist inside a change package. For example, a persistent production-program context assigns agreed revisions for several orders, while a package groups only a particular forthcoming publication. A working view, saved selections and the scope of changes being applied are kept distinct. See [[Selection contexts|Selection-contexts]] and [[Persistent revision preferences|Selection-soft-concretion]].

## Preparation sequence

### 1. Expand the order lines

Each line is considered independently: product, quantity, configuration and place in the order. Several top-level products are not combined into an artificial engineering assembly.

### 2. Determine the included structure

Configuration conditions determine which branches are required, which are excluded and where parameters are missing. An excluded branch must not subsequently affect revision selection or material calculations.

### 3. Select the product alternative

If a position permits the primary option, an alternative or a replacement, the specialist determines which product or complete set will be used. The substitute's content is selected through the normal revision selection mechanism. This does not allow the absence of an eligible revision to be concealed by silently substituting a different catalog object.

The source of authorization matters. Alternatives may be assigned to a revision of the original object. If motor revisions 04 and 05 have different approved alternatives, the system must first determine which original revision the position refers to, read that revision's authorization and only then select a substitute. It must not use a more convenient authorization from a neighboring revision. A general catalog that is not tied to a revision does not require an artificial preliminary stage.

The library of approved replacements is not a global switch for orders. An order for plant A may select “motor and flange”, while an order for plant B selects “geared motor, plate and fasteners”, both referring to the same description of alternatives. Each order retains its own selection, application positions and exact authorization edition. The system applies the complete alternative: a missing mandatory plate does not make the replacement a partial success.

### 4. Select the revision

For each included position, the engineering revision is selected, followed by its content in the specified mode: working data for development, or a particular published state for issue. A revision pin is not the same as fixing its content as of a particular date. Detailed scenarios are provided in the separate [[Revision selection guide|Version-selection-guide]].

### 5. Apply manufacturing data

Routes, operations, material and labor norms, and production documents are determined for the selected engineering structure. Manufacturing data may depend on the part revision, its occurrence, the enterprise and the order. The working result may still retain alternatives; all mandatory supporting data must become exact in the official package.

### 6. Check the result

The system distinguishes:

- an **error** — an exact result cannot be obtained;
- a **warning** — work may continue, but attention is required; eligibility for official issue is checked separately;
- a **selection question** — several admissible results exist and an approved decision is needed.

Each message must identify the business position, reason and possible action. An internal technical number does not replace an understandable path: “Order 1847 → pumping station, position 10 → pump → mechanical seal”.

In addition to early configuration checks, the system must check the content already selected: a particular board with particular firmware, a coating with its material and operating medium, or a route with the site's resources. Three pairwise authorizations do not prove that the whole set is suitable. If two drives are individually permitted with a power supply but together exceed its capacity, issue is blocked. The system does not correct this by silently selecting an older revision or removing a revision pin; it shows the violated requirement and proposes a separate decision.

## Scenarios that must be covered

| Enterprise need | Interlink solution |
|---|---|
| Prepare a structure from several ordered products | Independent top-level lines in one order revision |
| Account for configuration | Explicit parameters and inclusion conditions for each line |
| Select revisions by context | A shared selection mechanism with retained conditions and an explanation |
| Work with alternatives and replacements | Establish the source of authorization, explicitly select an approved complete alternative, then select the content of the chosen targets |
| Account for the route | Manufacturing data applied to the exact engineering structure |
| See preparation problems | Structured errors, warnings and selection questions |
| Change the result in a controlled way | Working edits, a new published state, a checked calculation and a separate issue snapshot |
| Reproduce a past production launch | An immutable complete snapshot instead of rereading current data |

## Example 1. A pumping station for the Far North

The order contains three NS-400 stations. The configuration includes cabinet heating and low-temperature seals. A condition excludes the standard ventilation branch and includes an insulated enclosure.

Two engineering revisions are found for the electric motor: one has an authorized published state; the other is still being developed. In this example, the normal issue rule selects eligible published content. During collaborative work, a designer can check the future alternative, but handover is possible only after its authorized publication. If the position is pinned to a revision that is not yet ready, the system will not substitute another merely to complete the calculation.

The manufacturing route is selected for the northern site. If the required painting route is undefined, the system shows the problem specifically on the enclosure. The working production order can be saved with diagnostics, but issue of this scope to production is blocked.

## Example 2. A machining center with a purchased rotary table

The order includes the center, a rotary table and a set of jaws supplied separately. The center's configuration requires a reinforced bed. The primary supplier of the purchased table is unavailable, but an alternative is approved.

The specialist explicitly selects the alternative and sees that it requires a different adapter flange. The system shows the affected branches, selects the content of the flange drawings and checks its manufacturing route. Before issue, it evaluates the complete set of mandatory constraints, not only the changed line. The separately supplied jaws remain an independent order line and do not become an installed part of the machine.

## Example 3. A lot of gearboxes with different shaft routes

The order contains ten identical gearboxes. Both an in-house manufacturing route and a subcontracting route are eligible for the output shaft. The enterprise's conditions allow both, so the system must not arbitrarily choose the “first”.

The planner decides to manufacture six shafts at the enterprise's own site and subcontract four. The gearbox's engineering structure remains the same, but production fulfillment is split. This decision is retained as part of the particular production result.

## Example 4. An assembly line with a reused module

A guarding module occurs at a welding station and at a packaging robot. The first position requires a fire-resistant variant; the second requires a variant with an additional service window.

Preparation follows the complete path of each position. The system does not transfer a selection from one branch to another merely because the original module designation matches.

If both selected replacements require a shared safety controller, the requirement for its presence does not mean two controllers must be ordered. However, another replacement must not remove or change that controller in a way that violates the first replacement's conditions. The combined result is checked: what was replaced, what must remain and what is required for operation.

## Tabular supporting data for preparation

When selecting the pumping station's seal, a manufacturing engineer may use an “operating medium × temperature × housing material” map. It returns approved candidates or reports that no mapping has been defined. Coating consumption norms are read from a reference dataset, and coating formulation test results from a separate dataset. These are not three files that can be silently replaced after release: the production issue retains the particular editions used and the information needed to explain the calculation.

The candidate map does not itself install the seal or confirm compatibility of the whole pump. Selection, checking and application remain explicit actions. See [[Reference tables|Reference-tables]], [[Coordinate maps|Coordinate-maps]] and [[Compatibility matrices|Compatibility-matrices]].

## Boundaries

Interlink determines and explains the structure. It does not replace:

- capacity scheduling;
- inventory fulfillment and netting of available stock;
- shop-floor dispatching;
- recording actual completion of operations;
- commercial order portfolio management.

These functions use Interlink's exact result through the host PLM system, ERP or MES.

## Open questions

- Which messages need enterprise-defined names and severity levels?
- Where is the boundary between automatic selection and a mandatory specialist decision?
- Can the quantity of one line be split across different alternatives and routes?
- Which manufacturing data is mandatory for a result to be considered complete?
- How is partial regeneration handled after one branch changes?
- Which rules are corporate rules, and which belong to the common product requirements?

## Acceptance criteria

1. An order can be prepared with several top-level products and different configurations.
2. Branches excluded by conditions do not participate in subsequent selection.
3. An alternative or replacement is selected separately from the product revision.
4. Repeated use of the same subassembly is resolved independently for each path.
5. An ambiguous result is not published without an explicit policy or decision.
6. The user receives a business explanation for every error and replacement.
7. The exact result can be reproduced after the source data changes.
8. A working production order retains permitted alternatives and warnings, but is not issued as a ready, unambiguous task.
9. Participants' exact content and the combined requirements of all selected replacements are checked; a failure does not trigger silent revision substitution.

## Implementation status

The preparation sequence and its product guarantees describe the target state. The architecture already defines explicit contexts, applicability, revision preferences and position addresses. Full execution of applicability and revision selection rules, multilevel expansion, the configurator, alternatives, manufacturing data and order publication are not yet a complete user workflow and belong to later stages.

## Related documents

- [[Structure preparation in Interlink|Versions-and-composition]]
- [[Revision selection scenario guide|Version-selection-guide]]
- [[Routes, norms and fulfillment|Order-routes-and-norms]]
- [[Approved replacements|Allowed-replacements]]
