# Designated main revision: what “base” means in the new model

## User task

An enterprise needs a revision to use for ordinary work even when newer experimental designs already exist. The designated main, or base, revision serves this purpose. It must not be confused with a source for copying, an approved document set or historical release evidence: changing the ordinary revision for new resolutions and rewriting a previously approved set are fundamentally different actions.

In Interlink's target model, the main revision is an explicit designation of an **object's engineering revision**. It is neither a choice of the newest content across all revisions nor a structure snapshot.

## First, distinguish a revision from its content

For example, “RC-250 gearbox housing, revision 02” is a stable engineering revision. It may acquire successive published states: before and after a surface-finish correction. Both belong to revision 02 but contain different data. Each published state is immutable. Unfinished edits are held separately in a workspace.

The designation “main: revision 02” answers only the first question: which engineering revision to use. The viewing inputs then determine whether to read its current published content, a permitted working copy or an exact state specified in advance. See [[Revisions and their states|Versions-and-composition]].

## Requirements covered by Interlink

The main-revision rule selects the designated revision, which is not necessarily the latest. The designation may change manually or as a declared effect of a lifecycle transition. Interlink must check authority, retain the designation history and explain its effect on selection.

For the ordinary designation, an object can have no more than one main engineering revision. The architecture also provides for named designations: for example, separate reference revisions for series production and a modernization program. These do not become several simultaneous “defaults”: the operation must explicitly name the designation it needs.

## How the user will work

The person responsible for the product opens the object, selects the “For series production” designation and proposes an engineering revision. The system shows which live views will begin selecting it instead of the previous revision, and checks authority and maturity requirements. Once the decision is accepted, the designation changes; revision content and published snapshots are not edited.

When forming a structure, the main-revision rule runs only when the selected order of resolution reaches it. A revision pin, effectivity, context or persistent revision preference may determine the result earlier. Their relative order is explicit: a workspace does not receive unconditional precedence over effectivity in every mode.

```mermaid
flowchart TD
    A["Selection has reached the main-revision rule"] --> B["Read the designation for the required scope"]
    B --> C{"Is a main revision designated?"}
    C -->|No| F["Show the missing designation and check permitted fallback"]
    C -->|Yes| D{"Is the revision accessible and permitted for use?"}
    D -->|Yes| E["Select the revision and read its content under the viewing inputs"]
    D -->|No| G["Show the refusal without invoking fallback"]
```

The diagram shows a portion of overall selection; it does not override stronger decisions. A missing designation does not mean “take the latest”. If fallback is provided for this operation, its result is flagged separately. An explicit prohibition on using the designated revision or an access denial is a different outcome: neither invokes fallback or is treated as a missing designation.

## Example 1. A production housing and an experimental upgrade

A gearbox housing has revisions 01, 02 and 03. Revision 01 has been withdrawn from use, 02 is in series production, and 03 has been prepared for an experimental lot with reinforced ribs.

The chief designer's department designates revision 02 as the main revision for series production. An ordinary live gearbox structure selects 02 even though 03 was created later. The experimental lot receives 03 through explicit project configuration or effectivity. Ten experimental gearboxes do not require changing the ordinary designation for every order.

If an authorized correction to a drawing note is later published within revision 02, a live view of its current content will show the correction. A test report pinned to the earlier exact state will remain unchanged. Designating an engineering revision does not itself pin a file.

## Example 2. A manufacturing process for two sites

A standard carburizing process has revision 05 for the main workshop and 06 for a contractor. The contractor uses different equipment and a different furnace loading procedure; selecting revision 06 must not change the main workshop's production routes.

The enterprise uses two explicitly named designation scopes. When preparing an assignment, the manufacturing engineer specifies the site; the operation profile selects the corresponding designation. If a required site is missing, the system asks for it instead of deriving it from the last window opened.

An authorized manufacturing engineer may open the working materials for revision 06. A production issue uses only admissible published content. Access to a working copy does not by itself permit its handover to production.

## Example 3. An old order after the main revision changes

When the ST-500 machine was handed over to production, a snapshot was created with control cabinet revision 08 and the exact state of its documents. A month later, revision 09 becomes the main revision.

A new live resolution may select 09. The order already handed over continues to open from its retained snapshot with the earlier documents. Changing the order requires a separate decision and a new fixed result. Changing the main revision is not such a decision.

The immutability of one parent assembly state does not make its entire tree exact if child references still require resolution. A snapshot is needed to prove the complete structure previously used.

## Example 4. A designation lost during migration

Three engineering revisions of a coupling have been migrated, but the information about the base revision is contradictory. The system does not designate the revision with the highest number as main. The responsible person receives a task to verify the designation.

For a preliminary view, “latest eligible revision in the production branch” may be separately permitted as fallback. The explanation retains the fact that no main revision was established. Production acceptance of the migration is not complete merely because fallback made it possible to display a structure.

## What the user will see and how to verify the result

The explanation needs the designation name, the selected engineering revision, its content-reading mode and the reason a higher-priority source or the main designation could not provide the selection, within the information available to the user.

Acceptance must verify:

1. A newer experimental revision does not displace the designated production revision.
2. Two named scopes do not substitute for one another.
3. A missing designation does not lead to an undisclosed choice of the latest revision.
4. Changing content within the same engineering revision is distinguished from changing the designation.
5. An old snapshot changes neither when the designation changes nor when new content is published.
6. A lifecycle transition that designates the main revision performs all associated mandatory actions consistently.

## What to clarify with the enterprise specialist

Establish where “base revision” means a default choice and where it means a source for copying or a process indicator. Separately check automatic designation of the first revision, lifecycle-step actions, eligibility of a revoked revision and differences between enterprise modules.

## Implementation status

This page describes the accepted target approach, not a finished user interface. Complete selection, designation management, result explanations and checks of all rule combinations require implementation and testing.

## Related documents

- [[Latest eligible revision|Selection-latest-version]]
- [[Engineering maturity|Selection-maturity]]
- [[Selection contexts|Selection-contexts]]
- [[Exact order structure|Selection-order-snapshot]]
