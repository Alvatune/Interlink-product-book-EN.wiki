# Configuration, data migration and operations

## Why migrating data and configuration is more than loading reference datasets

A particular installation of a source system contains not only domain data but also its own types, forms, lifecycles, permissions, rules, reports, software extensions and connections to external systems. Some of these choices reflect necessary enterprise requirements, some compensate for limitations of the old architecture, and some are no longer used. Migration must preserve meaning, but need not reproduce every historical technical construction.

## 1. Which changes can an administrator make without a developer?

**Main question.** Which types, attributes, relationships, reference datasets, forms, permissions, lifecycles and rules are created or changed using the enterprise's configuration tools? Which of these changes are made directly in the live environment?

**Why we ask.** A verifiable transition between model versions is an accepted decision for Interlink: changing the shape of data must not silently change the meaning of history already retained. This does not mean rejecting enterprise configuration. We need to establish where administrators must be able to work quickly and independently, how much time checks may take and how changes can reach users without losing their unfinished edits.

**Example follow-up.** The enterprise adds a climatic suitability attribute for pumps. Establish who creates it, when it appears in forms and search, how it moves between test and live environments and who checks existing records.

## 2. What constitutes a complete enterprise configuration package?

**Main question.** Which elements must be assembled to reproduce an installation's behavior from scratch: metadata, forms, rules, workflows, reports, seed data, permissions, module settings, software extensions and environment-specific bindings? In what order are they installed?

**Why we ask.** An export of metadata alone may omit a form handler or rule on which a process actually depends. An incomplete package creates a false impression of reproducibility.

**What to ask to see.** The transfer of one configuration change from development to test and live environments, followed by a comparison of the results.

## 3. Which local customizations actually need to be preserved?

**Main question.** Which custom forms, reports, rules and software extensions are used today? For each, what need does it meet, who maintains it and what would happen if it disappeared?

**Why we ask.** Migrating a software extension as a “black box” is dangerous and may reintroduce a second path for changing data. Its user-facing outcome may nevertheless be essential.

**How to record the answer.** Make one decision for each customization: reproduce it through a standard Interlink mechanism, implement it in a domain module, replace it with an external service or discontinue it with the process owner's agreement.

## 4. Which settings must remain quick to change after the transition?

**Main question.** What must the enterprise be able to change without releasing a new platform version: reference values, infrequently used additional attributes, forms, selection rules, workflows or permissions? Who approves the change, and how long must the previous version be retained?

**Why we ask.** Not every change requires the same rigor. Adding a supplier, extending a list of values and changing the meaning of quantity are different domain operations. Distinguishing them in a verifiable way is already an accepted decision; the answer will determine the user-facing tools, permissions and acceptable times to apply changes, rather than the internal storage method.

**Example follow-up.** A new bearing supplier can appear immediately as a reference record, while a new mandatory certificate field requires a model change, validation of existing data and a controlled transition.

## 5. Which sources and volumes need to be migrated?

**Main question.** Which source-system databases, file stores, archives, catalogs, external tables and historical systems are included in the transition? What are the volumes of objects, engineering revisions, intermediate states, relationships, files, orders and history? Must unfinished working copies, named iterations, selection contexts, suspended persistent revision preferences and previous reference-dataset editions be migrated?

**Why we ask.** Without a complete inventory of sources, neither semantic completeness nor transition time can be estimated. A historical file in a separate archive may be a mandatory part of a signed document set.

**What to ask to see.** Totals by type, distribution by year, the largest structures and files, and a list of external sources that users regard as part of the source system.

## 6. Which known data-quality problems need to be considered?

**Main question.** Where are there duplicate designations or global identifiers, missing mandatory attributes, dangling relationships, damaged files, unknown units of measurement, discrepancies between a performance-oriented view and the underlying data, or unused types?

**Why we ask.** Automatic “correction” can change engineering meaning, while blind copying will carry defects forward. Each class of problem needs a rule: correct it before the transition, transform it, quarantine it or preserve it as an explicitly known exception.

**Example follow-up.** Two parts have the same designation but different actual uses. Only a product specialist and the data owner can determine whether this is a duplicate or a legitimate distinction between sites.

## 7. What demonstrates that the migration preserves meaning?

**Main question.** Which user outcomes will be compared beyond record counts: direct structure and where-used results, parallel revisions, iteration restoration, suspension and restoration of persistent revision preferences, signatures, permissions, reference-data calculations, orders and completed processes? Which differences in presentation are acceptable, and who confirms that domain meaning has been preserved?

**Why we ask.** Equal row counts do not prove that the user will open the same revision or obtain the same production structure.

**What to ask to see.** A set of reference products of varying complexity with expected results before and after the transition. Examples include an old gearbox with two revision branches; a suspended bearing preference that must be restored; an order partially accepted by production; and a calculation using a previous table of manufacturing norms. A new on-screen name may be acceptable by agreement, but turning a soft binding into a hard one or merging independent branches is not a “cosmetic” difference.

## 8. How will cutover and a possible return to the source system work?

**Main question.** Is downtime acceptable, will there be a period of parallel reading, which system owns writes for each type of data and under what conditions is a return to the source system authorized? After a backup is restored, how are completed external handovers reconciled if they may be absent from the restored history?

**Why we ask.** Two independent owners of one fact create discrepancies that are difficult to resolve with evidence. At the same time, ordinary integration does not require migrating an entire external PLM system into Interlink. Explicit ownership boundaries and reconciliation after restoration are needed: the absence of an old operation receipt from a restored copy does not prove that the recipient never accepted the production order.

**Example follow-up.** The database is migrated during a weekend window, then reference scenarios are run. Establish who authorizes enabling writes in Interlink and what happens to operations performed after that point.

## 9. What are the actual volumes, peaks and response-time expectations?

**Main question.** How many users work concurrently, how large are the biggest structures, how frequent are bulk operations, what is the file volume and what seasonal peaks occur? Which actions should feel immediate, and which may run in the background?

**Why we ask.** Average volumes conceal dangerous cases. Agent automation will further multiply reads and checks, so testing must start from the source system's actual workload profile.

**What to ask to see.** Statistics for several typical months, the largest structure, the most demanding report, a bulk import and the period of maximum activity.

## 10. Which availability, recovery and diagnostic requirements are mandatory?

**Main question.** How much downtime is acceptable, how much data may be lost in an incident, how quickly must the database and files be restored together, which logs does support need and which information must be excluded from a diagnostic package?

**Why we ask.** Restoring only the database without matching files can produce a system that formally runs but contains damaged domain information. Requirements must be validated through a full recovery exercise.

**What to ask to see.** The latest backup or incident report, support procedures, log-retention periods and a successful recovery exercise using a copy.

## 11. Which regulatory and protection requirements apply to particular data?

**Main question.** Which data classes require special access, electronic signatures, mandatory identifying details, retention periods, a prohibition on deletion or a protected execution environment? Do requirements differ between projects and enterprises?

**Why we ask.** A general reference to a standard is insufficient: the objects and processes to which it applies must be known. This affects storage, audit, export and security testing.

**Example follow-up.** Ordinary reference material and a signed set of design documentation may have entirely different retention periods and destruction rules.

## Outcome of the discussion

The result should be a complete catalog of configuration and customizations, an inventory of sources, a data-quality register, a cutover strategy, an actual workload profile and measurable operational requirements.

## Related material

- [[The object and data model|Object-model-and-data]]
- [[Extensibility and migration|Extensibility-and-migration]]
- [[Current state and roadmap|Current-state-and-roadmap]]
- [[Tabular data|Tabular-data]]
- [[The shared object foundation|Object-foundation]]
- [[How we work with sources|Trust-and-sources]]
