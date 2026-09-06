# Product structure, configuration and revision selection

## Why the resulting structure must be checked as one complete decision

A single position can be affected by a revision pin, a persistent revision preference, a working context, effectivity, a selection rule, engineering maturity, a configurator, an alternative and an approved replacement. A mechanism that is clear on its own may produce the wrong result when combined with others. The questions below should therefore be explored using one multilevel product, all the way through to its final selected structure.

In the Interlink target model, a persistent revision preference is retained as a choice for a particular relationship, rather than a temporary setting for the whole object. A reading context can outlive the completion of a change. These capabilities are part of the plan; their combination rules, users' working expectations and the completeness of acceptance testing need to be clarified.

## 1. What selection precedence is needed for production and experimental work?

**Main question.** What is the actual precedence of revision pins and active persistent revision preferences, revision assignments in a context, effectivity, a standard or corporate rule and additional selection? At what point is a global alternative considered? Does the result change when moving between user interfaces and viewing modes?

**Why we ask.** Rule precedence determines which revision of a part is selected. Production may require effectivity for a series, while experimental work may require an explicitly chosen working context. Agreed profiles and examples of conflicts are needed, rather than one arbitrary order for every task.

**What to ask to see.** A bearing at a gearbox position is pinned to revision B, assigned revision C in the context and assigned revision D by series. Then test a separate case with a persistent revision preference and an approved alternative. Each combination needs the initial settings, selected object and revision, message to the user and where-used search result. One successful example without competing conditions cannot establish precedence.

## 2. What exactly does a hard binding pin, and how does a persistent revision preference work?

**Main question.** Which relationships pin an engineering revision, and what do they show after an authorized change to the content of that same revision? Where is a persistent revision preference assigned manually or automatically, which lifecycle transitions suspend it and which restore it? What is the outcome of a bulk command for the first level and for the whole structure if some relationship owners cannot be edited?

**Why we ask.** Pinning an engineering revision and retaining its immutable content are different things. A persistent preference belongs to a position and may temporarily cease to apply while retaining the original intention. Acceptance testing must check automatic restoration for the lifecycle scheme actually used, rather than assuming it is required after every return for rework.

**Example to explore.** The same bearing is used at two positions in one gearbox, but the positions have persistent preferences for revisions B and C. In the lifecycle scheme under discussion, the preferences are suspended after release and must be restored on a particular transition back to work. Separately check what happens if the user has changed one choice in the meantime, and how the “whole structure” command handles a shared subassembly occurring in two branches. An old retained preference must not overwrite a newer decision.

## 3. What exactly does effectivity by series, date and root product mean?

**Main question.** Does “series” mean a range of serial numbers, a lot number, a variant or another attribute? How do series, date and root product combine, and how are open boundaries, gaps, overlaps and partial cancellation of a range interpreted?

**Why we ask.** The same word, “series”, may describe different production concepts. A mistake would select a part for the wrong physical instance or period.

**What to ask to see.** The release of a new seal revision partway through a series of pumping stations, overlapping ranges from two change notices and an order at the boundary of a rule's effectivity.

## 4. How are contexts created, populated and read together?

**Main question.** Which long-lived contexts do users need, and what should remain in them after work is completed? Which actions populate an ordinary context when automatic updating is enabled, and which maintain the portion of a context derived from the contents of a change notice? What does the user add manually? How is a revision conflict resolved when several contexts are read together?

**Why we ask.** A selection context is not simply a list of objects being edited. It may contain revisions for reference; several reasons may sustain the same assignment. Access to working content and permission to change it are defined separately. Removing one reason must not inadvertently remove another, and completing design work must not end access to a set that a manufacturing engineer still needs to read.

**Example to explore.** A drawing entered the context automatically through a change notice, and a manufacturing engineer also included it manually. The change-notice line was then removed. Establish the expected context contents after that action. In a second experiment, the design and manufacturing-engineering contexts assign different revisions of an electric motor: what do the participants, a report and purchasing see, and can one effort finish independently of the other?

## 5. How are the main, latest and sufficiently mature revisions selected?

**Main question.** Which standard rules are actually assigned in different modules? Which maturity levels are acceptable for a designer, manufacturing engineer, production, the archive and an analysis engineer? Do revisions under approval, in archival storage or withdrawn from use participate?

**Why we ask.** One global “take the latest” rule does not cover different working tasks. Named rules and clear limits on their use are needed.

**What to ask to see.** An object whose newest revision is still under approval, whose main revision was designated manually and for which production uses the previous released revision.

## 6. Where is fallback selection of a “not quite suitable” revision allowed?

**Main question.** Which processes allow the closest revision to be shown when there is no exact match? Which attributes determine closeness, who accepts the risk and what actions are prohibited with that result?

**Why we ask.** Fallback selection can help analysis but is dangerous when handing over to production. Interlink must distinguish a warning from the state “no eligible revision found”.

**Example to explore.** No released motor is available for a pump's climatic variant. A designer may view the closest option for assessment, but official issue of the order must stop or use a separately authorized exception with a decision by the responsible person. A requirement that cannot be waived must not be bypassed by an ordinary acknowledgement of a warning.

## 7. Which structure views exist, and how do they relate?

**Main question.** Which structures do users distinguish: design, manufacturing engineering, production, service, installation or others? Are these separate relationships, filters on one structure or views transformed in sequence?

**Why we ask.** Not every tree-shaped list can be treated as the same structure. Each structure has its own owner, positions, quantities, eligible revisions and update rules.

**Example to explore.** Fasteners may appear individually in the design structure and as a set for an operation in the production structure. Establish how the origin of a quantity is retained and how the user moves between views.

## 8. How does an overcomplete structure become a specific configuration?

**Main question.** Which kinds of options and values are used, where are defaults set, how do parameters propagate into nested assemblies and how is an explicit decision not to include an option represented?

**Why we ask.** A position inclusion condition answers whether a position is needed at all; revision selection answers which revision to use at a required position. Mixing these decisions makes errors impossible to explain.

**What to ask to see.** A pumping station with choices for a standby pump, climatic variant and cabinet heating; separately, the same assembly included in two branches with different parameters.

## 9. How does linking an alternative to the source revision affect the result?

**Main question.** Which alternative lists are needed for different revisions of the source object? How should the source revision supplying the list be determined, and what happens when it has a revision pin or a persistent revision preference? How do validity periods, priorities and the modes “do not select”, “only if unambiguous” and “select one” apply when several alternatives are eligible?

**Why we ask.** If authorization applies to an object revision, merging such lists into one general list for the part loses a condition of use. The order of selecting the source revision and the alternative must be defined, including no result and ambiguity. A mode name without a reproducible example is not a sufficiently precise requirement.

**What to ask to see.** One alternative is approved for pump revision B and another for revision C. An order first selects B, then C; repeat the experiment separately at the boundary of a validity period and with two candidates of equal priority. Record the selected revision of the alternative itself. Consulting another source revision's list when no result is found must not be introduced by guesswork: if this fallback is needed, discuss its conditions and the required authority separately. Set replacements and compatibility are discussed in [[a separate topic|Questions-tables-and-compatibility]].

## 10. How does the user understand the result of generating a structure?

**Main question.** Which selection reasons, exclusions and warnings must the user see? Is it necessary to show all rejected candidates, the reasons a position is absent and the source of every manual pin?

**Why we ask.** A wrong result and an unexplained correct result are equally problematic for the user. Explanations are especially important in a large tree, where hundreds of identical warnings may hide a critical error.

**Example to explore.** Bearing revision 02 is selected for a gearbox because revision 03 has not yet been released and revision 01 is not effective for the series. The user should see that business reason without having to examine internal rules.

## 11. Which results must be retained as immutable snapshots?

**Main question.** Which results require the exact past content to be reproduced, and what is their domain scope: structure, files, standard values, selection conditions, excluded positions and warnings? Which results serve only as current reference information and allow recalculation? What are the retention period and viewing permissions for each kind of supporting basis?

**Why we ask.** For an immutable production basis, Interlink has already adopted retention of the exact result, with no new selection when it is read. The question concerns a sufficient retention scope, rather than replacing a snapshot by rerunning a rule. Restoring a drawing or calculation cannot be promised if only position names were retained; nor should unnecessary confidential data be collected without permission to retain it.

**What to ask to see.** A previously handed-over production order that would expand differently under live selection today, and the information needed to reconstruct the original decision.

## Outcome of the discussion

The outcome should be a table of mechanism priorities, an enterprise effectivity glossary, a list of structure types, configurator rules and a set of reference products with conflicting conditions for Interlink acceptance testing.

## Related material

- [[Revisions, structure and configuration|Versions-and-composition]]
- [[Persistent revision preferences|Selection-soft-concretion]]
- [[Selection contexts|Selection-contexts]]
- [[Tables, replacements and compatibility: questions|Questions-tables-and-compatibility]]
- [[Changes and verifiable history|Changes-and-evidence]]
- [[Orders and production|Orders-and-production]]
- [[How we work with sources|Trust-and-sources]]
