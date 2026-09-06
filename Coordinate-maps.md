# Coordinate maps: results from combinations of attributes

## Why a “table with unfilled intersections” is useful

An engineer specifies the working medium, diameter and environmental variant to find a valve design. A manufacturing engineer selects the materials of two surfaces to be joined to obtain a list of adhesives. In each case, the result is determined by a combination of attributes, but data need not exist for every possible combination.

Interlink plans to use a coordinate map for this task. It stores only explicitly defined combinations and their results. On screen, a map may look like a table with empty cells, but it does not require an object or empty record for every intersection.

**Status: accepted direction and implementation plan.** Neither the described user interfaces nor all search forms constitute a completed subsystem yet. The examples below explain working with domain data, rather than prescribe an interface design.

## A coordinate is a meaningful address, not a cell number

A coordinate is the full set of attribute values used to find a result. For example: “water, nominal size 50, marine variant”. Within a particular map and its selected edition, this is a stable address even if the user swaps rows and columns.

Suitable axes include:

- enumerated values, such as environmental variants;
- members of a managed list, such as approved sizes;
- numerical quantities with units, such as nominal diameter;
- references to domain objects, such as materials or production sites.

Permitted attribute values must not be confused with values that happen to occur in current orders. If no order uses diameter 80 yet, that does not remove it from the established size series. Fixing a map edition retains that map's axis membership; a new row in a shared list does not automatically expand an earlier map.

Two axes may reference the same object type while playing different roles. “Base material” and “overlay material” are not one axis. Swapping their screen positions does not prove that reversing their order must produce the same result. Symmetry is defined only where the domain justifies it.

## What an intersection can contain

| Result | What the user receives | What remains undecided |
|---|---|---|
| A number or small set of measures | For example, a packaging allowance and unit | Whether it may be used for this task |
| An object reference | For example, a valve family | Which revision and content are needed |
| An engineering-revision reference | A particular object revision is selected | Whether its current published content or previously fixed content is required |
| An immutable-content reference | Particular retained content is specified | Its suitability for a new use and the necessary dependencies |
| Several proposals | A list of possible adhesives or supplies | Which proposal to select and whether its application is authorized |

One map may be single-valued: only one result is permitted per coordinate. Another may return a set of alternatives. This choice is made when the map's meaning is defined, not accidentally because an import delivered two rows.

If a single-valued map contains two different results, that is a data conflict. If a list of proposals is declared, two results are normal. Taking “the first one found” is unacceptable in either case. A preference rule, if needed, is defined separately and does not replace a suitability check.

For some tasks, the assertion that a combination is permitted is enough. There is no need to create a dummy “permitted triple” record. However, that assertion already has the meaning of a [[compatibility rule|Compatibility-matrices]], rather than merely a retrieved value.

## How to interpret an empty cell

The basic meaning of an absent entry is: **no mapping is defined in this map**. The combination may not have been studied yet, the result may be maintained in another source, or it may fall outside the map's purpose. An empty location does not automatically imply a prohibition, permission or the absence of a suitable object throughout the system.

There is a stricter case: the enterprise has declared this edition to be the complete list of permissions for a particular domain. If that entire domain has actually been checked, absence means “this edition provides no permission”. This is still not equivalent to a separate prohibition with its own reason and validity period.

An incomplete results page, hidden rows and a read error do not justify that negative conclusion. The user must receive a safe explanation of the limitation, rather than false engineering certainty. “Not defined”, “unknown”, “prohibited” and “cannot be determined from accessible data” remain different situations.

## How data will be prepared

The responsible person selects the map form, axis membership, result type and uniqueness rule. They then enter or import mappings into working preparation. The system shows invalid axis values, duplicate coordinates, ambiguity and row provenance. Empty intersections are not errors in themselves.

```mermaid
flowchart TD
    A["Define the axes and result meaning"] --> B["Enter or import mappings"]
    B --> C{"Are keys, results<br/>and sources consistent?"}
    C -->|No| D["Resolve errors and ambiguity"]
    D --> B
    C -->|Yes| E["Accept particular map content"]
```

Participants preparing the data see working edits according to their permissions; ordinary consumers of the accepted map continue to receive its previous content. Saving a new working row neither publishes it nor applies a retrieved part to a structure.

After checking and any required approval, a particular edition is accepted. Axes or rows added later do not receive retrospective approval. Old results retain their own basis, while new requests use a new edition only under its established selection rule.

## From query to application

```mermaid
flowchart TD
    A["Specify the map, its content<br/>and query attributes"] --> B["Find a mapping"]
    B --> C{"Was a definite result obtained?"}
    C -->|No| D["Show absence,<br/>incompleteness or ambiguity"]
    C -->|Yes| E["Determine the target content needed<br/>and check the intended use"]
    E --> F["Propose a separate application<br/>to an object or order"]
```

A search performs no edit. If it finds an object reference, the object's revision is selected by the ordinary mechanism under explicit conditions. If it returns several results, the system returns the alternatives or uses a separately declared selection rule. It does not assign a revision preference or remove a revision pin in a structure merely because the map found another object.

For application, the user sees the target found, the precision of its reference, the source map, the conditions and the affected location. If the map or structure changes between viewing and confirmation, the decision basis must be checked. An unknown outcome of a submitted change is first investigated through the operation history; blind repetition must not create a second effect.

## Example 1. A valve design for operating conditions

A pump-unit designer specifies the medium, diameter and variant. For water, diameter 50 and the standard variant, the map contains one valve design. For the same diameter and the marine variant, no mapping has been defined yet.

In the first case, the designer receives a design reference, after which the system determines its revision from the operating conditions and checks the required properties. In the second case, it does not substitute the standard variant as the “nearest” one. The user contacts the map's steward or considers another explicitly authorized solution.

If another valve is mistakenly imported into a single-valued cell, a conflict arises. The responsible person must correct the mapping or deliberately change the contract to a list of alternatives. Accidental import order does not determine future configuration.

## Example 2. Selecting an adhesive for a base and overlay

A manufacturing engineer selects the base material and the overlay material. Each role may allow either a specific material or a material group to be chosen. The map returns several adhesive grades, rather than assigning one automatically. The necessary operation conditions and authorization to use the selected result are then considered.

This domain-specific lookup is part of the required reference-data coverage. Separately, Interlink plans an explicit capability to use confirmed membership of a specific material in a group. For example, an exact grade belongs to an approved aluminium-alloy group for which a mapping is defined. The explanation must retain the memberships and rule editions used.

Group-based search requires explicit definitions of role order, pair symmetry, group nesting and precedence among overlapping rules. If a direct mapping and two group-based grounds produce different results, the procedure must explain the resulting proposals or conflict, rather than conceal it by choosing the first row.

## Example 3. A historical order and a map with live references

A map from “voltage × variant × power class → converter” is accepted for a machine's electrical equipment. An order is prepared using particular map content. However, the cell stores a reference to the converter as an object, rather than to immutable content of its documentation.

Later, a new publication of the converter changes its interface. The old map itself has not changed: it still points to the same object. Yet reading that object's current content again no longer reproduces the old order's decision.

An exact issue therefore fixes the converter states and necessary dependencies actually used, together with the map basis. A new order may consider the updated content and undergo another check. The old order remains explainable from its previous data; if that data has been lost, the system reports the loss rather than substituting current data.

## A logistics example: services by route

A map from “origin zone × destination zone × cargo type” may return several carrier offers. An absent mapping does not prove that transportation is impossible in general. It indicates only that this map and its domain contain no offer.

Offers are retained independently of the choice made. Selecting a carrier for a shipment requires checking the conditions and current authority, while the actual dispatch is recorded separately. The reverse route is not automatically treated as equivalent: it may have different restrictions and participants.

## What indexed access will provide

Planned structured storage will make it possible to find one coordinate, retrieve several known points together and display slices by some of the attributes. For example, an engineer will be able to see every defined diameter for a particular medium without exporting the whole map.

Such a slice shows the data in the selected relation. It does not yet prove that every displayed value can be extended to a fully admissible product under all constraints. That is the job of a [[compatibility check|Compatibility-matrices]]. Interpolation, inheritance from an adjacent cell and an “any value” condition also do not arise from an ordinary empty location; advanced forms require their own explicit contract.

## Acceptance and open questions

Testing must cover stable addresses when axes are rearranged, mixed attribute types, the distinction between one and several results, safe imports and reading an old basis after targets change. Negative answers in the presence of hidden data and the absence of side-effect edits during search are checked separately.

The initial plan includes typed maps and required domain-specific selections. Complex interval rules and general-purpose solution search follow in later development. The system must not declare an unsupported rule satisfied merely because it was possible to store it in a table.

Related material: [[tabular data forms|Tabular-data]], [[reference datasets|Reference-tables]], [[complete grids|Multidimensional-tables]], [[approved replacements|Allowed-replacements]], [[compatibility matrices|Compatibility-matrices]].
