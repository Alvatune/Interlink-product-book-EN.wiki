# Selection by engineering maturity

## The task being addressed

A designer, a reviewer and production work with the same product, but they need different admissible structures. A revision verified for calculations is not necessarily authorized for manufacture. An overdue reviewer task does not mean that a drawing's engineering properties have changed. Revoked documentation is needed for investigations but must not enter a new production order.

Users need to compare the maturity of revisions following different lifecycles and select them at the required level. Interlink separates the process step, progression level and engineering maturity so that a document's movement through a workflow does not stand in for its suitability for a particular task.

## Four different questions

| Question | Example |
|---|---|
| Where is the revision in its lifecycle? | “Standards review”, “Approval”, “In effect” |
| What is its engineering maturity? | Verified, reviewed, authorized for production |
| What is happening with people's tasks? | A reviewer received a task, requested a correction or missed the response deadline |
| May the data be used for this operation? | The revision is withdrawn, access is restricted or a valid signature is required |

None of these aspects replaces the others. Published and working revision content are another separate distinction. A working copy does not become official merely because its engineering revision retains a high maturity level.

## How this works in the target model

A lifecycle belongs to an engineering revision. The application product defines its steps, transitions and permissions. Selection may use an engineering maturity scale with an explicitly defined order.

Different domains may have different scales. The maturity of an engineering document and the qualification of a supplier do not have to be comparable as one number. If a shared rule spans several scales, the enterprise must define a mapping. Without one, the system reports that the maturity levels are not comparable instead of assuming that identically numbered stages mean the same thing.

Typical rules include:

- the latest revision authorized for production;
- a revision at or above an agreed maturity level;
- a revision strictly at the selected stage;
- a revision within an explicitly listed set of stages for a particular task.

The rule defines eligible engineering revisions and how to choose among them. The required content of the selected revision is then read, and mandatory operation conditions and compatibility of the resulting structure are checked.

```mermaid
flowchart TD
    A["Work purpose selected"] --> B["Determine the scale and required maturity"]
    B --> C{"Are maturity levels comparable?"}
    C -->|No| D["Require an explicit mapping"]
    C -->|Yes| E["Select an eligible engineering revision"]
    E --> F["Read permitted content"]
    F --> G["Check signatures, prohibitions and final compatibility"]
```

The diagram does not mean that completing a task automatically changes maturity. A transition requires a separate managed action with all prescribed checks.

## Example 1. A gear drawing

Revision 03 of a gearbox gear is authorized for production, revision 04 is undergoing approval, and materials for revision 05 are being prepared in a workspace.

The production coordinator selects the production selection profile and receives the admissible published content of revision 03. The reviewer receives the exact set of materials from revision 04 submitted for review. The designer sees unfinished revision 05 in their working context.

These differences must not depend on whichever window happens to be open. Every action has a purpose and explicit inputs. If the reviewer signs a specific state of revision 04, the next publication of corrected state 04 does not automatically inherit the signature: the decision concerns the earlier data.

## Example 2. A revoked casting

Revision 08 of a housing casting was authorized for use but later withdrawn because its wall thickness was insufficient. Corrected revision 09 is still undergoing tests.

The ordinary production rule does not regard 08 as “the most mature” merely because revocation happened after release. It accounts for the prohibition. If no other eligible revision exists, the structure remains unresolved for production.

A quality investigation must still be able to read the retained data of 08 and the documents applicable when the lot was manufactured. Historical readability and permission for a new release are separate.

## Example 3. A drawing, a manufacturing process and a purchased motor

The enterprise uses three workflows:

- drawing: “Development → Standards review → Approval → Production”;
- manufacturing process: “Design → Verification → In effect”;
- purchased motor: “Under review → Qualified → Prohibited”.

A methods specialist defines which states permit inclusion in a production structure. The mapping is approved on domain grounds: similar names are not evidence of equivalence.

For the motor, qualification may additionally depend on the site and intended use. A universal “above approved” level must not bypass that scope of eligibility. Before release, the order is checked against the full set of mandatory conditions.

## Example 4. Preliminary analysis of a welded frame

An analysis engineer needs a frame that has passed internal verification but has not yet been released. They select “Preliminary assessment: verified or higher”. The report retains the exact content used and records that it is not a basis for production.

After the analysis, the designer changes the wall thickness within the same engineering revision. The earlier analysis does not become evidence for the new content. The change must be assessed and, if necessary, the analysis and approval repeated.

## If the required maturity is unavailable

A strict profile ends selection without an eligible result. An exploratory profile may use a fallback rule authorized in advance: for example, showing a revision under approval when no released revision exists. The warning remains and does not become permission for production.

Fallback must not bypass denied access, explicit revocation for this operation or a mandatory safety restriction. A permitted one-time exception is recorded as a separate domain decision; some restrictions prohibit exceptions altogether.

## What the user will see

The explanation must identify the selected engineering revision, its maturity, the content read, the operation's purpose and the restrictions that took effect. “Level 4 is above level 3” is insufficient: the reader must understand exactly what is permitted.

## What to check in acceptance examples

Confirm the actual progression levels and their relationship to lifecycle steps, the meaning of “Storage”, the behavior of revoked revisions and any module-specific rules. Separately examine where one scale, multiple scales or a simple list of eligible stages is needed.

Acceptance:

1. The production selection profile does not accept a revision under approval in place of a released revision.
2. Revocation is not treated as an increase in maturity.
3. An approval task does not change maturity by itself.
4. Incomparable scales are not compared by number.
5. The signature on one state does not extend to corrected content of the same revision.
6. Working materials do not become official because the revision has reached a high stage.
7. Fallback is explicitly flagged and permitted only for an authorized purpose.

## Implementation status

Separation of lifecycle, maturity, working materials and exact evidence has been accepted as the target workflow. Complete mechanisms, scale configuration and product user interfaces are being implemented in stages; coverage of the agreed scenarios still requires testing.

## Related documents

- [[Latest eligible revision|Selection-latest-version]]
- [[Fallback and no eligible result|Selection-no-match]]
- [[Exact bindings|Selection-exact-fixation]]
- [[Revisions and their content|Versions-and-composition]]
- [[Named iterations and restoration|Selection-iterations]]
