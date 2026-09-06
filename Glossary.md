# Glossary

This glossary describes the book's target model as of 6 September 2026. Words such as “revision”, “save”, “pin” and “context” do not determine the outcome unless their meaning is made explicit.

## Object, engineering revision and content

| Term | Domain meaning |
|---|---|
| Object | A product, document, organization, shipment or other entity whose identity persists as its data changes |
| Engineering revision | A distinct line of development of a design or document: for example, revision B of a pump housing. New published states may appear within it |
| Published state | Immutable content of a particular engineering revision, retained when editing is explicitly completed. It does not automatically constitute a new engineering revision |
| Working content, draft | An unpublished edit of a selected revision in a workspace. Saving the draft does not change official content |
| Exact content | A particular immutable state or retained evidence read without selecting the “latest” content again |
| Mutable record | Data that can be edited after checking that another participant has not changed it. A supplier record with contact details is an example. Correcting its telephone number changes that record's attribute, not a separate engineering revision |
| Immutable fact | A record of an event or observation. A correction is a new linked fact, not the erasure of the earlier one |
| Structure position | A particular place where a component is used, with its own quantity, designation and conditions |
| Position lineage | The stable identity of a place across structure states. The owner, relationship type and lineage identify a local position. A particular occurrence in an expanded structure additionally requires the root and complete path |

A designer corrects a surface-finish requirement in revision B of a housing. An intermediate save changes only the working content. Explicit publication creates a new state of the same revision B. Moving to revision C is a separate engineering decision. A previously issued drawing continues to refer to its earlier exact content.

In a logistics example, a contact number is corrected in a mutable carrier record. Receipt of goods is recorded separately as an event. If that event record contains an error, a corrective record refers to the original; the event history remains intact. See [[The shared object foundation|Object-foundation]].

## Work, reading and approval

| Term | Domain meaning |
|---|---|
| Workspace | Where unfinished work is prepared; it can outlive a publication and contain several design efforts |
| Selection context | Saved revision assignments and content-reading choices for collaborative work. Not the workspace, change notice or package |
| Read and selection inputs | All inputs of a particular view: root, context, series, date, rules, access and required precision |
| Change package | A selected, coordinated set of future actions that is prepared, checked and committed as one domain change |
| Atomic publication set | Several packages committed together on an all-or-nothing basis. Grouping selection contexts does not itself require this |
| Applying a change package | Committing exactly the checked actions. Publishes states for engineering edits; performs an authorized update for ordinary records |
| Named iteration | A durable, named checkpoint of selected object content or working edits |
| Restoring an iteration | Returning selected content to validated working destinations. Does not itself publish new states |
| Approval subject | The exact content and relevant supporting inputs approved by a person. Approval does not automatically apply to other data |

Two contexts can select the same engineering revision and still conflict: one requires its earlier exact state, the other a working edit. Conversely, two departments can view a future structure together without requiring each other to finish at the same time. See [[Selection contexts|Selection-contexts]] and [[Workspaces and parallel work|Workspaces-and-parallel-work]].

## Binding and selection

| Term | Domain meaning |
|---|---|
| Revision pin, hard binding | A requirement to remain on the specified engineering revision. Does not itself freeze its content forever |
| Exact-state pin | A requirement to read a particular published state rather than newer content of the same revision |
| Persistent revision preference, soft binding | A retained intention to use a specified revision at a position; whether it participates depends on the mode and rules. Not a temporary package setting |
| Temporary preference | A separate, scoped trial choice, not a substitute for a persistent soft binding |
| Designated main revision | A revision explicitly designated as the main one. Need not be the newest |
| Latest eligible revision | The newest revision in the declared ordering among those allowed in the scenario |
| Effectivity | Conditions governing use: root product, series, serial number, date and other declared domain attributes |
| Engineering maturity | A revision's level of readiness. Does not replace its full lifecycle, signatures, permissions or tasks |
| Selection rule | A managed rule for selecting a revision and its content from given inputs |
| Fallback selection | A pre-authorized alternative method with an explicit reason. Not a way around a revision pin, denied access or incompatibility |
| Selection basis | An explanation of the data and rules that produced the result |
| No eligible revision found | The position is required, but no admissible result is available. The position must not silently disappear |
| Position inclusion condition | A rule determining whether the position is required in the selected configuration |

If a pump is pinned to revision 02, revision 03 is not substituted for it. A reproducible test also needs the exact state of revision 02. A soft intention to “use 02” is a third situation: it remains position data even when an authorized viewing mode temporarily disregards it. See [[Persistent revision preferences|Selection-soft-concretion]].

## Tables, replacements and compatibility

| Term | Domain meaning |
|---|---|
| Indexed dataset | Reference rows or values that can be searched efficiently using declared attributes, rather than just an attached file |
| Complete multidimensional table | A grid of all combinations of selected finite axes. A cell's existence does not guarantee that its value is known or suitable for every purpose |
| Coordinate map | A sparse mapping from combinations of attributes to values, objects, revisions or candidate sets |
| Coordinates | Named axis values, such as a temperature of 80 °C and steel as the housing material. Not necessarily geometric coordinates |
| Exact dataset edition | A fixed reference-data basis. A live reference from a cell requires a separate choice of exact target content |
| Approved replacement | Directional authorization to replace a specified object or set under stated conditions |
| Alternatives library | Reusable descriptions of alternatives. Their existence does not mean they are selected for every order |
| Contextual alternative selection | A decision to use an alternative for a particular order, structure or occurrence |
| Compatibility | Compliance of the complete selected set with all mandatory constraints evaluated together |
| Application record | A change to specific data under the selected and authorized plan |
| Installation record | Confirmation of a physical action: what was actually removed and installed |

An empty cell is not by itself a prohibition. Each component being compatible with a controller individually does not prove that the complete cabinet stays within its capacity. These distinctions are explained in [[Tabular data|Tabular-data]] and [[Compatibility matrices|Compatibility-matrices]].

## Orders, history and agents

| Term | Domain meaning |
|---|---|
| Live order | An evolving description of demand and its preparation |
| Manufacturing norm | A declared material-consumption or labor standard, with its unit and calculation basis: for example, material per part or setup time per lot. Distinct from a machining allowance, which is extra stock to be removed |
| Handover snapshot | The immutable, complete structure of a particular issue, not recalculated retrospectively |
| Physical instance | A particular manufactured unit with its own identity |
| Lot | A traceable group of units, not one large physical instance |
| Functional location | A place fulfilling a function that persists when its equipment is replaced |
| As-built or as-maintained configuration | What is actually installed in an instance, based on confirmed events |
| Exact decision evidence | Object content, files, rules and observations used in making a decision |
| Delivered context | What a person or agent was actually shown: data, pages, excerpts and completeness limitations |
| Operation receipt | Durable confirmation of the result of a particular intention, helping prevent duplicate effects |
| Unknown outcome | A response has been lost or confirmation is insufficient. This proves neither success nor rollback |
| History retention | Keeping data, files and ways to read them for the purpose and period set by policy |
| Delegation of authority | An explicitly bounded right to act on behalf of a person or another actor; not a permanent copy of all their permissions |

Permission to install a new motor does not rewrite a machine's actual configuration: installation must be recorded. A log entry saying “the agent read the drawing” is also insufficient: it matters which drawing, and which part of it, the agent actually received.

Further reading: [[Orders|Orders-guide]], [[Agent traceability|Agents-and-traceability]], [[Safe agent actions|Agent-safe-actions]].
