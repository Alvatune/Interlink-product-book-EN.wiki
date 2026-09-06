# Objects, revisions, lifecycle and changes

## Why similar words are especially dangerous here

The terms “revision”, “current”, “working copy”, “iteration”, “lifecycle stage” and “change notice” answer different questions. Expected actions and consequences must be agreed for each process. Interlink distinguishes these concepts so that saving work, changing selection and official release do not stand in for one another.

The target model already distinguishes an object, its engineering revision, the exact published content of that revision and a working edit. Saving work does not publish it; publishing new content does not always require a new revision designation. The questions below clarify enterprise rules and expected outcomes, rather than proposing that these distinctions be chosen anew. A complete plan does not mean that every operation is ready.

## 1. What preserves an object's identity when a new revision appears?

**Main question.** For which entities does the user think “this is still the same object in a new state”, and for which must a change create a new product, document or manufacturing-engineering object?

**Why we ask.** The answer determines the boundary between a new object and a new revision. A mistake would undermine history, effectivity, references and duplicate detection.

**Example to explore.** Changing the material of a gearbox housing may create a new revision of the same housing. Changing its mounting dimensions so that the housing is no longer interchangeable may remain a new revision at one enterprise but require a new designation at another. Actual rules and exceptions are needed.

## 2. What do main, latest and eligible revision mean in your processes?

**Main question.** How do users understand the designated main revision, the newest revision and a revision eligible for a particular task? Which opens by default in different user interfaces?

**Why we ask.** A “main” revision may be explicitly designated and need not be the newest. Production, the archive, designers and manufacturing engineers may use different rules. Interlink must not silently substitute one concept for another.

**What to ask to see.** One object with several revisions whose main revision differs from its latest, and the user's actions in a structure, search, report and export.

## 3. How is work developed before release?

**Main question.** When does a working copy appear, and who can see it? Which intermediate results does the user save as named iterations? What should the restore command do: return the selected content to work only, or also complete its publication after a separate confirmation? Which data and participants are included in the operation?

**Why we ask.** Interlink provides for separate actions to save, publish, create an engineering revision and restore. Migrating existing data requires mapping actual commands, permissions and visibility to those actions. Restoration must not erase intermediate history or unexpectedly publish work that has not yet been checked.

**Example to explore.** A designer saves an iteration called “Before increasing the spindle diameter”, then changes the shaft, housing and drawing. The designer wants to restore only the shaft and keep the new housing. Show the expected list of data to be restored, the behavior of the related drawing and the outcome if editing one of the objects is prohibited. Separately explore restoring the whole context and continuing work after a failure.

## 4. What does each lifecycle stage in use mean?

**Main question.** Which stages actually exist for products, documents and manufacturing-engineering objects, which transitions are allowed and which automatic actions run on entering or leaving a stage?

**Why we ask.** Engineering maturity must not be confused with the status of an approval task. A transition may change permissions, designate a main revision, suspend or restore a persistent revision preference, initiate signing or trigger a handover. Suspending a retained choice must be distinguished from the user explicitly cancelling it.

**What to ask to see.** Lifecycle schemes and one completed example each of an ordinary release, return for rework and withdrawal from use.

## 5. How are changes grouped, and which objects are within their scope?

**Main question.** Which types of change notices, editing contexts and change logs are used? How does an object enter a change, can several change notices be linked and are several simultaneously active changes to one object allowed?

**Why we ask.** In Interlink, a workspace retains unfinished edits, a context determines revision selection when reading, and a change package defines the managed scope of a change. These scopes may be linked but need not coincide. Reading several efforts together does not itself require their simultaneous completion. Domain completeness and the allocation of responsibility must be agreed.

**Example to explore.** A routine material change is already open when an urgent safety change requires immediate release. Establish whether it displaces the first effort, is linked to it or creates a parallel branch, and what the participants see.

## 6. May a change be applied partially?

**Main question.** Which domain sets must be released in full, and which may be divided in advance into independent stages? How does the user confirm the division, and which dependencies must remain verified? What result is expected if one document is unsigned or some data is unavailable at completion?

**Why we ask.** Interlink has adopted the principle “the entire result or nothing” for an operation already declared to be one atomic application of changes. The domain definition of its boundary remains open: for example, two independent release stages may be two separate applications. A half of one approved set that happened to succeed must not be presented as authorized phased delivery.

**What to ask to see.** A real set containing several parts, an assembly and documents, where application of the change was stopped or performed partially.

## 7. How does the user compare past, present and future states?

**Main question.** Which comparisons are needed directly from the history: attributes, structure, files, geometry, manufacturing route, standard values or affected products? Must working content and branching changes be visible alongside released engineering revisions?

**Why we ask.** Retaining history is of little benefit without an understandable comparison. The answer determines which data must be available as exact states and which views users need.

**Example to explore.** When investigating a gearbox complaint, it matters to compare not only housing revisions but also the bearing-assembly structure, drawing, effectivity that applied and the basis for the change.

## 8. What do withdrawal, archival storage and deletion mean?

**Main question.** Which states end further use of a revision while retaining its history? What may the user physically delete, which dependencies prevent deletion and how are mistakenly deleted objects or files restored?

**Why we ask.** Simply hiding something, withdrawing it from use and physically deleting it have different consequences for old structures, signatures, orders and required retention.

**What to ask to see.** One case each of a withdrawn revision, an archived object, accidental deletion and restoration in a test copy.

## 9. Which decisions and actions must remain verifiable?

**Main question.** Which changes require retention of the author, time, basis, approvers, exact changed content and rule used? How long is this history kept, and who may view it?

**Why we ask.** Interlink must provide not only a history of values but also a way to explain why a state came into being. This is especially important for signed documents, release to production and future agent actions.

**Example to explore.** Five years later, the enterprise must establish who authorized a bearing replacement, which structure the approver saw and whether the file changed after signing.

## Outcome of the discussion

The discussion should produce an agreed map of the concepts “object — revision — work in progress — lifecycle — change — history”, three to five reference histories and a list of states that must not be confused in Interlink.

## Related material

- [[Revisions, structure and configuration|Versions-and-composition]]
- [[Changes and verifiable history|Changes-and-evidence]]
- [[Workspaces and parallel work|Workspaces-and-parallel-work]]
- [[Named iterations and restoration|Selection-iterations]]
- [[User scenarios and Interlink solutions|User-scenarios-and-solutions]]
- [[How we work with sources|Trust-and-sources]]
