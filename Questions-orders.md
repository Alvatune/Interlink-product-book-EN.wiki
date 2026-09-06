# Manufacturing engineering, orders, production and physical instances

## Why this area must be examined from the order through to actual manufacture

An order can encompass product configuration, a production statement, manufacturing routes, manufacturing norms, handover to an external system and physical-instance records. Different enterprises distribute these functions among the engineering system, enterprise resource planning (ERP), manufacturing execution systems (MES), 1C and local modules. Deploying Interlink requires a precise responsibility boundary: the same fact must not be changed independently in two systems.

The target design distinguishes a working plan, an official issue, the recipient's acknowledgment and actual execution. A working production order may still contain alternatives and warnings. This does not mean it is ready to be issued to production without the required clarifications. These questions establish how orders are prepared and the boundaries of a particular deployment; having a plan does not mean an order module is already available.

## 1. Which kinds of orders does the enterprise distinguish?

**Main question.** Which concepts exist in practice: sales order, configuration order, production order, repair order, internal demand or delivery set? Are they revisions of one object, related objects or views of an external system?

**Why we ask.** “Order” can mean a customer's intention, an engineering configuration or an approved instruction to production. Each state has different owners, change rules and evidence.

**What to ask to see.** One custom pumping-station order from the customer's request through handover to production and shipment.

## 2. Which information belongs to the order, the product and the external system?

**Main question.** Where are the customer, contract, price, due date, priority, delivery terms and payment status held? Which parameters belong to a particular configuration, and which should become attributes of a new fully specified product?

**Why we ask.** Interlink should not become a second owner of commercial data, but must preserve the link between an engineering decision and an order. An incorrect boundary will create discrepancies in dates, designations or configurations.

**Example follow-up.** Climatic suitability can be a parameter of one order or the basis for creating a reusable product with a new designation. Establish who makes that decision.

## 3. How are order lines, quantities and units of measurement organized?

**Main question.** Does a line have its own number and lifecycle? Are quantity ranges, sets, fractional quantities, partial cancellation and splitting one delivery between dates or sites permitted?

**Why we ask.** Order quantity, quantity at a structure position and production demand are different quantities. They must not be copied unconditionally from one to another.

**What to ask to see.** An order for ten gearboxes delivered in two lots, with one spare-parts set for the entire delivery and a partial cancellation.

## 4. How is a fully specified configuration created and reused?

**Main question.** When does a parameter set remain an order configuration, when does it become a separate fully specified product, and can an existing configuration be reused? How are duplicates detected?

**Why we ask.** Without a rule, the enterprise will end up with many identical fully specified products or, conversely, will change a shared object for a single customer.

**Example follow-up.** Two pumping stations have identical pumps, control cabinets and climatic suitability, but different delivery dates and customers. Establish whether they use one fully specified product and two orders.

## 5. When is a live order recalculated, and when does it retain its previous selections?

**Main question.** Which product changes automatically affect a working order? Which manual and contextual decisions survive an update? What requires a new engineering revision of the order, what requires new published content within the same revision, and what remains a working edit? When is it acceptable to retain a previously approved manufacturing norm or manufacturing route, and when must their current state be used before a new issue?

**Why we ask.** Saving an edit, publishing an order and handing over a production assignment are different actions. The basis of an earlier issue must not be recalculated silently. For a new issue, it must be clear which dependencies must remain as previously approved and which must satisfy requirements in force at that moment. Earlier approval does not override a current prohibition on use.

**What to ask to see.** An electric motor replacement after order approval but before production starts, and the same replacement after the first two stations have been manufactured.

## 6. How is the production structure formed, and what counts as complete readiness?

**Main question.** How far is the structure expanded, and how is the production statement formed? When are alternatives and unselected routes deliberately retained in a working production order, and when does an unspecified quantity remain a warning? Which separate checks are mandatory before official issue, and can a quantity be split between supply methods?

**Why we ask.** Official issue to production requires more than an engineering structure: it needs an unambiguous result with quantities, supply methods and manufacturing routes. A different level of completeness is acceptable during planning: outstanding problems need to be visible while work on an unfinished plan remains possible.

**Example follow-up.** A working order for machine tools retains both in-house manufacture and purchase of the control cabinet as alternatives. Before issue, six cabinets are assigned to the enterprise's own shop and four to a supplier. Show which alternatives remain available during planning, who confirms the split and why a selection in a second order does not change the first order or the shared alternatives library. Separately check compatibility of the selected route, equipment and exact document states.

## 7. How do manufacturing rules, routes and manufacturing norms work?

**Main question.** Which rules for automatic matching and expert calculations are actually used? How are the route, site, equipment and trade selected? How are setup, waste, scrap, lot size and group processing accounted for?

**Why we ask.** Migrating only the final manufacturing norm loses its provenance and the ability to repeat the calculation. Migrating all historical rules without selection may preserve mechanisms that are no longer needed.

**What to ask to see.** A gearbox-housing machining route with changeovers, a standard material allowance, several sites and a manual exception made by a manufacturing engineer.

## 8. What do a production statement and official handover represent?

**Main question.** When are one or more production statements created, what does each contain and what exactly is signed? How do the outcomes of a full handover, adding a previously unissued portion, replacing an earlier issue and cancelling an earlier issue differ? What must happen to quantities already accepted when the overall plan changes?

**Why we ask.** A production statement has its own history, while an official issue has an exact quantity scope and supporting basis. Their storage method is not a question for the product specialist. The domain meaning of the operations must be established: a new plan variant must not reset quantities already handed over or create duplicate demand.

**Example follow-up.** After a set for ten gearboxes has been handed over, the seal changes for the remaining four. Establish whether this creates a new complete production statement, an additional handover or a separate change notice.

## 9. How is responsibility divided with planning, production and procurement systems?

**Main question.** Which system assigns the order number, calculates demand, tracks stock and creates assignments? What exactly does each response confirm: receipt of the message, acceptance of the assignment, manufacture or shipment? Who investigates partial acceptance, a lost acknowledgment, cancellation followed by a late response and a reliably reported quantity above plan, and what information do they use?

**Why we ask.** The end-to-end process must have one owner for each fact and handle repeated handovers safely. Successful transmission does not yet mean that every line has been successfully accepted.

**What to ask to see.** For an order of ten shafts, acceptance of six is confirmed and the response for two is lost. The plan is then reduced to eight. Show how the outcome for those two shafts is established and why they cannot immediately be treated as available for reissue. Another example is a reliable report that five parts were manufactured against an assignment for four: the fact must be referred for investigation, not disappear because it differs from the plan.

## 10. When do physical instances, lots and actual configurations appear?

**Main question.** Which products are tracked individually and which by lot, who assigns serial numbers and who owns actual genealogy? How are actual replacements, disassembly, lot merging and service condition recorded?

**Why we ask.** A planned lot does not prove that a manufactured lot exists, and replacement authorization does not prove that the replacement happened. A digital twin needs a link between the design position, the physical instance actually installed and its period of service. A later correction to an erroneous record preserves the original message and the reason for correction without rewriting design history.

**Example follow-up.** During installation of a pumping station, the motor is replaced with an approved alternative from another lot. Establish who authorized the replacement, where it is recorded and how all stations containing that lot can be found five years later.

## Outcome of the discussion

The result should be a map of the objects used in orders and production, an owner for each fact, publication and replanning rules, and one complete reference example from order configuration to the physical instance.

## Related material

- [[Orders and production|Orders-and-production]]
- [[Revisions, structure and configuration|Versions-and-composition]]
- [[Development toward digital twins|Digital-twins]]
- [[Approved replacements|Allowed-replacements]]
- [[Tables, replacements and compatibility: questions|Questions-tables-and-compatibility]]
- [[How we work with sources|Trust-and-sources]]
