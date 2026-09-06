# Latest eligible revision: recency within a declared scope

## Why the highest number is not enough

Users often need the newest engineering design. The latest-revision rule serves this purpose. In a simple sequence of “01, 02, 03”, the result seems obvious. But a production line, an experimental modification and a restoration of an old variant for repair may be developing alongside one another. The most recently created revision is not necessarily suitable for all these tasks.

In Interlink, the rule must answer two separate questions: **which engineering revisions to search for the latest one** and **which content of the selected revision to read**. Neither question replaces the other.

## What meaning carries over from an existing system

The convenient mode that selects one newest eligible engineering revision of an object is retained. Revision pins, effectivity, contexts and persistent revision preferences participate according to an explicitly selected order. Requirements validation must confirm this order for the particular installation, rather than merely matching the rule's name.

The new approach does not assume a single linear chain: a separate development branch may be created from a historical revision. The search scope is therefore a required part of the rule. It may be a production family, a modernization project or another declared set of candidates.

## How selection will run

The user selects a purpose, such as “Current production structure”. The profile determines the eligible revision scope, maturity requirements and ordering. The system does not compare designations as ordinary strings or treat a later content publication within an old revision as a new engineering revision.

When overall selection reaches this rule, it chooses the winner within the declared scope. The selected engineering revision's content is then read: current published content, explicitly accessible working content or exact content, according to the operation's inputs.

```mermaid
flowchart TD
    A["Purpose and engineering revision scope specified"] --> B["Retain eligible candidates"]
    B --> C{"Is there an unambiguous winner?"}
    C -->|Yes| D["Select the engineering revision"]
    D --> E["Read its content in the specified mode"]
    C -->|No| F["Explain the lack of a result or the conflict"]
    E --> G["Check final conditions without silently returning to an older revision"]
```

Recency does not override safety and access requirements. Lack of authority must not be disguised as the absence of a revision, and the explanation must not disclose information about hidden objects.

## Example 1. A washer in an ordinary revision sequence

Revisions 01, 02 and 03 of a gearbox lock washer successively refine its material, hardness and protective coating. All belong to the production family; revision 03 is eligible for the operation.

The “Latest production revision” rule selects 03. If the position has a revision pin to engineering revision 02, the ordinary rule does not replace it. When reading current published content, the system takes the state of revision 02, not an arbitrary state of revision 03.

This preserves the required outcome while making clear where engineering revision selection ends and content selection begins.

## Example 2. A working correction is not a new engineering revision

Revision 07 of a pump housing has been released. A designer corrects a thread designation in a working copy of **the same revision 07**. Pressing “Save” does not change the published documentation or create revision 08.

An ordinary view continues to read revision 07's published content. An authorized participant with an explicitly selected working context can see the content of 07 being corrected. An authorized publication will create a new immutable state of the same engineering revision.

If the designer instead performs the separate “Create new engineering revision” action, revision 08 will appear. Until it has admissible published content, the production selection profile must not accidentally include it merely because of its new number.

## Example 3. An experimental branch and a production order

Production revision 06 and the experimental “Lightweight frame” revision were created from revision 05 of a machine housing. The experimental revision was registered later and already has published materials for calculations, but it is not approved for the series production program.

The production coordinator prepares a production order. The rule is limited to the production scope and selects 06. An analysis engineer opens the lightweight-frame project and receives the experimental revision under a different, explicit profile.

If the rule does not define how to order the two branches, the system does not guess from creation time. The rule must be clarified before it is used in an unambiguous structure.

## Example 4. A revoked revision and a display filter

Gear revision 06 has been excluded from ordinary use because of a heat-treatment error. If the profile permits searching the remaining production revisions, 05 may be the latest. A historical view continues to show 06 with its status; this is not permission for a new release.

Now consider another object: motor revision 05 has IP54 protection, while revision 06 has IP55. The general “Latest production revision” rule selects 06. An IP54 display filter added after selection hides the row but does not bring back 05.

If the user needs “the latest revision with IP54”, the IP54 requirement must be declared as part of the candidate eligibility rule itself. Filtering an already selected result and defining the search scope are different actions.

## How the rule differs from related mechanisms

| Mechanism | What it determines |
|---|---|
| Designated main revision | Which engineering revision the responsible person designated for this scope |
| Latest eligible revision | Which revision is newer within the declared candidate set |
| Latest released revision | Which eligible revision has reached the required maturity and is newer than the others |
| Working-content mode | Whether unfinished content of the already selected revision may be read |
| Exact state | Which immutable data must be read without a new selection |
| Structure snapshot | Which exact multilevel result has already been retained for a specific purpose |

## What the user will see

A useful explanation reads: “Revision 06 selected within the production scope; read the published state following the correction of 12 May. The experimental branch is outside this rule.” Details about excluded candidates are limited by access rights.

If the selected revision fails the final compatibility check, the system shows the domain problem. It does not silently try older states or other revisions until it finds a convenient answer.

## Validation with the enterprise

Agree on how recency is determined, the available branches and projects, and the treatment of revisions under approval and revoked revisions. Separately establish which user conditions form part of the rule and which merely filter the display.

Acceptance cases:

1. In a simple production sequence, the latest eligible revision is selected.
2. An experimental branch does not enter the production structure.
3. Saving a working copy does not change the published result.
4. A revision pin retains the selected engineering revision.
5. A late filter does not bring back a historical candidate.
6. Undefined ordering between branches is detected before release.
7. An old snapshot remains unchanged after new revisions and new states appear.

## Implementation status

This is the target behavior of extended selection. Complete execution, the user interface, explanations and rule tests remain to be implemented. A revision scope does not imply that a universal branch editor is ready.

## Related documents

- [[Designated main revision|Selection-main-version]]
- [[Revision content and iterations|Selection-iterations]]
- [[Engineering maturity|Selection-maturity]]
- [[Configurable rules|Selection-custom-rule]]
