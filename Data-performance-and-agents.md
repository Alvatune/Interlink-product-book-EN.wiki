# Performance, high workloads and agent orchestration

## Why the workload will change

A conventional PLM system serves people, integrations and background jobs. The planned Alvatune will add managed agent processes capable of sharply increasing machine activity. One user request can generate several parallel context reads, option comparisons, constraint checks, proposal preparations and repeat outcome reconciliation. The following sections describe architectural foundations and a test program, not industrial performance already demonstrated.

Agents must not gain a route around data controls, but they will significantly increase:

- the number of individual object and revision reads;
- the frequency of structure traversals and reverse searches;
- the volume of repeated queries against the same reference datasets;
- the number of model and authority checks;
- the number of short, competing change attempts;
- the stream of audit, event and correlation records;
- the need to retain exact evidence for significant decisions and actions, including the data and files read.

Interlink is therefore designed for highly concurrent machine orchestration as well as interactive record views.

```mermaid
flowchart TD
    A["User or process"] --> B["Alvatune agent run"]
    B --> C["Parallel object reads"]
    B --> D["Structure and dependency traversal"]
    B --> E["Rule and context checks"]
    C --> F["Action proposal"]
    D --> F
    E --> F
    F --> G["Typed Interlink command"]
    G --> H["Atomic write, audit and event"]
```

## Architectural sources of scalability

### Typed tables

A frequently executed query works with columns of concrete types for which PostgreSQL has statistics and specialized indexes. This reduces dependence on universal “object–attribute–attribute type” joins.

### Predictable query shapes

Planned queries use types, properties, relationships and conditions known to the system. The enterprise gains repeatable scenarios that can be measured and compared after a model update. Fast search must not silently change the domain result or bypass access checks.

### Indexes derived from domain meaning

Fast lookup structures are planned for structure children, where-used queries, workspaces, published content and snapshots. They are distributed across domain storage. The shared object registry provides addressing and checks that references belong to the correct scope, but does not collect every property in one universal table. Its cost is included in testing too.

### Streaming reads

A large list or structure should not have to be loaded entirely into memory just to view the first portion. Bounded results with continuation and separate ways to process large results are planned. However, continuation of an ordinary live query does not promise a single read time for all portions: a reproducible result requires an appropriate exact snapshot.

### Materialized snapshots

A large reusable structure can be retained as a sequential set of records. It can be loaded in full without repeating the recursive calculation. The business snapshot remains immutable; a technical representation used for acceleration may be rebuilt and does not replace the evidential result.

### Managed caching

An already computed result may be reused only with a compatible model, the same data scope and query conditions, and current permissions. A stale result must not be described as fresh. After a database restore or change to the installed model, matching table names do not authorize continued use of old results. The specific acceleration methods and their operation across multiple nodes still require implementation and verification.

### Optimistic concurrency

For a short write, the system compares expected and actual state and does not overwrite another actor's edit. Long-running engineering work uses separate workspaces and coordinated publication. Checking the complete configuration can reveal a conflict even between changes to different rows; in that case, the entire relevant operation is retried and rechecked, not only its final step.

### One controlled write path

A person, system operation and agent use domain actions subject to the same controls. Engineering publication, updates to operational records and addition of facts use different, appropriate ways of changing data, but nobody receives a direct bypass. Mandatory history, the operation receipt and external delivery jobs must be retained atomically with the change itself.

This matters when communication fails. If an agent receives no response, it must not assume that the operation did not happen and create a duplicate order handover. The original operation's outcome is reconciled first. This protection reduces both duplication risk and needless retry load.

## How high workloads are intended to be supported

Intensive searches over shared value tables and synchronization of several parallel data representations can increase query and write costs. Interlink provides for typed storage of known domain data, managed indexes and a consistent access approach. The choice must be tested against real queries, not judged solely by the appearance of the schema.

Interlink moves frequently used type semantics directly into the schema. For known types, the expected benefits are therefore:

- fewer joins when reading records and filtering;
- more precise statistics on value distributions;
- fewer branches between “read the universal path or a slice”;
- less global contention for the same tables and indexes;
- the ability to optimize one type without overloading all others;
- more predictable behavior as agent count grows.

This is the rationale for the chosen architecture, not a completed test report. Target figures are validated against fixed scenarios, volumes, access rules and hardware.

## Load-test program

The accepted plan covers:

- 10 thousand, 100 thousand and 1 million objects;
- 100 thousand, 1 million and 10 million structure positions;
- structure depths of 5, 25 and 100 levels;
- wide assemblies and repeated component usage;
- varying proportions of exact-state pins and extensions;
- individual reads, structures, where-used queries and quantity roll-ups;
- comparison of recursive calculation with a materialized snapshot;
- checking stable memory use during streaming reads;
- measuring index sizes;
- a scenario with one million physical instances and ten million historical facts for a future digital twin.

One test reference is a comparison of typical structural queries with a hand-optimized baseline. The 1.5× threshold recorded in the technical plan is a trigger for reconsidering the design, not a user-facing latency promise or the result of a comparison already performed.

The program must account for new workload shapes: reference-row lookup, checking completeness of a multidimensional grid, resolving a coordinate map and checking compatibility of a complete configuration. Checking every component pair does not replace a more complex overall constraint. Measurements must include correct results, the cost of mandatory checks, concurrent writes and the effect of agent jobs on human response time.

## Example 1. Ten agents analyze one machine tool

In the target scenario, agents check the structure, documents, suppliers and changes in parallel. The host platform limits work volume and priorities so that an engineer can continue interactive work. Consistent immutable data can be reread without recalculation, but every access checks current permissions. No agent changes an object directly; a significant proposal is linked to the exact evidence read.

## Example 2. Bulk where-used checks for gearboxes

A background operation checks one hundred thousand uses of a component. The defined reverse-search path finds the affected structures, after which the check processes the result in bounded portions. The host platform decides whether work may continue now or should be deferred for a production user. Testing measures both memory and correct handling of changes between portions; an official report uses a reproducible basis.

## Example 3. Rereading a released configuration

Several agents build reports for the same approved line. They read an immutable snapshot instead of expanding the graph again. This reduces the cost of repeatedly reading the same complex configuration and ensures the same result.

## Example 4. Competing pump-change proposals

Two agents propose changing the housing material based on the same published content. Their working proposals can coexist. Once the first is published, the second cannot automatically be applied against a basis that has already changed. The system shows a conflict or requires renewed preparation and checking. Even if another field changed, earlier approval must refer to exactly the content that will be published.

## Example 5. A stream of facts for a future twin

Millions of operational observations must not invalidate the cache for every engineering type. Cache dependencies are separated by type. High-frequency telemetry remains in an external time-series store; Interlink retains signal definitions and configuration-significant facts.

## Limits of the commitment

- Consistent reuse of results across multiple nodes still requires implementation and verification.
- Partitioning the largest tables is deferred until after the pilot stage.
- Bulk batch writes for operational facts are not implemented.
- PostgreSQL is the only target dialect at the current stage.
- Results depend on the quality of the model, queries and indexes.
- Industrial acceptance requires an agreed enterprise workload profile.

## Acceptance criteria

1. A load test runs at the declared volumes and publishes execution plans and memory measurements.
2. Typical queries are compared with a hand-optimized baseline.
3. Concurrent writes neither lose changes nor return stale cached results.
4. Streaming reads maintain bounded memory consumption.
5. A snapshot of a large structure is faster than repeated recursion under the target workload profile.
6. An agent receives no separate write path or permission bypass.
7. Requirements verification uses the same data and explicitly records the product configuration.

## Implementation status

Load volumes and criteria are recorded in the plan. Alongside the model and some application views, the current code already contains building blocks for the physical schema and migration planning. Complete commands, queries, revised storage, snapshots and the agent platform have not yet been accepted as one industrial system. A claim of superior workload performance remains a testable architectural hypothesis, not a published test result.

## Related documents

- [[Physical materialization|Data-database-materialization]]
- [[Requirements verification|Data-architecture-decisions]]
- [[Digital twins|Data-digital-twins]]
- [[Agents and traceability|Agents-and-traceability]]
- [[Safe agent actions|Agent-safe-actions]]
- [[Tabular data|Tabular-data]]
