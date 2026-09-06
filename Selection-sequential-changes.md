# Sequential change processing

## Why this mode is needed

The “Sequential change processing” rule should find object revisions at the intended maturity levels, such as “Creation and modification” or “Review and approval”. The exact levels and their mapping to lifecycle steps are defined by the process configuration.

The rule's practical purpose is to show a coordinated set of revisions that have not yet become production revisions but are already part of a change being processed.

This mode is closely related to editing contexts and change notices, but is not identical to them:

- a context contains the specific revisions of a particular change;
- a level-based rule can find suitable revisions with published states at working stages;
- the approval process manages tasks and decisions.

## How Interlink separates the responsibilities

The target model distinguishes four responsibilities:

1. A **workspace** stores unfinished copies, while a **selection context** determines which revisions and which content of those revisions need to be viewed together.
2. A **working-stage rule** selects engineering revisions at the intended maturity levels. Their permitted published content or an explicitly selected, accessible working copy is then determined.
3. A **change package** defines which specific results must be published in full.
4. The **approval process** assigns tasks, gathers decisions and authorizes domain transitions.

These are not four competing selection algorithms. One reading mechanism receives an explicit context and a declared rule. It explains separately why an engineering revision was selected and why that particular content is shown. A context can survive publication; a workspace can contain results that are not included in the current package.

This separation helps explain why a revision appears in the structure:

- the context points to an accessible working copy;
- an engineering revision at the approval stage and its published state were selected;
- the revision is authorized for production and was selected by a production rule.

```mermaid
flowchart TD
    A["Change initiated"] --> B["Open a workspace and context"]
    B --> C["Prepare and save working copies"]
    C --> D["Check the future structure and select the set to publish"]
    D --> E["Submit the package's exact content for approval"]
    E --> F{"Is the change approved?"}
    F -->|No| C
    F -->|Yes| G["Recheck the basis and publish the package in full"]
    G --> H["Retain new states and the planned maturity and effectivity decisions"]
```

## Example 1. A gearbox bearing assembly change

Change notice `CN-RC250-047` changes:

- the output shaft;
- the bearing;
- the bearing cover;
- the spacer ring;
- the assembly drawing;
- the assembly operation in the manufacturing process.

During development, the designer and manufacturing engineer view working copies through a shared context. Saving edits does not publish them. After an internal check, the selected set is prepared for approval and subsequent publication.

The change lead needs to see the whole set as one future state, not an accidental mixture of:

- a new shaft;
- an old cover;
- an already released drawing;
- a working manufacturing process from another change.

The context defines a coordinated set of assignments; the package defines an indivisible release. A working-stage rule is useful for a separate view, but being at the required level does not itself prove that all the documents found are coordinated with one another.

## Example 2. A joint mechanical and electrical machine upgrade

The following are changed for machine `ST-500`:

- the work-area guard;
- cable routes;
- the electrical cabinet;
- the component list;
- the operating manual.

The mechanical and electrical parts follow different approval routes. They nevertheless need a joint release because the holes in the guard depend on the new cable layout.

In Interlink, the contexts of both disciplines are read together even if their work finishes at different times. For atomic publication, dependent results are combined in one package or a shared atomic publication set containing several packages. A “depends on another change” reference alone does not guarantee that results are committed together. Approval processes can remain different, but a partly approved set is not presented as a production-ready structure.

## Example 3. A revision with a published state under review

The enterprise publishes an intermediate state of a document revision before external approval. This state is no longer an editable working copy, but has not yet been released to production.

The object `ST-500.01.000 machine frame` has:

- revision 10, used in production;
- revision 11, with a published state submitted for approval;
- revision 12, under development in another workspace that the current user cannot access.

A dedicated sequential change processing rule can select revision 11 and its declared content. The production rule continues to select revision 10. The working copy of revision 12 is not exposed by a “show everything” request or by a matching maturity level.

If further work on revision 11 is authorized and then published, the number 11 can remain, but a different immutable state appears. The reviewer's earlier decision applies to the earlier content, not automatically to every future correction under the same number.

## Example 4. A change after approval

Reviewers approved the exact prepared content of pump impeller revision 04. After approval, the designer changed the hub diameter in the working copy.

The earlier approval remains in history and confirms the decision on the earlier content. It does not authorize publication of the corrected result: the changed package goes through preparation, checking and the required approval again.

This preserves the enterprise's central need: applying a change is tied to a verified domain result, not just a change notice or revision number. If only an unused current reference-data edition changed after approval, that is a different case: the retained exact basis may remain valid. A requirement to recalculate using today's data must be explicit in the process; current permissions and mandatory prohibitions are always checked.

## Why one level-based rule cannot replace the entire workflow

Using only a “Creation or approval” rule can produce revisions from different, unrelated changes. They formally occupy the required levels but do not form a coordinated set.

A context is therefore specified explicitly for joint development. Its priority relative to effectivity is determined by the chosen selection profile, not by a blanket claim that “the package always takes precedence”. The working-stage rule is used as a separate view, not as proof that the whole set is coordinated.

## How a change is applied

Before applying the change, checks cover:

- the complete list of affected objects;
- the absence of unresolved publication conflicts and inadmissible changes to the source bases;
- structure consistency;
- the results of standards compliance and domain checks;
- effectivity of the new revisions;
- exact correspondence with the approved content;
- compatibility of the actual selected content of every mandatory participant;
- the disposition of explicitly temporary settings and preservation of durable assignments and persistent revision preferences.

Successful publication creates new immutable states of the selected engineering revisions, and the maturity and effectivity decisions specified in the plan are committed in coordination with them. A new engineering revision is created only through a separate explicit intention. Publishing content and authorizing its use in production are not equivalent: authorization follows the established process.

## What the user sees

The interface should explain:

- `Showing a working copy included in the bearing assembly change context`;
- `Showing the published state of revision 04 at the approval stage`;
- `Revision 03 remains in effect for production`;
- `Other work is not included in the current context`;
- `The earlier approval applies to different content; the new result is not yet approved`.

## Why the solution meets the domain requirement

The following are preserved:

- viewing revisions undergoing change;
- a coordinated set of affected objects;
- working with several preparation stages;
- a separate production structure;
- applying several revisions as one change;
- a verifiable connection to the change notice and approval.

## Questions to validate with the customer

- Which levels and conditions should the sequential change processing rule use?
- In which modules is it assigned by default?
- When does an intermediate revision acquire a published state?
- Is a shared set of change notices required?
- Is partial updating possible?
- Which modifications automatically move revisions between levels?
- How do users distinguish a working context from a level-based rule?

## Acceptance scenarios

1. A participant with the required permissions sees working copies explicitly included in the context.
2. Production continues to see the released structure.
3. A revision under review appears through an explicitly permitted rule or context assignment, rather than accidentally entering the production structure.
4. The working-stage rule does not present a mixture of different changes as a coordinated set.
5. Changing the approved content to be published requires a new decision; the earlier approval is retained for the earlier result.
6. The package is published in full or not at all; other working copies are retained.
7. The engineering revision number does not change automatically after saving or publishing corrected content within that revision.

## Implementation status

The separation of work, context, engineering revision and its states is accepted in the target architecture. End-to-end behavior still requires implementation and verification against agreed process configurations. Approval and user forms remain functions of the application built on Interlink; an architectural contract does not mean a finished user interface exists.

## Related documents

- [[Work, context and change package|Selection-change-package]]
- [[Selection contexts|Selection-contexts]]
- [[Selection by engineering maturity|Selection-maturity]]
- [[Configurable rules|Selection-custom-rule]]
