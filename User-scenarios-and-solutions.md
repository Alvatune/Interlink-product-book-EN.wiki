# User scenarios and Interlink solutions

Interlink must provide specific user outcomes through explicit, consistent mechanisms. This chapter connects needs with target solutions; implementation readiness is described [[separately|Current-state-and-roadmap]].

## A brief comparison

| Enterprise need | Interlink solution |
|---|---|
| An object and its revisions | A stable object, engineering revisions, and immutable published states within each revision |
| A working copy | Working content of the selected revision in an independent workspace |
| An editing context and context group | Retained selection conditions and a combined view of shared work that does not require joint completion |
| Iterations and restoration | Exact checkpoints in working history and explicit restoration into working content without rewriting the official past |
| A hard binding | A pin to an engineering revision; exact content is specified separately |
| A soft binding | A retained choice at a position, with its own rules for participation, disregard, and restoration |
| Exploring a temporary alternative | A separate temporary preference that does not replace a persistent revision preference |
| A change notice and applying changes | Preparation of a specific set of operations, validation, approval, and atomic application |
| Alternatives and set replacements | Replacement authorization, binding to a location, contextual selection, a complete application plan, and compatibility checks |
| An exact order or issue | An evolving order with separate exact publications for significant handovers |
| A configurator and extensions | A verifiable model release, enterprise settings, and controlled typed extensions |
| Reference and tabular data | Indexed datasets, complete multidimensional tables, and sparse coordinate maps |

The table defines required areas of behavior. Each area is refined through roles, execution conditions, normal examples, and conflicting examples, and then verified through acceptance tests.

## Why a revision and its content are separate

Revision B of a gearbox housing denotes a particular engineering line of development. A surface-finish requirement is corrected within it. Saving the edit updates only the working content; explicit publication creates a new immutable state of revision B. There is no need to create revision C merely because a save has occurred.

If an assembly is pinned to revision B, it must not suddenly switch to C. But a separate decision is needed on whether new published states within B are allowed. For documentation already issued, the answer is usually stricter: the exact content of the issue is retained. This is the distinction between a revision pin and an exact-state pin.

For details, see [[Revisions and product structure|Versions-and-composition]] and [[Pins|Selection-exact-fixation]].

<a id="why-a-package-does-not-replace-all-contexts"></a>

## Why separate the workspace, context, and change package

A team is modernizing a machine over several months. One shared design view shows the future cooling system, a new guard, and a modified program. But the guard needs to be released before the other assemblies.

The workspace retains unfinished data. The selection context assembles a shared view of the machine. The package includes only the prepared guard change and its necessary dependencies. Once it has been applied, work on cooling continues.

Combining contexts also does not make a conflict disappear. Two participants can choose the same engineering revision but different content within it. The system must show the incompatibility and require an explicit decision.

For more, see [[Workspaces|Workspaces-and-parallel-work]], [[Contexts|Selection-contexts]], and [[Changes|Change-package-guide]].

## Why a persistent revision preference is more than a temporary choice

At a position in a pump, the designer saves a preference for a tested seal revision. This decision belongs to the place of use and can outlive the current work. In particular modes, it is checked, taken into account, disregarded when authorized, or restored.

Temporarily viewing an experimental seal before making a decision is a different matter. That choice is useful during design work and must not silently become permanent. These mechanisms have different lifetimes, owners, and completion rules, even though both can affect the selection result.

For the full scenario, see [[Persistent revision preferences|Selection-soft-concretion]]; for the temporary case, see [[A preference during design work|Selection-temporary-preference]].

## Why replacements have a separate model

Authorization to replace one drive with another does not mean that the replacement has already been applied to every product. An alternative is selected for a particular order, and its application to the required positions is then checked. Actual installation is confirmed later still.

For a set replacement of “one pump with two smaller pumps”, the complete solution is checked: both pumps, connections, power supply, and constraints. If an alternative is authorized specifically for a revision of the original object, that revision may need to be determined before the replacement authorization is read. This operation must not be hidden inside a fallback search for any eligible revision.

One replacement authorization can be used in different orders, but the selection and application result are retained separately for each case. For more, see [[Approved replacements|Allowed-replacements]] and [[Compatibility|Compatibility-matrices]].

## What the new data organization provides

Domain model types become actual database tables and constraints. The model, read mechanisms, and migration are released together. This is intended to reduce the cost of reconstructing domain meaning from generic records and make enterprise evolution manageable.

But not all data should be stored as revision-controlled parts. A supplier record can be mutable: a contact number, for example, can be corrected in it. A recorded test result is retained as a separate immutable fact; the test report document has its own approval process. A coefficient table is an independent dataset with an exact edition. Shared permissions, relationships, and history are retained without an artificial engineering process.

For more, see [[The type system|Data-guide]], [[The object foundation|Object-foundation]], and [[Tables|Tabular-data]].

## End-to-end example: three correct structures for the same gearbox

Early gearbox series used bearing revision A. Revision B has been released for new series; revision C is still being explored experimentally.

Servicing an old physical instance returns A under the conditions of the product being maintained. A new order selects B. A participant in experimental work chooses the editing selection profile with context priority and an authorized workspace: they then see the working content of C. In the production selection profile, effectivity priority may keep the series-production revision A or B; simply enabling a context is not enough to promise a different result. A previously issued set continues to read the exact content retained at issue, even if B has since been corrected.

If the supply of B falls through, an approved replacement does not change all four results at once. The specialist selects it for the relevant order, checks compatibility, and releases a new exact set. The earlier issue and history remain independent evidence.

<a id="the-cost-of-transition-and-how-to-control-it"></a>

## What implementation at an enterprise requires

A strict model requires releases and migrations. Some features are implemented by applications rather than the core. The required behavior of a particular installation must be identified and demonstrated, including exceptions, permissions, and errors.

Explicit boundaries make it possible to support different working processes without silently changing the meaning of an operation. Verification starts with a real user scenario: [[How to participate|How-to-participate]] and [[Open questions|Open-questions]].
