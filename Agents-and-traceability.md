# The agent, its assignment and the data behind its decision

If an agent proposes replacing a bearing or releasing a corrected configuration, the enterprise must be able to recover more than its answer. It needs to understand who actually did the work, who assigned it, which information was available, what the agent actually received, which action was approved and what changed as a result.

For Interlink, this is a foundation requirement, not an additional chat log. **The following describes the target workflow; a complete agent system has not yet been implemented.** The future Alvatune is envisaged as a separate system for running and supervising agent cycles, with work planning, requirements management and quality capabilities. Its main concept includes integrations with external PLM systems; Interlink may also support an experimental PLM of its own. Alvatune's specific design may still change.

## What Interlink provides and what the host application does

Interlink should provide verifiable data, exact historical evidence, safe domain commands and confirmation of local outcomes. The host application organizes schedules, waits, agent memory, model selection, tools, interaction with people and external environment restrictions. It may use Interlink to store some of this information, but the shared foundation does not require every application to embed one mandatory agent orchestration mechanism.

This separation is useful even without artificial intelligence. A calculation program, importer, background check and human user need the same guarantees for provenance, permissions and recovery. An agent does not get a separate, less demanding path for changing a structure or bypassing revision-binding rules.

## Who is acting: three clear cases

**Autonomous cycle.** A nightly completeness-checking service regularly checks new orders. It has its own service identity and an explicitly authorized assignment. There is no need to record a fictitious person as the author of every nightly action. The agent itself, its procedure definition and an individual nightly run are distinct: another run does not create a new actor.

**Manual launch.** A designer asks the same service to check a pumping station. The designer becomes the initiator. This does not mean the agent can do everything the designer can. Acting on the designer's behalf is allowed only under a verified assignment with specific actions, objects and boundaries. History retains both the human initiator and the actual actor.

**Subagent.** A primary agent assigns another worker to extract a table from a drawing. History links the child work to the parent, but a causal link is not authorization. The subagent receives its own authorized assignment; its permissions do not expand merely because of its origin. Completion of the parent run and revocation of the assignment must also have explicit behavior, rather than implied behavior.

Renaming the service later must not alter past authorship. Historical assignment information explains the past but does not restore permissions that have since been revoked. Secrets and access keys must not be kept in the general log merely to prove authorship.

## Three datasets often mistakenly called one context

| Dataset | Question it answers | What it does not prove by itself |
|---|---|---|
| Engineering selection inputs | Which rules, assignments and conditions were used to form the structure | Exactly what was shown to the agent |
| Evidence of a particular read | Which values or exact states the system returned in that request | That the application did not subsequently shorten or transform the response |
| The actual package prepared for an agent step | Which messages, data, file excerpts and instructions were sent to the worker | That the model internally considered every line or will repeat the same answer |

A selection context may retain durable assignments of engineering revisions and content. The complete request additionally specifies the mode, rules and relevant conditions. This is an engineering mechanism. The information package for an agent is a different subject: it may contain the result of such a request alongside a person's question, an excerpt from an instruction and permitted document pages.

If the system retrieved an entire configuration of a thousand positions but passed twenty rows to the agent, it cannot claim that the agent analyzed a thousand. If the response was sorted, shortened or converted to another unit, the representation actually delivered and the provenance of that transformation must be retained.

## Retain the observation before delivering it

```mermaid
flowchart TD
    A[Define the task and permitted data scope] --> B[Obtain a consistent observation]
    B --> C[Prepare the actual package for the worker]
    C --> D[Durably retain data and provenance]
    D --> E[Deliver the retained package]
    E --> F[Record delivery and the step result separately]
```

This is the workflow for a mode requiring evidence-based traceability. The system must not send information and then hope to retain it after the agent responds: a failure between those events would leave the decision without its evidence. Confirmation of retention also differs from confirmation of delivery. If the delivery response is lost, the outcome remains unknown, but the prepared package itself is already known.

A large structure may be delivered in pages. Each delivered portion has its own evidence, and the final record shows which pages actually completed and where reading stopped. Several exact pages do not automatically form one consistent snapshot: a single-snapshot mode requires separate support. A connection lost after the second page must not be recorded as “the agent read the entire structure”.

## Example 1. The pump housing changes during analysis

An agent receives the housing's working content: an 8 mm wall thickness. The second page of the attached calculation contains a load table. While the agent analyzes the data, a designer changes the thickness to 10 mm and the calculation file is replaced by a new version.

In a later investigation, the user must see 8 mm and exactly the earlier table that was delivered. The observed working-content values, the exact permitted representation of the page and the extraction provenance are therefore retained. A link to today's housing record and current attachment does not solve the problem.

This capture does not publish the draft or make it an approved engineering configuration. A new request will show 10 mm. If the agent proposes a housing change based on the earlier 8 mm value, application separately checks the freshness of relevant source data. Exact history explains the decision but does not authorize overwriting another person's edit.

## Example 2. “There are no open issues” proves too strong a conclusion

Before releasing a drive, an agent asks whether any issues remain open. It may receive an empty result within the permitted scope. This does not always mean that the entire project has no issues: some data may be inaccessible, search may lag behind, and the result may cover only one assembly.

The evidence must retain the absence response itself, its scope, restrictions and known freshness boundary. A list of found objects alone is insufficient: it does not show which negative conclusion was delivered to the worker. Diagnostics must not disclose restricted issues or their count.

If release requires proven absence of mandatory issues, the domain command performs the corresponding authoritative check. Even yesterday's complete negative result does not authorize ignoring an issue created between analysis and publication. The agent sees that the evidence is stale or insufficient, rather than receiving a false success.

## Example 3. Replacing a drive with an incomplete compatibility table

An agent is assigned to assess replacement of a machine-tool drive. It receives a permitted table slice covering the motor, power module and control-program versions. Compatibility of two individual pairs does not prove that the full trio is suitable. Nor does a search stopped by a time limit establish that an admissible configuration exists.

History needs the selected inputs, exact editions of mandatory rules, checked published states and the extent of the check performed. Users must be able to distinguish “a complete admissible option was found”, “no conflict has yet been found in the portion checked” and “the check could not be completed”.

A positive technical conclusion remains a conclusion. The decision to select the replacement for this machine tool is retained separately from its authorized application, while actual installation is confirmed by its own records. An agent cannot silently select another revision against a binding merely to make the check succeed.

## Files, memory and external sources

For a file, both the original material and the representation delivered matter: a particular page, image, recognized text or extracted table. Permission to read a page does not necessarily permit retention of the entire source document. If the mode defined for the task requires retaining the source and there is no lawful, authorized basis for doing so, execution in that mode is rejected. The same task cannot continue merely by weakening a mandatory guarantee. A separate task with a less complete evidence bundle may run only in a mode explicitly authorized for it: for example, retaining one permitted page and its provenance without promising retention of the whole source document.

An external PLM may provide an exact version or only an observation of the current record. In the latter case, the source, time and content actually received are retained; the system does not invent a common instantaneous snapshot across independent systems. Exact decision inputs and observations of external state remain distinguishable.

Agent memory also has versions, provenance, permissions and a retention period. A new summary does not replace the earlier information package or become an engineering fact simply because an agent produced it. The next step checks the purpose and freshness of memory. Explaining a decision relies on retained materials and observable actions, not a promise of access to the model's hidden internal reasoning.

## What a reviewer will see

```mermaid
sequenceDiagram
    participant P as Reviewer
    participant A as Application
    participant H as Retained history
    P->>A: Open the decision evidence
    A->>A: Check current permissions
    A->>H: Request the permitted historical package
    H-->>A: Return data, provenance and retention limitations
    A-->>P: Show the evidence used then separately from current state
```

The intended user interface should show the assignment, actual actor, run chain, delivered materials, reading limitations, analysis result and linked actions. The current state can be opened alongside it for comparison. This describes expected behavior, not a list of completed screens.

Historical reads check the current reviewer's permissions. The agent's former permission does not give the reviewer access to data restricted today. If required content has been disposed of under an authorized policy or lost, the interface identifies which source materials are unavailable and which part of the decision can therefore no longer be reproduced. A retained file hash helps verify known bytes but cannot reconstruct a missing document.

## Boundaries and verification criteria

Retention serves a declared purpose and period, not indefinite accumulation of everything. Alongside data, the essential meaning of the read must be retained: units, transformation rules and a usable way to read the historical format. History, backups, sensitive information and restrictions on external recipients require a separate enterprise policy.

One exact record does not make everything it references exact. An immutable test result may refer to a mutable calibration record. If that calibration is needed to justify the conclusion, its content at the time must also enter the retained bundle. The boundary follows the purpose of the evidence: there is no need to copy the entire accessible graph, but a dependency essential to the decision's meaning must not be lost.

The next foundation test can run without a real language model: a test worker reads a pump's working content, receives a child assignment, retains an exact proposal and encounters a concurrent edit. The test verifies that the content observed at the time can be recovered, permissions are not inherited automatically and an incomplete result is not declared complete. Real schedules, memory, tool isolation and user supervision are developed in the host application.

Three questions are especially important for product discussion: which actions require a complete evidence bundle; what may be sent to an external worker; and for how long, and to whom, the evidence must remain available. The answers affect storage cost and process design, but do not remove the distinction between factual data, an assignment and authority.

Continue with: [[Safe actions and recovery|Agent-safe-actions]], [[Performance under agent workloads|Performance-and-agents]], [[Digital twins|Digital-twins]], [[Current state and roadmap|Current-state-and-roadmap]].
