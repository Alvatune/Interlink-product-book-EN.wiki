# Global alternatives for an object

## What is a global alternative?

A global alternative is another object that may replace the original object within a defined scope of use. “Global” means that the authorization is not limited to one position in one structure: it may be used across different products. It does not mean unconditional replacement at every enterprise, for every revision and every purpose.

When migrating existing data, it matters that the alternative descriptions in the guide relate to the **revision of the original object**. Alternatives approved for revision 02 of a motor therefore cannot automatically be declared alternatives for all its revisions. Interlink allows different declaration scopes, but preserves the original revision binding during migration.

For example, a bearing from one manufacturer may have an approved alternative from another manufacturer with the same principal characteristics. A particular pump model may be replaced by a new model after supplies cease. Each alternative object has its own documentation revisions.

This leads to an important separation:

1. Establish which original object, revision and, where necessary, exact content the authorization covers.
2. Explicitly decide **which object** to use: the original or an approved alternative.
3. Use the normal mechanism to select **which engineering revision and which content within it** to apply.
4. Check the compatibility of the resulting set and the mandatory authorizations for its intended use.

An alternative is not “another revision” of the original object. Selecting the alternative's revision does not automatically authorize its use.

## Required scenario outcomes

Global alternatives must support validity periods, priorities and modes that display one or several candidates. Required coverage includes:

- linking the original object or its revision to approved alternatives without broadening the original scope;
- conditions under which the link is valid;
- candidate priorities;
- the ability to disable automatic consideration of alternatives;
- a mode showing one recommended alternative or all eligible alternatives;
- subsequent revision selection for the object already chosen;
- an explanation of why the system proposed that particular alternative.

Interlink must also clearly distinguish a recommended alternative from a replacement finally accepted into the production structure.

## General sequence

```mermaid
flowchart TD
    A["Position and original engineering solution"] --> B["Identify the authorization owner and read its exact edition"]
    B --> C["Check the scope, date and proposal conditions"]
    C --> D["Show candidates and the recommendation basis"]
    D --> E["A user or authorized procedure explicitly selects the target"]
    E --> F["Normal revision and content selection for the chosen target"]
    F --> G{"Is the complete resulting set compatible and authorized?"}
    G -->|No| H["Show the problem without hidden substitution"]
    G -->|Yes| I["Prepare to apply the chosen solution"]
```

When the authorization belongs to the original revision, that specific revision and the required content must first be established: either read an already exact basis or use normal selection. A catalog genuinely defined at object level does not need an artificial preliminary selection step. Once an alternative is chosen, the same mechanism operates on the new target. This is a dependency on the source data, not a second arbitrary revision algorithm.

If the selected original revision lacks the required authorization, the system does not borrow it from a neighboring revision. If the final compatibility check fails, it does not silently switch to an older revision of the alternative. Another option may be explored through a separate, explainable action that respects hard constraints. The profile defines how this sequence interacts with bindings, and acceptance data must verify that behavior.

## Example 1. Bearings from different manufacturers

A gearbox specifies bearing `3620` from manufacturer A. Following qualification tests, the enterprise authorized a bearing of the same size from manufacturer B as a global alternative.

The link specifies that:

- the alternative is permitted at the serial assembly site;
- its validity begins on 1 March 2031;
- marine gearboxes require separate approval;
- the original bearing remains the first preference while it is in stock.

In the normal engineering structure, the system continues to show the original object. In order fulfillment mode, it proposes manufacturer B's alternative when there is a shortage. After the alternative is chosen, Interlink determines its revision: for example, the latest approved revision with the current list of lubricants and certificates.

A new revision of the alternative, or new published content within an existing revision, does not necessarily require a change to the link between the objects. However, the authorization may be limited to previously tested revisions and states. Being newer does not itself authorize use of new documentation: the restrictions are checked again for a live decision. An older published order retains its exact basis.

## Example 2. Replacing a discontinued electric motor

A pump installation uses an electric motor from an older series that the manufacturer has discontinued. The engineering department approved a motor from a new series as a global alternative subject to three conditions:

- power and rotational speed must match;
- an adapter plate is required;
- the control cabinet must have an updated protection setting.

The system may propose the new motor to a service specialist, but must display the associated conditions alongside it. A simple “alternative found” line is insufficient because the physical replacement affects both mounting and electrical equipment.

Once the decision is accepted, the exact service set includes specific published states of the motor revision, adapter plate revision and revised cabinet documentation. The historical structure of the previously manufactured installation is not rewritten.

This example also shows the limits of a global alternative. If replacing one motor always requires adding two other positions, a single “object replaces object” link may be insufficient. The solution is then defined as a [[set replacement|Selection-group-substitution]].

## Example 3. An alternative material for a pump housing

A particular steel grade is specified for a cast pump housing. Because of supply restrictions, the enterprise qualified another steel grade as an alternative, but only:

- at temperatures no lower than −20 °C;
- after additional heat treatment;
- for equipment not exposed to hydrogen sulfide;
- for a limited validity period.

The alternative is eligible for an ordinary industrial pump, but not for an arctic or chemical-service variant. “Global” therefore does not mean “unconditional”: the link has a managed scope of use and retains the original revision's restrictions if the authorization was granted specifically for that revision.

After the material grade is chosen, a revision of the corresponding specification or material object is selected. The revision may define current certification and quality-control requirements.

## Example 4. A temporary alternative during a component shortage

A bearing assembly from another supplier is approved for three months to fulfill a major order. It has higher priority only within a particular project and delivery period.

When preparing an order for that project, the system proposes the temporary alternative first. Other projects continue to use the original object. When the period ends, the temporary link stops participating in live selection, but previously fixed orders retain the chosen alternative and the basis for its use.

This preserves the historical basis and avoids changing old orders retrospectively. The request date, authorization period, design effectivity and actual installation date are different pieces of information. The enterprise rule must explicitly state which date is checked; the system clock does not replace the order's conditions.

## Example 5. A safety-critical brake module

A technically compatible alternative is registered for the brake module of a lifting mechanism. Certification requirements, however, prohibit automatic selection.

The system may show the alternative to a specialist and identify the tests and authorizations required. Automatic “take the highest-priority candidate” mode is prohibited for this category. A responsible employee makes the final decision; after verification, it is applied to an authorized order or working structure. The exact published content is fixed separately for an official handover. Applying the decision does not mean that the brake has physically been installed: that requires a separate execution record.

An alternative's priority is therefore not an unconditional instruction. The rules for a particular object category may require manual confirmation. By default, authorization to replace brake A with brake B does not establish permission for the reverse replacement; nor does a chain A → B → C automatically authorize A → C.

## Example 6. Different motor revisions have different alternatives

Revision 02 of a pumping-station drive uses the older flange size, while revision 03 uses a reinforced flange. Testing authorized a motor from manufacturer B for revision 02. A motor from manufacturer C with a different mounting arrangement is authorized for revision 03.

A service order specifies revision 02 of the original drive. The system first establishes that original basis, reads the authorization belonging to it and proposes manufacturer B. It does not merge the two lists simply because the original object's designation is the same. After the choice is made, it selects a revision of manufacturer B's motor and the permitted content within it, then checks mounting, power supply and compatibility with neighboring participants.

If manufacturer B is unavailable, manufacturer C's motor does not automatically become an authorized fallback. A separate engineering decision is required: for example, testing a new mounting kit and issuing an additional authorization. The user sees that no confirmed replacement is available within this scope, rather than an arbitrary next search result.

## Modes for working with alternatives

Different tasks may require different modes:

- **Ignore alternatives** — show the original design structure.
- **Show the recommended alternative** — use the defined priority and conditions.
- **Show all eligible alternatives** — give the specialist a choice.
- **Apply the order's previously approved decision** — use the object already chosen without searching again.
- **Check alternative availability** — analyze options without changing the structure.

The selected mode forms part of the inputs for a particular view or order. Switching the mode in one window must not change another calculation's result.

## How a global alternative differs from a local replacement

| Global alternative | Local or set replacement |
|---|---|
| Applies within a declared catalog for an object or its revision | Applies to a particular structure, assembly or path in the structure |
| Usually replaces one object with another | May replace several positions with a different set of positions |
| May be proposed in many products | Applies only where explicitly defined |
| Selects a candidate object | Selects a complete structural option |
| The object's revision is selected separately after the object is chosen | Revisions are selected for each participant after the option is chosen |

Local replacements must not be turned into global alternatives without separate authorization. Doing so would broaden their scope and could propose an unsafe replacement in a product for which it was never approved.

## What the result explanation must include

A product specialist benefits from seeing:

- which original object and revision formed the basis of the authorization;
- which alternative was proposed or selected;
- why the link is considered valid;
- what restrictions and associated actions apply;
- whether the choice was automatic or confirmed by a specialist;
- which rule selected the alternative's revision and which content within that revision was checked;
- which constraints on the resulting set were checked, what has already been applied and what remains a proposal.

Example:

> An approved global alternative from motor series DB was selected in place of motor series DA. The original series is no longer supplied. Replacement is authorized for service repairs when an adapter plate is installed. Approved revision 03, valid on the repair date, was selected for the DB motor.

## Open product questions

- Which conditions governing global alternatives does the enterprise need?
- Is priority enterprise-wide, or does it depend on the site, project and process?
- Which object categories prohibit automatic replacement?
- Should the system consider stock availability, or is that the responsibility of an external procurement system?
- How should mandatory associated changes be shown to the user?
- When should a proposed alternative become an exact order decision?
- Do temporary alternatives require separate approval after their validity period ends?

## Acceptance criteria

1. The system distinguishes the original object, the alternative object and each object's revisions.
2. An alternative is proposed only within its authorized scope, including the original revision when the authorization is bound to it.
3. When there are several candidates, the recommendation mode and criteria for an unambiguous result are explicit; uncertainty is not hidden by arbitrarily choosing the first candidate.
4. The normal revision-selection mechanism applies to the chosen alternative.
5. A historical structure does not change when an alternative recommendation expires or is removed.
6. A safety-critical replacement is not performed automatically when confirmation is required.
7. The user sees associated restrictions, not just the replacement object's name.
8. The selected content is checked for compatibility; failure does not trigger a hidden revision substitution or bypass a revision pin.
9. Authorization, selection, application and physical installation remain distinct facts.

## Implementation status

Separating authorization, alternative selection, normal revision selection and verification of the resulting content is an accepted target contract. The dependency of authorization on the original revision is also covered. The end-to-end subsystem is not yet a finished user capability; it must be verified against real alternative lists and settings for dates, priorities and bindings.

## Related documents

- [[Approved replacements: from authorization to application|Allowed-replacements]]
- [[Approved set replacements|Selection-group-substitution]]
- [[Compatibility matrices|Compatibility-matrices]]
- [[Configurable revision-selection rules|Selection-custom-rule]]
- [[The exact structure of a production order|Selection-order-snapshot]]
