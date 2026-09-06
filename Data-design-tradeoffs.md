# Architectural approaches and tradeoffs

Interlink is built around a verifiable domain model, typed storage, managed changes and exact decision evidence. This page explains why these approaches were chosen, what benefits they are intended to provide and which limitations must be accepted.

**This describes the target architecture, rather than measured performance already achieved.** Working parts and missing mechanisms are listed in the [[readiness map|Data-status-risks-acceptance]].

## Model flexibility and explicit storage

An enterprise acquires new data types and additional properties. At the same time, bulk searches by material, mass, variant and status need to remain predictable.

Core types are described in a verifiable model and materialize in real PostgreSQL tables and typed columns. Infrequent additional properties can begin as managed typed extensions. If a field becomes widely used, it can be promoted to the core model through migration and closure of the old write path.

The cost is that the core schema cannot be changed without control during operation. A change needs model comparison, dependency checks, a transition plan and confirmation of the result. [[Extensibility|Data-extensibility]].

## Comparing approaches by task

| Task | A possible simplified approach | Interlink's decision and its cost |
|---|---|---|
| New fields | Store arbitrary values without a strict model | Typed extensions; the type, permissions and development path must be defined |
| Frequent queries | Reconstruct the object from generic values each time | Domain columns and indexes; schema changes must be managed |
| History | Keep only the latest record and a message log | Exact states and retained evidence; storage volume and historical reading requirements grow |
| Collaboration | One shared mutable original | Independent workspaces with conflict checks; differences need a resolution process |
| Shared viewing | Tie reading to one publication package | Independent contexts; their assignments must be managed explicitly |
| Model changes | Edit every production database separately | Verifiable delivery and controlled migration; a test environment and installation procedure are needed |
| Integration | Copy data and permit writes in both directions | An explicit owner for each area; stable mappings and an exchange contract are needed |
| High load | Accelerate reads without considering context | Batch operations and correct result reuse; permissions and precision are conditions for reuse |

## Why a relationship graph does not determine storage

Engineering data form a network: a product is linked to documents, requirements, materials, changes and orders. Users need forward and reverse traversal, impact analysis and an explanation of the selected path.

In the target architecture, relationships have their own types and constraints, and supported traversals are translated into relational plans. This allows search to remain consistent with referential integrity, permissions and revision semantics. Long, highly branching traversals need measurements, bounded results and explicit stopping rules.

An additional search or graph representation can be a derived projection. It must not silently become a second owner of domain data. [[Search and traversal|Data-search-and-queries]].

## A workspace is distinct from publication

A designer and manufacturing engineer can view a future modernization together while releasing documents in different stages. A workspace therefore stores unfinished data, a context defines selection, a package describes actions, and an atomic publication set determines the required atomicity.

The cost of this separation is additional internal concepts. The user interface should present understandable actions and consequences, rather than require manual management of every technical object. [[Change package|Change-package-concept]].

## A reference table, complete grid and map are not interchangeable

A fastener table stores manufactured sizes. A test grid must account for every declared point. A material-and-medium map returns only explicitly defined correspondences. The same tabular display does not remove these different requirements.

Interlink's approach uses shared typing, indexing, editions and provenance, with different completeness and selection rules. Replacement authorization and compatibility add domain meaning on top of data; a green cell does not record a replacement that has been performed. [[Tabular data|Tabular-data]], [[Compatibility|Compatibility-matrices]].

## Domain-specific mechanisms connect to a shared foundation

A hydraulic cylinder design needs engineering revisions, a product structure and release. A warehouse's contact details need safe record changes. A measurement result needs registration of a fact and a linked correction.

Types, authority, integrity, provenance and conflicts remain shared. Forcing an engineering lifecycle on all three cases would complicate implementation without adding a useful guarantee. [[Domain requirements|Domain-requirements]].

## Four practical examples

### A new hydraulic cylinder type

The model owner declares dimensions, permitted pressures, materials and relationships to drawings. The validated model should generate consistent storage structures and application contracts. A field list does not, however, automatically create the hydraulic cylinder approval process: its rules and user interface are designed separately.

### Extending a machine record

The service department introduces an infrequently needed preservation conditions field. Type and authorization checks already apply while it is an extension. When bulk reports need the field, it is promoted to a core column. The value and history must not split into divergent versions across old and new storage.

### A million repeated agent reads

Two agents open the same pumping station, but the first can access the motor design, while the second can access only released documents. Reusing the first read result must not expose working data to the second agent. For an operation that requires evidence, the basis actually used is retained, rather than only the cache configuration.

### Traversing a production line structure

A specialist investigates which units are affected by a drive change. Traversal accounts for relationship types, selected revisions, cycles and permissions. The result must distinguish an inaccessible area from relationships that are actually absent. An incomplete set returned quickly cannot be labeled a complete impact analysis.

## Boundaries and validation criteria

- The initial physical dialect is PostgreSQL; portability to other database management systems is not claimed as ready.
- A typed schema does not replace validation of the entire command, permissions and coordinated change.
- An exact reference is useful only while data, files and the means of reading them are retained.
- Derived indexes and caches must have explicit currency and recovery rules.
- Application interfaces, workflows and industry compliance need their own implementation.
- Load metrics are tested on scenarios with the same results, permissions and precision requirements.

Every decision needs a normal example, a failure case and an operating cost. The architecture is considered demonstrated in a given area only after end-to-end validation, rather than after tables or a diagram have been created. [[Implementation status|Current-state-and-roadmap]].
