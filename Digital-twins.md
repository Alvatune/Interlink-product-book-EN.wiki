# Development toward digital twins

In Interlink's concept, a digital twin is a connected representation of a particular product or operational asset: its design, actual configuration, work history, measurements and calculation models. It is not another record into which all information is copied, nor is it necessarily a three-dimensional model.

The goal is to answer a practical question: **what exactly is this physical instance, why do we believe that, and what evidence was available when the decision was made?** A complete service system and industrial digital twin have not yet been implemented. The following describes the accepted foundation boundaries and the direction of further development.

## First distinguish the design, physical instance and installation location

The NC-80 pump design describes what a pump should be. The pump identified as “NC-80, manufactured in 2026, serial no. 0042” is a particular manufactured object. The “standby pump in the second cooling circuit” is a function within a system. Physical instance no. 0042 performs it today; after maintenance, another instance may do so.

These subjects retain independent histories. Replacing a serial number in an old record does not record installation of a new pump. Nor should moving a unit to a neighboring site create a new engineering revision.

| Distinct subject | Question it answers |
|---|---|
| Design definition and its engineering revision | What design is specified? |
| Exact released configuration | Which content was officially retained? |
| Order configuration | What had to be manufactured or delivered? |
| Physical instance | Which particular manufactured object are we tracking? |
| Material or component lot | From which physical lot do the material or components originate? |
| Functional location | What role must the installed object perform? |
| Installation, repair or measurement fact | What happened, according to whose information, and on what evidence? |

Serial identifiers and lot numbers have an origin scope: the same string used by two manufacturers does not identify one object. A room, a functional role and physical equipment are likewise not merged into a universal “location”.

## As-designed, as-built and as-maintained

The design structure describes an admissible engineering solution. A production order specifies which solution must be implemented. The actual configuration is derived from accepted information on manufacture, installations, removals and corrections. Operation adds maintenance history.

Publishing a new drawing does not itself change a pump already manufactured. Permission to replace a bearing does not prove that it was replaced. Even a “work completed” message may require acceptance of evidence before it can support the accepted actual configuration.

```mermaid
flowchart TD
    A["Exact design configuration"] --> B["Manufacturing or repair assignment"]
    B --> C["Execution and source reports"]
    C --> D["Check evidence and discrepancies"]
    D --> E["Accepted execution facts"]
    E --> F["Actual configuration on the selected date"]
```

This is a transition between different kinds of evidence, not an automatic conversion of a plan into a fact. Information about a deviation from the design must be retained without retroactively approving the deviation. Deciding whether equipment may continue in use remains a separate domain decision with its own authority requirements.

Continuity of significant positions is retained for structure comparison. For example, the “standby pump drive” position can be linked to the design and the actual installation. But a name or row number alone is insufficient: a system may contain two identical assemblies. Exact evidence must distinguish the particular occurrence within a retained structure. The functional location remains a separate operational subject, not merely a row in the design structure.

## Two times: what happened and what was known

A repair can happen before the system learns of it. The plan therefore distinguishes **event time** from **the time information was recorded**.

A bearing was replaced on 3 September, the work record arrived on 8 September, and an incorrect lot number was corrected on 9 September. Two different answers are needed:

- “Which bearing was installed on 5 September, according to what we know now?” includes the late work record and its correction.
- “Which bearing did the dispatcher believe was installed on 5 September when making a decision then?” does not use information that appeared only on 8 and 9 September.

Both answers are useful and can differ without either being wrong. The first reconstructs the actual history using current knowledge. The second explains the earlier decision without introducing information from the future.

A correction creates a new linked assertion with a reason, rather than rewriting the original work record. Interpretation rules determine which reports are accepted, which have been corrected and which contradict each other. If the evidence is insufficient, the right result is “unknown” or “requires reconciliation”, rather than an arbitrarily chosen latest record. An exact historical result retains the facts used and their interpretation rules.

## How the user will work

A maintenance supervisor starts with a particular physical instance or functional location and a maintenance assignment. The supervisor sees the design basis, accepted actual configuration, current restrictions and work scope. Incomplete information must be visible before a decision is made.

After the work, the supervisor records what was removed and installed, the event time, actor, serial numbers or lots, procedure used and supporting documents. Depending on the process, an authorized actor either accepts the information or routes it for review. A recorded fact does not silently become an editable note.

```mermaid
flowchart TD
    A["Open the physical instance and work basis"] --> B["Specify the removed and installed assemblies"]
    B --> C["Add time and evidence"]
    C --> D{"Are the evidence and authority sufficient?"}
    D -->|"No"| E["Route for reconciliation"]
    D -->|"Yes"| F["Accept facts under the process rules"]
    F --> G["Update the view of the actual configuration"]
```

A failed check does not justify losing the report: with the necessary permission, it is retained as source evidence or a nonconformity. But it must not silently gain the status of an accepted installation. The service or manufacturing module defines the specific review route.

If two actors record different pumps at a location intended for one unit, the system must detect the shared location conflict. After a lost response, a retry does not create a second installation: the original operation's outcome is established first. For an external contractor, message receipt and acceptance of the fact are also distinct.

Useful views in the target interface include the configuration on a date, an event timeline and a comparison with the design. From a discrepancy, the user should be able to open the work record, procedure, exact configuration, source and acceptance decision. This is the required user experience, not a claim that the screen is ready.

## Three mechanical-engineering examples

### 1. Replacing a pump while preserving the location's independent history

At a pumping station, NC-80 pump no. 0042 performs the standby function. It is removed for repair and replaced by no. 0078 of an admissible design. The supervisor links the removal to the earlier installation, records the new physical instance and specifies the actual time.

The location's history now shows two pumps in sequence. The history of no. 0042 continues: removal, repair, testing and installation elsewhere. The history of no. 0078 does not inherit the repairs of no. 0042. The station design does not receive a new engineering revision simply because physical instances changed.

If the work record arrives late, the system refines its view using current information while preserving the ability to see earlier knowledge. If a contractor reports a conflicting installation of another pump, reconciliation is required: two reports do not become two “true” sole pumps at the same location.

### 2. Recalling a bearing lot across a series of gearboxes

A supplier reports a defective lot used in RC-250 gearboxes at two sites. Some gearboxes are still in stock; others have been delivered to customers; some have already had their bearings replaced during service.

The responsible specialist starts from the supplier lot. Provenance and installation facts lead the system to specific gearboxes, delivery documents and locations of use. It then shows historical usage separately from presumed current presence. A bearing removed a month ago must not remain in the current actual configuration merely because it appeared in the original order.

The specialist prepares the inspection or recall scope; the corresponding action undergoes its own approval. The supplier's report does not create a removal event. If one gearbox lacks a reliable service record, it is marked for investigation rather than silently excluded from the risk.

For heats, blanks and reprocessing, input and output lots, operations and quantities are also linked. Splitting a heat belongs to the history of physical provenance, not to a branch of engineering revisions. A fast genealogy index helps search, but facts and corrections remain the evidence.

### 3. Compressor diagnostics after a sensor change

Compressor vibration is rising. An agent receives a defined measurement interval, calibration, exact actual configuration and diagnostic-model version. It proposes an unscheduled inspection of the bearing assembly.

Later, the sensor is replaced, the warning threshold is refined and the model is updated. The proposal must still open its earlier evidence, not today's chart using new coefficients. The permitted representation of the interval, provenance, units, processing procedure and completeness limitations are retained.

A forecast of “about 300 hours of remaining life” remains an estimate under a particular model, not a fact about a future failure or automatic permission to operate. An engineer reviews the proposal and, if needed, issues an inspection assignment.

If some measurements are lost or the old interval is no longer available, the system identifies which evidence is unavailable and what cannot be checked by recalculation. It does not present a new calculation as the original. Here, the twin's value is the ability to check a decision's evidence, not a promise of infallible diagnostics.

## Measurements and calculations remain in specialized systems

High-frequency measurements are best kept in a specialized time-series system. Calculation models and simulators can also remain external. Interlink is planned as the place that connects domain evidence: which physical instance was observed, what measured it, which calibration was in force, which interval and model were used, and what conclusion was reached.

A link to the current chart page is insufficient for investigating an earlier decision. Where evidence is required, the exact permitted interval or its representation is retained together with the meaning of the read. Not every stream needs to be copied in full: retention depth depends on purpose, permissions and enterprise policy.

A calculated estimate, a measurement, a human observation and a decision to authorize use have different bases. Links between them do not prove forecast accuracy, compliance with an industry standard or certification of the installation.

Interlink need not own all primary information. An external PLM may own the design, a manufacturing system the manufacturing fact and a service system the completed work. Integration preserves the provenance and precision of received data. Simultaneous commitment of changes across external systems cannot be promised without a contract that provides for it.

## Which requirements must be met and what is added

Physical instances, lots, orders, modifications and related documents are part of the mandatory scenario program. They cannot all be deferred under the label “future digital twin”. Results are verified against concrete enterprise data and processes.

Development directions include explicit separation of design, physical instance and functional location; two times in historical reads; exact evidence for external observations and agent conclusions; and independent histories of physical transformations and long-lived assets. Each direction needs its own working scenarios and acceptance criteria.

In construction, the same foundation connects a functional system, a room and replaceable equipment. In food manufacturing, it connects a formulation, raw-material lots, transformation and sample testing. In logistics, it connects package contents, repacking and movement. A measurement or cargo movement need not receive a fictitious engineering revision. See [[Scenarios across industries|Multidomain-scenarios]].

## Historical facts and retention

Retaining a file alone is insufficient for investigations years later. Units, reference codes, transformation rules used and a way to read the old format are needed. Retention is checked periodically, not assumed to last forever after the first write.

A historical view checks the reviewer's current permissions. An actor's former authorization or a retained signature explains the past decision but does not automatically open the archive to someone who cannot read it today. Possession of retained evidence also does not authorize sending it to an external recipient.

Immutable history does not mean indefinite retention of sensitive data. The enterprise defines retention periods, retention holds and deletion authority. If required content is disposed of through an authorized procedure, a truthful record of the availability boundary remains. Promising the same full reproducibility after losing a necessary file would be incorrect.

For medical devices, nuclear infrastructure and other regulated domains, purpose, evidence requirements and system approval are determined by separate profiles and checks. This plan sets no universal retention periods and promises no certification.

## Development stages

The next tests should validate exact records and references, the distinction between records and facts, protection of shared constraints, retention of late corrections and safe retries. A narrow lot or service-record example tests the foundation's suitability before a large application is built.

The next needs are domain records for physical instances and lots, interpretation of the two times, reproducible views of actual configurations, service commands and integrations. Complete diagnostic models, industrial telemetry and a digital-twin user interface are developed on top of these foundations. They do not become a mandatory part of every Interlink object.

Product acceptance must show that:

- two physical instances and one location have independent, linked histories;
- a late work record produces different, explainable answers about actual state and earlier knowledge;
- a correction preserves the original evidence and its reason;
- a defective lot can be traced to real physical instances, with history gaps visible;
- replacement permission is not presented as installation, or a design release as a completed upgrade;
- conflicting installations and retries after lost responses do not corrupt history;
- diagnostics open their earlier evidence or identify which source materials are unavailable and why.

## Open product choice and implementation status

The first complete scenario still needs to be chosen with users: lot recall, warranty service, repair control or comparison of design with actual installation. This will define a useful implementation scope, but does not remove the already mandatory scenarios.

Exact references, history, physical instances, lots, service and retention are described as target-behavior requirements and module plans. A schema or a small test does not establish a ready industrial twin. Alvatune is envisaged as a separate application for managing agent work; it can use these data, but does not automatically replace a manufacturing or service system.

Related pages: [[Physical instances, lots and the actual order configuration|Order-units-lots-as-built]], [[The shared object foundation|Object-foundation]], [[Agents and traceability|Agents-and-traceability]], [[Performance and agent workloads|Performance-and-agents]], [[Current state and roadmap|Current-state-and-roadmap]], [[Questions about further development|Questions-agents]].
