# Tables, reference data and multidimensional mappings

Much of an enterprise's engineering knowledge lives in tables rather than part records: size series, consumption standards, test results and lists of approved combinations. Keeping such a table only as an attachment is insufficient when a designer, calculation program or agent needs to retrieve a particular value quickly, check its provenance and later reproduce the decision made.

In Interlink's target model, tabular information becomes managed data in its own right. A file remains a convenient source and exchange format, but looking up a coefficient does not require opening and parsing the entire workbook each time. Identical screen layouts do not imply identical rules: a size catalogue, a complete measurement grid and a map of permitted designs serve different purposes.

**Description status: accepted direction and implementation plan as of 6 September 2026.** The following describes a future user workflow. These user interfaces are not yet available. Exact size limits, performance and the completeness of migration from a particular source-system installation must be demonstrated through testing.

<a id="three-forms-with-different-data-requirements"></a>

## Three forms with different data requirements

| Form | Question it answers | Meaning of an empty location |
|---|---|---|
| [Reference table of existing rows](Reference-tables) | Which sizes, standards or offers are actually defined? | This row does not exist in the selected source; not every combination of column values is implied |
| [Complete multidimensional table](Multidimensional-tables) | Is there a result for every point in the declared finite programme? | In a working table, unfinished work; in a published complete grid, a violation of the declared completeness |
| [Coordinate map](Coordinate-maps) | What result is defined for this combination of attributes? | No mapping is defined; a prohibition or permission requires an additional rule |

Screws with diameters of 6 and 8 mm may not be manufactured in every length. A screw table must therefore not invent missing sizes. Conversely, if a laboratory has committed to testing two materials at three temperatures and two pressures, all twelve points are expected. A map from “medium, diameter, environmental variant → valve design” stores only known mappings and may deliberately remain sparse.

```mermaid
flowchart TD
    A["What information needs to be maintained?"] --> B{"Is every combination of<br/>the specified values required?"}
    B -->|Yes| C["Complete multidimensional table"]
    B -->|No| D{"Is the main purpose to obtain a result<br/>from a combination of attributes?"}
    D -->|Yes| E["Coordinate map"]
    D -->|No| F["Reference table of existing rows"]
```

First establish what the dataset represents and what it must provide: individual rows, every combination of finite axes, or only defined mappings. Then choose its presentation. Swapping rows and columns does not turn a reference table into a complete grid. If the table also expresses engineering authorization, rules for checking that authorization are added to the selected form.

## From a table to an engineering decision

The existence of a row does not by itself authorize using its result in a product. Two related mechanisms are also needed:

- [[Approved replacements|Allowed-replacements]] explain **what may replace the original object or a complete set**, within which scope and on what basis.
- [[Compatibility matrices|Compatibility-matrices]] explain **whether all selected participants can work together**, including constraints on particular revisions, materials, operating modes and shared resources.

For example, a reference table may return three seals with suitable dimensions. A replacement list may authorize two of them for this pump. Checking the medium and temperature may leave one. Selecting the seal's revision remains ordinary [[revision selection|Version-selection-guide]], while its physical installation is a separate [[operating event|Order-units-lots-as-built]]. A single green cell cannot stand in for these stages.

## What all forms share

A dataset has a clear owner, purpose, structure and exact content. Its owner may be, for example, the plant fastener catalogue or a test programme. The structure defines the meaning of columns and axes, value types, units and permitted results. An edition fixes particular rows, values and axis membership. A presentation merely determines what appears as rows, columns or filters.

Axes may contain numbers with units, enumerated values such as “standard / marine variant”, members of a managed list, or references to materials and other objects. There is no need to create a separate record for every temperature or every number in a cell. A record is needed when the subject has relationships, history and responsibility of its own.

A cell's address consists of its meaningful attributes, not its row number on screen. “Housing steel, 100 °C, thickness 12 mm” retains its meaning after columns are rearranged. However, this address must belong to a particular reference dataset and its content: the same coordinate in two reference datasets does not imply the same result.

## How the work will be organized

The data steward selects the established form, identifies the source and prepares working content. Rows can be entered manually or imported in portions. The system must show type and unit errors, duplicate keys, unknown values, differences from previous content and the scope of the received import.

Saving working content does not constitute official publication. Participants preparing the data see unfinished content according to their permissions; consumers of the approved reference dataset continue to use its previously accepted content. If the process requires approval, the approver reviews a particular checked result. Changing one cell after approval must not silently bring it under the old approval.

Official acceptance fixes the approved data and its provenance. The new edition becomes available to new requests under enterprise rules. An old calculation or order is not recalculated automatically: it must retain the basis it actually used. Old data may be restored to working content; this action must not replace history.

It is also necessary to distinguish the precision of the table itself from the precision of its outgoing references. An immutable map pointing to “a valve of this family” preserves that mapping but does not freeze future revisions of the valve. Reproducible issue requires separately fixing the target content and necessary dependencies actually used.

## Three end-to-end examples

### 1. Fasteners for a bearing assembly

A gearbox designer looks for a screw with a particular diameter, length and coating. The reference table returns existing rows from the standard. If the combination is absent, the system does not create a new size from a diameter and length that are each known separately. The designer changes the query or considers an authorized alternative.

The selected row supplies dimensions and a designation. Creating or updating the record for a part to be used from that row is a separate action that retains the source. A later mass correction in the reference table does not rewrite an already issued bill of materials without a managed change. The detailed workflow is described in [[Reference tables|Reference-tables]].

### 2. Preparing a pump thermal calculation

A laboratory maintains characteristics of two housing materials at three temperatures and two pressures. A manufacturing engineer sees twelve planned points, but one is marked “not measured”. The test programme is fully accounted for, yet the data is still insufficient for the final calculation.

Once the final measurement is obtained, new exact content is accepted. The calculation uses it with its sources recorded; the earlier preliminary calculation retains its incompleteness and previous inputs. If an intermediate temperature is needed, the system does not present unsolicited interpolation as a measurement result. This is a matter for the [[complete grid|Multidimensional-tables]] and a separately authorized calculation procedure.

### 3. Configuring a pumping station for an offshore site

A map based on medium, diameter and variant proposes two valves. Replacement authorization limits the choice for this station location. Ordinary revision selection determines the selected valve's content, after which its actual connection dimensions, coating and environmental conditions are checked.

A failed check does not mean that the system may silently take another valve revision. The user needs a new proposal with an explanation. The approved decision concerns a particular order or structure position; information about the valve actually installed will arrive later. The [[map|Coordinate-maps]], [[replacement authorization|Allowed-replacements]] and [[compatibility check|Compatibility-matrices]] operate in sequence here.

## Extending beyond mechanical engineering

In apparel, a measurement table may be complete for all declared sizes and measurement points, while a “colour × size × market” assortment map is sparse. A complete measurement table does not automatically create a product in every colour and size. Permitted combinations may be approved before individual product records exist.

In logistics, a tariff reference table, a complete distance table and a map of served routes are likewise different. Knowing a distance does not mean that a carrier accepts freight on that route. Interlink's generality lies in preserving these distinctions, rather than imposing an engineering lifecycle on all data.

## Why this matters for workload and agents

Indexed values are planned to be stored in structured form. The system will therefore be able to query a single cell, a small group of points, a range of indicators or a slice along selected axes. An agent will not need the entire reference dataset for one decision. This provides a basis for handling heavy workloads and controlling response sizes, but does not promise identical speed at every number of dimensions.

Specialized storage for very large numerical arrays is planned as a further development. It must not change address semantics, lose history or conceal incompleteness. Advanced computation and such arrays are no reason to defer required reference-data scenarios: sizes, material substitutes, adhesive selection and coatings.

An agent uses the same access restrictions and decision evidence as a person. The word “suitable” in its answer does not replace a system check. An incomplete response, hidden rows and a read error do not become proof that data is absent.

## What remains to be demonstrated

Acceptance must demonstrate more than an attractive table: stable addresses after rows are rearranged, controlled imports without data loss, a distinction between unknown and prohibited, historical reproduction of a calculation, and correct handling of conflicting edits. Migrating existing data additionally requires real examples of sources, formulas, selection rules and ambiguous empty cells.

Start with the nearest task: a [[reference table|Reference-tables]], a [[complete multidimensional grid|Multidimensional-tables]] or a [[sparse coordinate map|Coordinate-maps]]. The shared model is explained in the [[data guide|Data-guide]], and work status in the [[roadmap|Current-state-and-roadmap]].
