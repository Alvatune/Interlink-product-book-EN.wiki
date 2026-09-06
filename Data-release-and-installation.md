# Model release package, installation and upgrades

## What is delivered

Three concepts must be distinguished:

- **Model module** — an independently delivered part, such as the engineering foundation or manufacturing engineering.
- **Enterprise model version** — a consistent set of exact versions of all modules and settings.
- **Model release package** — the complete set of materials used to validate and install a new model version and establish evidence of the result.

An engineering change package for products does not replace a model release package. The former organizes work on domain object content and its coordinated publication; the latter changes definitions of types, properties, relationships and rules. An engineering revision, such as “NC-80 pump, revision 03”, is also distinct from its exact published state. Saving working content is neither publishing it nor releasing a new model.

The model can also describe data without engineering revisions: a mutable vehicle-assignment record, an immutable acceptance fact or a reference table. Installing the model defines how these are stored and changed, but does not require every assignment or measurement to pass through an engineering package.

## Release package contents

The target complete package consists of immutable delivered content and evidence from a specific environment added to it. All evidence refers to the fingerprint of the same delivered content. The package must include:

1. The source and target model versions.
2. The exact list of modules and dependencies.
3. A stable fingerprint of the normalized model.
4. A semantic comparison for the product specialist.
5. A technical plan for physical database changes.
6. Rules for transforming existing data.
7. Initial reference datasets and their provenance.
8. Rules for reconciling enterprise settings with the new delivery, and known limitations.
9. Impact on commands, queries, object forms, reports and integrations.
10. Reference products and expected results.
11. Trial migration and load-test results.
12. Decisions by responsible people.
13. Installation procedure, stop conditions and recovery arrangements.
14. A report of the state actually installed.
15. Exact descriptions of earlier data forms, the rules for reading them and verified transformations needed to preserve required history.

Parts 1–10, 13 and 15 constitute the immutable delivered content: the model, plan, rules, historical compatibility and expected results. Parts 11, 12 and 14 are immutable records of testing, decisions and actual installation in a particular environment. Local conflicts actually discovered are also part of the environment evidence. These records are added to the release dossier but do not rewrite the delivered content. If an exact physical plan is constructed separately for a particular environment, its fixed version is linked to the initial installation and the validated package; this is not permission to invent a transformation during execution.

Some foundations exist today: the validated model, its fingerprint, a compilation manifest, semantic comparison of model versions and an initial transition plan. The complete dossier and machine-installable package are not yet a finished production mechanism. This list defines the future readiness boundary.

Matching names and model version numbers are insufficient. Two packages may have identical object forms but different initial reference datasets, transfer rules or methods for reading numbers. The model's meaning, the complete delivered package and the actual installed storage are therefore compared separately. A checksum helps detect content substitution, but does not replace authorization to install from the responsible person or trust in the supplier.

## Environments and promotion

```mermaid
flowchart LR
    A["Model preparation"] --> B["Automated validation"]
    B --> C["Test environment (planned)"]
    C --> D["Trial migration of a data copy (planned)"]
    D --> E["Functional and load acceptance (planned)"]
    E --> F{"Release authorization"}
    F -->|"No"| A
    F -->|"Yes"| G["Production installation (planned)"]
    G --> H["Checks after switchover (planned)"]
```

The same exact delivered content is promoted between environments. Each environment adds its own testing, decision and installation evidence linked to that content's fingerprint. Manually “touching up” the production model after testing cannot leave the result classified as verified.

## Clean installation

**Target mechanism.** When creating a new site, a specialist will need to:

1. Prepare a supported storage environment and verify ownership of the installation location.
2. Supply the exact validated package authorized for the site. An arbitrary model description file does not replace that package.
3. Execute the accepted plan for creating the structure, constraints, indexes and initial data.
4. Prepare a compatible host application and readers for the required formats.
5. Compare actual storage with expectations and run reference domain scenarios, including rejection of invalid data.
6. Retain the confirmed fact of successful installation and make it active.
7. Open work only to applications whose compatibility with this installation has been confirmed.

If any mandatory step is incomplete, the site is not declared ready.

## Upgrading an existing installation

This entire section describes the future complete executor and operational process. The existing comparison of model versions and planner are its building blocks, not evidence that a transition executes in a live database.

### Preliminary checks

The target executor will compare the installed and target model versions and check actual storage state, free space, long-running operations, incompatible settings and application state. For the first production profile, the host product stops admitting new operations and waits for those already started to finish. Relevant checks are then repeated: data may have changed since the preliminary assessment. Upgrading without a shutdown is a separate future capability with its own acceptance criteria, not a general promise.

### Data checks

Before changing the schema, the future executor must run precondition queries: are values populated, do duplicates exist, can a range be narrowed, and are elements scheduled for removal still in use? The package records the point or interval of validation and reconfirms before switchover that prohibited changes have not appeared.

### Transformation

The future plan must execute only the specified steps, in a known order. For lengthy transformations, the implementation may provide controlled portions and safe continuation. The baseline contract does not promise an exact percentage or resumability of every step: these are defined separately for each operation.

### Switchover

The host product must switch the model and compatible application in a coordinated way. Interlink records the immutable fact of an exact successful installation and the selection of that installation as active together. These are different pieces of information with a coordinated change point; the previous successful release remains in history. Old open sessions and jobs undergo admission checks again and do not continue writing in an obsolete form.

Consistency within Interlink does not mean instantaneous switchover of an external PLM system, manufacturing execution system and every integration. They require a shared operations plan, a stop to the relevant operations or a separately tested compatibility period.

### Result verification

After installation, checks must cover the exact package, physical database structure, constraints, initial data, critical queries and application scenarios. Expectations are linked to the exact model, enterprise settings, site, effective time and access scope; explicit selection inputs or a snapshot are retained for a structure. Retained history is opened separately: published states, files, table editions and decision evidence. An old model version number without its readable content does not pass this check. The report retains actual timing and deviations.

## What the product specialist sees

A clear release record, rather than a list of installation commands:

- what was added, changed, deprecated and is being removed;
- which users and processes are affected;
- how many records were examined, changed, skipped, failed and quarantined — only for operations that count these outcomes reliably;
- which exceptions remain;
- which reference scenarios passed;
- how search and structure traversal times changed;
- which model version is actually active;
- whether the environment is technically ready and which limitations are known; authorization to resume work is issued separately by the host product.

## What the operations administrator sees

The target host-product interface should display known control information: completed steps, locks, volume, diagnostic records and permitted actions. Progress and expected duration are displayed only when the particular operation can estimate them reliably. A “Retry” button is available only for steps specifically designed to be safely repeatable.

## Failure before switchover

**Target behavior.** If a problem is discovered before the production database is changed, the database remains unchanged. The package is returned to its owner with a structured reason. Incompatible records are attached only when actually found; access, connection, timeout or resource failures are described separately and not disguised as data errors.

### Example

A new rule requires tooling designations to be unique within a plant. Validation finds 74 duplicates. Installation does not create the constraint over invalid data. The responsible people resolve the list, then repeat the trial.

## Failure during installation

The target plan must specify a strategy for each step in advance:

- the operation is designed so that an unsuccessful step is rolled back in full;
- a lengthy step, if specifically designed for this, works in portions and can continue from a confirmed point;
- in the first production profile, ordinary work remains stopped until the result is confirmed; possible continuation of writes under the old model belongs to a separately tested future mode;
- if reversing is more dangerous, the release stops for a controlled forward correction.

“Roll back the migration” must not be a blanket promise. Data deletion, rewriting a large volume and the start of new production writes have different degrees of reversibility.

A loss of connection is treated separately as “the outcome is not yet known”. An error message does not prove that the last step did not occur. Retained confirmations and actual state are checked first; only then is continuation or safe retry allowed. After a partial change, the absence of a running installer does not open database access to ordinary users.

## Failure after switchover

**Target behavior.** If users have already created data under the new model, restoring the old database may lose work. A corrective model version will usually be needed. The host product will be able to temporarily disable the problematic command while retaining compatible functions.

The future installed-model history must show both model versions and the reason for correction.

## Application and integration compatibility

The target complete package will classify changes as:

- compatible additions;
- changes requiring a consumer update;
- deprecations with a transition period;
- breaking changes in a new major model version.

For each consumer registered by the host product in an exact inventory snapshot, its supported model version must be stated. An unregistered consumer cannot be considered automatically verified. Compatibility is not promised for every unknown application.

## Example 1. Adding an accuracy grade

A required accuracy grade is added to the gear model. Trial validation separates working content from already published history. Working data are populated before the next publication. Old approved states preserve what was actually known at release; later classification is recorded separately and does not replace earlier content. New publications cannot be permitted without a value.

After installation, the object form and search use the field, and a reference structure checks that selection rules have not changed unexpectedly.

The specialist opens an earlier order and sees the gear's original state without an invented historical value. In current design work, they see the populated accuracy grade. The difference is explained, rather than hidden behind a single “current” display.

## Example 2. Splitting a document type

The generic “Test report” type is split into hydraulic and electrical test reports. Analysis shows that some old documents can be classified by template, while 320 require a specialist's decision. Until the quarantine is resolved or an explicit history policy is accepted, the release is not considered fully confirmed.

## Example 3. An index for agent load

After a pilot, agents frequently search for components by a supply-discontinuation attribute. The field already exists but is not indexed. A new model version adds a physical index without changing domain meaning. Trial installation measures build time and query improvement; the production window is chosen according to actual volume.

## Example 4. Evolving a reference table

A bearing's permissible-load table previously depended on diameter and temperature. Engineers add a third axis: rotational speed. This changes the form, rather than merely adding another row. The plan defines how to interpret the earlier two-dimensional values: retain the old edition for old calculations, prepare new tested data, and do not automatically copy unknown values across all speeds.

After installation, a new calculation uses the three-dimensional table, while the calculation for a previously released gearbox continues to open its earlier axes, units and cells. If readers for the old form are unavailable, release is blocked. Likewise, new compatibility rules must not retroactively replace the basis on which an earlier order was accepted.

## Implementation status

As of the book update on 6 September 2026, model validation, the compilation manifest, derived application representations, semantic comparison of model versions, the initial migration planner and the definition catalog are implemented. Domain-table creation is local work undergoing separate verification. Complete transition execution, activation, application admission checks, the production user interface and end-to-end installation acceptance are not yet complete. The complete release package and installation process on this page are therefore a target operational contract, not instructions for a finished installer.

Related documents: [[Model lifecycle|Data-model-lifecycle]], [[Migration and evidence|Data-migration-execution]], [[Enterprise settings|Data-enterprise-settings]], [[Status and risks|Data-status-risks-acceptance]], [[Multidimensional tables|Multidimensional-tables]], [[Agent actions and traceability|Agents-and-traceability]].
