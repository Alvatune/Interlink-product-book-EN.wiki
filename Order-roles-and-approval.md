# Roles, approval and permissions

## Why an order cannot be released through one anonymous operation

An exact production result brings together decisions by different specialists. The order author is responsible for demand, the designer for the product, the configuration specialist for an eligible variant, the manufacturing engineer for routes and norms, and the planner for the fulfillment method. Release must preserve these responsibility boundaries.

Interlink provides engineering revisions and their exact content, structure, decision provenance and snapshots. The host PLM system defines role names, approval stages, signatures and corporate permissions.

```mermaid
flowchart LR
    A["Order author<br/>lines and quantities"] --> B["Configuration specialist<br/>options and completeness"]
    B --> C["Designer<br/>product revisions and documents"]
    C --> D["Manufacturing engineer<br/>routes and norms"]
    D --> E["Planner<br/>fulfillment and site"]
    E --> F["Approvers<br/>release authorization"]
    F --> G["Trusted publication<br/>complete snapshot"]
    G --> H["Integrator<br/>controlled handover"]
```

The sequence at a particular enterprise may be parallel or follow a different order. The diagram shows the division of decisions, not a mandatory workflow.

## Typical roles

| Role | Primary responsibility | Must not do without separate permission |
|---|---|---|
| Order author | Lines, quantities, purpose and order-specific notes | Release an unfinished design |
| Configuration specialist | Options, compatibility and completeness of the variant | Change the standard design |
| Designer | Product revisions and engineering documents | Select the manufacturing route in place of the manufacturing engineer |
| Manufacturing engineer | Routes, operations, norms and manufacturing documents | Change customer demand |
| Planner | Site, fulfillment method and quantity splitting | Make an unauthorized engineering replacement |
| Production statement author | Production statement content and presentation | Substitute for the exact source snapshot |
| Approver | Check their area and authorize a stage | Silently correct data while signing |
| Publisher | Create a complete snapshot after all checks | Publish only the incomplete fragment they can access |
| Integrator | Reliable handover and exchange protocol | Change the business structure during transformation |
| Model administrator | Types, rules, reference datasets and permissions | Make business decisions on behalf of specialists |

A role may be performed by a person, group or trusted service. What matters is explicitly retaining the decision author and the basis of their authority.

If an AI agent performs part of the work, it does not receive anonymous system-wide permissions. Its own identity, the person or other agent delegating the work, the scope of authorized actions and the data actually shown to it are retained. An agent may propose a replacement or prepare a calculation; authority to approve and apply the result is determined separately. Resuming work after a failure must not issue the same task again under a new number.

## Approval of particular content

A signature must refer to exact data content. An engineering revision designation is insufficient if that revision may acquire a subsequent published state. It is not acceptable to sign “the order in general” and then silently replace drawing content or a route. The approval record identifies:

- the order revision;
- the exact result being checked or its unambiguous basis;
- the approver's area of responsibility;
- comments and decisions;
- time and identity;
- the outcome: approved, rejected or returned for rework;
- the link to subsequent publication.

When a significant change occurs, the system determines which approvals are no longer valid. For example, changing the quantity may not require fresh design approval, but changing the material always does. The enterprise defines the rules.

Releasing a new norm edition does not itself rewrite the subject of an earlier signature. If particular content was approved, it remains historically approved. However, authorization valid today is checked separately before a new use: revoked qualification, a material ban or expired authority may prohibit a new issue. Historical evidence and current authorization are different questions.

## Permissions and the complete snapshot

A user may not have permission to see a confidential subassembly. However, when a production snapshot is prepared, that branch cannot simply be removed and the remainder called the complete order.

Two safe options are permitted:

1. The user does not receive permission to publish the complete order.
2. A trusted service has independent permission to prepare the complete snapshot, while the user interface shows only an authorized representation without changing the snapshot itself. Invoking the service does not grant the user its authority or disclose restricted data through explanations.

The recipient must also be authorized to receive all the data. A separate authorized delivery package may be created for an external subcontractor, but it is not presented as the complete production snapshot of the entire order.

## Separation of duties

For high-responsibility products, the enterprise may prohibit the same person from doing all of the following:

- introducing an order-specific replacement;
- approving it;
- releasing the production result.

This separation reduces the risk of a concealed error and must be configurable in the corporate process rather than hard-coded in the Interlink core.

## Example 1. A northern variant of a pumping station

The manager specifies three stations and a northern configuration. The configuration specialist confirms compatibility of the heating, enclosure and seals. The designer releases the missing drawing. The manufacturing engineer selects the coating route. Those responsible sign for their areas, after which a trusted operation creates the complete snapshot.

The manager cannot bypass an unfinished manufacturing document merely because they can see the top of the order.

## Example 2. Replacing the housing material

The manufacturing engineer proposes replacing the housing material because the blank is unavailable. This affects strength characteristics, so the decision is referred to the designer and quality department.

The manufacturing engineer does not approve the replacement alone. After approval, new content for the design, norms and affected order is published. Whether the material change requires new engineering revisions is set by the domain procedure; saving an edit alone is insufficient for release. Old signatures remain in the history of the previous handover.

## Example 3. A subcontractor package

A subcontractor coats machine frames and should not see the complete line structure. The integrator prepares a separate package: exact frame drawings, coating requirements, quantity and deadlines.

The complete internal order snapshot is retained without truncation. The subcontractor package is linked to it as an authorized representation for a limited purpose.

## Example 4. Correcting a production statement

The production statement author corrects an erroneous instruction link in the statement's working content. The earlier signature does not extend to the corrected content. Approvers see the exact difference and sign the new published result; a new engineering revision of the statement is created only according to procedure. A production snapshot that already exists is not edited. If the structure being handed over or its mandatory supporting evidence bundle changes, a new publication is prepared; otherwise, the corrected statement may refer to the earlier exact basis.

## What replacement approval actually authorizes

Authorization of an [[alternative set|Allowed-replacements]] confirms its suitability within the specified scope. The order separately selects that set for its own positions. Before issue, all participants, quantities, retained assemblies and the [[compatibility of selected content|Compatibility-matrices]] are checked. A signature does not turn a missing mandatory part into an optional one or waive a non-waivable safety requirement.

A manufacturing engineer may, for example, accept a coating from a [[reference dataset|Reference-tables]] for a steel housing and a marine environment. The same choice for an aluminum housing requires its own justification. The check retains the particular norm edition, conditions and tests used. A reference-data change does not rewrite the earlier decision, but its revocation may require a new handover to be stopped and affected orders analyzed.

Even after the task is issued, the replacement motor is not yet considered installed. The actual configuration changes only upon accepted confirmation that a particular instance was installed. Authorization, dispatch of a part from inventory and physical installation are three different events.

## Action audit

For significant operations, the following must be retained:

- who acted and in which role;
- what existed before and after;
- which rule or permission authorized the action;
- which warnings were accepted;
- what justification was entered;
- which handovers and instances were affected.

The log must be understandable for product and quality audits, not only to a developer.

Mandatory records of the author, operation outcome and dispatch task are saved together with the local business effect. A published structure must not be left without mandatory confirmation merely because the application disconnected immediately after saving. A lost response is not treated as rollback: the system establishes the actual outcome and does not create a second issue on a guess. The retention period is determined by purpose, regulatory obligations and deletion holds; “immutable” does not mean automatic perpetual retention of every copy.

## Open questions

- Which roles and stages are needed in the selected enterprise process?
- Which changes invalidate which approvals?
- Is a qualified electronic signature required?
- Who may create an exact product and an exact snapshot?
- How are limited packages for suppliers prepared?
- Is publication with warnings allowed, and who accepts the risk?
- How long is the audit retained, and who may view it?

## Acceptance criteria

1. Every significant decision is linked to a role, author and reason.
2. A signature refers to exact content.
3. A significant change invalidates the required approvals.
4. Permission restrictions do not silently truncate the complete snapshot.
5. A subcontractor package is explicitly distinguished from the complete internal snapshot.
6. Separation of duties can be configured through the host system.
7. An auditor can reconstruct the decision sequence without internal technical knowledge.

## Implementation status

Requirements for atomic publication, an exact basis and complete recording have been formulated. User roles, approval workflows, signatures and corporate permissions belong to integration with the host PLM system and are not implemented as a ready Interlink order module.

## Related documents

- [[Exact handover structure|Order-exact-publication]]
- [[Production statements|Order-production-documents]]
- [[Model delivery and host-system boundaries|Extensibility-and-migration]]
