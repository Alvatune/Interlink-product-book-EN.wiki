# The enterprise, users and deployment scope

## Why the discussion starts with the enterprise's work

An enterprise's working environment consists of processes, data, roles, applications, reports, integrations and organizational agreements. Deploying Interlink requires understanding the outcomes users need, the information that already exists and the boundaries of responsibility. A list of screens or licenses alone does not explain this.

Interlink's required scope includes persistent revision preferences, iterations, reference tables, production and application workflows. Discussion with a particular enterprise determines configuration and deployment priorities, but does not remove a shared scenario simply because the first participant does not use it.

## 1. Which sites, processes and information environment is the deployment planned for?

**Main question.** At which sites and in which processes will Interlink be used? Which applications, versions, platforms and integrations are already running? Is the plan for a new application, collaboration with external systems or migration of existing data?

**Why we ask.** An answer needs a defined scope. For example, the main site may have shared release workflows while a branch has a separate archive and a different production procedure. Restrictions from one process must not be applied to every deployment without verification.

**What to ask to see.** A list of modules and versions, a map of sites, a list of the main integrations and one anonymized snapshot of the environment configuration.

## 2. Which modules and functions are actually used, and which are merely installed?

**Main question.** Which user-facing tools and modules do users open every day, which are used a few times a month and which exist only as licenses or historical installations?

**Why we ask.** Having a license does not make a module the first priority for a particular transition. Conversely, a small local function can be critical if all documentation is released through it. “Outside this pilot” must be distinguished from “not required in Interlink at all”: these are different decisions.

**Example follow-up.** If a geometry-similarity search module is installed but designers actually find parts through a classification system, the first Interlink scenario should test classification-based search. If shape-search results are mandatory for part standardization, however, this capability must not be pushed into a distant roadmap.

## 3. Who will use the system, and which outcome is each role responsible for?

**Main question.** Which user groups work with the system: design engineers, manufacturing engineers, work measurement specialists, archive staff, configuration specialists, production planners, procurement, quality, service and administrators? What completed outcome is expected from each role?

**Why we ask.** A role matters because of its responsibilities, not its name. One manufacturing engineer may only read a released structure, another may create manufacturing routes and manufacturing norms, and a third may approve a replacement. These differences determine commands, permissions and tests.

**What to ask to see.** For each key role, one ordinary task, one rare but critical task and an action that role is prohibited from performing.

## 4. Which end-to-end user stories must be preserved?

**Main question.** Which five to seven processes does the enterprise consider essential to continuing work after the transition? Where does each process start and end?

**Why we ask.** A feature list does not establish an end-to-end outcome. “Revisions, structure and approval are available” does not yet prove that a designer can modify a gearbox, release a document set, hand it over to a manufacturing engineer and later reproduce the state that was handed over.

**Example follow-up.** For a bearing-assembly change, follow the path from opening the change through a released revision, updated structure and signed documentation to handover to production. Identify the manual steps and external systems.

## 5. Which consequences of errors are unacceptable?

**Main question.** Which errors do users consider most dangerous: an incorrect revision in a structure, a missed affected product, access to a restricted document, duplicate order transmission, a lost signature, an incorrect manufacturing norm or extended unavailability?

**Why we ask.** The cost of an error determines where Interlink must stop an operation, where a warning is sufficient and which negative tests are mandatory.

**Example follow-up.** Fallback selection of a revision that is “not quite suitable” may be acceptable for preliminary analysis but unacceptable when publishing a production structure. These require two different acceptance regimes.

## 6. Which user workarounds have become part of the actual process?

**Main question.** Where do users supplement their applications with spreadsheets, shared folders, correspondence, custom reports or verbal approvals? Which unmet need does each workaround address?

**Why we ask.** Reproducing a familiar sequence of screens may preserve the original problem. A workaround often reveals a more valuable requirement: bulk comparison, a clear explanation of selection, collaborative exploration or rapid data correction.

**What to ask to see.** One file or template in actual use, with confidential content removed, and the sequence of actions around it.

## 7. What should Interlink do, and what remains outside its responsibility?

**Main question.** For each story in the particular deployment, what does the enterprise decide: preserve the familiar outcome, achieve it in another way, leave execution to an external system or formally discontinue the local process? Which limitations apply to the first phase, and which are confirmed as permanent boundaries of this particular deployment?

**Why we ask.** The same outcome can be achieved in different ways. For example, explicit selection conditions make a choice verifiable, but introducing them must not silently change an agreed production structure. The boundary between a required outcome and the convenience of a particular interface must be testable.

**How to record the answer.** Each function needs a decision owner and a rationale. “Users do not seem to use it” is insufficient grounds for discontinuing a significant process. One enterprise's decision does not remove the overall commitment to preserve confirmed scenarios. If responsibility passes to an external system, the entire user journey must be tested, not merely the existence of a connection.

## 8. Which measures will users use to judge the transition successful?

**Main question.** Which measures define success: task completion time, number of manual actions, clarity of the result, structure completeness, search speed, handover reliability or the ability to explain a decision? Where is an agreed minimum sufficient, and where must the current process improve?

**Why we ask.** Measurable acceptance needs baseline figures against which deployment results can be compared. The average time to open a record says little about the process if an engineer spends hours manually checking selected revisions.

**What to ask to see.** Three to five typical cases and one demanding case, with actual times, data volumes, numbers of participants and known difficulties.

## Outcome of the discussion

The discussion should produce:

- a description of sites, processes, data and external systems;
- a map of roles and modules actually used;
- a list of mandatory end-to-end stories;
- responsibility boundaries and reasoned decisions on disputed functions;
- an initial set of measures for future acceptance.

## Related material

- [[Why Interlink is being developed|Why-Interlink]]
- [[User scenarios and Interlink solutions|User-scenarios-and-solutions]]
- [[Current state and roadmap|Current-state-and-roadmap]]
- [[How we work with sources|Trust-and-sources]]
