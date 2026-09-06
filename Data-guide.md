# The Interlink type system and data structure

<a id="section-purpose"></a>

## What this section covers

This section explains how Interlink turns an enterprise's domain model into an extensible, verifiable and efficient system for storing engineering data. It is intended for product specialists and enterprise experts, architects of product lifecycle management (PLM) and computer-aided engineering systems (CAx), implementation leads and specialists who need to assess the capabilities of the future platform, rather than program syntax.

The central idea is simple:

> The enterprise model is validated as a single description. In the target physical schema, known types become real PostgreSQL tables, attributes become typed columns or specialized value tables, and relationships become tables in their own right, with constraints and indexes. This allows the domain to grow while retaining consistent rules for storing and working with data.

This approach preserves the richness of PLM modeling while moving a substantial part of validation from late execution to model release and the database itself. It provides a foundation for predictable queries, managed updates and greater concurrent load, which becomes particularly important as the number of background processes and Alvatune agents grows.

## A brief answer: what the enterprise gains

- A rich type system for products, documents, requirements, manufacturing processes, orders, relationships and other domain entities.
- Separate representations of the persistent object, engineering revision, its published content and unfinished working edit.
- Mutable operational records and immutable facts where engineering revisions are unnecessary.
- Type inheritance, typed relationships, product structures, tuples, reference datasets, references, computed attributes and measured attributes.
- A domain-specific language (DSL) for describing the model as a single declaration.
- Generation of physical tables, integrity constraints and indexes from the model, with further development for new domain contracts.
- Three planned, managed levels of extension: a version of the supplied model, permitted enterprise settings and typed runtime extensions.
- A future managed database migration process.
- Future detection of differences between the model, application representations and database.
- The ability to assemble one model from versioned domain modules.
- A foundation for a digital thread and digital twins of physical instances.

```mermaid
flowchart LR
    A["Enterprise domain model"] --> B["Validated description in a domain-specific language"]
    B --> C["Normalized model semantics"]
    C --> D["Real tables, columns and indexes"]
    C --> E["Typed application tools"]
    C --> F["Database change plan"]
    D --> G["Predictable storage and queries"]
    E --> G
    F --> G
    G --> H["PLM, Alvatune and future digital twins"]
```

The main point of the diagram is that tables, software contracts and migrations are not designed independently. They are coordinated results of one domain model.

## Combining flexibility and reliability

An enterprise needs to add new types and properties without constantly reworking the application core. It also needs reliable references, understandable constraints, fast search and controlled updates to production databases. Interlink addresses these needs through an explicit model and managed evolution of its physical representation.

The main decisions and the conditions for using them are:

| Question | Requirement | Interlink solution |
|---|---|---|
| Where does the core model reside? | Changes must be comparable and reproducible | In a versioned DSL and its validated release |
| How is a known type stored? | Data and its constraints must be explicit | In a typed table or a coordinated group of tables |
| How is a value's type checked? | An error is detected before the value is used incorrectly | By the compiler, command layer and database constraints |
| How does the enterprise extend the model? | Local settings must not break the shared contract | Through modules, permitted settings and typed extensions |
| How are environments compared? | Differences must be detectable | By version, model fingerprint, module composition and a discrepancy report |
| How are frequent field accesses accelerated? | Independent sources for one value must not appear | By managing the promotion of an extension into a core column |

Interlink's performance in production has not yet been demonstrated. The chosen architecture is intended to reduce specific costs of generic storage, strengthen referential integrity and make common queries more predictable. Numerical limits still need to be established through load tests with fixed data and operations; large reference datasets, deep product structures and frequent concurrent changes require separate tests.

<a id="different-data-forms"></a>

## Different kinds of data and their change rules

The first step is to establish which data the enterprise maintains and how it should change. A gearbox design needs a history of engineering revisions and published states. Contact details in a warehouse reference record can be changed with checks for concurrent edits. A measurement result is registered as a separate fact; a correction is saved as a new linked record. A report document prepared from measurements has its own preparation and approval procedure. These data use shared typing, relationship and access-control capabilities, but follow different change rules.

Tabular data that require search and indexing are planned as datasets in their own right, rather than only attached files. A fastener size series is stored as an indexed set of rows; a complete test table is a grid in which every declared point is checked; valve selection by medium, nominal diameter and pressure uses a map of explicitly defined correspondences. Approved replacements and compatibility constraints are described separately on top of these data. An empty map cell does not by itself imply either prohibition or permission.

Precision also extends to the basis of a decision. For an approved order or an agent action, retaining a revision designation is insufficient: the content used, relevant reference datasets, rules and means of reading them must be retained. A new reference dataset edition that has not yet been used does not rewrite the previous selection or automatically invalidate its approval. A new operation is checked against the current requirements for its purpose.

These topics continue in:

- [[The shared object foundation across industries|Object-foundation]] and [[examples beyond mechanical engineering|Multidomain-scenarios]];
- [[tabular data|Tabular-data]], [[engineering reference tables|Reference-tables]], [[multidimensional grids|Multidimensional-tables]] and [[coordinate maps|Coordinate-maps]];
- [[approved replacements|Allowed-replacements]] and [[compatibility matrices|Compatibility-matrices]];
- [[agents and decision traceability|Agents-and-traceability]].

<a id="section-contents"></a>

## Pages in this section

### Vision and capabilities

- [[Why the type system is the product foundation|Data-type-system-vision]]
- [[Domain constructs supported by the model|Data-type-system-capabilities]]
- [[The DSL as the language of the enterprise model|Data-model-language]]
- [[How types materialize in a physical database|Data-database-materialization]]
- [[Extensibility, enterprise settings and model evolution|Data-extensibility]]

### Scale and transition from existing systems

- [[Performance, high load and agent orchestration|Data-performance-and-agents]]
- [[Data architecture decisions|Data-architecture-decisions]]
- [[Existing database migration strategy|Data-migration-strategy]]
- [[Migration execution and proof of equivalence|Data-migration-execution]]

### Market and development

- [[Architectural approaches and tradeoffs|Data-design-tradeoffs]]
- [[Evolution toward digital twins|Data-digital-twins]]
- [[End-to-end mechanical engineering examples|Data-engineering-examples]]
- [[Implementation status, risks and acceptance criteria|Data-status-risks-acceptance]]

### How people work with the model

- [[How the enterprise model changes|Data-model-lifecycle]]
- [[How the model becomes a working system|Data-model-runtime]]
- [[Search, queries and relationship traversal from the user's perspective|Data-search-and-queries]]
- [[Model release package, installation and updates|Data-release-and-installation]]
- [[Enterprise settings and conflict resolution|Data-enterprise-settings]]
- [[How product specialists participate in migrating existing data|Data-migration-operating-model]]

<a id="reading-path"></a>

## Where to start reading

Product specialists are encouraged to begin with [[Why the type system is the product foundation|Data-type-system-vision]], [[How the enterprise model changes|Data-model-lifecycle]], [[How the model becomes a working system|Data-model-runtime]] and [[How existing data are migrated|Data-migration-operating-model]]. Data architects will find the pages on capabilities, physical storage, releases and settings useful. The pages on agents, search and digital twins are relevant to discussions of load and future development.

## An important readiness boundary

As of the documentation review on 6 September 2026, the project has a model compiler, module assembly and generation of typed application tools. The current development code also includes PostgreSQL physical schema generation, transition planning and model catalog checks. This goes beyond a language description, but is not yet a production-ready installation: the complete safe path for updates, query execution and domain changes, as well as the transition to new revision rules, still needs to be completed and accepted through end-to-end validation.

Indexed tabular datasets, coordinate maps, replacement and compatibility relationships, neutral record forms and exact agent contexts are established in the target architecture. Pages describing these mechanisms do not mean that they are already available in a finished user application. The current boundaries are collected in the [[maturity and acceptance map|Data-status-risks-acceptance]].

The pages in this section therefore describe the implemented foundation, the accepted target contract and product benefits that must be confirmed through an end-to-end demonstrator. Each page distinguishes status from the target promise.

## Main sources

- [[Why Interlink is being created|Why-Interlink]]
- [[The domain-specific model language|Model-language]]
- [[The object and data system|Object-model-and-data]]
- [[Extensibility and migration|Extensibility-and-migration]]
- [[Domain requirements|Domain-requirements]]
- [[Current state and roadmap|Current-state-and-roadmap]]
- [[How evidence and status are checked|Trust-and-sources]]
