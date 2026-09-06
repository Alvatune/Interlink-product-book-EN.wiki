# Compatibility matrices: checking a complete combination

## The question compatibility answers

Two products may not replace one another, but must work together: a motor and converter, a board and firmware, or a material and coating. A list of alternatives is insufficient for this question. The combination of participants must be checked under particular conditions.

Interlink plans compatibility as an explicit set of domain constraints with known evidence and a defined scope of checking. A matrix is one convenient way to display and edit those constraints. An entry in a matrix has meaning only together with a defined rule: it may represent permission, a prohibition or a combination not yet checked. Before application, the system must consider the entry's scope and the other mandatory constraints.

**Status: accepted target workflow and implementation plan.** Checking simple relations, required scenarios and later complex solution search belong to different stages. The existence of a storage schema or rule text does not prove that a mechanism capable of executing it is ready.

## What a cell may mean

| Data meaning | Example | Permissible conclusion |
|---|---|---|
| List of permitted combinations | Drive, voltage and cooling method | The specified rule permits the combination within its scope |
| List of prohibitions | Board, firmware and operating mode | The set found violates a particular prohibition |
| Test confirmation | Material, medium, temperature and test report | Evidence exists for particular conditions and a method |
| Candidate list | Base and overlay materials → adhesive grades | Alternatives have been found for further selection |
| Logical condition | An option requires exactly one of two assemblies | The composition and quantities of selected participants are checked |

An enterprise may need to permit combinations of attributes before creating individual product records. For example, permitted “voltage, cooling, variant” combinations may exist before machine variants are documented. There is no need to create a dummy object for every combination just to perform the check.

When a table editor displays a complex rule, it must preserve its meaning. Part of a condition must not be lost when moving from text to a matrix, nor may a hidden column be treated as excluded from checking. Rearranging rows does not change priorities; if order matters when migrating a source rule, it must be retained explicitly.

## Empty, not prohibited and permitted are different

An ordinary [[coordinate map|Coordinate-maps]] treats an empty cell as neither permission nor prohibition. A stronger conclusion is possible only when a complete list for a known domain has been declared and all of its authoritative content has been checked.

In a complete permission list, absence means that this list does not permit the combination. In a complete prohibition list, absence means only: **this constraint does not prohibit the combination**. It does not yet prove that the product's other requirements, qualification or authority to manufacture have been satisfied.

A list containing only known prohibitions is not necessarily complete. “Everything else is allowed” cannot be concluded from an incomplete page, an outdated copy, hidden data or an interrupted check. A complete storage grid also does not guarantee complete knowledge: a cell may have a “not investigated” status.

## More than pairs must be checked

A converter may suit a motor, and a cooling system may suit the converter. Two positive pairs do not establish that the whole triple is admissible in the selected mode. For example, the combination may have insufficient overall thermal capacity.

Constraints may therefore connect three or more roles and account for quantities and aggregate resources. They cannot be decomposed without loss into independent yes/no tables for pairs. Roles retain their meaning: base material and overlay material do not become interchangeable simply because both axes contain materials.

All applicable mandatory constraints are checked together. A local catalogue of authorized parts does not override a general prohibition on use in a particular medium. This is ordinary incompatibility of the selected set with a mandatory requirement, not a reason to arbitrarily choose the “more local” rule.

If the process permits exceptions, each needs its own justification, scope, validity period and authority. A requirement that cannot be waived by an exception under the established process remains mandatory.

## What admissibility of a partial selection means

Early in the process, an engineer may have selected a drive but not yet the cooling system and cabinet. The system can show possible values of the next attribute from a particular table. This list is useful, but does not yet prove that at least one complete set will satisfy every product requirement.

There is a significant difference between three results:

1. “This table contains these possible extensions” — local filtering has been performed.
2. “At least one complete admissible extension of your partial selection has been proved” — all mandatory constraints in the declared scope have been checked.
3. “No obstacle has been found so far, but no complete extension has been proved” — there is no positive conclusion yet.

A future execution mechanism may be able to check an already complete set without being able to search for all ways of completing it. This is an acceptable capability boundary if the user can see that checking a finished set is supported while searching for admissible extensions is not yet supported. The lack of that feature does not mean that the partial selection is technically impossible.

## How checking will be organized

The rules steward defines the scope: which roles, attributes, data and purposes are covered. They enter permissions, prohibitions, qualifications or conditions and identify their provenance. Working rules may be incomplete; consumers must not silently receive them in place of accepted content.

```mermaid
flowchart TD
    A["Define the scope and rule meaning"] --> B["Prepare the data<br/>and check known examples"]
    B --> C{"Are the rules unambiguous<br/>and supported by the execution mechanism?"}
    C -->|No| D["Clarify the rule<br/>or state the limitation"]
    C -->|Yes| E["Accept particular content<br/>with its evidence"]
```

Approval concerns a particular rule edition and rule set. Migrating several source tables must preserve the meaning of their combined operation, not only each individual cell. If the data changes after checking, the new content needs a new basis for acceptance.

An application user specifies the product, order or operation, the conditions of use and the selected participants. The system determines the mandatory set of constraints, not merely those in tables the user has opened on screen.

```mermaid
flowchart TD
    A["Participants, conditions<br/>and mandatory rules"] --> B["Check early selection conditions"]
    B --> C["Determine revisions<br/>and actual content"]
    C --> D["Check the complete set<br/>against all mandatory constraints"]
    D --> E{"Has compatibility been proved?"}
    E -->|Yes| F["Retain the conclusion<br/>and its exact evidence"]
    E -->|No| G["Show the reason for rejection<br/>or the limit of what has been proved"]
```

An early check helps eliminate an obviously wrong voltage. However, the final conclusion may depend on particular content of a board, firmware, geometry, a test file or a qualification. Successful revision selection does not therefore constitute confirmation of compatibility.

A failed final check does not authorize the system to silently change a revision, remove a pin or delete a problematic position. Automated search may prepare a new explicit proposal with its own evidence. Applying the proposal is a separate action under the rules for [[changes|Changes-and-evidence]] and [[approved replacements|Allowed-replacements]].

## What the user must see

| Result | Clear explanation |
|---|---|
| Complete set is admissible | All mandatory conditions in the checked scope are satisfied for the specified data |
| Partial selection has an admissible extension | A complete alternative has been proved to exist within the stated scope |
| Incompatible | A particular constraint is violated, or the absence of an admissible extension has been proved |
| Insufficient information or proof | Neither a positive nor a negative conclusion can be reached; the reason is stated |
| Check not supported | The execution mechanism cannot apply a mandatory rule form or the required operation |
| Conflicting bases | Incompatible source bases have been presented without an accepted rule for choosing between them |

Insufficient time for a supported check is not technical incompatibility. An unsupported rule is not considered satisfied. Access errors, cancellation and execution failure remain separate situations and are not disguised as the engineering status “not investigated”.

A positive conclusion must explain which participants and content were checked, which rules were applied, the scope, and which constraints remained outside it. Checking a connection interface does not automatically mean that all files and the entire product have been checked. An agent saying “everything is compatible” without a system basis is not such a conclusion either.

## Example 1. Seal material and working medium

An engineer selects a pump seal. The part has been found in a size catalogue, but use requires considering the seal material, working medium and temperature. The accepted table contains permitted combinations for a particular test domain.

Positive evidence exists for one combination. For another, the cell is absent. If this is a declared complete permission list for that domain, the second combination receives no authorization from it. If the table contains only completed tests, the correct answer is insufficient evidence, not a claim that the material has been proved unsuitable.

Even a positive row does not override a mandatory constraint for the particular purpose. The user sees which rule produced the result and what else is needed. This information is retained with the exact selection basis, rather than only as a cell colour.

## Example 2. Two loads and a shared power supply

Two actuators and their joint operating mode are selected for an electrical cabinet. Each device is individually compatible with the power supply. In simultaneous operation, however, their combined demand exceeds the project's established limit. The numbers and limits in this illustrative example are hypothetical; the enterprise's domain methodology determines the real calculation.

Checking the “first device — supply” and “second device — supply” pairs produces positive results. A complete check including the operating mode and aggregate resources must reject the set. These two pairs cannot be turned into proof of compatibility of the entire system.

The engineer considers a higher-capacity supply or another authorized mode. If only the first device has been selected so far, a list of candidates for the second from one table does not yet guarantee that a complete configuration is possible: cabinet, cooling and purpose constraints remain. A proved extension must account for them together.

## Example 3. Firmware, a board and a previously approved order

A station order is approved with particular board and firmware content and a particular edition of the compatibility rules. Later, a new edition of those rules appears in the library, not yet accepted for this order. Its appearance alone does not rewrite the previous conclusion or invalidate approval of the exact content.

When preparing a new application, the system distinguishes retained evidence from active constraints. If an authorized process introduces a mandatory prohibition of a particular mode because a defect has been discovered, this may stop a new issue even of a previously approved set. History retains what was authorized and used before, and why the new action is stopped now.

If the engineer proposes new firmware, ordinary revision selection does not yet prove its compatibility with the old board. The actual selected content and operating mode are checked. On failure, the system does not silently fall back to other firmware; it proposes a reconsidered decision with an explanation. Evidence links can identify affected orders and physical instances, but impact assessment does not automatically remove or replace their equipment.

## An apparel example: permitted assortment before product records

A manufacturer defines permitted combinations of model, fabric, colour, size and market. Individual product records have not yet been created for every combination. A permitted combination itself can be stored without a separate product.

A fabric-and-colour matrix does not prove that the entire assortment is admissible: size, market and labelling constraints also apply. The user may see locally possible colours, but promising a complete admissible configuration requires considering the entire declared set of conditions. This is the same principle as checking an engineering set, with different domain rules.

## Requirements Interlink covers and what is added

Required coverage includes incompatible options, original logical conditions, directional filling of related values and reference procedures: material substitutes, adhesive selection by materials or groups, and coatings by material and operating conditions. Directional filling is a separate rule action; reading a cell must not itself change an object.

Migrating existing matrices must not lose the meaning of “and / or”, empty locations or ordering where it matters. Differences between source rules and their editions are checked separately. The use of material membership in groups is planned as an explicitly configurable capability; it must not be enabled without checking the agreed meaning of the matrix.

The extension consists of explicit checking of relations involving several participants, shared resources, particular content and exact evidence. More complex search and optimization methods may be connected later. Their arrival does not require changing the meaning of retained authorizations, nor authorize skipping a mandatory constraint that a new execution mechanism does not understand.

## Acceptance criteria and open questions

Acceptance must include a triple that is admissible pairwise but not as a whole; an unknown result instead of a false prohibition; an empty cell under different semantic profiles; an inaccessible rule; participant content changing after a check; and a new mandatory prohibition alongside retained historical approval. Every result must be explainable without revealing restricted data.

Real composition rules, authority to grant exceptions, the source of dates, admissibility of historical evidence and typical problem sizes remain to be clarified with product specialists. Performance is measured on these scenarios, rather than inferred from the mere presence of an index or matrix.

Related material: [[coordinate maps|Coordinate-maps]], [[complete grids|Multidimensional-tables]], [[approved replacements|Allowed-replacements]], [[position inclusion conditions|Selection-position-presence]], [[order configuration|Order-configuration]].
