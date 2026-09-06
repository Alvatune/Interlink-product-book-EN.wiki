# Search, named queries and relationship traversal from the user's perspective

## Why search is part of the data model

In PLM, finding an object form by designation is insufficient. Users search for:

- a stable object or a particular revision of it;
- every product that uses a part;
- documents at a particular maturity level;
- structure positions that satisfy an engineering condition;
- objects being changed in a particular package;
- the exact structure of an order or release;
- data with an additional enterprise attribute.

For these answers to be consistent across the interface, reports, integrations and agent work, search must use the same typed model and an explicitly specified reading mode. A revision selection context is mandatory only when the system must make a selection. It is not required to read known exact immutable content, history, unversioned data or a completed snapshot.

## Five different user tasks

### Find an object

The user searches for a part, document, material, process or order as a stable entity, regardless of how many revisions it has.

### Find a revision

The user needs to find a named engineering revision, then explicitly choose which content to open: published content, working content in an authorized scope or exact retained historical content. For example, revision B of a pump housing and its state after approval of a new fit dimension are not the same address.

### Find through relationships

Examples: “Which gearboxes use this bearing?”, “Which operations use this tooling?” or “Which requirements does this test cover?”

### Expand a structure

The user needs to traverse a product structure, manufacturing route, requirements traceability structure or another named structure in a particular direction and context.

### Run a named query

An enterprise may publish a named query: “released parts without an assigned material”, “orders using fallback selection” or “tooling approaching the end of its service life”.

These tasks produce different results and must not be hidden behind one ambiguous “search everywhere” field.

## How the user starts a search

```mermaid
flowchart TD
    A["Choose a domain"] --> B["Specify the purpose: object, revision, usage, structure or named query"]
    B --> C["Host application explicitly supplies the reading mode<br/>and selection context when needed"]
    C --> D["User specifies domain conditions"]
    D --> E["Application checks permissions; Interlink checks fields, units and domain constraints"]
    E --> F["Execute a typed query (planned capability)"]
    F --> G["Show the result and explain its completeness"]
    G --> H["Open an object form, tree or comparison, or create a task"]
```

The user interface may prefill the selection context from the current task, but when selecting a revision it must display and transmit it explicitly. When opening a particular approved or issued structure for a production order, the application supplies its immutable snapshot. Interlink returns the retained content and does not make a new selection using the current date, site or changed rules.

The entire order need not be frozen: an explicit working context is supplied for its live preparation and replanning. The user can compare a new option with the previously issued structure, but cannot substitute it for the old issue. A new official result requires separate capture. When working on a change, search may show authorized working copies.

## Stable object and particular revision

The result “Part SHAFT-250” must be clearly distinct from “revision 04 of part SHAFT-250”.

An object list shows:

- designation and name;
- type;
- the displayed revision and the mode used to obtain it;
- maturity level;
- whether an open change exists;
- the ability to request a revision-selection explanation separately.

A revision list additionally shows the revision designation, dates, provenance and available content states. A working copy is distinguished from a published result. Historical content does not become current merely because a user found and opened it.

## Explicit reading mode and selection context

Every query explicitly states the required reading mode:

- official state with revision selection using the supplied context;
- future state of a particular package with revision selection using the supplied context;
- a specified engineering revision with an explicit method for reading its content, or known exact immutable content;
- an exact immutable snapshot of a baseline or order;
- history of all revisions;
- unversioned reference data.

If an operation requires selection but the host application has not supplied the mandatory context, Interlink rejects it before executing the query. There is no hidden “safe default mode”. The user may see a prefilled form, but the submitted operation still contains the exact purpose, rule and required conditions. This requirement does not apply to reads that do not need to select a revision at all.

A selection context is unnecessary where no revision selection occurs: reading exact specified immutable content, the history of all revisions, an unversioned object or a completed snapshot. A completed snapshot is read directly and is not recalculated using today's rules.

## Domain conditions instead of technical expressions

The user chooses available properties from the model:

- diameter from 40 to 50 mm;
- material belongs to the corrosion-resistant steel group;
- maturity is at least “approved for production”;
- used in product RC-250;
- effective for series 145 on a specified date.

The user interface checks units, value types and compatibility of conditions before execution. Mass cannot be compared with length, or a date with a designation.

## Relationship search and where-used analysis

### Forward traversal

From an assembly to components, from a manufacturing process to operations, or from a requirement to confirming tests.

### Reverse traversal

From a part to higher-level products, from tooling to operations, or from a document to the processes that use it.

The user chooses a predefined domain route, rather than an arbitrary join of tables. The route definition specifies permitted relationship types, direction, depth and result form.

### Example

The quality department searches for pumps in which seals from a defective lot were actually installed. Where-used analysis of the design part alone is insufficient: it shows where that seal is specified, but does not establish the provenance of installed physical instances. Relationships among the lot, actual installations and released pumps are required. The user must receive that particular kind of result or an explicit statement of which facts are missing. The system does not present possible design usage as a proven list of products to recall.

## Named queries

A named query is a reusable query definition with a clear name and stable identifier. Its content belongs to the exact version of the entire model; Interlink does not promise a separate independent query version. The host product adds ownership, approval, user availability and an execution schedule if needed. Typed execution and the complete user workflow are not yet implemented.

When preparing a new model version, the product team defines:

- business meaning;
- permitted parameters;
- result type;
- revision context;
- sorting and continuation;
- completeness and access rules;
- reference examples;
- expected scale.

A change to query conditions belongs to a new model version. Two reports with the same name must not silently use different conditions: they retain a reference to the query's stable identifier and the exact model version.

## Searching tables and multidimensional data

Three independent kinds of tabular reading have been added to the plan. For a row-based reference dataset, the user selects suitable records: for example, standard screws with the required diameter and length. For a complete grid, the user selects a slice: a coefficient for each material at specified temperatures. For a coordinate map, the user supplies a combination of conditions and receives the associated design, revision or value according to the map definition.

These actions must not be confused. The absence of a screw from a particular reference dataset does not prove that it is prohibited in production. A missing mapping in a “medium × bore × design variant” map means that no result is defined in that edition, unless a separate rule assigns another meaning. Having every grid cell also does not mean that every cell contains a known and verified value: the measurement may not yet have been performed.

A historical calculation uses the exact table edition, retained set of axis values and unit rules. A material added today does not retroactively expand the scope of yesterday's test. These queries are planned; the existing object-combination mechanism is not yet a complete multidimensional search capability. See [[Tabular data|Tabular-data]] and [[Coordinate maps|Coordinate-maps]].

## Large results

The target query must not require loading a million rows in one response. The baseline contract provides a bounded page or continuation that preserves order and context. An ordinary query with continuation does not guarantee a single read point for every portion: data may change between them. If the result must be reproducible later, a suitable immutable snapshot is created first, and subsequent reads use it. A technical projection that accelerates search is not an evidentiary snapshot: it can be rebuilt or deleted.

The total may be expensive to calculate or unknown; no commitment has been accepted to always display an exact row count, completion percentage, background job and stop button.

If an enterprise needs a lengthy export, the host product can organize it as its own job and retain the conditions, model version and read point. Specific progress, cancellation and scheduling mechanisms must be designed and tested separately.

## Completeness and access permissions

Permissions must not silently change domain truth. Three explicit outcomes are possible:

1. The user is authorized to receive the complete result.
2. The user receives a safe restricted list with an indication that it is incomplete.
3. An operation requiring the complete graph — such as publishing a snapshot — is prohibited in full.

A tree cannot be called complete if some branches are hidden by access policy. A sensitive business snapshot is governed by permission for the whole artifact. Historical reading and reused results still check current permissions: permission to see a document in the past is not an indefinite right to read it today.

## What an explanation retains

For an ordinary result, the concise information needed by the user is available:

- query purpose;
- type and model version;
- domain conditions and units;
- revision context;
- the named query used and its version;
- sorting and continuation;
- relationship path;
- revision-selection reason, if an explanation was requested;
- warnings about incompleteness;
- time and provenance, if the result is retained as a report.

An ordinary view does not have to calculate a detailed chain of reasons or retain every candidate considered. An explanation is requested separately when needed by the user, a check or an agent decision; its complete format remains a target capability. An ordinary view does not archive every user click. A published report, agent decision or evidence bundle must, however, retain sufficient provenance.

## How an additional attribute becomes searchable

In the target workflow, if an additional attribute is permitted for search, its type, unit and scope will be published. Such searches may initially be less efficient, and the host product will be able to observe their frequency and cost.

If the attribute becomes widespread, its owner will be able to decide to turn it into a standard physical field with an index and migration. This is managed model evolution, not an automatic action of the already working core. Its user-facing name and meaning must be preserved.

## What an agent does

An agent uses the same permitted named queries and typed queries, while the application sets volume, time and authority limits. To verify a particular issued order structure, the agent reads its exact snapshot. To propose replanning, it separately receives a live working context and compares the new option with the original structure. New preparation does not rewrite the earlier execution basis. If the result is too large for one response, delivery in portions is planned, preserving a consistent reading basis and explicitly indicating whether unread data remain. This portioned delivery still requires implementation.

The basis of a significant agent decision retains the exact content read, the files and tables used, and interpretation rules. Revision designations or query time alone are insufficient. If data are missing, the agent asks a person through the host platform's task mechanism, rather than inventing the missing branch. This is a target scenario, not a finished function of the current core. See [[Agent traceability|Agents-and-traceability]].

## Errors and user actions

| Situation | Clear message | Next action |
|---|---|---|
| Selection-operation context was not supplied | Revisions cannot be selected unambiguously without an explicit purpose and policy | The host application must construct and show the context; no hidden default is used |
| Unknown field | The attribute is not part of the installed model | Choose an available attribute or request an extension |
| Incorrect unit | The condition uses an incompatible quantity | Correct the unit |
| Workspace unavailable | The required permissions for this work or the selected content are not confirmed | Open an authorized official state or request access |
| Query too broad | An excessive volume is expected | Refine the conditions; the host product arranges a lengthy export if supported |
| Result incomplete because of permissions | Some data are unavailable | Use an authorized view; do not publish it as a complete structure |
| No revision in context | The object was found, but no eligible revision is available | Open the selection explanation and create a task for the owner |
| Query definition is outdated | The installed model is incompatible with the earlier definition | Correct the definition in the next model version or use a compatible model version |

## Example 1. A designer searches for a bearing

The designer specifies a bore diameter of 50 mm, a dynamic load rating no lower than required and a climatic design category. Search returns stable objects and shows for each the revision selected by the design policy. One bearing is found, but its latest revision has been canceled; the explanation shows that the previous eligible revision was selected or the result was stopped, according to the explicit policy.

The designer compares candidates and separately changes a position in their work. Depending on the task, they may pin a named engineering revision or exact verified content. Search itself does not change the structure, and saving the selected option does not yet publish the change.

## Example 2. A manufacturing engineer searches for tooling usage

Before retiring a die, a manufacturing engineer runs where-used analysis. The system shows the manufacturing operations, process revisions, products and open orders that require the die. Historical processes are separated from current ones, and working copies are available only with confirmed authority for the relevant workspace.

## Example 3. A manager monitors missing materials

In the target solution, the host product runs the “released parts without material” named query nightly and creates a work list. After a model change, the definition is validated again. The job scheduler, owners, permissions and trend screen belong to the host product; Interlink provides an identified query definition and the target typed execution path.

## How the result is verified

Search and traversal can be considered confirmed when:

- a selection query without its mandatory context is rejected, while exact and unversioned reading require no unnecessary conditions;
- a particular approved or issued order structure opens from a snapshot and does not change after new revisions appear; live preparation is read separately and requires a newly retained result;
- continuation does not create a false promise of a total count, completion percentage or a single read point;
- an explanation can be requested separately and matches the actual result;
- a named query retains its stable identifier and its link to the exact model version;
- a complete evidentiary result is not built from branches hidden by access policy;
- search, where-used analysis and multilevel traversals pass reference scenarios under identical initial conditions, and every difference has a clear classification.

## Implementation status

In the current implementation, the model language contains query and traversal definitions; some application representations and mechanisms for preparing the physical schema and its changes have been developed. Complete production search, execution of all PostgreSQL queries and the user interface are not yet available. New tabular forms, explicit reading mode, portioned delivery, explanations and exact bases for agent decisions are planned. They must still be implemented and verified using production-scale scenarios and load.

Related documents: [[How the model works|Data-model-runtime]], [[Revision selection|Selection-user-work]], [[Performance|Data-performance-and-agents]], [[Model lifecycle|Data-model-lifecycle]].
