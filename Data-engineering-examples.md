# End-to-end mechanical engineering examples

## Why this document is needed

Individual type-system capabilities are easy to understand separately, but Interlink's value emerges when they work together. The realistic stories below range from gearbox development and engineering tables to servicing serialized equipment. They trace the path from domain description to storage, changes, bulk processing and further evolution.

These are illustrative domain examples, not reports of tests already performed. They show which production meanings the platform must preserve and which decisions are expected to make behavior more manageable. Performance figures must be verified separately.

All the stories below describe target end-to-end behavior and a testing program. A model compiler, module assembly, application-tool generation and evolving physical-schema and transition-planning tools currently exist. Completed installation, domain writes, queries and the new contracts for revisions, tables and facts still require end-to-end acceptance.

```mermaid
flowchart LR
    A["An engineer describes concepts<br/>and rules"] --> B["Interlink validates<br/>model integrity"]
    B --> C["Types receive their own tables<br/>(target)"]
    C --> D["Users and agents work<br/>under shared rules (target)"]
    D --> E["Model changes undergo<br/>managed migration (target)"]
    E --> F["Data history and provenance<br/>are preserved (target)"]
```

## Example 1. A family of cylindrical gearboxes

### Production need

An enterprise manufactures a family of two-stage gearboxes. A product has a designation, variants by gear ratio, several housing and shaft options, purchased bearings and fasteners. Designers release new revisions of parts and assemblies, but the product designation must remain stable. The structure of a particular released state must not change silently after release.

In Interlink, the domain model can distinguish:

- the product as a stable engineering entity;
- its engineering revision, for example revision B;
- its exact published content and a separate working edit;
- a structure position with quantity, unit of measure and effectivity conditions;
- material, standard part and in-house part as different types;
- reference values, such as heat-treatment type or accuracy grade.

### What happens in the data

In the target physical schema, the gearbox will have domain structures for the corresponding types, rather than rows in one shared attribute table. For an engineering product, the persistent entity, revision, published content and working content are stored separately; a structure position has its own data and belongs to the parent's content.

Suppose an engineer changes the surface finish of a bearing seat while retaining the revision label B. Saving does not alter the released drawing. After the agreed publication, new exact content of B appears. An old order continues to reference the earlier content; new work may use the correction. The revision letter therefore does not conceal the history of specific values.

When the system needs to find all gearboxes using a particular bearing, it works with a known structure relationship and an index on the child product. It does not first need to reconstruct the engineering meaning from generic “object–attribute–value” records.

### How the model evolves

Later, designers add a mandatory calculated torque for new gearbox publications. The change is defined in the enterprise model, validated before application and accompanied by a transition plan. For working and operational data, the team defines verifiable backfilling or a period during which the value may still be omitted. The calculation is not inserted retrospectively into old published content: that content remains readable with its former meaning, while the new calculation appears in new content with an explicit justification.

### Value to the enterprise

- A gearbox's designation is not confused with the state of a particular revision.
- A released structure can be reproduced exactly.
- Where-used search relies on direct relationships and appropriate indexes.
- A new mandatory property is introduced through a managed process rather than appearing silently on only some records.
- A structure-checking agent receives the same constraints and history as an ordinary user.

## Example 2. A custom pumping station

### Production need

A pumping station is assembled to customer requirements: working fluid, flow rate, head, climate rating and redundancy. The base design includes a frame, pumps, electric motors, pipework, a control cabinet and instruments. Individual orders add heating, a soundproof enclosure or a special leak-monitoring system.

One rigid schema is insufficient here, while turning everything into an unrestricted collection of attributes is dangerous. Interlink allows changes to be separated into three rates of evolution:

- core engineering concepts and mandatory relationships belong to the released model;
- enterprise-specific features are supplied as managed configuration;
- occasional additional attributes of a particular type are introduced as typed runtime extensions.

### How an occasional attribute evolves

Initially, only one customer requires a frame coating class on its own scale. The enterprise adds a validated extension specifically to the “Pumping station frame” type. The value cannot accidentally be assigned to an electric motor or control cabinet.

A year later, most orders use this class, and it appears in filters and reports. It is promoted from an extension to a regular field in the domain table. Accumulated values are migrated, transfer completeness is checked, and the old write path is then closed. The attribute's meaning is preserved, and the correspondence between the earlier and new definitions is recorded explicitly. Whether to retain the old extension identifier or replace it with a provable mapping is a separate transition question; integrations and historical data must not have to infer that connection from the name.

### Connection to the order and manufacturing

A snapshot is fixed for approval of a particular set or for an individual order handover: the pumping station, exact content of the selected assembly revisions, parameter values and selection reasons are retained as one reproducible state. The live order can continue to evolve; the earlier handover remains immutable. An approved motor replacement does not yet mean the motor is installed: first the alternative is selected for this order and the final combination with the drive and cable is checked. During manufacturing, separate facts identify the actual installed instances and lots. This creates a path from the design structure to a future digital twin of the physical instance.

### Value to the enterprise

- An occasional customer requirement can be supported without uncontrolled core changes.
- A widely used attribute gains a fast regular storage path without duplicate storage.
- The order remains linked to an exact engineering configuration rather than the current state of records.
- Planned model evolution does not destroy the history of previously manufactured stations.
- A configuration agent can check orders in bulk without creating a special parallel store.

## Example 3. Migrating a machine-tool manufacturer's data from an existing system

### Starting point

For many years, the enterprise has maintained machine tools, assemblies, parts, documents and purchased components in the source system. Over time, it has added custom types, additional attributes and data slices to accelerate access. Some rules reside in metadata, some in forms and handlers, and some have become established organizational practice.

Direct table copying would transfer the historical storage arrangement without recovering its meaning. Migration therefore starts with an inventory:

1. Identify the types, attributes, relationships, reference data and constraints in use.
2. Separate active rules from obsolete settings and settings never used.
3. Prepare a draft Interlink domain model.
4. Have product specialists check the concepts against familiar products.
5. Define a mapping of stable identifiers for each entity.
6. Perform a trial data transfer and compare results using verification scenarios.

### Verification scenario

Select a released state of the machine's headstock and check:

- the full multilevel structure;
- where the spindle is used;
- attached engineering documents;
- additional enterprise attributes;
- lifecycle states and access permissions;
- matching counts of objects, revisions and positions.

Discrepancies are not concealed with “default” values. They enter quarantine: a separate list of records whose meaning needs clarification. Matching designations do not prove that two parts are one object: merging requires a confirmed mapping. An unknown engineering revision must not be invented from a row date, and an intermediate working edit must not be presented as previously released content.

Until cutover, the source system retains write ownership of the domain being transferred. After confirmed cutover, that domain is changed only through the designated system. With ongoing integration, different domains may remain with different owners, but two systems must not independently edit the same domain. Changes accumulated since the verification export are transferred before cutover, and remaining discrepancies are checked. An old trial export alone is insufficient.

### What the enterprise gains after migration

Every type significant to production gains clear physical storage boundaries. Constraints previously scattered across forms, handlers and conventions become part of a verifiable model. Frequently used queries do not depend on generic joins across many value tables. Useful source system features—revision management, structures referencing stable child entities, and separate object-level and revision-level relationships—are preserved as domain mechanisms.

## Example 4. Servicing a compressor fleet and its digital twins

### Production need

A manufacturer services hundreds of screw compressors. The same model was delivered in different revisions, and electric motors, separators, controllers and sensors were changed in service. The enterprise needs to understand both the design structure and the actual configuration of each serialized unit on a selected date.

### How the model evolves

The “Compressor” design entity and its engineering revisions remain the basis. A record for a planned physical unit can be created in advance, but manufacturing is confirmed by a separate fact. Installation identifies a particular occurrence or functional location and a specific motor. History links successive representations of that location rather than treating all identical motors in nested assemblies as one installation.

If a motor was replaced on 3 September but the service record was registered on 8 September, the system distinguishes the repair date from the time the information became available. A report using current knowledge includes the late record; analysis of a decision made on 5 September shows what was still unknown then. An incorrect lot number is corrected by a new linked record, preserving the previous assertion and the reason for correction.

A lot of separators is linked to every physical unit in which they were installed. If the supplier reports a lot defect, the system can find the affected compressors and orders. A signal catalog links pressure, temperature and vibration to the appropriate assembly, while the high-frequency measurements themselves remain in an external telemetry store. Interlink holds the engineering context, linking rules and necessary aggregates.

### Agent work

A maintenance agent receives the exact basis for its decision: the design content used, the actual configuration at an explicitly chosen time and state of knowledge, confirmed replacements, the edition of permitted ranges and the retained measurement interval. A recommendation to replace a separator is retained with the identity of the actual actor and the assignment. It does not become a repair authorization or prove that the replacement was performed. Automation therefore does not remove authority checks, approval or recording of facts.

### Value to the enterprise

- The connection between the design model, order, manufacturing and service is visible.
- The actual configuration can be reconstructed for the date of an incident or warranty claim.
- A defective lot can be traced to serialized units.
- Telemetry does not overload the main PLM database but remains linked to engineering meaning.
- Human and agent decisions are reproducible under one set of rules.

## Example 5. A fastener reference table, a test grid and valve selection

### Three similar screens, three different rules

A designer searches for a screw of a specified diameter and length. The standard's table contains permitted sizes, not every mathematically possible combination. The designer receives an indexed set of rows: filters by size and material, opens the source and uses the selected row. A size absent from the standard must not be automatically extrapolated from neighboring rows.

A laboratory tests two materials at three temperatures and two thicknesses. All twelve points are declared in advance. If one point is absent, the grid is incomplete. If a point exists but has not yet been measured, the structure is complete but the required results are still insufficient. A zero measurement, an unknown value and non-applicability are not interchangeable. The reviewer sees the specific outstanding points and does not release the table for calculation prematurely.

A third screen selects a valve by working fluid, nominal diameter and pressure. Some combinations point to a particular design; others have not yet been defined. This is a coordinate map: an empty cell does not prove that the valve is technically prohibited or does not exist anywhere. If the enterprise wants to use it as a complete list of permitted combinations, it separately declares the scope, completeness and authorization rule.

### How the result is preserved

A released calculation retains the edition of the reference table, grid or map it used. Adding a new temperature or valve does not automatically expand the old basis. If the map identifies only a valve design or engineering revision, its content is selected separately afterward; the map does not become a second hidden revision selection mechanism.

This storage serves more than files: the application and agent must quickly obtain a slice, an individual point or a reverse list of uses. But an index alone does not prove adequate speed at production scale. Acceptance includes growth in row counts, different filters and concurrent reads.

## Example 6. Replacing a drive as a set

### Production need

A pumping station is allowed to replace its original motor and coupling with the set “new motor, adapter plate and a different coupling.” The authorization describes the entire alternative. An order for a northern site selects this set, while an order for the standard variant retains the original. The replacement scheme is shared; order decisions differ.

The user sees which roles in the original set map to specific positions, what will be removed, what will be added and which quantities will change. Applying only the motor while omitting the required plate is not allowed. A required adjacent controller may be a compatibility condition without automatically becoming a part to remove or replace.

### Why validation does not end with object selection

The reference data identifies the motor, converter and cable of the required category as compatible. However, the wiring scheme has changed in a particular published state of the motor. The approved alternative is therefore selected first, the required revisions and content are then determined, and the final complete combination is checked afterward. Successful checks of each pair do not prove that the entire trio meets the mandatory rule.

If a source system alternative rule belongs to a particular revision of the original part, that basis must first be established. It must not be claimed that selecting an alternative always precedes every selection of the original revision. Revision selection for the new component still uses the ordinary mechanism; a compatibility error does not trigger a hidden search through old revisions until one happens to work.

The fixed set for a particular approval or handover retains the selected alternative and exact supporting inputs without freezing all subsequent work on the order. Actual installation of the new motor is registered later as a separate fact. Separating the proposal, decision, validation and execution makes the result understandable and verifiable.

## What the examples share

| Production need | Interlink's response |
|---|---|
| Distinguish the product, engineering revision and exact content | Separate levels; saving work does not substitute for publication |
| Store structure and effectivity | A dedicated typed relationship for the structure position |
| Evolve the model without disorder | A verifiable description, managed migration and three rates of extension |
| Transfer the enterprise's active data | Preservation of meaning, stable identifier mappings and verifiable user scenarios |
| Support automation at scale | Shared read and change paths, snapshots and data provenance |
| Develop a digital twin | Physical units, lots, position lineages and facts with retained history |
| Use engineering tables without manually inspecting a file | Indexed rows, complete grids and coordinate maps with different rules for missing entries |
| Select a permitted design alternative | A replacement scheme, an order-context decision, validation of the whole combination and separate application |

## Validation criteria

1. Each example is reproducible in a pilot vertical slice without manually bypassing the model.
2. Domain constraints actually operate in the database rather than existing only in documentation.
3. After a model change, old data remains readable and unambiguous.
4. The verification structure and where-used results match the agreed reference.
5. Bulk agent processing follows the same access rules, validation and audit.
6. The actual configuration on a given date can be reconstructed without rewriting history.

## Implementation status

The compiler, module assembly, application-tool generation and evolving physical-schema and transition-planning tools already exist. Full operations under the new model, installation, tabular datasets, replacements, existing-data migration and digital twins still require implementation and end-to-end acceptance. These examples define a validation program, rather than declaring the entire path complete.

## Related documents

- [[Type-system capabilities|Data-type-system-capabilities]]
- [[Extensibility and configuration|Data-extensibility]]
- [[Migrating an existing database|Data-migration-strategy]]
- [[Developing digital twins|Data-digital-twins]]
- [[Indexed and multidimensional tables|Tabular-data]]
- [[Approved replacements|Allowed-replacements]] and [[compatibility|Compatibility-matrices]]
