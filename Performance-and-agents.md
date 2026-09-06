# Performance: human work and agent cycles

Interlink must remain usable for designers while automated workers check structures, trace the consequences of changes and prepare proposals alongside them. The aim is not the highest possible request count at any cost, but predictable operation while preserving access control, complete results and an explainable history.

This page describes the **target approach and its verification program**. Typed-storage components are already being developed as part of the foundation. The complete agent mode and target performance have not yet been confirmed by end-to-end load testing.

## Why the workload will change

A designer opens a pump, examines a few positions and considers a decision. In the same time, an agent may expand hundreds of structures, check bearing usage in orders, read documents and call helpers. Useful work includes more than search: it must also retain exactly which data was read and what supports the proposal.

Quick record views and human commands will coexist with long traversals, file processing and bulk checks. If every operation receives the same priority, background analysis can make the human user interface practically unusable.

The host application must therefore limit concurrent runs, work volume, retries and the cost of retaining evidence. Interlink must support bounded queries, cancellation and predictable domain operations. The future Alvatune is envisaged as a separate system for managing agent cycles: schedules, budgets and worker allocation belong there, rather than becoming hidden responsibilities of the object core.

## Architectural foundations

### Domain types materialize as real tables

The definition of a “pump” type does not remain merely a form setting. In the accepted approach, it corresponds to a typed database structure: numbers are stored as numbers, dates as dates and relationships as verifiable references. Indexes, auxiliary structures for fast lookup, are selected for frequently used conditions.

For example, a search for pumps in a given flow-rate range at a particular site can use the corresponding fields and indexes. It need not reconstruct all pump properties from universal “object — property name — value” rows and determine their meaning on every request.

This gives the database more information for choosing an efficient query execution method. But real tables do not mean “everything is always fast”: a large number of relationships, an unsuitable index or a complex condition still carries a cost. Indexes occupy space and increase write cost; automatically indexing every property without checking its benefit is not planned.

Indexed reference datasets and multidimensional data need the same approach: the system should retrieve the required range of values without necessarily exporting the entire table as a file. See the [[Data guide|Data-guide]] for the overall picture.

### Bounded batch processing

When the properties of a hundred bearings are needed, reading a bounded group together is advantageous. Structure expansion can process the next part of a traversal together. This reduces the overhead of individual calls.

Batch execution does not weaken checks. Permissions, reference precision, integrity and mandatory operation history remain in force. Bulk processing does not become a special administrative route around ordinary rules.

### Rereading an exact result

A released order should be read from its exact retained structure. Repeating selection using today's designated main revisions is not only costly but incorrect: it would change the meaning of the old order.

A live structure is calculated under declared conditions; a historical configuration is read from its retained exact evidence. If a required old file is unavailable, the system shows the retention limitation rather than substituting a new one for a quick answer.

### Streaming

A large report can be read in pages and processed sequentially to limit memory use. But the first hundred rows do not prove that the part has no other uses. An error on the third page must leave the result incomplete.

An official complete result requires declared completeness and a consistent snapshot. Pages read at different moments must not silently be presented as one unchanging observation. Receiving the first page also does not guarantee that the search itself is inexpensive: large sorts and traversals require limits of their own.

## How safe bulk analysis works

```mermaid
flowchart TD
    A["An engineer defines the goal and scope"] --> B["The application assigns a priority and work limit"]
    B --> C["Interlink reads permitted data"]
    C --> D["Delivered evidence and completeness are retained"]
    D --> E["The agent prepares a proposal"]
    E --> F["Application undergoes a separate check"]
```

Reading and proposing do not yet change the product. In evidence-retaining mode, the material read is retained before delivery to the agent. Lengthy reasoning must not hold a database write operation open. Before a change, current authority and the conditions whose freshness the selected command requires are checked again.

The future user interface should show the permitted analysis scope, progress, result limit, limitations that may be disclosed and proposal state. “100 of 800 positions checked” is more useful than a generic green indicator, provided all 800 positions fall within a known scope authorized for that message. An incompleteness indicator must not reveal the number or names of hidden objects or why they are restricted.

## Safe reuse of results

A cache is fast intermediate storage for reusable results. A search index is a prepared representation for search. Neither becomes a second independent owner of domain data.

A result may be reused only when its applicability is known: which conditions, data and rules influenced the answer. Even an immutable drawing can become unavailable to an employee after permissions change. An old cached answer does not override a prohibition; this also applies to document excerpts, result counts and explanations.

An index may lag behind its source. Exploratory search can allow this with a clear freshness indication. For a mandatory “no blocking issues” check before release, an old search answer is insufficient: the condition is checked against authoritative data and protected against concurrent change.

```mermaid
flowchart TD
    A["A prepared result is found"] --> B{"Are its scope and freshness suitable?"}
    B -->|"No"| C["Read a suitable source again"]
    B -->|"Yes"| D{"Is delivery currently permitted?"}
    C --> D
    D -->|"Yes"| E["Deliver with a completeness explanation"]
    D -->|"No"| F["Refuse without disclosing restricted information"]
```

Acceleration must not change the answer's meaning. A prepared result passes applicability and current-access checks; stale or restricted information is not mixed into a decision for the sake of speed.

## An agent has no special privileges

A person, external system and agent must use verifiable domain operations. An autonomous agent cycle, a manual run assigned by a person and a helper launched by another agent are distinct. A causal link to a manager or parent agent does not by itself transfer all their authority.

Every action requires an identified actual actor, permitted scope, assignment basis and exact operation meaning. Human confirmation is required where the process demands it; bounded autonomous work is also possible under an explicit policy. But neither autonomy nor approval removes current prohibitions or integrity checks.

## Three practical examples

### 1. Finding bearing usage before replacement

The designer of an RC-250 gearbox receives notice that a bearing is being discontinued. The designer asks an agent to find its usage in current products and open orders, and to show historical deliveries separately.

Interlink should use reverse relationship navigation, read results in bounded groups and retain the analysis evidence. Current usage is determined under the declared conditions; historical orders are read from their own exact configurations. One gearbox may occur along two different paths, and those occurrences must not be lost through simple “deduplication”.

The designer receives a grouped list with explanations and a completeness indication. If some orders are inaccessible or traversal stops at a limit, the agent does not claim to have found every use. Creating a change package remains a separate action. Benefit is measured by analysis time and the absence of missed uses.

### 2. Nightly checks of pumping stations

At night, several agents check materials, document completeness and drive compatibility across a series of pumping stations. In the morning, manufacturing engineers begin opening structures and applying changes.

In the target scenario, the host application reduces background concurrency and prioritizes interactive work. Interlink bounds the operations it supports: read size, traversal branching, execution time and result volume. If a long analysis is stopped, its result is marked incomplete, identifying which objects and checks were processed and which were not. That result cannot serve as a conclusion for the whole task.

A successful test is more than the number of stations checked overnight. In the morning, records must open within the agreed time, queues must not grow without bound, cancelled jobs must release resources, and a former worker must not be able to apply a late result after the job has been transferred to another worker.

### 3. Two agents change one control cabinet

One agent proposes replacing the variable-frequency drive; another proposes reducing cooling in the ST-500 machine tool's cabinet. Each option appears admissible on its own against the structure that was read. Together, they may violate thermal limits.

The proposals are retained separately. Application checks not only an individual record but also the shared conditions of the affected configuration. The first accepted change may require reassessment of the second. The engineer receives a conflict and a comparison, rather than an inadmissible structure silently assembled from both changes.

If the connection drops after application, the agent first establishes the outcome of the earlier operation. Resending must not create a second change. Disabling these checks to produce an attractive load-test result is not a system improvement.

## Domain requirements and scaling

User requirements remain: correct revision selection, exact order history, explainable limitations, change control and access separation. Agents do not receive simplified semantics different from those used for human work.

The planned approach to scale includes typed physical storage, defined query shapes, batch processing, exact configurations that can be reread and control of machine workloads. The expected effect is an **architectural hypothesis** that must be tested with indexes, settings, permissions and the installed modules taken into account.

Performance comparison requires the same domain task, data volume, hardware, permissions, completeness and retention. Comparing a complete evidence-based analysis in one system with a fast incomplete query in another does not establish an architectural difference.

## Load-validation program

Tests account for database size, structure width and depth, worker count and document-processing cost. Measurements cover not only average time but also infrequent slow responses, resource waits, errors, memory use, index lag and the volume of retained history.

Product acceptance requires that:

- different accelerated reading methods produce the same complete domain result;
- rising background load does not deprive people of the agreed service level;
- limits, cancellations and unavailable sources remain visible;
- revoked permissions apply to caches, search, files and explanations;
- concurrent changes do not violate shared constraints;
- retries after lost responses do not duplicate completed operations;
- the cost of retaining evidence is included in the test rather than excluded.

Numerical commitments will become meaningful after baseline measurements and agreement on enterprise scenarios. The next small tests validate the foundation's suitability; they do not establish readiness of an industrial Alvatune or the entire agent-driven PLM.

## Implementation status

The project has components for model definition and materialization of typed storage. Shared guarantees for reading, actions, recovery and mixed workloads are recorded as target-behavior requirements and need incremental implementation and testing. This page makes no claim of industrial performance already achieved.

Related explanations: [[Type system and data|Data-guide]], [[The shared object foundation|Object-foundation]], [[Agents and traceability|Agents-and-traceability]], [[Safe agent actions|Agent-safe-actions]], [[Current state and roadmap|Current-state-and-roadmap]]. For discussion of enterprise workloads, see [[Questions about agents and testing|Questions-agents]].
