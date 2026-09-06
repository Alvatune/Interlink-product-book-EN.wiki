# Complete multidimensional tables

## What “complete” means

An enterprise may define a data programme in advance: test every material at every specified temperature and pressure. In that case, it is important not merely to store incoming results, but to know that no planned point has been lost.

In Interlink's target model, a complete multidimensional table contains one cell for every combination of values on its finite axes. An axis is an independent part of an address, such as material, temperature or pressure. “Multidimensional” does not mean the product's three-dimensional geometry here. There may be four or five attributes, with two displayed on screen and the rest specified through filters.

**This is an accepted plan, not a completed numerical module.** Small typed grids, their modification, completeness and exact reading must be tested first. Huge arrays, advanced interpolation and specialized storage methods belong to further development.

## The finite domain must be stated

Suppose a test programme includes two materials, three temperatures and two pressures. Twelve cells are then expected. “Measured at all temperatures” does not define a domain: temperature is continuous, while the table contains a finite list of points.

A cell may have several measures, such as strength, elongation and a reference to a test report. Adding a measure does not create a new axis. Conversely, adding another condition, such as the test medium, changes the point's address and requires a deliberate transition to a new data form.

| Change | What changes |
|---|---|
| Display temperatures as rows instead of columns | Presentation only |
| Add another temperature point to the programme | Axis membership and the expected number of cells in the new content |
| Correct a measured value | A measure in a particular cell |
| Add a “test medium” axis | The data form and the meaning of an address |

Previously accepted content retains its previous axis membership. A new material in a shared reference dataset does not automatically expand an old test programme. Equivalent values in different units must not create two points: under agreed absolute-temperature rules, 20 °C and 293.15 K identify one coordinate.

## Three checks that cannot be replaced by one

| Check | What it proves | What it does not prove |
|---|---|---|
| All points are represented | Every expected coordinate has a cell | That the cell contains a known measurement |
| Mandatory values are known | The measures needed for the purpose are available | That they have been tested and authorized for this application |
| Data is suitable for the task | The requirements of the selected calculation or issue are met | That the data is suitable for every other purpose |

A cell marked “not measured” accounts for a programme point but contains no test result. Zero, “unknown”, “not measured” and “not applicable” have different meanings. Zero thermal conductivity must not appear merely because the laboratory has not filled in a row yet.

Completeness is also not simply a row count. Twelve rows may include a duplicate of one coordinate and omit another. The system must check that values belong to the correct axes, that cells are unique, and that coverage concerns precisely one consistent content state. A temperature from another programme edition must not be mixed in.

## How users will work

A laboratory technician or responsible manufacturing engineer creates a working dataset using the established form and selects finite axis lists. They see the expected size and enter data in portions. A working grid may be incomplete: this is a normal preparation state if it is clearly marked.

```mermaid
flowchart TD
    A["Define the programme and finite axes"] --> B["Fill in working points"]
    B --> C["Show gaps, duplicates<br/>and unknown measures"]
    C --> D{"Is the data ready<br/>for the selected task?"}
    D -->|No| B
    D -->|Yes| E["Submit particular content<br/>for checking and acceptance"]
```

Participants preparing the data see unfinished points according to their permissions. A user of the official reference dataset must not silently receive a half-filled grid in place of the accepted one. The approver receives particular content and a report: which points are planned, which measures are known, where they came from and for what purpose suitability is claimed.

```mermaid
flowchart TD
    A["Candidate for official use"] --> B{"Are all planned<br/>points represented?"}
    B -->|No| C["Return for completion"]
    B -->|Yes| D{"Are the values and evidence<br/>sufficient for the purpose?"}
    D -->|No| E["Restrict use<br/>or request data"]
    D -->|Yes| F["Fix the accepted content"]
```

The diagram shows two different obstacles: a missing point and insufficient knowledge at an existing point. If values or axes change during approval, the old check result does not extend to the new content. Saving working content is not publication.

After acceptance, the new edition is available under the established rules. Previous calculations retain the values, sources and necessary dependencies they used. Returning an old dataset to working content provides a basis for a new change; it does not rewrite the earlier edition.

## How to read a large grid

A designer can request one point, several needed points together, or a slice: for example, all temperatures for one material and pressure. There is no need to display the entire multidimensional space or send it to an agent. The system must show the selected edition, fixed axes, units and response boundaries.

If a coordinate is outside the declared axes, the correct answer is “outside this table's domain”. If an expected cell really is missing from an accepted complete grid, that is an integrity violation, not an ordinary empty location. If the user cannot access the data, an access response must not masquerade as a missing measurement.

A point between grid nodes does not appear automatically. Given 100 and 200 °C, a request for 150 °C does not authorize averaging the measures. Interpolation must be a separately authorized procedure with specified inputs, method and scope of applicability; it must not present a calculated result as a measurement.

## Example 1. A test programme for two housing materials

A laboratory compares two pump-housing materials at three temperatures and two pressures. All numerical conditions in this example are illustrative, not design recommendations. The programme contains twelve addresses; each point requires a strength value and a test report.

After the first stage, ten cells contain results and two are marked “not measured”. The system can confirm that the whole programme is accounted for, but does not present it as a complete set of measurements. An engineer uses the data for a preliminary comparison with clearly stated limitations. Final use requiring every result is blocked until testing is complete.

After the two points are filled in, new content is accepted. If an import accidentally duplicates one point in place of another, an unchanged total row count will not conceal the error. The user will be shown the duplicate and the omission.

## Example 2. A pump-characteristic test grid

A test engineer maintains pump measures by rotational speed, flow rate and medium temperature. Each cell retains several measures and the result's provenance. The engineer first opens a slice for one speed and temperature to see the relationship with flow rate, then changes the slice without changing the data itself.

One point is tested twice with different instruments. Both original test reports must remain separate facts. If the resulting grid requires one value, the results are selected or combined using a declared procedure. The requirement for one cell does not authorize deletion of an “extra” test report.

A customer requests a value between tested nodes. If a suitable calculation procedure has not yet been implemented or is not authorized for this purpose, the system explains that limitation. It does not silently select the nearest cell or present the lack of a calculation mechanism as a failed pump test.

## Example 3. Adding an axis to a machining-parameter reference dataset

A manufacturing engineering department maintains a complete table of recommended parameters for selected stock materials and tool sizes. Later, it becomes clear that two cooling methods must be considered separately. This is more than a new notes column: the address and applicability of a value depend on it.

Before the transition, the department determines which old results apply to each method. It must not automatically duplicate every previous value across both methods and declare the new cells confirmed. The working transition shows transferred evidence, new points and unknown values. Approval concerns the particular resulting content.

The old manufacturing process remains reproducible from its previous two-axis table. A new process uses the three-axis table. If removing an axis in the future merges several different values into one coordinate, an explicit decision will be required, rather than selecting the last row. The ability to change the data form does not authorize losing the meaning of history.

## An apparel example: a measurement table

A technical package defines the sizes and mandatory measurement points for a garment. Every size requires a value at every point. This is a suitable complete grid, even though a “colour × size × market” assortment may contain far fewer than all possible combinations.

Some measurements may be taken from a sample; others may be calculated using grading rules. Their provenance remains distinguishable. Complete measurements do not automatically create a product record for every size and colour or confirm readiness for sale.

## What this adds to reference-data scenarios

Required coverage of engineering reference datasets is not reducible to complete grids: many existing tables are lists of rows and must remain so. A complete multidimensional grid is an additional, explicitly defined contract for test programmes, numerical reference datasets and other tasks requiring every specified combination.

A complete grid makes it possible to check the presence of every planned point and support targeted lookup without separate objects for every number. It is used only where completeness of the Cartesian product of the axes is an actual requirement; an ordinary list of existing rows should not be forced into such a grid.

## Stages and acceptance criteria

The initial implementation must demonstrate finite axes, unique coordinates, working incompleteness, acceptance of complete content and exact reading. Conditional domains, advanced calculations and storage for large arrays may follow. Unlimited dimensionality and identical speed for all slices are not promised: supported sizes and modes are determined through testing.

Acceptance scenarios include a duplicate coordinate with the correct row count, an unknown measure in a complete grid, an axis change after checking, a query between nodes and reading an old calculation after a new publication. In each case the user must understand exactly what is missing: a cell, a value, authorization, access or a supported procedure.

Related topics: [[choosing a tabular data form|Tabular-data]], [[ordinary reference datasets|Reference-tables]], [[sparse coordinate maps|Coordinate-maps]], [[compatibility rules|Compatibility-matrices]].
