# What has changed in the architectural design

This chapter is a route back into the book for readers who have already read it. The update of 6 September 2026 concerns more than new features: it clarifies the responsibilities of the shared foundation, which decisions are stored independently, and what must be demonstrated before large applications are built.

This is a **plan for target behavior**, not an announcement that finished capabilities have been released. [[Implementation status|Current-state-and-roadmap]] is discussed separately.

## 1. “Version” no longer conceals several different things

A pump has a persistent object record; its design has engineering revision B; revision B has a sequence of published states. A designer can edit its working content and save intermediate results. Saving an edit, publishing a new state, and creating revision C are three different actions.

This matters for binding. Pinning revision B does not necessarily pin its content as it stood on the day the documentation was issued. If the issued documentation itself is required, an exact state or an exact snapshot is needed. The old explanation that “a hard binding always freezes everything” was insufficient.

For the full explanation, see [[Revisions and product structure|Versions-and-composition]] and [[Revision pins and exact-state pins|Selection-exact-fixation]].

## 2. A persistent revision preference is a separately retained decision

In a compressor assembly, the designer prefers a seal revision that has been tested for a particular position. That choice can remain with the position and participate in future selection calculations under established rules. It is more than a temporary preference that must disappear when the package is completed.

The book separately describes a retained soft binding, a temporary preference used during design work, authorized disregard, restoration, and eligibility checks. Undefined combinations of rules remain questions for acceptance examples rather than being filled in with guesses.

For details, see [[Persistent revision preferences|Selection-soft-concretion]] and [[Temporary preferences|Selection-temporary-preference]].

## 3. Working together does not mean releasing everything together

A workspace stores unfinished work. A selection context determines which revisions and what content participants view together. A change package contains specific actions prepared for application.

For example, modernizing a production line takes six months. Mechanical and automation engineers view the future installation together, but release a correction to a protective guard before the new control system. A shared context does not make two independent efforts subject to mandatory joint completion. If two results cannot be used separately, they are deliberately combined.

Checkpoints and the restoration of working content alone are described separately: returning to yesterday's design work does not rewrite history that has already been released.

For details, see [[Workspaces|Workspaces-and-parallel-work]], [[Contexts|Selection-contexts]], [[Iterations|Selection-iterations]], and [[Change packages|Change-package-guide]].

## 4. The domain model extends beyond engineering revisions

A shipment, a supplier record, and a measurement result represent different kinds of data. A shipment has a route, participants, and movement events. A supplier record has editable details, such as a contact number. A measurement result has a value, unit, time, method, and reference to the measured physical instance. Mutable records need protection against losing someone else's edit; facts need a correction history that does not replace the original event; designs need full revision management.

The shared foundation provides types, relationships, constraints, permissions, history, and controlled operations. A domain module selects the appropriate lifecycle. Expansion into logistics or construction should therefore not begin by trying to call every record a “part”.

For details, see [[The object foundation|Object-foundation]], [[Examples from different industries|Multidomain-scenarios]], and [[Types and data|Data-guide]].

## 5. Tables become system data, not just attachments

Three distinct tasks have been added. An indexed reference dataset provides fast searches for rows by their attributes. A complete multidimensional table stores a defined grid of values. A sparse coordinate map associates particular combinations of coordinates with an object, revision, or value.

In a fastener reference table, users search for bolts by thread, length, and material. In a test table, they read a coefficient for a temperature and pressure. In a configuration map, they find a seal for a medium, temperature range, and pump variant. These cases look similar, but differ in the meaning of an empty intersection, completeness rules, and access methods.

An exact table edition does not guarantee that every value has been measured or is suitable for calculation. An exact coordinate map also does not automatically freeze the content of the objects it references.

For details, see [[The overview|Tabular-data]], [[Reference tables|Reference-tables]], [[Multidimensional tables|Multidimensional-tables]], and [[Coordinate maps|Coordinate-maps]].

## 6. Replacement is separate from authorization and compatibility

“This motor may replace the previous one” is reusable library knowledge. “For the northern-site order, we choose this set” is a separate decision. “The set has been applied to this structure” is a validated change. “This particular motor is installed in the physical instance” is a manufacturing or service fact.

This makes knowledge reusable without switching every order through one shared flag. Replacing one pump with two smaller pumps is considered as a whole: quantities, installation locations, connections, and mandatory associated components must not be lost by splitting the replacement into pairs.

A compatibility matrix answers a different question: can the selected components work together? Pairwise authorization for a motor, converter, and cooling system is insufficient if the total load exceeds the system limit. Unavailable data likewise do not become proof that no prohibition exists.

For details, see [[Approved replacements|Allowed-replacements]], [[Compatibility|Compatibility-matrices]], and [[Selecting a structural alternative|Selection-group-substitution]].

## 7. An agent's work must leave verifiable evidence

It is not enough to record that an agent changed a pump at 14:30. We need to know who initiated the action, what authority they delegated, which objects, states, and files the agent actually received, which parts of the context were shortened, and what outcome was confirmed.

A reference to a source document does not prove that the whole document was shown to the model. A lost response from an external system does not prove that the operation was not performed. Retaining context, limiting authority, checking results, and resolving unknown outcomes therefore belong in the design of the foundation.

Interlink is not becoming a system for planning every agent workflow. That is the responsibility of Alvatune or another host product; the main scenario includes work with external PLM systems.

For details, see [[Agent traceability|Agents-and-traceability]], [[Safe actions|Agent-safe-actions]], and [[Performance|Performance-and-agents]].

## 8. Plans test the difficult boundaries earlier

There is no need to build a complete digital twin, industrial configurator, or every user interface now. But we cannot wait for those applications before checking that the foundation distinguishes revisions from states, retains exact evidence, supports domain-neutral data, and keeps a context distinct from a package.

Early tests must also include tabular dependencies, set replacements, permissions, concurrent edits, and restoration. Later capabilities extend boundaries that have already been tested instead of requiring the meaning of basic data to change each time.

For details, see [[Current state and roadmap|Current-state-and-roadmap]]. [[Questions about tables and compatibility|Questions-tables-and-compatibility]] have been prepared for discussion of the new topics; the other [[Discussion topics|Open-questions]] have also been updated.
