# When no eligible revision is found: fallback, refusal and uncertainty

## Why a missing result needs an explanation

A required position may have no eligible revision: a document is not yet approved, an effectivity range has a gap, or no revision meets the order conditions. Being able to show a revision that “does not quite fit” can be useful for investigation, but it must not conceal an unresolved production problem.

Interlink retains this useful mode as **explicitly authorized fallback selection**. It separately retains the outcome “no eligible revision found”. Neither outcome may be used as a catch-all name for every error.

## What is distinguished

| Situation | Meaning for the user |
|---|---|
| The position is not required in the selected configuration | A normal exclusion of the position |
| No eligible revision found | The position is required, but known candidates do not satisfy the rule |
| Fallback applied | Another rule authorized in advance provided a conditional result |
| The selected data is incompatible | Revisions were found, but their combination violates domain constraints |
| A selection conflict exists | Two mandatory assignments or source decisions contradict each other |
| Information is insufficient or the mode is unsupported | The system cannot yet prove the required result |
| Access denied or technical failure | Execution did not succeed; this is not evidence that no eligible revision exists |

An empty query result must not be treated as permission for a replacement or proof of incompatibility. The explanation must retain the meaning of the outcome without disclosing information the user cannot access.

## How fallback works

Fallback is part of an approved operation profile. For example, preliminary analysis may permit showing the latest revision under approval when no released revision exists. This relaxation may be prohibited for a production issue.

```mermaid
flowchart TD
    A["Primary rule completed the permitted search"] --> B{"Revision found?"}
    B -->|Yes| C["Show the selected revision"]
    B -->|No| D{"Is fallback permitted for this outcome?"}
    D -->|No| E["Retain the position as unresolved"]
    D -->|Yes| F["Run the separate fallback rule"]
    F --> G{"Did fallback produce a result?"}
    G -->|Yes| H["Show it with the reason and restrictions"]
    G -->|No| E
```

The diagram starts only after a search has completed correctly. An access error, uncertainty, a conflict or an explicit effectivity exclusion does not become an invitation to relax requirements.

For a validated scenario, a special view of a result that does not meet effectivity may be explicitly configured. This is not hidden fallback: the reason for the mismatch is retained, and production release requires a separate permissible decision. There is no universal rule to “show something anyway after any refusal”.

In strict exact-state mode, a missing exact reference ends verification immediately. A working context, effectivity and fallback do not retrospectively make an inexact position exact.

## Example 1. A housing is not yet approved

Gearbox housing revision 04 was previously used in series production but was removed from the eligible scope following a defect. Revision 05 has reinforced ribs and is undergoing approval.

The production selection profile finds no eligible revision and stops the issue. An engineering profile may, if authorized in advance, show 05 for assessment with the explanation:

> No eligible released revision exists. Revision 05, which is under approval, is shown for preliminary analysis. This result is not a basis for a production issue.

The same data may permit different actions depending on the purpose. Having the right to view revision 05 does not by itself make it suitable for production.

## Example 2. A seal cannot withstand the required temperature

An order requires operation at −55 °C. One seal family has approved revisions rated down to −40 °C and −50 °C. Neither meets the requirement.

A preliminary cost estimate permits showing the closest available option, rated down to −50 °C. This is **less cold-resistant than required**, not “a more cold-resistant suitable alternative”. The calculation records the five-degree shortfall and the need for new development or qualification.

Engineering approval does not permit this fallback. The retained assessment report is useful for discussion but does not eliminate the mismatch.

## Example 3. A pump replaced by a set with an adapter plate

The service department is repairing an old machine. The original lubrication pump is no longer supplied. A modern pump requires an adapter plate and different fasteners.

This is not fallback selection of a revision of the same pump. The object and the composition of the installed set change. The system must separately show the approved replacement, its scope and its complete set of participants. The engineer makes an explicit decision, after which ordinary selection chooses revisions for all new targets.

If replacement authorization depends on the revision of the original pump, that particular source revision is established first and its applicable authorization read. Authorization cannot be borrowed from another revision of the same object.

The machine's historical structure does not change because of a proposal. The authorized set, the recorded repair decision and actual installation remain separate events.

## Example 4. A problem deep inside a pumping station

When an order is being prepared, the root assembly and major subassemblies have been determined. At the fourth level, a cable gland has no revision with the required protection rating and climate suitability.

In an exploratory view, the system retains the path to the position, shows the other available branches and marks the structure as incomplete. It does not delete the inconvenient row.

An exact, unambiguous production result is not published until the required position is resolved. A planning order with alternatives may, under its own explicit process, retain unresolved alternatives and warnings. It is not presented as a completed production handover.

Publication of the change itself and publication of the complete structure are also different: a package may release the missing revision so that the problem can subsequently be resolved when forming the structure. Blocking conditions are determined by the operation's purpose, not by a single universal flag.

## Example 5. Revisions are found, but the combination does not work

The controller, drive and firmware each have individually eligible revisions. However, the selected exact content does not support the required shared protocol.

The result is an incompatible combination, not “drive revision not found”. The system does not silently return to older firmware, especially when a revision pin or an exact-state pin is specified.

A permitted search for an alternative set within a declared scope may be started separately. That search must show the proposed changes and the full basis for compatibility. If domain data is insufficient or a previously declared limit on checking alternatives has been exhausted, compatibility remains unproven. This is neither a proven prohibition nor the absence of a revision for one position.

A technical timeout or cancellation is a different outcome: execution was interrupted. Neither may be presented as the domain conclusion “compatibility unknown”, concealing an execution problem. The user must understand whether to add information, expand the permitted search or retry the operation.

## When a manual exception is permitted

A responsible person's decision for a particular order does not become a general fallback rule. It has a scope, justification, approvers and exact data.

The authority to grant an exception must already exist. Some safety requirements and regulatory restrictions cannot be waived. Not everything can be permitted simply by calling an action a “manual decision”.

## What the explanation retains

The user needs the original requirement, the reason it was not met, the fallback applied, the selected engineering revision and content, and the permitted next actions.

For a multilevel structure, the warning must also be visible at the top level. A hundred repeated problems may be grouped, but they must not disappear from the overall assessment.

If the result is used as an assumption in a calculation, the exact basis and warning are retained. Saving the document later does not turn a conditional choice into a fully admissible one.

## Acceptance criteria

Gather real cases of revisions that “do not quite fit”: where they are useful, which measures of closeness apply and which operations are prohibited until the problem is resolved. Separately check whether the same term was used for alternatives and set replacements.

Acceptance:

1. Fallback applies only for a prescribed outcome and purpose.
2. Access denial, failure and uncertainty are not disguised as a missing revision.
3. A position without a result retains its path and domain explanation.
4. Strict exact-state mode is not supplemented by weaker rules.
5. Replacing an object or set is not hidden within fallback revision selection.
6. Incompatibility of selected states does not cause an undisclosed return to older states.
7. A production result is not declared complete while a required position is unresolved.
8. A planning order with alternatives is clearly distinguished from a completed handover.

## Implementation status

Distinct outcomes, explanations, fallback restrictions and separate replacement management are part of the target workflow. The complete execution mechanism and user interfaces still require implementation; specific fallback rules are agreed with the enterprise and verified through testing.

## Related documents

- [[Configurable rules|Selection-custom-rule]]
- [[Global alternatives|Selection-global-analog]]
- [[Set replacements|Selection-group-substitution]]
- [[Exact bindings|Selection-exact-fixation]]
- [[Production order structure|Selection-order-snapshot]]
