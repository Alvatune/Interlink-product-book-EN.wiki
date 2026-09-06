# Effectivity: which revision applies to this product

## User need

A new revision does not have to replace the old one across all products at once. A change may take effect from a particular serial number, for a specific root product, lot or period. “The latest revision” and “the revision for gearbox number 145” therefore answer different questions.

Effectivity connects an engineering decision to the domain conditions governing its use. In Interlink, these conditions must be explicit and verifiable, and their application must be explainable.

## What carries over from an existing system

Selection must account for the root product, series or serial numbers, dates and the cancellation of effectivity. The ranges themselves matter, as do checks for overlaps, gaps and the boundaries at which a change notice takes effect.

Interlink aims to deliver the required user outcomes. No single proposed order can be declared universal for every combination of conditions. Each profile's rules must be defined and checked against representative acceptance examples.

## What domain coordinates mean

Here, coordinates are not geometric positions in space. They are named input conditions: “root product: AN-160 pump unit”, “serial number: 220”, “manufacturing date: 1 April”.

Each coordinate has a domain meaning. A delivery date does not automatically become the date used for effectivity. A series number, a physical instance's serial number and a range of order numbers must not be confused either.

If an order covers numbers 195–205 and a change takes effect from 201, a single value of “200” is insufficient for the entire order. The system must divide the scope into the corresponding groups or require another explicitly agreed representation of the result.

## How effectivity will work

The change owner defines the ranges and the basis for their application. The system shows adjacent rules and checks boundaries and possible contradictions. Resolution uses the actual conditions of the product or order and a specific rule edition.

The check result must distinguish four situations:

- no conditions are defined for this scope;
- a specific engineering revision has been selected;
- use is explicitly excluded;
- the data or combination of rules is ambiguous.

This matters: an explicit prohibition must not be treated as a missing setting and then bypassed by selecting the latest revision.

```mermaid
flowchart TD
    A["Obtain explicit product or order conditions"] --> B["Check effectivity under the selected profile"]
    B --> C{"What is the result?"}
    C -->|Revision determined| D["Select the engineering revision and its permitted content"]
    C -->|No restrictions defined| E["Continue selection in the declared order"]
    C -->|Explicit exclusion| F["Show the prohibition for this scope"]
    C -->|Ambiguity| G["Require clarification of the rules"]
```

The diagram does not authorize fallback after every negative result. Whether selection may continue depends on the meaning of the result and the purpose of the operation.

If a scenario being migrated allows a revision to be displayed outside its exact effectivity, this must be a separate, explicitly configured mode that preserves that scenario's behavior. The result retains a mismatch flag; ordinary production publication is blocked until a permissible domain exception has been recorded separately. Such a view does not turn a prohibition into a missing rule or authorize the bypass of restrictions that cannot be waived.

## Why the profile determines the order

The production selection profile provides an order in which effectivity is checked before the selection context and an active persistent revision preference. Engineering exploration may use another explicitly named mode: for example, showing the working context assignment first to assess a future change.

Both modes must be visible to the user. The simple claim that “a package participant always sees the working revision before effectivity is considered” would be incorrect.

Series taking precedence over date must be explicitly established in the corresponding profile. That alone does not settle every overlap: for example, a date-based entry for a particular root product may coincide with a general series-based entry. Such combinations require a complete, agreed decision table. Until a particular case is defined, the system reports ambiguity or an unsupported mode, rather than choosing an arbitrary order.

## Example 1. A bearing changeover boundary

The RC-250 gearbox uses the following rules:

| Bearing engineering revision | Gearbox serial numbers |
|---|---|
| 01 | 001–100 |
| 02 | 101–200 |
| 03 | From 201 onward |

An order for number 100 selects 01; an order for 101 selects 02. The boundaries in this example are inclusive, and this rule is defined explicitly.

If revision 02 is mistakenly assigned the range 090–150, it overlaps with 01. For this scope, which requires an unambiguous choice, publication of the contradictory conditions must stop. Selecting the newer revision does not correct the data.

An order for numbers 195–205 contains two scopes: 195–200 with revision 02 and 201–205 with 03. It must not receive one arbitrarily selected revision for the whole lot.

## Example 2. A seal selected by manufacturing date

Early hydraulic cylinders were not tracked by serial number. The old seal material is permitted up to and including 31 March; the new material applies from 1 April.

When preparing a repair decision, the specialist specifies the cylinder's manufacturing date. The date of today's service request does not replace it. If the manufacturing date is unknown, the system shows that input data is missing.

When a serial number with a separate changeover rule becomes available later, the agreed combination of axes is used. The explanation shows which date and number participated and why a particular condition matched.

## Example 3. A coupling for two root products

The MU-125 coupling is used in a conveyor drive and a pump unit. Revision 03 takes effect on the conveyor from number 050, but only from 180 on the pump unit, following testing.

For number 100, the conveyor receives 03 and the pump unit receives 02. The number 100 alone is insufficient: the root product is required.

If a general “for any product” entry is also introduced, the enterprise must define how it interacts with specific entries. The system must not silently assume that every specific entry overrides a general one regardless of the axis, date or prohibition: the approved decision table is checked.

## Example 4. A change notice and a future working structure

A change notice changes the impeller, bushing and assembly drawing of a pump unit from series 220. Designers prepare the materials in workspaces and check the future combination.

In working mode, the context may show the new revisions before their effectivity begins. The production selection profile for an order for series 210 continues to select the currently applicable design.

Before joint publication, the system checks that all planned changes agree on the changeover scope. If the bushing mistakenly takes effect from 210, the system shows a domain conflict. Matching the change notice name alone is insufficient.

## Effectivity does not replace compatibility or precision

After engineering revisions are selected, their content must be read and compatibility checked: for example, the shaft diameter and coupling fit. A correct changeover range does not itself prove that the actual selected data is compatible.

A revision pin may retain a revision different from the one proposed by effectivity. The system does not rewrite the pin, but the operation check may prohibit a new release. An exact state or an old snapshot is read as retained evidence, without selecting again under today's ranges.

## What a useful explanation looks like

The user must see the root product, the value of every significant coordinate, the condition applied, the selected engineering revision and its content. Errors distinguish an overlap, missing information, an explicit exclusion and the absence of configured restrictions.

A gap in a range does not always mean the same thing: it may be an intentional prohibition or missing data. The rules for the scope determine its meaning; the software does not guess.

## Questions and acceptance

The enterprise specialist needs to agree on the meaning of “series”, range boundaries, cancellation within part of a scope, intentional gaps and combinations of specific and general entries. Disputed combinations should become acceptance tests.

Acceptance:

1. Boundaries 100/101 and 200/201 produce the expected revisions.
2. An order crossing a changeover boundary does not receive an arbitrary single result.
3. An explicit prohibition is not bypassed by a general or fallback rule.
4. An unknown date is not replaced with the delivery date.
5. The two modes of precedence between context and effectivity are distinguishable and reproducible.
6. An undefined overlap between specific and general conditions is diagnosed.
7. An old order snapshot does not change after effectivity is corrected.

## Implementation status

This page describes the accepted target approach. Complete range checks, profiles preserving source-system behavior, the user interface and automatic order splitting require implementation and testing. Unconfirmed rule combinations remain open until checked against acceptance data.

## Related documents

- [[Selection contexts|Selection-contexts]]
- [[Persistent revision preferences|Selection-soft-concretion]]
- [[Position inclusion conditions|Selection-position-presence]]
- [[Exact order structure|Selection-order-snapshot]]
