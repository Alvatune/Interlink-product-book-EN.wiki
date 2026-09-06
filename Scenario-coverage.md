# User scenario coverage map

Interlink must provide the outcomes listed below regardless of the layout of its internal tables or the names of its commands. This map connects requirements to detailed working scenarios.

**A required scenario does not imply a completed implementation.** The status of the mechanisms is described in the [[Roadmap|Current-state-and-roadmap]] and the specialized sections. A limited first release does not remove the obligation to support the remaining scenarios.

## Revision and product structure selection

| Requirement | Detailed description |
|---|---|
| Select the designated main revision separately from the most recently created revision | [Main revision](Selection-main-version), [Latest revision](Selection-latest-version) |
| Pin an engineering revision or exact content, with different guarantees | [Revision pins and exact content](Selection-exact-fixation) |
| Retain a position's revision preference and support bulk operations and automatic binding | [Persistent revision preferences](Selection-soft-concretion) |
| Distinguish a temporary preference from suspending, disregarding, or deleting a retained choice | [Temporary preferences](Selection-temporary-preference), [Rule operation and lifecycle](Selection-rule-lifecycle) |
| View work together through contexts and groups while keeping releases independent | [Contexts](Selection-contexts), [Related changes](Selection-change-package) |
| Account for the root product, series, date, ranges, and cancellation of effectivity | [Effectivity](Selection-effectivity) |
| Select by maturity and apply changes sequentially under the configured process | [Maturity](Selection-maturity), [Sequential changes](Selection-sequential-changes) |
| Create and evolve system, shared, and personal rules | [Named rules](Selection-custom-rule) |
| View all accessible revisions without substituting that view for an unambiguous product structure | [All revisions](Selection-all-versions) |
| Separate position inclusion from revision selection and checks on the combination of components | [Position inclusion](Selection-position-presence), [Compatibility](Compatibility-matrices) |
| Select global alternatives while accounting for the owner of the authorization, its validity period, and priority | [Global alternatives](Selection-global-analog) |
| Replace complete sets N:M and select alternatives independently for different orders | [Set replacements](Selection-group-substitution) |
| Return to a named iteration without rewriting published history | [Iterations](Selection-iterations) |
| Distinguish no eligible revision from an excluded position, access denial, and an authorized fallback | [No eligible revision](Selection-no-match) |
| Retain and read an exact handover set without repeating live selection | [Order snapshot](Selection-order-snapshot) |

All mechanisms are also tested together: [[End-to-end selection examples|Selection-end-to-end]] and [[User actions|Selection-user-work]]. A mechanism working on its own does not prove that it works correctly in combination with the others.

## Changes and parallel work

Saving a draft, creating a new engineering revision, publishing a state, making a lifecycle transition, and changing the main-revision designation must be separate operations. Two workspaces can prepare different solutions at the same time; a publication conflict must not erase someone else's work or the work that was not published.

Publication is tied to the content that was shown and approved. Changes to significant data after approval must not be covered by the earlier decision. If a response is lost, the outcome of the same operation must be established instead of creating another attempt under a different number.

For details, see [[Workspaces|Workspaces-and-parallel-work]], [[Change packages|Change-package-guide]], [[Applying a change package|Change-package-commit]], and [[History and snapshots|Change-package-snapshots]].

## Orders and production

Required scenarios include orders with multiple lines, different variants and quantities, preparation of an unfinished production order, selection of routes and fulfillment methods, materials, norms, and production documents.

An independent production statement must be supported, along with different relationships between its preparation and order creation, partial handovers, and planned physical instances or lots before manufacture. Official issue, delivery, recipient confirmation, and actual installation do not replace one another.

For details, see [[The order scenario map|Order-coverage-and-status]], [[Production statements|Order-production-documents]], [[Routes and norms|Order-routes-and-norms]], and [[Physical instances and lots|Order-units-lots-as-built]].

## The model, reference data, and enterprise evolution

Domain types, attributes, relationships, units, and constraints must form a verifiable model. Core types are materialized as tables; extensions have a controlled path for evolution. A schema change must not silently change the meaning of retained history.

Reference rows, complete multidimensional grids, and sparse maps need their own rules for completeness, indexing, provenance, and synchronization. Migration from an existing data source requires an assessment, a baseline extract, a trial migration, acceptance, and a safe transfer of responsibility for writing the data.

For details, see [[The data system|Data-guide]], [[Tabular data|Tabular-data]], and [[Data migration|Data-migration-strategy]].

## Agents and other industries

The foundation must distinguish the agent, its run, the initiator, and delegated authority. In evidence mode, the data actually used and the significant basis for a decision are retained. An unknown outcome of an external operation, revoked permissions, and incomplete reading require explicit handling.

Future domain modules can support apparel, formulations, medical devices, construction, long-lived equipment, and logistics. The development of industry modules must not impose engineering revisions on operational records and events.

For details, see [[Agent traceability|Agents-and-traceability]], [[Safe actions|Agent-safe-actions]], and [[Industry requirements|Domain-requirements]].

## What “scenario covered” means

1. The role, objective, initial data, authority, and settings are defined.
2. The expected outcome, explanation of the selection, and prohibited side effects are specified.
3. The normal path, conflict, failure, and recovery have been tested.
4. The user interface, integration, and background operation agree on the meaning of the result.
5. There is a repeatable implementation check and confirmation by a domain specialist.
6. Support limitations are stated explicitly; a data schema or demonstration screen is not a substitute for the complete outcome.

For clarifications and feedback, use the [[Open questions|Open-questions]] and [[Participation guide|How-to-participate]].
