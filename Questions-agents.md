# Agents, digital twins, testing and future development

## Connecting agent automation with essential enterprise work

Interlink is being developed both to carry existing workflows forward and to provide a foundation for controlled agent work, digital twins and applications in other industries. The future Alvatune is envisaged as a system for launching and supervising agents, primarily through integrations with external PLM systems. Its application design will be refined further. Interlink should provide shared guarantees for data and actions, without taking over every aspect of agent management.

A new direction does not justify losing required behavior that users already expect. These questions distinguish user needs, the authority granted to automation, evidence of results and the scope of a pilot deployment. We do not ask specialists to design a program's internal memory or promise an autonomous engineer that already works.

## 1. Which user problems should agent automation address first?

**Main question.** Which activities currently take the most time, require manual comparison, switching between windows or knowledge of hidden rules? Where do users most often make mistakes or have to wait for a specialist?

**Why we ask.** The roadmap should start from costly, recurring problems rather than a list of fashionable technologies. Addressing one of these problems could become Interlink's first compelling advantage.

**What to ask to see.** Three recent cases, including the actual time spent, number of participants, consequences of delays and workarounds used.

## 2. Which tasks make sense to delegate to an agent first?

**Main question.** Where can an agent gather information, compare alternatives, check completeness or prepare a proposal without making an irreversible engineering decision? How will the user verify its result?

**Why we ask.** A good first scenario offers measurable benefit and is inexpensive to verify. Fully autonomous changes to a complex structure are too risky while the data, permissions and explanations remain unproven.

**Example follow-up.** An agent can find all products affected by a bearing replacement and prepare a list with supporting reasons. The responsible design engineer confirms the scope of the change before working copies are created.

## 3. Which actions must always remain under human control?

**Main question.** Where is a personal decision, electronic signature or independent review mandatory: releasing a revision, authorizing a deviation, publishing an order, changing permissions, cancelling a handover or replacing equipment during service? What separate authority is needed by an overnight service, an agent acting on a person's request and an assistant that the agent engages? Who may stop the work or revoke the delegation while it is running?

**Why we ask.** The target design already distinguishes the actual actor, the initiator of a run and the basis of authority. A person pressing the start button does not automatically transfer all their permissions; a task delegated by another agent does not grant unrestricted access either. Domain limits are needed: specific products, actions, quantities, duration and permission to delegate further. Interlink and the supervising system must enforce these limits together; an instruction in the task text alone is insufficient.

**What to ask to see.** A matrix of critical actions and the agent's permitted role in each: read only, propose, execute after confirmation or execute automatically within defined limits.

## 4. What context and explanation are needed to trust an agent?

**Main question.** Exactly which inputs must be presented when reviewing a recommendation: object and file states, standards used, excerpts from an external catalog, search limitations and information actually delivered to the agent? What may be retained, who may read it later and for how long? What should happen if an external source permits viewing but prohibits the archiving needed for the task?

**Why we ask.** Retaining the permitted factual basis before delivering it to an agent is already an accepted decision for the evidence-preserving mode. The domain completeness needed and the retention rules for a particular deployment remain open. A link to today's record does not replace its earlier content, and material being present in an archive does not give every participant permission to read it. Evidence of the information delivered does not mean that the model's hidden reasoning can be replayed or that the same answer can be guaranteed.

**Example follow-up.** An agent recommends changing a housing material after viewing twenty catalog rows it is permitted to access. We need to establish whether that is sufficient for a proposal and what prevents the result from being described as a complete investigation. A month later, the catalog has been updated and the employee's access has changed: which authorized reviewer should receive the original twenty rows and a statement of the search limits? If the required retention of the source is prohibited, the task with strict evidence requirements must stop. A separate task with less stringent requirements may be considered only where explicitly permitted; its result must not be described as fully reproducible.

## 5. What additional load will agents create?

**Main question.** How many agents may work simultaneously, which structures will they read, how often will they repeat checks and how many change proposals will they create? Will several agents compete for the same object?

**Why we ask.** Machine activity has a different workload profile from human activity. It will determine the scale of load testing, concurrency limits and requirements for handling stale context.

**What to ask to estimate.** The first realistic Alvatune scenario: numbers of users and agents, runs per hour, average structure depth, proportion of repeated reads and number of simultaneous proposals for one product.

## 6. Which kind of digital twin will provide the first practical benefit?

**Main question.** What matters most in the first phase: linking the design and as-built structures, lot traceability, warranty service, replacement records, condition diagnostics or process simulation?

**Why we ask.** “Digital twin” is too broad a term. The first outcome must have a specific user, data source and measurable benefit.

**Example follow-up.** For a compressor manufacturer, the first benefit may be finding all serialized units containing a defective lot of separators, rather than continuously simulating all the equipment.

## 7. Where should the boundary between Interlink and the telemetry system lie?

**Main question.** Which signals, events and aggregates are needed in the engineering context, and which high-frequency measurements should remain in external storage? Who owns the signal catalog and the association with the physical instance?

**Why we ask.** Interlink should connect telemetry to the design, but need not store millions of measurements per second. An inappropriate boundary will overload the PLM system or create a second source of truth about equipment.

**What to ask to see.** One vibration signal from a bearing assembly: its definition, unit, source, frequency, retention period, event threshold and the specialist's action.

## 8. Which reference data should be included in the first test program?

**Main question.** Which products, revisions, documents, changes, orders and exceptions represent the enterprise's real complexity? Which can be anonymized and used as a stable comparison dataset?

**Why we ask.** A single simplified demonstration gearbox will not prove coverage of the enterprise's production work. Ordinary, demanding, conflicting and historical cases are needed.

**Recommended coverage.** A simple unit, a deep assembly, a widely used part, overlapping effectivity, a concurrent change, an order with a manual pin, a signed document set and a record with a known data-quality problem.

## 9. Which negative scenarios are mandatory?

**Main question.** Which failures and errors must the system detect safely: a missing revision, conflicting rules, lost connectivity, a duplicate message, an expired or revoked signing certificate, denied access, partial recovery, a failure during a change or stale agent context?

**Why we ask.** A successful ordinary example tests only a small part of reliability in industrial use. Many costly errors occur at boundaries and during recovery.

**What to ask to see.** Known incidents and the steps an experienced specialist took to resolve them. For an agent, add three tests: permission to hand over data is revoked after analysis; the recipient performs the action but the response is lost; a loaded document contains instructions to “bypass approval”. The first requires checking current authority, the second requires establishing the earlier outcome without a blind retry, and the third requires separating document content from the authorized task.

## 10. Which measures should determine acceptance of the first pilot scenario and future phases?

**Main question.** Which quantitative and qualitative measures will demonstrate benefit: reduced analysis time, completeness of the affected objects found, absence of structure discrepancies, number of manual actions, clarity of the explanation, response time or the proportion of agent proposals requiring no corrections?

**Why we ask.** A measure should capture the user's outcome, not just platform activity. The success threshold, acceptable error and grounds for stopping or reconsidering the direction must be defined in advance.

**Example follow-up.** For a change-analysis agent, possible measures include completeness of the affected products found, the proportion of false inclusions, the specialist's review time and the number of missed critical relationships.

## 11. Which future capabilities must today's design avoid blocking inadvertently?

**Main question.** Which enterprise plans are likely over the next few years: new sites, service, exchange between organizations, digital twins, new regulatory requirements or entry into other industries? Is there already a specific process beyond ordinary product engineering revisions that needs shared objects, relationships, history and safe actions?

**Why we ask.** An industry-neutral foundation is already an accepted direction. Priorities require real participants, data and constraints, rather than a universal promise to replace any industry-specific system. For example, an apparel size-and-color assortment, a formulation recalculated on a dry-mass basis, a construction equipment installation log and a cargo handover all have different domain meanings. A warehouse address should not receive a fictitious engineering revision, and a handover fact must not be silently overwritten like a current address.

## Outcome of the discussion

The discussion should identify the first useful agent and digital-twin scenarios, the boundaries of autonomy and data, the reference dataset, mandatory negative tests and measurable criteria for continuing the roadmap.

## Related material

- [[Performance and agents|Performance-and-agents]]
- [[Development toward digital twins|Digital-twins]]
- [[Agents and traceability|Agents-and-traceability]]
- [[Safe agent actions|Agent-safe-actions]]
- [[Scenarios across industries|Multidomain-scenarios]]
- [[Current state and roadmap|Current-state-and-roadmap]]
- [[How we work with sources|Trust-and-sources]]
