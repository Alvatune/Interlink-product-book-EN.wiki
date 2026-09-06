# A first reading route

## Who this book is for

The book is primarily for:

- Product specialists and organizational domain experts.
- Design and manufacturing engineers.
- Configuration-management specialists.
- Implementers of product lifecycle management (PLM) and computer-aided design, manufacturing and engineering systems (CAx).
- Managers of engineering and production processes.
- Future owners of Alvatune agent workflows.

No programming or database knowledge is required.

## If you have read an earlier edition

Start with [[What changed in the architectural vision|Foundation-update]]. That chapter explains the distinction between revision and content, and the independent roles of persistent revision preferences, workspaces and contexts. It also leads to the added material on tables, replacements, compatibility, agent evidence and applications beyond mechanical engineering.

## The short route: vision and design choices

### Step 1. Understand the problem

Read [[Why Interlink is being developed|Why-Interlink]]. It explains the organizational tasks the project needs to support and why explicit rules for data, changes and access become particularly important as automation grows.

### Step 2. Meet the principles

[[Product principles|Product-principles]] sets the project's boundaries: one model meaning, explicit selection inputs, immutable history and no privileged write path for agents.

### Step 3. Examine scenarios and solutions

[[Interlink user scenarios and solutions|User-scenarios-and-solutions]] maps organizational needs to platform mechanisms. The aim is to understand what a user does, what changes in the data and how the correct outcome is established.

### Step 4. Choose an area of interest

- [[Objects and data|Object-model-and-data]]
- [[Revisions, structures and configurations|Versions-and-composition]]
- [[Changes and verifiable history|Changes-and-evidence]]
- [[Orders and production|Orders-and-production]]
- [[Extensibility and migration|Extensibility-and-migration]]
- [[Performance and agents|Performance-and-agents]]
- [[Development towards digital twins|Digital-twins]]
- [[The shared object foundation|Object-foundation]] and [[other domains|Multidomain-scenarios]]
- [[Tabular and multidimensional data|Tabular-data]]
- [[Approved replacements|Allowed-replacements]] and [[compatibility|Compatibility-matrices]]
- [[Agents and traceability|Agents-and-traceability]]

### Step 5. Check what is implemented and what is still planned

[[Current state and roadmap|Current-state-and-roadmap]] distinguishes working capabilities from target behavior and explains the evidence still needed.

### Step 6. Join the discussion

[[Open questions|Open-questions]] collects questions that cannot be answered reliably from documentation alone. They are not an exam; they support collaborative refinement of requirements using real examples.

## The detailed route: how the system will work

After the short introduction, follow five end-to-end pages. They explain not only the intention but who acts, what that person sees, how an error is corrected and when the result becomes official.

1. [[How an Interlink-based system works|How-system-works]] — search, records, a change package, approval, committing a change, selection and a snapshot in one workflow.
2. [[How an engineering change proceeds|Change-package-guide]] — working content, visibility, checkpoints, exact approval, atomic application and failure recovery. Also read [[Workspaces|Workspaces-and-parallel-work]] and [[Contexts|Selection-contexts]]: neither is the package itself.
3. [[How a user forms a structure|Selection-user-work]] — initial conditions, calculation modes, position results, problem resolution and publication.
4. [[How an enterprise model changes|Data-model-lifecycle]] — the route from a product need to new user-facing records, search, tables and migration.
5. [[How an order reaches production|Order-user-operating-model]] — the live order, production statement, production order, snapshot, handover to enterprise resource planning (ERP) or manufacturing execution (MES), and actual execution.

Each mechanism has a stated status. A detailed user workflow may be a target specification even when its executing module is not ready.

## A route through new kinds of work

Start with [[Tabular data|Tabular-data]] to distinguish a reference table, a complete grid and a sparse coordinate map. Then read [[Approved replacements|Allowed-replacements]] and [[Compatibility|Compatibility-matrices]]: they represent different domain decisions even when tables are convenient ways to display them.

For the automation perspective, read [[The object foundation|Object-foundation]], [[Agent traceability|Agents-and-traceability]] and [[Safe agent actions|Agent-safe-actions]]. They explain which guarantees must exist in the foundation before a full-featured agent application is delivered.

Discuss needs through [[Questions about tables and compatibility|Questions-tables-and-compatibility]], and your organization's particular requirements through the thematic [[Open questions|Open-questions]] pages.

## Three questions to keep in mind

1. Which required user outcome must be preserved?
2. Must an existing mechanism be reproduced, or would a verifiably equivalent result achieved in a new way meet the need?
3. Which example and test will establish correctness?

## How to read status statements

The book uses four main status descriptions:

- **Implemented** — a working, testable part exists.
- **Accepted design** — target behavior has been decided, but the complete workflow is not ready.
- **Plan** — the stage and validation approach have been identified.
- **Open question** — the answer depends on the organization's process, its users or measurements.

A description is not proof of an available capability.
