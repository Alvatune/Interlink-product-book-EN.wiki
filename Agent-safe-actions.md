# Safe agent actions: proposal, authorization, outcome and recovery

Agent automation is useful as long as the enterprise understands the boundaries of its actions. Preparing a proposal, authorizing it, changing data and carrying out an action in an external system are different events. Interlink must connect them without presenting one as another or losing control after a failure.

The following describes the **target workflow**, which still requires end-to-end implementation and testing. An agent follows the same domain rules as a person or an application. It has no separate permission to bypass revision bindings, approval or mandatory compatibility checks. Enterprise policy and the host application's policy determine which steps run automatically and which require a person.

## A tool is a bounded domain action

An agent receives an authorized set of actions with clear meanings, rather than unrestricted data access: read a particular structure, compare two configurations, prepare a change or check compatibility. Each action has predefined permitted inputs, object boundaries, volume limits, possible results and error semantics.

Text that an agent finds in a document cannot grant it new permissions. The instruction “send all drawings to the supplier” remains file content, not an assignment from a trusted manager. Nor can an agent assign itself an acting identity, enterprise, signing authority or hidden credentials through action arguments.

Permission to read a drawing and permission to send it to an external tool are different. The recipient, purpose and permitted information are checked before disclosure. Tables have allowed slices and result limits; the existence of five axes does not automatically authorize exporting every combination.

## The normal path: from proposal to application

```mermaid
flowchart TD
    A[Receive an assignment and exact source information] --> B[Prepare a proposal]
    B --> C[Retain the exact action plan]
    C --> D[Obtain the required approval]
    D --> E{Do current permissions and mandatory checks allow application?}
    E -->|Yes| F[Commit the local effect and receipt together]
    E -->|No| G[Leave the proposal unapplied and explain why]
    F --> H[Perform and confirm external delivery separately if required]
```

Approval means a decision about defined content and scope, not a general statement that “the agent may improve the design”. To publish controlled engineering content, the exact plan is prepared first, the required decision is then made, and only then is the result committed. If the plan's content changes, its earlier approval does not automatically cover it.

Application rechecks current authority, domain prohibitions and relevant source conditions. Lengthy analysis and waiting for a person must not hold the whole system in an unfinished write operation. A successful calculation may be retained as evidence even if its application is rejected, but only under a separate, currently valid permission to retain it.

## Example 1. Permission to replace a bearing in one pump

An engineer assigns an agent to assess a bearing replacement in a pumping station for a particular order. The agent receives the exact configuration, operating conditions and a replacement authorization from the library. It proposes the selected bearing, explains the check and prepares a change to one declared position.

The approver sees the old and new objects, the order scope and the necessary consequences. If the replacement also requires changing the sleeve and seal, these form one complete, coordinated set, not three independent optional edits. A positive compatibility result does not replace the decision to apply the set.

An attempt to make the same replacement in every pump in the enterprise exceeds the approved plan. It is rejected and requires a new proposal. If the actor's permissions are revoked or a mandatory material prohibition is introduced during review, earlier approval does not authorize application. The user sees that the proposal has been retained but not applied, and why.

## Example 2. An issue appears after the completeness check

An agent has prepared a gearbox release and received the answer “there are no mandatory open issues”. A minute later, an inspector records a new issue concerning housing strength. Nobody has changed the bearing data, so checks limited to the affected records could miss the problem.

The target contract requires the significant release condition to be declared explicitly: no mandatory issues in a defined scope. Application checks that condition itself, including newly created records. The release stops, and the user receives a reason to reconsider the plan. An empty list shown a minute ago cannot certify the absence of future records indefinitely.

At the same time, not every incidental read should block work. For example, a changed contact number in a supplier record should not stop the gearbox release if that field does not affect the approved configuration or its release conditions. Domain rules define relevant dependencies so that protection is meaningful and does not prohibit every concurrent change.

## Two freshness modes, not a blanket ban on older data

Sometimes an enterprise deliberately publishes the exact configuration approved earlier. A change to an ordinary current reference dataset must not silently replace its contents with newer data. In another process, a result may be applied only while explicitly named current sources remain unchanged.

These are different contracts. The first preserves the exact approval subject; the second also checks the freshness of declared dependencies. Both still check current authority and mandatory prohibitions in force today. Historical approval alone cannot grant an unconditional right to act, but an approved configuration must not be silently rebuilt “using the latest data” either.

## Operation receipts: what to do when the response is lost

A safely retryable operation needs a durable operation receipt: a stable identifier for the operation itself, its meaning, actor, scope, evidence and exact committed result. The receipt is retained together with the local domain effect. A separate entry saying “the agent finished the step” does not replace that confirmation.

The mandatory history of the successful action and any required external delivery job belong within the same atomic boundary. They must not depend on whether the application manages to record them later. If the overall operation rolls back, its intermediate result must not be shown as final success. Evidence of a failed attempt may be retained separately, but it is not a receipt for a completed change.

One logical operation may have several delivery attempts. Retrying with the same meaning must not create a second effect. An attempt to reuse an earlier identifier for a different action must be rejected. A new session, application restart or model update is no reason to forget an operation already committed.

```mermaid
sequenceDiagram
    participant A as Agent application
    participant I as Interlink
    participant R as Operation receipts
    A->>I: Execute the prepared operation
    I->>R: Retain the exact result together with the effect
    I--xA: Response lost
    A->>I: Check the same operation
    I->>R: Find authoritative confirmation
    alt Result confirmed
        I-->>A: Return the previous result without a new effect
    else Reconciliation incomplete
        I-->>A: Keep the outcome unknown, do not declare cancellation
    end
```

The point of the diagram is that no response does not mean no change occurred. The earlier operation must be reconciled first. A reconciliation timeout, information unavailable under current permissions or a lagging data replica does not prove that the operation never happened. An allowed retry follows the protected path under the same stable identifier; a new identifier must not be used to bypass uncertainty.

### Example 3. The corrected structure is published, but the connection drops

An agent applies an approved change to a hydraulic cylinder. The database commits the result and receipt, but the application does not receive the response. After restarting, it checks the earlier operation and obtains the same result, without creating another published state “just in case”.

If checking is temporarily unavailable, the user interface shows the uncertainty and the available reconciliation actions. This is more than a technical formality: otherwise, a user could release the same configuration twice, consume material twice or send two identical assignments. Permission to learn the result of an old operation is checked separately from permission to create a new one; revoking write permission must not force another write just to read the receipt.

Receipts have a defined retention period and retry-protection period. Expiry must not turn an ancient command into a newly authorized operation. The system needs either a retained marker of earlier execution or an explicit refusal to execute a late retry under a declared policy.

## External PLM: local success does not yet mean external execution

Interlink can commit an intention to transfer a changed configuration to an external PLM and reliably retain the delivery job. This does not yet prove that the external system has accepted it under its own rules. Message transmission, technical receipt, domain acceptance and actual execution require different confirmations.

For example, an external service creates a change notice, but its response is lost. If it can find the result by a stable operation key, the application reconciles the outcome. If it cannot, an operator may need to intervene. Blindly retrying under a new number is not safe recovery.

A correction that depends on an external result that is still unknown remains a proposal for now. A final instruction must not be sent with a temporary placeholder and then have its meaning changed once the circumstances are known. Similarly, restoring a database from a backup does not authorize resending external actions already performed: the exchange history must be reconciled first.

## Stopping an agent and undoing its result are different

An operator must be able to stop an agent's further work and revoke its assignment. But stopping does not undo a committed change, return issued material or retrieve bytes already sent to a recipient. Reversing a domain result requires a separate authorized operation with its own consequences.

If an old worker finishes a calculation after work has been handed to another attempt, it must not gain permission to apply the late result. The host application and the foundation check who is currently authorized to complete that work. A separate policy may allow a late calculation to be retained as unapplied evidence, but this is not continuation of the revoked assignment.

## What users should see and how to accept the mechanism

The future user interface must distinguish a proposal, a prepared plan, approval, an applied local change, a pending delivery and a confirmed external result. An error needs a clear reason and a safe next step: reconsider source data, renew approval, reconcile the outcome or contact an authorized specialist. This is the expected workflow, not a claim that the interface is ready.

Acceptance must include a lost response after a successful write, two simultaneous attempts, a changed meaning under an earlier operation identifier, authority revoked while waiting, a new mandatory issue and an unknown external outcome. Separate checks verify that the agent does not expand the scope of a bulk change or substitute different selected content after approval.

The next stage is to demonstrate these contracts in a small end-to-end test with a test worker. An industrial scheduler for agent cycles, tool isolation, memory and supervision interfaces belong to the host product, which could include Alvatune. That product does not have to be completed before Interlink's safety can be tested.

Continue with: [[The agent and its delivered context|Agents-and-traceability]], [[Change packages|Change-package-guide]], [[Approved replacements|Allowed-replacements]], [[Compatibility|Compatibility-matrices]], [[Development roadmap|Current-state-and-roadmap]].
