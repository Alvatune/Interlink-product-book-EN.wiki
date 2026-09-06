# Why Interlink is being developed

## Organizations need a connected model of engineering work

Products and their revisions, documents, typed relationships, structures, positions with their own data, effectivity, change contexts, orders, routes and organizational rules form one working environment. Users need to see not just the data, but its meaning, currency and basis for use.

Interlink must support these interconnected tasks as a coherent workflow. A file catalog or collection of records is not enough: users need to know which content is authorized for use, which changes belong together and how a result was obtained.

## Why a new foundation is needed

Building such an environment requires addressing risks early:

- The meaning of data may have to be reconstructed from metadata and database-specific settings.
- A consistent user outcome may depend on several implicit contexts interacting correctly.
- Test and production settings can diverge.
- Performance-oriented views create another access path to the same data.
- Some relationships may depend on application checks rather than database-enforced integrity.
- Rules may be distributed among configuration tools, forms, extensions and handlers.
- Migration may require reconstructing not just data, but the implicit semantics of a deployment.

These challenges matter particularly for the future Alvatune system. One user request may produce many parallel reads, structure traversals, rule checks and proposed changes. An architecture adequate for human activity must also withstand substantially more intensive machine activity.

## The central hypothesis

Interlink is testing the following hypothesis:

> Rich PLM semantics can be preserved by treating the domain model as an explicit, releasable product, validating it in advance and materializing known types in actual typed storage structures.

This is expected to provide:

- Stronger data integrity.
- Predictable queries and indexes.
- Reproducible model deployment across environments.
- An understandable history of changes to the model itself.
- Common rules for users, integrations and agents.
- A path from an infrequently used extension to a fully supported field serving high workloads.
- Exact evidence explaining why a particular structure was produced.

## What “covering required scenarios” means

It does not mean copying screens, tables or historical names. Every capability needs four steps:

1. Identify the user's need.
2. Identify the engineering invariant that must not be violated.
3. Show which combination of Interlink mechanisms produces the result.
4. Test the ordinary outcome, a conflict and recovery from failure using one real scenario.

For example, a designer needs to see a future component during collaborative development. Interlink separates the workspace containing unfinished data, a saved selection context and the package for a particular publication. Participants obtain a consistent view of the future design; others receive authorized official content under the conditions of their own task. Viewing two efforts together does not require publishing them simultaneously.

Another example is replacing components after a supply disruption. A library authorization can be reused, but choosing it for one order must not switch all other orders to the same alternative. Once the structure has been checked, a separate exact handover bundle is created; production confirms physical installation later.

A third example is a reference table of allowable loads. Attaching a file is not enough: values are needed in fast queries, and an engineering decision must refer to the particular edition of the row it used. The new foundation therefore provides for both indexed data and retention of exact supporting inputs. The new directions are collected in the [[architecture update|Foundation-update]].

## How the project will be judged

Interlink's success is not defined simply by having a model language or a fast query. Specialists must be able to perform required tasks under understandable conditions, obtain reproducible results and work with acceptable performance. That foundation can then support safe agent automation and new digital workflows.
