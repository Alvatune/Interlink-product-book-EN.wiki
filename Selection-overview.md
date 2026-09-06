# How revision selection works in Interlink

<a id="preserving-results-refining-the-design"></a>

## The problem revision selection solves

Interlink must support a floating structure: a position refers to a child object, and the required revision is determined when it is read. This allows a new revision of a reused component to appear without immediately requiring a new revision of every parent product. The design provides for revision pins and persistent revision preferences, effectivity, linked contexts, named rules and an exact record of the production result.

To let people view work together without requiring everyone to finish at the same time, Interlink separates the workspace, selection context and change package. A persistent revision preference retains the durable intention for a particular position; a temporary choice serves a separate exploration. This separation is intended to support the mandatory user scenarios and predictable parallel work by people, integrations and agents.

This document describes the **accepted workflow as of 6 September 2026**, rather than a production-ready module.

## A revision and its content are different things

An engineering revision is a stable designation for a development result, such as “Gearbox housing, revision B”. A succession of immutable published states can appear within it. Between publications, the engineer works with an editable working copy.

This distinguishes two common commands. “Create revision C from revision B” starts a new engineering branch. “Correct revision B and finish editing it” retains the designation B and creates new published content of B, if the process allows that work. Simply saving a working copy performs neither of these publications.

| Mechanism | Domain meaning |
|---|---|
| Revision pin, hard binding | Do not substitute another engineering revision for B; read B's content in an explicitly selected mode |
| Exact state | Read precisely the retained content of B, without incorporating later corrections or a working copy |
| Persistent revision preference, soft binding | Retain a preference for an engineering revision at an individual position, while that preference participates in the current mode |
| Selection context | Retain consistent assignments of revisions and, where needed, their exact or working content |
| Immutable snapshot | Retain the exact result for the entire declared structure, beyond the choice at an individual position |

A revision pin and a persistent revision preference can select the same engineering revision but impose different constraints. Neither automatically provides an exact historical basis.

## Work, selection and application are separate

A workspace answers “Where is my unfinished material?” A context answers “Which revisions should be considered together?” A change package answers “What exactly must become official together?”

A design context can include a new revision of a housing, the current revision of a shaft and a particular published state of a supplier drawing. These materials are not all being edited in the current package. After the package finishes, the context remains useful: it retains the chosen combination and the history of its assignments.

Two teams can maintain different working copies of one engineering revision. When the first publishes its result, the second cannot overwrite it with its latest save: it receives a conflict and retains its material for comparison and integration. An enterprise may separately enable exclusive work, but a long-lived shared lock on the object is not a mandatory feature of the core design.

## Persistent revision preferences are a complete, retained mechanism

The selected revision is stored at a position in the parent's structure and survives publication. If a pump has two identical seals, B can be preferred at the suction flange and D at the discharge flange. A global assignment of one revision to the object cannot replace these two independent decisions.

Suspending preferences during a lifecycle transition does not destroy the retained intention. A defined transition can restore it. Manual removal and replacement of a preference mean something different: later automatic restoration must not bring back a canceled choice. The viewing mode “Ignore user revision preferences” deletes nothing at all.

The separate [[persistent revision preferences page|Selection-soft-concretion]] explains manual, automatic and bulk operations. [[Temporary exploration|Selection-temporary-preference]] remains useful, but does not replace this mechanism.

<a id="why-this-is-still-one-resolution-mechanism"></a>

## What one resolution mechanism means

One mechanism means common execution rules and a shared understanding of inputs and reasons for results. It does not require all sources to be placed in a single, permanently fixed order.

The engineering revision is selected first, then its content. An exact reference completes both stages at once. A revision pin completes revision selection but leaves the declared content selection within that same revision. Neither an access error nor missing content permits a silent switch to another revision.

| Source after hard constraints and strict-mode checks | Production profile | Interlink editing profile |
|---|---|---|
| First source | Effectivity | Context and context group |
| Next, if proceeding is allowed | Context and context group | Effectivity |
| Then | Active persistent revision preference | Active persistent revision preference |
| Common completion | Named rule and explicitly authorized fallback | Named rule and explicitly authorized fallback |

The production profile gives priority to release conditions and effectivity. Special ranges and their intersections need an agreed decision table. The editing profile must not silently replace the production profile.

The words “if proceeding is allowed” matter. The absence of an effectivity constraint allows the next source to be considered. An explicit exclusion, conflict or error is not an empty result to be concealed by a fallback rule. Strict mode is also checked before a result is returned: a revision pin alone does not meet a requirement for an exact state.

```mermaid
flowchart TD
    A["Inputs and selected profile"] --> B["Select an engineering revision"]
    B --> C{"Is the result unambiguous?"}
    C -->|"No"| D["No result, conflict or refusal"]
    C -->|"Yes"| E["Select content of this revision"]
    E --> F{"Is the content admissible?"}
    F -->|"No"| D
    F -->|"Yes"| G["Revision, content and two selection reasons"]
```

Both stages use the declared inputs. The lower stage has no authority to overturn the upper one. A working copy of another engineering revision cannot replace the selected revision. If no permitted working copy of the selected revision exists, an ordinary working mode can read its published content; however, an explicitly assigned working copy cannot silently be replaced with archived content.

<a id="related-processes-that-remain-separate-from-selection"></a>

## Related processes performed separately from revision selection

Configuration conditions determine whether a position is present. An approved replacement determines which objects, and in what quantities, replace the originals. Compatibility checks whether the selected participants can work together. Revision selection determines the revision and content of a target that has already been identified.

These dependencies cannot be reduced to “choose all alternatives first, then perform any selection”. If authorization for an alternative applies to a particular revision of the original motor, that revision must be determined **before the authorization is read**. The replacement is then selected explicitly, and ordinary revision selection runs for it. Authorization for revision B cannot be borrowed from C.

A further compatibility check may be needed after content selection: new firmware can change controller requirements. Failure of that check does not start a hidden search for older firmware. An alternative set is proposed through a separate action with an explanation.

## Three practical examples

### 1. A production bearing and an experimental design

Bearing revision B is effective for gearbox series 145. The design context assigns revision C, which is still being tested. In the production selection profile, confirmed effectivity selects B. In the editing profile, the context can select C, and an authorized working mode can select its working copy.

Both answers can be explained. Showing C to a planner merely because a designer opened it in a neighboring window would be incorrect. A production handover requires its own complete selection run and valid authorization.

### 2. Correcting a drawing revision without losing its signature

The working navigation of a change notice has a revision pin to gearbox housing drawing B. After an authorized correction to a hole depth, new published content of B appears. The link continues to point to B and may show its updated content. This does not authorize changing the exact basis of an already approved notice: its source and resulting material are fixed separately.

The signature on the earlier issue applies to the earlier exact state. It remains evidence of what was signed, but does not become a signature on the corrected file. Delivering the correction requires a new instance of the prescribed process, rather than relabeling old evidence.

### 3. Replacing a machine drive with a set

A purchased geared motor may be replaced with a set consisting of a motor, gearbox, coupling and adapter plate. The manager selects this alternative for an order. The system checks the complete set, selects its participants' revisions and then checks their actual dimensions, interfaces and operating conditions.

If the plate is missing or the coupling's exact content is incompatible with the shaft, the result is not suitable for handover. Publishing only the rows whose revisions were selected successfully is not permitted. After an explicit correction, an exact snapshot is issued; the new decision does not rewrite earlier orders.

## What the user will see

The position card explains presence, the selected object, engineering revision, content and compatibility result separately. It distinguishes “preference retained but suspended by lifecycle”, “revision assigned by context” and “reading an exact state from an earlier snapshot”.

A conflict between two contexts shows its cause and an available action. Where content is restricted, the system neither discloses inaccessible information nor substitutes an older visible revision. A complete production snapshot is not reduced to the visible portion of the tree.

## How to demonstrate scenario coverage

Acceptance scenarios are needed for two persistent preferences for one object, lifecycle suspension and restoration, combining contexts and finishing independently, creating a new revision from a historical prototype, iterations, effectivity ranges, named rules, alternatives and complete set replacements. Initial data, expected results and prohibited side effects are defined in advance for every case.

Comparison covers content, scope, visibility, error outcomes and historical evidence as well as revision numbers. The target contract is accepted; full coverage is considered demonstrated only after these checks have been executed, including migration and application-specific user interfaces.

Next: [[the guide to all scenarios|Version-selection-guide]], [[contexts|Selection-contexts]], [[revision pins and exact-state pins|Selection-exact-fixation]], [[iterations|Selection-iterations]], and [[compatibility|Compatibility-matrices]].
