# Reference datasets and tables of existing rows

## Why a table needs to be part of the system, not only a file

A designer needs standard fastener dimensions, a manufacturing engineer needs consumption standards, and procurement needs supplier offers. This information often takes the form of a table in which each row has its own domain meaning. The user wants to find a suitable record, understand its provenance and use a particular value in a part, calculation or order.

Interlink plans to maintain this information as structured reference datasets. Searches by diameter, material or mass range must query the data itself, rather than the text of an attached file. The original catalogue file is retained as a source, but does not become the only way to access each value.

**This is an accepted target approach, not a claim of a completed subsystem.** The workflow described is a requirement for the future product. It must be tested against real catalogues, formulas, update rules and user tasks.

## Why this is not a complete grid

Suppose a table contains screws of two diameters and three lengths. This does not imply that the standard permits all six combinations. The reference table stores the rows that actually exist. A missing size is not a data-entry error if it is absent from the accepted source.

| Row in the illustrative catalogue | Diameter | Length | Variant |
|---|---|---|---|
| Screw for a small housing cover | 6 mm | 20 mm | Protective coating |
| Screw for a medium housing cover | 6 mm | 30 mm | Protective coating |
| Screw for a reinforced cover | 8 mm | 30 mm | Protective coating |

This table does not create a screw of 8 mm diameter and 20 mm length. If the source adds one later, it will be a new row with provenance. If two manufacturers offer identical dimensions, their rows may remain distinct: manufacturer, standard or variant form part of their domain identity.

Completeness of a reference dataset means conformity to the declared source and scope: for example, “all rows in the selected section of this edition of the standard”. It is not the same as [[completeness of a multidimensional grid|Multidimensional-tables]].

## What must be defined before adding data

The reference-data steward determines the catalogue's purpose, owner and source. The row structure is then chosen: which values are mandatory, where units are needed, what distinguishes rows and which references are permitted. “Length” and “material” columns must not become free-text notes if they will be used for filtering or checking applicability.

Common catalogue properties can be stored separately from the size series. For example, the standard's name and source concern the entire series, while mass and connection dimensions concern a particular row. One size series can serve several related views without manually copying each value.

Selecting a part often requires two bases together: **the catalogue variant and a stable row in the size series**. The variant defines, for example, material and coating; the row defines dimensions. The same dimensional row may serve both standard and corrosion-resistant variants. A stable reference to the row and the selected variant with its content must therefore be retained: otherwise the dimensions will be known but the material of the part used will not. A row number on screen does not replace these bases. In source scenarios where an object is linked only to a catalogue section without selecting a dimensional row, that link must also retain its more general meaning.

A table and part records do not have to correspond one to one. A reference row may exist before a particular part is created for use. If the enterprise needs a separate record with approvals, files and relationships, it is deliberately created or linked to the row, rather than created automatically just to store any number.

## How import and acceptance will work

```mermaid
flowchart TD
    A["Choose the source and import scope"] --> B["Import working rows"]
    B --> C["Map columns, units and rows"]
    C --> D{"Have errors and discrepancies<br/>been resolved?"}
    D -->|No| E["Correct or defer disputed data"]
    E --> C
    D -->|Yes| F["Submit exact content for acceptance"]
```

Before importing, the user distinguishes a full replacement of a declared section from the receipt of individual changes. If only corrected rows have been received, the absence of other rows from the file does not mean they should be deleted. Likewise, an unfilled column in a partial message must not silently erase the previous value.

Preparation retains the source, received information, mapping result and list of discrepancies. The responsible person sees which rows will be added, which will change and which need a decision. Searches by ordinary consumers continue to use the accepted edition unless they have explicit access to working preparation.

A check result applies to particular content. If concurrent editing occurs or the source changes, the system must show that the preparation basis has changed. A checked row must not be silently replaced with a new one while treating the previous approval as valid for it.

```mermaid
flowchart TD
    A["Checked reference-dataset content"] --> B{"Are acceptance rules and<br/>current authority satisfied?"}
    B -->|No| C["Keep in preparation<br/>and explain the obstacle"]
    B -->|Yes| D["Fix the accepted edition"]
    D --> E["Use it for new requests"]
    D --> F["Retain the previous bases<br/>of old calculations and issues"]
```

Saving working content and official acceptance are different. For a reference dataset under engineering control, these are content preparation and publication; operational data may follow another established recording process. In every case, exact consumption must retain the agreed basis. There is no need to invent a separate engineering revision for every row or numerical correction.

## How the user obtains and applies a result

The planned user interface must show the catalogue's source and content, selection conditions, matching rows, units and usage restrictions. It will support requesting one row, several known entries together, or a small range of suitable values. Large result sets are divided into pages or portions. Users must see that they received only part of the catalogue, which selection conditions were applied and how to obtain the remaining results.

A search does not itself change records or structures. If a manufacturing engineer decides to transfer a standard value into an operation or update linked records from a new reference dataset, this is a separate action. It shows the affected objects and retains the source link. This is especially important where enterprise-specific adjustments are permitted only in certain fields.

Importing a normative source does not make the enterprise its author. Interlink may provide agreed access to an accepted copy, but does not gain the right to change the original standard on behalf of its publisher.

## Example 1. Selecting fasteners for a gearbox cover

A designer develops a gearbox cover and specifies diameter, length, coating and the source of the size series. The system returns two rows of the same size from different manufacturers. The user sees that these are not accidental duplicates: the rows have different provenance and usage conditions.

The designer selects a series authorized by the enterprise and links it to the part to be used. Dimensions can be transferred into the record through an explicit action; the source remains in the history. If the required length is not in the series, the result is an absent row in that source, not an automatically created part or a worldwide prohibition on such a part.

Later, the supplier corrects the mass. The responsible person accepts a new catalogue edition. This makes it possible to assess the impact on products still in preparation, but does not silently change the mass in an already issued order. Updating information already used is a separate action.

## Example 2. Stock allowances and consumption standards for two production sites

A manufacturing engineer prepares a table of machining allowances and stock consumption standards. One site uses one set of values for its cutting method; the other uses different values. The reference dataset explicitly distinguishes material, size, processing method and scope of application; identical stock names do not make the standards identical.

A branch sends a file containing corrections only to its own section. That precise scope is declared during import. Rows for the other site are retained. If two different values arrive for one key without an explanation, the system presents a conflict rather than choosing the last row in the file.

After checking, the manufacturing engineer accepts the updated section and proposes reviewing the standards of particular unfinished manufacturing processes. Approval concerns the list of affected operations. Opening a new table is not enough to change all production across the enterprise automatically.

## Example 3. Formulas and a shared dimensional basis for a pump family

A pump family uses a common size series for its nozzles. Some values come from the source; others are calculated using an accepted formula. Several pump variants reference the same series, without requiring a manual copy in every variant.

The responsible person corrects a source dimension in working content. The system must show the changed rows and dependent calculated values. A calculated value is not presented as a measured value: its inputs and procedure are known. An unsupported formula must be identified as requiring migration or separate implementation, rather than replaced with the previous number without a warning.

Exact content with checked results is selected for approval. If the formula or inputs change after checking, another check is required. An old pump calculation retains its previously used data and the meaning of the computation within the accepted retention policy. A lost historical basis cannot be replaced with a current one and the calculation called reproduced.

## An example from another industry: a food-ingredient catalogue

A food manufacturing technologist may maintain rows of supplied ingredients with component content, units, sources and usage restrictions. Two apparently identical entries from different suppliers are not merged automatically. Copying a new reference dataset does not retrospectively correct the actual composition of a lot already produced.

Such a catalogue uses the same search and provenance principles, while an industry module defines suitability rules for a formulation. A value's presence in a row does not by itself confirm permission for every market or product.

## Requirements to meet and what changes

The target scope retains reference catalogues, common properties, dimensional tables, search, necessary calculated fields and controlled use of information in object data. Material substitutes, adhesive selection and coating selection are not deferred alongside complex future computational capabilities.

The new foundation makes the table form, provenance, exact content used and separate synchronization action explicit. It must allow different domain reference datasets to be connected without turning each into a special, isolated subsystem. This is not proof of literal compatibility with every formula, macro and setting in every source-system database: their migration must be checked using real examples.

When a linked record is updated, its established source link must not be replaced with a new search for a “similar row” if the original process requires following that link. For ambiguous searches, the confirmed selection rule must be retained. Migrating formulas also requires reproducing the original evaluation order: an expression that looks identical after migration may produce a different result if its interpretation rules change. Such cases are checked against reference examples, rather than corrected on an assumption of “more conventional” arithmetic.

## Limitations, development and acceptance

Structured storage and indexes provide a basis for fast targeted searches and bulk agent requests. Specific indexes are chosen for real queries. There is no promise that every filter on every column will be equally fast, or that table size is unlimited.

Acceptance must establish three things: importing individual changes does not destroy the other rows; selecting from a reference dataset does not change an object without a command; and a previous calculation can be reproduced from its own basis after its source is updated. Access permissions are checked separately: a hidden row does not become proof that a size is absent.

Specific formula dialects, permitted local overrides, approval rules and target catalogue sizes remain open. They will be clarified with enterprise specialists. Related topics: [[the overview of tabular data|Tabular-data]], [[selection maps|Coordinate-maps]], [[compatibility of materials and other participants|Compatibility-matrices]], [[source-data migration|Data-migration-strategy]].
