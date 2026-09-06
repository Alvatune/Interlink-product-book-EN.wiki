# Configurable rules: shared and personal, with common execution semantics

## Why enterprise rules are needed

The standard “Main”, “Latest” and “Authorized for production” modes do not cover all real work. A manufacturing engineer selects documentation for a particular site, a designer for a project, and a service engineer for a repair program. Each may have their own permitted parameters and criteria.

Interlink must support system, shared and personal rules: not just a few built-in options, but the managed creation of named rules. A personal rule is not necessarily limited to remembering form values: it may have its own criteria within the boundaries established by the enterprise.

## How the rule catalog evolves

The rule catalog must be able to evolve independently of a complete model release when only permitted parameters and expressions change. New domain operations or changes to the language itself require separate, controlled platform development.

The new target model distinguishes:

- permitted concepts, parameters and types of conditions, defined by the model;
- a specific named rule with criteria and values, held as managed data with editions;
- permission to apply a rule in a particular operation, configured by the application product.

If a methods specialist changes a criterion using already permitted condition types, the entire model does not necessarily need to be released again. If a new kind of domain condition is needed that the model does not yet recognize, the model must be extended. Rules nevertheless do not become arbitrary programs and cannot bypass permissions or mandatory prohibitions.

## What questions a rule answers

A rule must explicitly define the engineering revision scope, eligibility conditions, the order for choosing among eligible revisions and permissible behavior when no result is found. How the selected revision's content is read is set consistently with the operation's purpose, rather than guessed from the rule name.

For example:

> “Documentation for production preparation: within the production program of the selected site, take the latest engineering revision to have passed manufacturing engineering review; read published content.”

Scope matters: a new experimental branch must not enter a production structure merely because it was created later.

## How a rule will be created and applied

A methods specialist selects permitted conditions and specifies a name, purpose and owner. The system checks parameter completeness and consistency, then allows the rule to be tested against reference structures.

Each accepted edition is retained separately. An operation uses a specific edition and actual parameter values. Editing a personal rule in another window does not replace an already prepared resolution or an approved exact result.

```mermaid
flowchart TD
    A["Select permitted conditions and revision scope"] --> B["Prepare a rule edition"]
    B --> C["Test against reference structures"]
    C --> D{"Is the result accepted?"}
    D -->|No| B
    D -->|Yes| E["Release the edition and authorize its use"]
    E --> F["Run with explicit parameters"]
    F --> G["Retain selected data and the explanation"]
```

The diagram describes the target process of the application product. Having this contract does not mean that a visual rule editor is ready.

## The key distinction: search conditions and result filters

A condition belonging to the candidate eligibility rule is applied before the winner is selected. A late display filter checks the already selected result and must not silently bring back an older revision.

If “Latest production revision” selected motor revision 06 with IP55, an IP54 display filter may hide the row. It does not make revision 05 the winner. For “latest production revision with IP54”, the protection rating must be part of the rule from the outset.

This distinction is especially important for compatibility and safety. Failure of the final structure check does not start a hidden search through older revisions for the first convenient combination.

```mermaid
flowchart TD
    A["Rule edition and actual parameters"] --> B["Determine the eligible revision scope"]
    B --> C["Select the winner in the declared order"]
    C --> D["Read the selected revision's content"]
    D --> E["Apply the late result filter"]
    E --> F["Show the selection or explain why the row is absent"]
```

Unlike the rule-release diagram, this diagram shows a single application of a rule. The arrows do not return from the display filter to a search for an older revision. Access and mandatory eligibility checks remain in force throughout.

## Example 1. A bearing for production and preparation structures

A gearbox bearing has the following revisions:

| Revision | Maturity and scope |
|---|---|
| 01 | Approved for series production |
| 02 | Under approval in the modernization project |
| 03 | Experimental development in another project |

The production rule selects 01. The modernization production-preparation rule permits revisions under approval in its own project and selects 02. Revision 03 does not enter the result merely because of its higher number: it lies outside the required scope.

The manufacturing engineer sees the reason: “Revision 02 is eligible for production preparation in the modernization project; this profile does not authorize a production issue.” If a reproducible calculation is required, the exact content used is retained as well.

## Example 2. An electric motor for two sites

The “North” and “East” sites use different lists of qualified suppliers. Revisions of the motor description contain different approved sets of supply documentation.

A shared rule receives the site parameter and selects an eligible revision within that site's scope. A manufacturing engineer can save a personal variant with the “East” site and additional permitted criteria, such as the presence of a particular certificate.

This is a separate edition of a personal rule, not a hidden change to the shared rule. An overnight calculation receives the rule and its values explicitly. If the site is unspecified, the system does not use the department of the last user to sign in as the answer.

## Example 3. A hydraulic cylinder for a cold climate

A mining excavator project's rule requires an approved hydraulic cylinder revision suitable for a cold climate and VMGZ hydraulic fluid. These conditions enter the rule before the newest revision is selected.

Among several eligible cold-resistant revisions, the winner is selected according to the established order within that scope. If two branches are incomparable and no order is defined, the system reports a rule conflict. The time a row was written or arbitrary name sorting does not become a hidden criterion.

After content selection, compatibility of the entire hydraulic drive is also checked. The cylinder meeting the climate requirement does not prove the acceptability of its combination with the pump, seals and fluid.

## Example 4. Tooling for a future robotic cell

A standard manufacturing process has tooling for an ordinary machine tool, a machining center and a future robotic cell. A methods specialist creates a cell-simulation rule permitting revisions that have been verified but not yet introduced into production.

The analysis department receives a structure for simulation with an explicit purpose limitation. A shift assignment uses another rule, permitting only tooling officially introduced into production. A user cannot turn an exploratory result into a production result simply by changing the report title.

If the rule criteria change after the simulation has been approved, the previous approval remains evidence for the earlier edition. A new application is checked separately.

## Common execution rather than a separate mechanism for every rule

Shared, personal and built-in rules use one contract: the same meaning of engineering revision, content, access, no result and explanation. They differ in their data and permitted conditions, not in independent hidden algorithms.

A rule does not remove a revision pin or override active sources placed above it in the selected order. The order of interaction with effectivity, context and persistent revision preferences also has an explicit edition.

## How to change a rule without losing history

The author prepares a new edition and compares its results with the old one. Changed positions, new failures and fallback results must be visible before activation.

A new live resolution may use the new edition once its use is authorized. An old snapshot is not recalculated. The mere appearance of a new, unused edition does not automatically invalidate an earlier exact approval; conditions of use and current mandatory prohibitions are checked separately.

## Questions and acceptance criteria

The enterprise needs to define the rights to create personal criteria, approval of shared rules, available parameters, edition retention periods and the operations in which fallback is permitted.

Acceptance:

1. Shared and personal rules are retained as distinguishable editions.
2. Changing a permitted criterion does not require an artificial change to the entire domain model.
3. A new, unsupported condition type is not executed arbitrarily.
4. Two windows and background calculations use their own explicit rules and parameters.
5. A late filter does not bring back an older revision.
6. Editing a rule does not replace an already prepared exact decision.
7. A rule does not bypass access, revision pins or mandatory compatibility.
8. No result and fallback have different explanations.

## Implementation status

The catalog of shared and personal rules, their editions and common execution are part of the target workflow. The complete editor, approval procedures, impact analysis and tests against an agreed rule set remain to be implemented.

## Related documents

- [[Rule lifecycle|Selection-rule-lifecycle]]
- [[Latest eligible revision|Selection-latest-version]]
- [[Fallback and no eligible result|Selection-no-match]]
- [[Selection contexts|Selection-contexts]]
