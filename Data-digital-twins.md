# Development toward digital twins

## Why the type system already provides the right foundation

A digital twin is more than another equipment record. For an industrial product, it must connect:

- how it was designed;
- which configuration was released;
- what was ordered;
- what was actually manufactured;
- which physical instances and lots were installed;
- what changed during operation;
- which signals and observations belong to a particular unit.

Interlink's target architecture connects stable objects, engineering revisions and their exact content, structure positions, physical instances and immutable facts. The type system can therefore provide a structural foundation for a twin without a second incompatible object core. This is a development direction, not a claim that a service system is ready.

```mermaid
flowchart LR
    A["As-designed"] --> B["As-released"]
    B --> C["As-ordered"]
    C --> D["As-built"]
    D --> E["As-maintained"]
    F["Position lineage"] --> A
    F --> D
    G["Physical instances and lots"] --> D
    H["Historical facts"] --> E
    I["Signal catalog"] --> E
    J["External telemetry"] -.-> E
```

## The first target kind of twin

The accepted direction is an **instance twin**: a digital representation of a particular physical unit with a serial number, connecting its as-designed, as-built and as-maintained configurations.

A complete operational platform with high-volume telemetry remains a later direction. But the boundaries it needs are tested earlier: a physical unit is not an engineering revision, a fact is not a plan, and an event date is not the date the information became available. These distinctions cannot be deferred until the core is finished in the hope of adding them without reworking history.

A process twin for managing human and agent work is another possible development. It could draw on process definitions, action provenance and exact contexts. Merely storing those data does not create a process prediction model or a ready process-twin capability.

## What the foundation already provides for

### Stable identity

A single portable identifier enables links between PLM, manufacturing, service and external platforms.

### Position lineage

A particular structure row belongs to particular parent content. A historical row must not be deleted merely because it no longer exists in newer content. Position lineage connects successive representations of the same place in the design and helps compare releases. Yet the same place within a reused assembly can occur several times in a machine: installation must identify the particular structure occurrence, not just the shared lineage.

A functional location exists separately, such as the “standby pump in the cooling circuit”. One serialized pump occupies it today and another tomorrow. This location is neither a serial number nor automatically the same row in the design structure.

### Exact snapshots

A snapshot retains a configuration that can be substantiated, rather than today's calculation. It provides the basis for comparing as-released, as-ordered and as-built configurations.

### Human and agent provenance

In the target system, a significant operation retains its actual actor, authority, run and evidence used. An agent can act autonomously in an authorized cycle or under an assignment from a person or another agent; these cases remain distinct. For an auditable twin, this is part of trust in the data, not merely a name in a log.

### References to definitions

Stable type and signal definitions can be addressed from data and external stores in the same way across deployments.

## What still needs to be added

### Physical instances, lots and genealogy

An executable domain model is needed for physical units, manufacturing and supply lots, and component installations and removals. Its main distinctions and connection to the order workflow are already described in the plan. A physical-instance record may exist before manufacture, for example for planned units in a production order. The record and a serial identifier alone do not prove that the object has been manufactured or installed: the corresponding facts are required.

### Historical facts

Facts with event time and recording time need their own storage rules: installation, removal, measurement, membership, state and accumulated usage. Correcting an erroneous work record creates a new linked assertion rather than silently rewriting the original. Operational changes must not clutter engineering revisions.

Facts provide the answer to “which configuration do we consider to be in effect?” If records contradict one another or are missing, the answer must show uncertainty rather than fill in a convenient history. The unit's fitness for operation is checked separately: an exact configuration is not yet permission to start it.

### An extended snapshot form

An as-built snapshot must retain the actual target at a position: the particular physical instance, lot, authorized deviation and provenance.

### Signal catalog

Signal type, physical dimension, unit, range and associated asset must be defined in the shared model. High-frequency samples themselves remain in an external time-series store.

### Bulk ingestion

Operational data needs managed batch ingestion, protection against redelivery and a clear result when an external system partially fails. Processing scale and partitioning of the largest tables are chosen according to measured workloads; they do not become a mandatory cost for every small installation.

## Why Interlink does not need to store all telemetry

PLM semantics are strongest where revisions, configuration, provenance and exact history matter. Millions of measurements per second require specialized time-series storage. The appropriate boundary is:

- Interlink defines which signals exist and what they relate to;
- the external platform stores measurements;
- the stable identifier of a signal, physical instance or position lineage connects the two;
- configuration-significant events return as historical facts.

Interlink therefore does not turn into a supervisory control and data acquisition system for equipment, commonly called SCADA, while the telemetry platform does not become a second source of truth for the design.

## Example 1. A serialized pumping station

The physical station instance is linked to its order and released snapshots. For every motor and seal, the actually installed physical instance or lot is known. A warranty claim can be traced from the serial number to the drawing revision and replacement authorization.

## Example 2. Replacing a motor during maintenance

The as-built state retains the original motor. The service team records removal of the old motor and installation of the new one, linking both facts to the specific physical instance, location and repair basis. These facts neither change the original manufacturing record nor create a new engineering revision of the station.

Suppose the repair took place on 3 September and its work record arrived on 8 September. The answer to “what was installed on 5 September according to what we know now?” includes the late record. The answer to “what did the dispatcher know on 5 September?” does not yet include it. If an incorrectly specified motor lot is corrected on 9 September, the original entry, correction and reason remain. This makes it possible to examine the dispatcher's decision without replacing the past with today's knowledge.

## Example 3. Bearing-assembly vibration

The model declares a vibration signal with its physical dimension, unit and links to a particular assembly and sensor. An external store receives the values. An Alvatune agent analyzes a selected interval and creates an inspection proposal. To substantiate the decision, the exact configuration basis, limits used, sensor information and a usable reference to a retained measurement dataset, or a consistent snapshot of the required data, are retained.

An ordinary link to the “latest measurements” is unsuitable: tomorrow the interval will shift, calibration will change and the sensor will be replaced. If required external data later becomes unavailable under retention rules, history must identify which original measurements are unavailable and which conclusions can therefore no longer be rechecked. A retained description of the decision does not justify claiming that missing measurements have been retained.

## Example 4. Recalling a bearing lot

A supplier lot is linked to actual gearbox instances. Following the supplier's notice, the system finds all affected machines, their current installation locations and service organizations.

## Development stages

1. During core redesign, test exact references, immutable facts, the two times and addressing of a particular position occurrence. These architectural checks do not wait for a completed digital twin.
2. In a small end-to-end example, connect the design basis, planned physical instance, manufacturing fact, installation, late work record and correction. Order planning and execution scenarios must be checked as part of this.
3. Develop domain modules for physical units, lots, repair and genealogy. Do not present a complete service product as a mandatory part of the object core itself.
4. Connect the signal catalog and an agreed method for retaining external decision evidence.
5. Test growth in fact volume, concurrent operations and recovery after repeated delivery of information.
6. Introduce large telemetry streams, remaining-life prediction and industry-specific user-facing tools in separate, justified stages.

## Acceptance criteria for the first twin

1. A physical instance is linked to its exact design and order basis.
2. An actual-configuration position can be addressed consistently across revisions.
3. As-designed, as-built and as-maintained configurations do not overwrite one another.
4. A replacement has a period, reason and author.
5. A supplier lot can be traced to every physical instance.
6. Telemetry is not duplicated in Interlink's domain tables.
7. An agent decision can be reconstructed from exact context and provenance.

## Implementation status

The instance-twin direction has been accepted; the current architecture describes physical instances, lots, functional locations, facts, their corrections and the two times in detail. Early checks of these boundaries belong to foundation development and coverage of mandatory order scenarios. Complete manufacturing, service, telemetry and forecasting applications are subsequent domain stages, not capabilities already implemented.

## Related documents

- [[Development toward digital twins|Digital-twins]]
- [[Physical instances, lots and actual configuration|Order-units-lots-as-built]]
- [[Performance and agents|Data-performance-and-agents]]
- [[Exact evidence for an agent decision|Agents-and-traceability]]
- [[Other industries and domain-neutral data|Multidomain-scenarios]]
