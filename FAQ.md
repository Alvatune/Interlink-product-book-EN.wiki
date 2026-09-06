# Frequently asked questions

## What is Interlink?

Interlink is an object foundation for applications that manage data, relationships, history and controlled changes. Mechanical-engineering PLM is the main proving ground, but the shared mechanisms must also support other domains. Complete scenario coverage and industrial readiness still require implementation and acceptance testing.

## Is the project a PLM system or a general-purpose platform?

Mechanical-engineering PLM remains the main proving ground. The shared model nevertheless accommodates data without engineering revision control. For example, a carrier's contact number can be changed under the rules for updating its record, with access control and history. That does not require engineering revisions of the record or design change notices. See [[The object foundation|Object-foundation]].

## Why distinguish an engineering revision from a published state?

They represent different user decisions. Revision B of a design can receive content corrections without automatically creating revision C. A published state retains particular content of B. A draft is an unpublished edit. This keeps saving, publishing content and creating a new engineering revision separate.

## Does hard binding mean that nothing can change?

It pins the engineering revision. Retaining exactly the content issued yesterday requires an exact state or snapshot. The selected reading mode determines which content of the pinned revision appears in a live view. Permission to publish a new state is checked separately against lifecycle rules and authority. [[A detailed example|Selection-exact-fixation]].

## Is a persistent revision preference just a temporary preference?

No. A persistent revision preference, or soft binding, is a retained choice at a position with controlled participation, suspension reasons and processing rules. A temporary preference serves a separate exploratory effort. [[Persistent revision preferences|Selection-soft-concretion]].

## Why distinguish workspace, context and package?

A workspace holds work, a context determines the content viewed together, and a package specifies the actions to commit. A long-running modernization effort can therefore have a shared view and several independent publications. [[An example of parallel work|Workspaces-and-parallel-work]].

## Can work be saved without publishing it?

Yes; that is the intended behavior. An intermediate save and a named checkpoint do not publish engineering content. Restoring a checkpoint returns data to work; subsequent publication requires a separate decision. [[Named iterations|Selection-iterations]].

## Why does an order need more than a reference to a product?

Repeating a live selection may choose new revisions and rules. Production needs the exact bundle for a particular handover. The order itself may continue evolving; each publication, delivery and actual execution has its own meaning and status. [[Orders|Orders-guide]].

## How does an approved replacement differ from compatibility?

An approved replacement authorizes a particular structure transformation. Compatibility checks the resulting combination. Three components may be compatible in pairs yet exceed an overall power limit. Authorization and a successful check do not establish that the replacement has physically been installed. [[Replacements|Allowed-replacements]], [[Compatibility|Compatibility-matrices]].

## Why have several kinds of tables?

A bolt reference table, a complete test grid and a map from configuration and operating medium to a seal have different requirements. One needs row lookup, another completeness of a declared grid, and the third the meaning of particular combinations and absent intersections. All three can be indexed data rather than just files. [[Tabular data|Tabular-data]].

## How will an organization configure the system?

Configuration remains possible, but is divided into a released model, authorized enterprise settings and managed typed extensions. Changing the strict schema requires validation and migration. This should preserve flexibility without unnoticed divergence between working environments. [[Extensibility|Extensibility-and-migration]].

## Why must migration verify the meaning of data?

Domain meaning is distributed among data, metadata, rules, forms and organizational practice. It must be transferred with verifiable correspondence of history, relationships and user outcomes, rather than by copying rows alone. [[Migration strategy|Data-migration-strategy]].

## Has Interlink's performance been demonstrated?

There is no general proven performance result yet. Materializing known types, indexes and a validated model establishes a basis for high workloads. Any gain must be measured using the same data and comparable permissions, history and concurrent operations. [[Performance|Performance-and-agents]].

## What is Alvatune's role?

Alvatune is envisioned as a system for starting and controlling agent loops, with elements of planning, requirements and quality management. Its design may still change. Interlink supplies object data, safe operations and traceable decision evidence; the application product manages agent work and integrations, primarily with external PLM systems.

## Is recording the agent's name and action time sufficient?

No. It matters which agent acted, which run it was, which person or other agent delegated authority, and what context was actually delivered. References to source documents do not prove that the agent received those documents in full. [[Agents and traceability|Agents-and-traceability]].

## What if an external system's response is lost?

Do not treat it as a proven failure or repeat the action blindly. First establish the outcome of that same operation through the declared exchange protocol. Redelivering a confirmed result does not create a new engineering commit. [[Safe recovery|Agent-safe-actions]].

## Will all digital-twin telemetry be stored here?

High-frequency measurements may remain in specialized systems. Interlink connects the instance, its designed and actual states, signal definitions and significant events. Important decisions require retention of exact input data, not just a link to mutable external storage. [[Digital twins|Digital-twins]].

## What is ready, and where should discussion begin?

Parts of domain-model preparation and migration planning work already; the complete user workflow is not ready. The [[roadmap|Current-state-and-roadmap]] explains boundaries and early validation. Choose a topic in [[Open questions|Open-questions]] and bring an anonymized ordinary case or conflict example.
