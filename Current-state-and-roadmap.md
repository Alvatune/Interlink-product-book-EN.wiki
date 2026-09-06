# Current state and roadmap

Book baseline: **6 September 2026**. This page separates existing technical results, target architecture and future product readiness. A detailed scenario description does not mean that a user can already perform it in an application.

## How to read status

| Level | Meaning |
|---|---|
| Implemented portion | Executable behavior and tests exist for this particular, limited part |
| Accepted design | Required target behavior has been specified; implementation may not exist |
| Planned validation | The experiment or test needed to establish the design is understood |
| Open question | Deployment data, a user example or measurement is needed |

## What already exists

The domain-model language, type and relationship checks, module composition, a stable model representation and typed artifact generation are developing. Model-version comparison, migration planning and a model-information catalog exist. These are important parts of moving from an organizational description to a managed database.

The physical schema and its migrations are under active implementation and testing. Table generation or isolated constraint checks are not equivalent to a ready installer, a complete domain-write path or an industrial upgrade of a running database. The new revision and state semantics also require a coordinated transition of existing code.

## What changed in the sequence of work

An earlier reading of the book could suggest building a simple core first and adding changes, snapshots, agents and complex data after gaining experience. That sequence has been clarified: **complete applications can come later, but their essential requirements on the foundation must be tested early.**

For example, an industrial digital-twin system need not be built immediately. The foundation must nevertheless distinguish a design decision from an installation event, event time from recording time, and immutable evidence from a rebuildable search index. Otherwise, a later module would require changing the meaning of data already accumulated.

## The next areas to validate

| Area | What must be established | Practical example |
|---|---|---|
| Physical storage | The model deploys into tables, constraints are enforced, and an upgrade detects divergence without losing data | Add a material attribute while preserving existing records and rejecting invalid values |
| Change semantics | Engineering revision, published state and working edit are distinct; saving does not publish | Correct content in revision B without automatically creating revision C |
| Collaborative work | Workspace, reading context and publication scope are independent; conflicts remain visible | View two design efforts together but publish them separately |
| Complete selection | Hard binding, persistent revision preferences, contexts, effectivity and rules produce explainable results | Select the correct, different bearings for repair of an older product and for a new order |
| Exact evidence | Required states, files, tabular inputs and ways to read them are retained | Reproduce exactly the bundle issued to production a year earlier |
| Safe operations | Mandatory logging agrees with the domain outcome; a retry does not duplicate the effect | Lose a handover response and establish the outcome without publishing again |
| Baseline data protection | Secure initial deployment, current permissions and denial when authority is insufficient are checked in the foundation | Prevent access to a restricted object both through a command and through an alternative access path |
| New data forms | Domain-neutral records, indexed tables and maps do not require artificial engineering revisions | Correct a carrier's contact number; separately record receipt of goods |
| Replacements and compatibility | Complete alternatives and the resulting configuration are checked; one selection does not apply to every order | Replace one pump with two smaller pumps and the required connections for a particular order |

These areas are connected. A major dependent stage of reading or domain automation must not rely on an unproven boundary in the preceding stage. Small validation scenarios for tables, replacements, permissions and agent context are needed before the corresponding full-featured modules.

## How workloads will be tested

Measurements are planned for large object populations, deep and wide structures, indexed reference data, exact snapshots and concurrent work. What matters is not only the speed of one query, but latency under load, storage volume, validation cost, change conflicts and recovery after a failure.

Agents increase request volume and the number of parallel tasks. Speed must therefore not be achieved by disabling permissions or losing history. Numerical commitments will follow comparable tests, not the mere use of separate tables.

## What can be developed later

Full PLM user interfaces, an industrial configurator, complex approval workflows, advanced order planning, digital twins and Alvatune domain applications will build on validated contracts. They will need their own acceptance testing, integrations and operational readiness.

Industrial migration of a particular source deployment, upgrades in a working organization, and operational acceptance of recovery and protection also require separate evidence. Baseline deployment security, permissions and database-level access belong among the early obligations; they are not deferred to that industrial acceptance stage. A documented plan to correct a weakness is not yet a code correction.

## How required scenario coverage is established

1. Define the scenario scope, roles, process settings and mandatory conditions.
2. Have a specialist describe an ordinary case, an exception and a dangerous conflict.
3. Record initial data, user actions, the expected result and its explanation.
4. Compare expected outcomes with Interlink's outcomes: not only the structure, but also history, visibility, permissions, messages and the next action.
5. Classify a discrepancy as an Interlink defect, a deliberately agreed difference or an open question.
6. Turn the check into a repeatable acceptance scenario.

Required coverage is not limited to convenient examples. It includes persistent revision preferences, context groups, named iterations, parallel work, alternatives and replacements, incomplete inputs and failures. New capabilities in other domains do not replace this program.

## What is not being claimed

There is no proof of fully automatic migration from any source database, readiness of every user interface or superior performance under every workload. Interlink does not simultaneously replace ERP, MES, CAD and workflow-management systems. An autonomous, safety-critical engineering decision by an agent without the required authority and checks is not a goal.

You can influence priorities through [[Open questions|Open-questions]]. For a concise view of the revised design, see [[What changed|Foundation-update]].
