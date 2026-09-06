# Interlink: a new foundation for engineering and object-based systems

Welcome to the English Interlink product book. It explains the vision, accepted design decisions, planned user workflows and questions we want to discuss with specialists at the organizations that will use it.

The material reflects the updated architecture as of **6 September 2026**. If you have read an earlier edition, start with [[What changed in the architectural vision|Foundation-update]].

## The central idea

Interlink is being developed as a shared foundation for systems that manage objects, attributes, relationships, history and controlled changes. Mechanical-engineering PLM is the primary proving ground; full coverage of the required user scenarios remains a requirement.

Different kinds of data call for different ways of working. A product design needs engineering revisions and structure management. A supplier record can be updated with permission checks and a history of its details. A transport event or measurement result is recorded as a fact. The application model determines which mechanisms are necessary; engineering revision control is not mandatory for every record.

An organization's domain model is checked in advance and converted into typed storage structures, constraints and data operations. Known types are materialized as actual database tables. This provides a foundation for controlled extensibility and high workloads, but does not by itself prove superior performance on a production database.

```mermaid
flowchart TD
    A["Objects, attributes, relationships and history"] --> B["Validated model and storage"]
    B --> C["Engineering revisions, structures and changes"]
    B --> D["Reference data, tables and other domain modules"]
    C --> E["PLM applications and integrations"]
    D --> E
    B --> F["Traceable human and agent work"]
```

The diagram shows domain applications sharing a foundation without having to reproduce the entire engineering workflow. The application product supplies user-facing tools, approval processes and connections to external systems.

## What the project needs to achieve

- Preserve the distinct meanings of an object, an engineering revision, a published state and unfinished work.
- Cover revision-selection scenarios fully, including hard binding, persistent revision preferences, contexts, named iterations, effectivity and replacements.
- Separate the workspace, the conditions for a shared view and the scope of a particular publication: a long-running design effort need not end in one enormous package.
- Give production, archives and integrations an exact, reproducible result.
- Store indexed reference tables, complete multidimensional arrays and sparse coordinate maps.
- Distinguish replacement authorization, alternative selection, application and actual installation.
- Provide a safe foundation for agents: their own identities, bounded permissions, retention of the context actually delivered and recovery from failures.
- Preserve a path towards digital twins and other domains, including logistics, construction and food production.

## What this book does not promise

Interlink is not yet a production-ready industrial PLM system. Domain-model validation, typed artifact generation, comparison of model versions and migration planning already exist in part and continue to develop. Work on the physical schema does not mean that the complete user workflow for writing, selecting, publishing and managing orders is ready.

The new architectural requirements are included in early foundation checks; full-featured applications will arrive later. Production-scale performance and the ability to migrate existing data are not claimed as proven in advance. See [[Current state and roadmap|Current-state-and-roadmap]].

## Where to start

For a first introduction, open [[Start here|Start-here]], then [[How the system works|How-system-works]]. Short answers are collected in [[Frequently asked questions|FAQ]]. For a domain discussion, compare [[User scenarios and solutions|User-scenarios-and-solutions]] with [[Open questions|Open-questions]].

To assess completeness, open the [[required scenario coverage map|Scenario-coverage]].

For a more detailed study:

- [[The domain-neutral object foundation|Object-foundation]] and [[The type system and data|Data-guide]].
- [[All revision-selection scenarios|Version-selection-guide]].
- [[Workspaces and parallel work|Workspaces-and-parallel-work]], [[Selection contexts|Selection-contexts]] and [[Change packages|Change-package-guide]].
- [[Orders and production|Orders-guide]].
- [[Tables and multidimensional data|Tabular-data]].
- [[Approved replacements|Allowed-replacements]] and [[Compatibility matrices|Compatibility-matrices]].
- [[Agents and traceability|Agents-and-traceability]], [[Safe agent actions|Agent-safe-actions]] and [[Digital twins|Digital-twins]].

This book starts a conversation; it does not supply final answers on behalf of users. [[How to participate|How-to-participate]] explains how to contribute a comment or an anonymized example.
