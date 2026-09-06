# Product principles

These principles explain why Interlink's mechanisms are separated as they are. They describe the system's intended behavior, not its implementation readiness.

## Start with the user outcome

Required scenarios must be supported, including awkward exceptions and work after a failure. Copying a command name, screen or table does not establish that support. A requirement is expressed through initial data, a person's action and a verifiable result.

Expansion into other domains does not lower that standard. First establish what a new domain means in its own terms, then choose appropriate shared mechanisms.

## One authoritative model meaning

Types, attributes, relationships and constraints are described by a coordinated, verifiable model. Storage structures, change validation and reading mechanisms must not redefine its meaning independently. A model delivery includes a controlled database transition and checks that the tools operating on it remain compatible.

## Object, engineering revision and content are distinct

A product keeps its identity when revision C follows revision B. Revision B may contain several published states. A working edit is not yet a new official state.

Pinning an engineering revision and pinning exact content are therefore different requirements. Other data may need different rules. A contact number can be corrected in a mutable supplier record after permission and concurrent-change checks. An error in a recorded measurement is corrected by a new linked fact so that the original value remains available for investigation.

## A position is more than a pair of objects

The same bearing design may be used on the input and output shafts. A shared object does not make those positions identical. Each use has its own quantity, designation, conditions and retained selection.

Within a nested structure, the product and path identifying an occurrence also matter. Otherwise, an authorized replacement in one assembly could incorrectly affect another.

## Work, viewing and publication are independent

A workspace holds unfinished activity. A selection context determines the revisions and content viewed together. A change package defines the selected scope of a future commit.

A shared view does not require every design effort to finish at the same time. A persistent revision preference does not become a temporary preference merely because both mechanisms affect revision selection.

## Selection inputs and evidence are explicit

Series, date, root product, context, rules and required precision must not be hidden in the state of a window. Given the same inputs, data and rule editions, results must be consistent.

A live view under unchanged conditions may change after new data is published. Reproducing the past requires an exact retained result. A live calculation is not immutable just because the user has not changed its filters.

## Exact evidence is distinct from a performance-oriented view

A bundle issued to production retains its exact supporting inputs. A search index can be rebuilt; historical evidence cannot be replaced by a new calculation.

Object identifiers and checksums alone are insufficient. When evidence depends on a file, table or external result, the required data and a way to read it must remain available. Retention, deletion and access conditions are explicit.

## One verifiable path for changes

People, agents and integrations do not have different integrity rules. The domain module nevertheless determines the workflow appropriate to each operation. Correcting a contact number in a supplier record may require permissions and concurrency checks; changing a released drawing may additionally require approval and an engineering change notice.

Mandatory logging and confirmation of the outcome must agree with the domain change. A lost response means an unknown outcome, not a proven failure. Establish the outcome of the original operation before choosing a safe continuation.

## Authorization, application and physical fact are separate

A library of approved replacements stores knowledge. An order selects an alternative. A validated plan applies it to specific positions. Production separately confirms actual installation.

Similarly, the presence of every cell in a table does not prove that all values are known and suitable. Pairwise component compatibility does not prove that the complete set works.

## Different rates of extension

The main model evolves through a validated release. An organization configures authorized settings within declared boundaries. Infrequently used attributes have a managed, typed extension layer.

If an attribute becomes widely used and frequently queried, it can be promoted into the main model through migration. Rapid extensibility must not become an uncontrolled parallel schema.

## No silent weakening of the result

An authorized fallback revision selection includes its reason. If no eligible result exists, the system explains why. Insufficient permissions, an unavailable source, incomplete knowledge and a proven prohibition are different situations.

Unknown data must not silently be treated as absent, nor a convenient preliminary result presented as a complete official bundle.

## Measurements matter more than promises

Actual tables for known types, indexes and advance model validation provide a basis for high workloads. Any performance advantage must be measured on comparable data, including the cost of history, permissions and concurrent changes.

The same principle applies to required scenario coverage, agent safety and migration. The [[validation program|Current-state-and-roadmap]] matters more than confident wording.
