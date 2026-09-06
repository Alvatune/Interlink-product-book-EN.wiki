# Reference tables, multidimensional data, replacements and compatibility

## What has been accepted, and what needs discussion?

In the Interlink target model, reference data is not limited to attached files. The plan includes managed tables with fast search, complete multidimensional grids and sparse mappings containing only known combinations. Approved replacements and compatibility checks use these data but have their own domain meaning. Replacement authorization, alternative selection for an order and the fact of installation are separate. This is an accepted plan, not a statement that the subsystem is ready.

The eight groups of questions below clarify enterprise needs and acceptance rules. Specialists are not asked to choose internal database tables, a rule language or search technology. Showing the initial information, actions and correct outcome, including exceptions, is sufficient.

## 1. Which tables are primary sources, and which are only views?

**Main question.** Which data are maintained in corporate reference datasets, spreadsheets and external catalogs: dimensional series, standard values, material properties, conditions of use and test results? What is edited directly, what is calculated and what comes from an external owner? Which catalog variants use a shared dimensional series?

**Why we ask.** Tables that look the same may mean different things. In one case each row is an independent standard size, in another it is a measurement, and in a third it is a report row that cannot be corrected independently of its source. The shared properties of a variant must also survive selection of an individual dimensional row.

**Example to explore.** Several screw variants use one table of diameters and lengths but differ in material and coating. Show what an engineer receives when choosing a standard size, how the shared table is edited and which variants are affected. An export file must not silently become a second independent authority for these data.

## 2. What do the axes, values and scope of a multidimensional dataset mean?

**Main question.** Which attributes does the user use to select a point or slice: material, temperature, thickness, pressure, site, size or color? Where do the allowed values for each axis come from, and which combinations must actually exist? Which units, precision and conversion rules matter?

**Why we ask.** Here an axis is a selection attribute and a coordinate is a combination of attribute values, not a geometric position in CAD. Having a list of diameters and a list of lengths does not mean that the standard provides for every combination. A test program, however, may require a measurement at every predefined point.

**Example to explore.** Two materials are tested at three temperatures and two thicknesses: twelve points are required. Establish whether an additional temperature belongs to the current program or only to its next edition, and whether 20 °C and 293.15 K count as the same point. For the screw catalog, separately confirm that a missing diameter-and-length combination is not a missed test.

## 3. What do an empty value, zero and an absent combination mean?

**Main question.** How do users distinguish “not yet measured”, “unknown”, “not applicable”, a known zero and “this combination has not been defined”? Where is a list known to be complete, so that absence of a record means absence of authorization, and where is there still insufficient data to draw a conclusion? Which results may be used in a calculation or release?

**Why we ask.** A structurally complete table may contain unknown measurements and therefore be unsuitable for a calculation. An empty cell in an ordinary coordinate map does not automatically become either a prohibition or a permission. If permissions hide some rows, or only the first page is shown, the user has received no evidence that the record is absent at all.

**Example to explore.** Records exist for all twelve test points, but two have not yet been measured. That does not amount to twelve known results. Another dataset lists all approved combinations of material and environment: a missing combination is not authorized by that particular list. Ask to see how both cases are represented today and who may authorize further work with incomplete information.

## 4. How are formulas, imports and reference-value updates reproduced?

**Main question.** Which formulas and row-selection order are mandatory for your reference datasets? Does the user distinguish a complete new dataset from the addition of individual changes? What does an omitted row or an empty cell mean during import? When should a catalog update change records already created, and when is a separate synchronization requiring confirmation needed?

**Why we ask.** Simple reference calculations are within the required coverage; interpolation — calculating an intermediate value between known points — must have a separately confirmed rule. A new source must not change an earlier calculation retrospectively. A partial data delivery also does not mean that all rows absent from it should be deleted.

**Example to explore.** A work-measurement specialist imports corrections to only twenty housing-machining standards from a large table. Show the result for the remaining standards, the handling of an incorrect unit and a retry of the same import after a failure. For an old order, verify the earlier formula and the edition of the standards that was used, rather than a calculation using today's reference dataset.

## 5. How are adhesives, coatings and material substitutes selected?

**Main question.** When selecting an adhesive, does the user explicitly choose two materials, two groups or a mixed pair? Should the system find the groups to which a specific material belongs on its own? Does swapping “base — facing” change the result? How are overlapping groups, several matching rows, operating conditions and several approved adhesives handled?

**Why we ask.** Selecting an adhesive through two “material or group” fields does not automatically specify traversal of all groups containing a material, symmetry of the pair or priorities. Explicit group selection and automatic membership-based search are different scenarios; acceptable results and reasons for rejection must be agreed for each.

**Example to explore.** Consider an aluminum base and a rubber facing. One recommendation applies to the specific pair, another to material groups and a particular temperature. Which adhesives should be offered when selecting materials, when selecting groups and when automatic search is authorized? Explore coating selection by material and environment in the same way: membership of one group does not itself authorize a material substitution.

## 6. How is a set replacement applied, and what is the scope of the choice?

**Main question.** Which complete sets replace one another, how do their quantities relate and which participants remain shared? When is a position's repeated participation in groups unacceptable? Do different orders or different locations within one assembly need independent choices from the same alternatives library, and when should a selected replacement change the shared structure?

**Why we ask.** The “motor and coupling” alternative cannot be replaced with only part of the “geared motor, plate and fasteners” set. Interlink separates a reusable description of alternatives from the choice for a particular order. Where necessary, a process may restrict an authored group to one active alternative, but that must not switch alternatives in every independent order.

**Example to explore.** One pumping-station order selects the original drive; a second selects a geared motor with a plate. Both use a shared library. What must stay unchanged in the first order? In a more complex case, two sets require the same installed controller without replacing it: that is different from removing one position twice. Separate examples of a shared participant and unacceptable repeated consumption of a position are needed.

## 7. How are a complete combination, a partial selection and exceptions checked?

**Main question.** Which rules check pairs, and which check several participants together: for example, drive, power supply and load mode? How should “and” and “or” conditions, prohibitions and automatic filling of related values interact? What should be reported when the user has selected only some parameters? Which exceptions are allowed, who approves them and which requirements cannot be waived?

**Why we ask.** Finding no conflict does not yet prove that a partial selection can be completed into an admissible product. Several acceptable pairs do not guarantee compatibility of the complete set. A local permission also does not override a mandatory general prohibition. If checking capabilities or data are insufficient, the result must state that compatibility has not been established and list the missing data or unsupported checks.

**Example to explore.** Each of two drives is individually compatible with a power supply, but together in boost mode they exceed its power rating. In a second case, board and firmware compatibility depends on the exact content of the selected revisions, not only their names. Establish the expected messages, correction procedure and explanation of why the system must not silently choose old firmware just to pass the check.

## 8. What changes after an approval is withdrawn, and how is application demonstrated?

**Main question.** Which products, calculations, orders and physical instances must be found when a table, test or replacement authorization changes? When is notification sufficient, when is a new check required and when is new use blocked? Who confirms that an approved replacement has actually been carried out, and which earlier supporting bases must remain available to an authorized reviewer?

**Why we ask.** A past decision retains its earlier basis but does not confer an indefinite right to perform a new action. Withdrawing authorization does not itself mean physical removal. History supports impact analysis and accountability; its existence does not override current access restrictions.

**Example to explore.** After testing, an adhesive's approval for elevated temperatures is withdrawn. Distinguish orders not yet issued, assemblies already manufactured and physical instances where use of the adhesive was only planned. Seal replacement is approved for one pump, but the service team has not yet confirmed installation: the data do not yet provide a basis for changing the accepted as-maintained configuration. This does not prove that the physical replacement has not happened; reconciliation is needed where appropriate. Ask to see the data a specialist would use to distinguish these cases and the expected notification and investigation procedure.

## Outcome of the discussion

Several anonymized datasets are needed: a shared dimensional series, a multidimensional test program, an adhesive or coating map, a complete replacement set and a conflicting combination. For each, record the data owner, meaning of empty values, selection rules, permissions, exact action sequence and expected result. Load-testing priorities follow actual access patterns: finding one point, retrieving a slice, bulk recalculation and finding affected products. Promising equal speed for every query across any number of dimensions is no substitute for this acceptance testing.

## Related material

- [[Tabular data|Tabular-data]]
- [[Reference tables|Reference-tables]]
- [[Multidimensional tables|Multidimensional-tables]]
- [[Coordinate maps|Coordinate-maps]]
- [[Approved replacements|Allowed-replacements]]
- [[Compatibility matrices|Compatibility-matrices]]
- [[Revision-selection precedence and alternatives: questions|Questions-composition]]
- [[Migration and operations: questions|Questions-migration]]
