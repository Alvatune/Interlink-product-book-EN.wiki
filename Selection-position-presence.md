# Position inclusion conditions and the product configurator

> This page describes the target mechanism. Full coverage of configurator scenarios and the new compatibility checks must be demonstrated through implementation and acceptance examples.

## Why this scenario relates to revision selection

Building a structure involves more than selecting revisions of parts and assemblies. For a configurable product, the first step is to determine which positions belong in a particular variant at all.

For example, a machine's complete structure may contain a chip conveyor, different types of protective guard, through-spindle coolant equipment and several drive variants. Only some of these positions will belong in the order for a particular machine.

To the user, these actions take place while expanding one tree, but they answer different questions:

1. **Is this position needed in the selected variant?**
2. **If so, which engineering revision of the object and which content of that revision should be used?**
3. **Can the selected objects work together in these particular states?**

Interlink must preserve the configurator's user capabilities and explicitly separates these decisions. A **position inclusion condition** determines whether a structure row is needed. Revision selection determines the engineering design and content to use. A compatibility check confirms that the entire selected set is admissible; successful selection of each part separately cannot replace it.

## Required scenario outcomes

Interlink must support the following capabilities:

- describing the complete, or 150-percent, product structure;
- options and permitted values;
- default values;
- incompatible combinations;
- values automatically derived from choices already made;
- inclusion conditions for individual positions;
- passing parameters into nested assemblies;
- obtaining a specific, or 100-percent, order structure;
- explaining why a position was included in or excluded from the structure.

A position excluded by a condition must not look like a position for which no revision could be selected. In the first case, the variant does not need the row; in the second, the structure remains incomplete. The interface and subsequent operations must distinguish these outcomes.

## Overall sequence

```mermaid
flowchart TD
    A["Complete product structure"] --> B["Obtain configuration parameters"]
    B --> C["Fill in permitted defaults"]
    C --> D{"Are parameters defined and consistent with the rules?"}
    D -->|No| X["Show why the structure is not ready"]
    D -->|Yes| E{"Is the position inclusion condition met?"}
    E -->|No| F["Exclude the position and record the reason"]
    E -->|Yes| G["Determine objects and selected replacement sets"]
    G --> H["Select revisions and their content"]
    H --> K{"Is compatibility of the whole set confirmed?"}
    K -->|No or not proven| X
    K -->|Yes| I["Obtain a verified specific structure"]
```

First, the parameter set for the particular variant is formed. The inclusion condition is then checked for each position. An excluded position requires no revision selection and is not returned to the structure by a fallback rule. Objects are determined for included positions, including explicitly selected alternatives and complete replacement sets. Engineering revisions and their content are then selected, after which constraints that depend on the resulting states are checked.

The diagram shows the main decision order, not a prohibition on reading revisions during preparation. If a replacement authorization belongs to a particular revision of the original pump, that revision must first be determined and its authorization read. A more convenient alternatives list cannot be taken from a neighboring revision. Once an alternative has been explicitly selected, the ordinary mechanism selects a revision of the new object.

**Neither a successful calculation nor filling in parameters publishes data automatically.** The planner can save a working variant and return to it. An official handover requires separate publication of the necessary content, verification of all mandatory authorizations and an exact handover structure.

## Example 1. A lathe with additional equipment

The complete structure of lathe `ST-500` contains these positions:

| Position | Inclusion condition |
|---|---|
| Bed and headstock | Always included |
| Enclosed protective guard | “Full protection” variant |
| Chip conveyor | Automatic chip removal selected |
| Through-spindle coolant tank and pump | Internal cooling selected |
| Oil cooler | Internal cooling and extended operating duty |
| Manual chip tray | Automatic removal not selected |

The customer chooses full protection, an automatic conveyor and internal cooling. The system includes the guard, conveyor, tank, pump and, for extended duty, the oil cooler. The manual tray is excluded.

A revision and its content are then selected for each included position. For example, the pump has an effectivity rule based on the agreed design introduction date. The order's planned delivery date is not automatically substituted for it. The guard revision may be hard-bound by the order; an exact handover additionally pins a particular published state of that revision.

If the manual tray is not shown, that is a normal configuration result. “No eligible tray revision found” would be incorrect because the tray is not needed at all.

## Example 2. A pump unit for a cold climate

The complete pump-unit structure includes:

- ordinary seals;
- cold-resistant seals;
- control cabinet heating;
- a weather canopy;
- a drain with a heated tube;
- standard and low-temperature lubricants.

The order parameters are climate classification KhL1, outdoor installation and a minimum temperature of −50 °C.

These values imply that:

- ordinary seals are excluded;
- cold-resistant seals are included;
- cabinet heating is included;
- the canopy is included;
- the heated drain is included;
- standard lubricant is excluded;
- low-temperature lubricant is included.

The system then selects revisions of the included objects. If the cold-resistant seal has no approved revision, that is a separate revision-selection problem. The position is needed, but the structure cannot yet be determined in full.

## Example 3. A gearbox with different mounting orientations

The same gearbox is manufactured with horizontal and vertical shaft arrangements. Mounting orientation affects the oil bath, breather location, level plug and lubricant volume.

The horizontal variant includes a side level plug and the standard oil volume. The vertical variant includes an upper breather, an additional lubrication tube for the upper bearing and an increased oil volume.

The “Gearbox breather” object may be the same, but its revision is selected separately by engineering maturity or effectivity. The inclusion condition answers whether the breather is needed at this position; the revision rule answers which documentation to use for it.

If a new vertical variant with forced lubrication appears in the future, position inclusion conditions change. Historical orders are not recalculated: their exact structures retain the previously selected parts and revisions.

## Example 4. A nested machine-drive configuration

A machine contains a purchased drive module. The top level specifies a 400 V supply and an IP55 protection requirement. The drive module contains an electric motor, variable-frequency drive, fan and braking resistor.

Voltage and protection rating must be passed into the nested assembly. The module also defines its braking mode. Intensive braking includes the braking resistor; ordinary braking does not need it.

Parameter scope must be bounded. A fan setting inside the drive module must not accidentally change the fan in a neighboring control cabinet. Interlink therefore treats parameters as the environment of a particular product branch, rather than one common set for the whole screen.

When viewing the reason, the user should see the chain:

> The braking resistor is included because intensive braking was selected for the drive module. The 400 V supply was passed from the machine parameters. Resistor revision 02, approved for this variable-frequency drive, was selected.

## Example 5. An incompatible option combination

The customer chooses both a compact guard and a 120-tool magazine for a machining center. These variants are incompatible in the layout.

The system must not arbitrarily disable one variant and continue calculating. It reports the conflict before revision selection:

> The configuration is not determined. The 120-tool magazine cannot be installed with the compact guard. Choose a standard guard or a smaller-capacity magazine.

Until the conflict is resolved, a valid complete structure cannot be obtained. The system can help analyze the disputed variants, but does not present that analysis as a ready configuration.

## Example 6. Suitable parts do not yet make a compatible drive

A controller, variable-frequency drive and electric motor are selected for a feed drive. Each object meets the power and voltage requirements. However, the controller's published state uses a new communication protocol edition, while the selected drive firmware state supports only the old one.

A check of the options “400 V, required power, required mounting method” would pass. The incompatibility emerges only after exact content is selected. The user sees which states were selected, which mandatory requirement is violated and which change should be considered.

Interlink must not silently use an older controller state or another drive revision. That would alter the decision and might violate a hard binding. The designer explicitly chooses another configuration or arranges a firmware update, then reruns the check.

There is also a more complex case: the drive and braking module are each compatible with the power supply separately, but their combined load in intensive operation exceeds its capacity. Several permitted pairs do not prove compatibility of the trio. The whole set must be checked against every mandatory constraint, rather than merely finding an authorizing cell for each pair.

```mermaid
flowchart TD
    A["Controller, drive and power-supply states selected"] --> B["Check protocols, power and combined operating mode"]
    B --> C{"Is the whole set admissible?"}
    C -->|Yes| D["Retain an explainable check result"]
    C -->|No| E["Show the violation without a hidden revision substitution"]
    C -->|Insufficient information| F["Request data and do not confirm compatibility"]
```

A positive result in this diagram applies to particular states and conditions. It is not permanent permission to use any future firmware for the same objects.

## Different reasons why a finished result is unavailable

| Result | Business meaning | Example |
|---|---|---|
| Position excluded | It is not required in the selected variant | Heating is not needed for a temperate climate |
| No eligible revision found | The position is needed, but no revision is suitable | A cold-resistant seal is required but is not yet approved |
| Incompatible configuration | The selected combination violates a mandatory constraint | A compact guard is incompatible with a large magazine |
| Insufficient information | The required inclusion or admissibility decision cannot be confirmed | Operating temperature is missing, or protocol compatibility data is unavailable |
| Rule not yet supported | The execution mechanism cannot perform the required check | The necessary domain module for a new type of calculation is not yet connected |
| Conflicting bases | The applicable rules or data cannot be determined unambiguously | Two mutually exclusive editions of conditions are supplied without deciding which to use |

These states need different interface messages and different remedies. An excluded position requires no action. A missing revision requires work on the object or rule. Incompatibility requires reconsidering the selected combination; insufficient knowledge requires obtaining information, not declaring the product impossible. An unsupported mandatory rule cannot be skipped to produce a successful output.

If the user has not yet filled in every parameter, a message saying “this partial choice can be completed” is admissible only when a full valid completion satisfying all jointly applicable constraints has been confirmed. “No conflicts found so far” is a weaker intermediate result and must be shown as such.

## Defaults and explicit choices

A default is convenient, but must not hide a missing important decision. For example, a cover color can be filled in automatically as standard gray. A production order's climate variant or supply voltage usually requires explicit confirmation.

Interlink must distinguish between:

- the user explicitly selected the value;
- the value came from a higher-level order;
- the value was derived from another parameter;
- a permitted default was applied;
- a required value is missing.

The position inclusion reason must include the origin of the values. This helps investigate complex cases and prevents an unnoticed default from becoming a production decision.

## Simple and extended parameter scopes

In a simple, explicitly selected mode, one parameter set may apply to the whole product tree. This is suitable, for example, for a pump station's common climate variant. This limited mode does not replace required scenarios for passing parameters into nested assemblies: they cannot silently be calculated as a flat set of values.

Complex products require extended behavior: a nested assembly receives some parameters from above, adds its own and sometimes overrides a value locally. Such an override applies only within that branch.

In product terms, this means:

- a parameter with the same name does not necessarily have the same value in every branch;
- the system retains the path by which a value reached the position;
- one assembly's local decision does not leak into a neighboring assembly;
- a reused assembly can receive different valid configurations in two places within one product.

## Requirements and decisions

| Aspect | User need | Interlink decision |
|---|---|---|
| Complete and specific structure | The configurator forms a 100-percent structure from a 150-percent structure | The capability is preserved with the same meaning |
| Place in the overall sequence | The configurator participates in building the structure | Position presence, object choice, revision selection and final compatibility have separate, explainable results |
| Reason for a missing row | Behavior is checked against scenarios from the particular deployment | Exclusion, missing revision, incompatibility and insufficient information are distinguished |
| Parameter passing | Value propagation is supported | Each value's origin and scope are explicit |
| Repeatability of the result | Depended on correct context configuration | The inputs of a particular calculation are retained with its result |

## Open product questions

- Which option types should be included in the first version of the Interlink configurator?
- Which values may be filled in by default, and which require explicit confirmation?
- Which parameter-propagation rules are actually used in nested assemblies?
- How should one assembly reused in different branches with different parameters be handled?
- Must the reasons for excluding every position be retained in the production evidence record, or are the selected structure and input parameters sufficient?
- How can a conflict between several rules be shown without an overloaded technical explanation?

## Acceptance criteria

1. A specific structure is obtained from the complete structure for a given parameter set.
2. An excluded position does not produce a missing-revision error.
3. An included position without an eligible revision makes the structure incomplete.
4. Incompatibility of parameters and selected content is detected before official handover; successful selection of individual revisions does not replace checking the set.
5. The user sees why a position is included or excluded and where the relevant parameters came from.
6. A local value in a nested assembly does not change a neighboring branch.
7. After the exact handover structure is published, later changes to configuration rules do not alter the retained result.
8. Insufficient information or an unsupported mandatory rule is not presented as an excluded position, proven incompatibility or a confirmed configuration.

## Implementation status

The separation of position inclusion conditions, revision selection and compatibility is established in Interlink's target architecture. A development path has also been defined for tabular rules and constraints involving several jointly selected participants. This is not a claim that a finished configurator exists: execution, the interface, nested parameter passing and scenario completeness still require implementation and acceptance. Extended checks do not remove the requirement to cover the mandatory scenarios.

## Related documents

- [[Effectivity by root product, series and date|Selection-effectivity]]
- [[Approved set replacements|Selection-group-substitution]]
- [[The exact structure of a production order|Selection-order-snapshot]]
