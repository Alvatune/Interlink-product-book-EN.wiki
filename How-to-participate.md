# How to join the discussion

<a id="beyond-like-or-dislike-feedback"></a>

## Where to start with feedback

You can start with a simple question or point to a paragraph that is unclear. A complete process description is not required for your first contribution. If possible, add a specific task, expected outcome, and example: these help us understand the reason for your feedback and test a solution.

Useful feedback answers at least some of these questions:

1. Who performs the task?
2. With which product, document, or order?
3. Which initial conditions matter?
4. What outcome does the user need?
5. What exception occurs?
6. What must be preserved in Interlink?
7. How will the user know that the result is correct?

## An example of useful feedback

Too general:

> Interlink must support effectivity.

More useful:

> At our enterprise, a seal revision takes effect from a particular pump-station serial number. The date of the change notice does not determine when it applies. If ranges overlap, order publication is blocked until a configuration specialist resolves the conflict. We need a scenario with two overlapping ranges and an order for a serial number at the boundary.

This kind of feedback directly informs the model, diagnostics, and acceptance test.

Equally specific examples help with the new topics. For example: “For the same medium, we use different seals at the same temperature because concentration matters; an empty intersection means no test has been performed, not that use is prohibited.” This immediately reveals a missing table axis and the risk of interpreting an empty entry in two different ways.

Another example: “Replacing one pump with two is allowed only with a new manifold; the choice applies to one order and must not change the others. Confirmation of the actual installation arrives later.” This description helps test the complete set, the independence of orders, and the boundary between a plan and a fact.

For an agent scenario, also specify which documents and data may be shown and retained, who is entitled to authorize an action, and how its outcome can be established if the response is lost. Initial questions are provided in the [[New section on tables and compatibility|Questions-tables-and-compatibility]] and [[Questions about agents|Questions-agents]].

## Where to send feedback now

Use one of the prepared forms: [describe a required scenario](https://github.com/Alvatune/Interlink-product-book-EN/issues/new?template=user-scenario.yml) or [submit feedback and a proposal](https://github.com/Alvatune/Interlink-product-book-EN/issues/new?template=product-feedback.yml).

Suitable topics include:

- an error or ambiguity in a scenario description;
- a required scenario that has not been considered;
- an Interlink mechanism that does not produce the needed outcome;
- an unclear term or one understood differently;
- the need for another negative example;
- a feature that is not used and should not be included in the initial scope;
- an idea for a future product scenario.

## What must not be published

- restricted product files and specifications;
- personal data;
- access keys and internal system addresses;
- information restricted by contract or enterprise policy;
- a complete snapshot of a production database;
- confidential customer settings.

For discussion, it is usually enough to anonymize designations while preserving the domain structure of the example.

## How feedback is handled

```mermaid
flowchart LR
    A["Feedback or example"] --> B["Clarify the conditions"]
    B --> C{"Does it change a requirement?"}
    C -->|"No"| D["Explain or close"]
    C -->|"Yes"| E["Update the product model"]
    E --> F["Add a test"]
    F --> G["Record the decision and status"]
```

## The next stage: an AI discussion assistant

Before that stage, the explanation, requirement, and test must remain consistent: accepted feedback is reflected in the related chapter and acceptance criterion, while rejected feedback receives a clear explanation.

A conversational assistant is planned that will use this book as a verifiable knowledge base.

Initially, it will help readers:

- understand a term or decision;
- find a related chapter;
- examine their own working scenario and Interlink's capabilities;
- ask for missing clarifications;
- develop an anonymized example;
- prepare structured feedback.

Later, it will be able to support discussion of a proposal, but it will not change product decisions on its own. Publication, acceptance of requirements, and handling of confidential information remain under human control.

## What good dialogue with AI should look like

AI must not answer confidently where the book contains an open question. It must:

- distinguish facts, accepted decisions, plans, and hypotheses;
- state the scope of its answer;
- ask for a real example when the meaning is ambiguous;
- avoid applying the answer for one installation to every enterprise;
- show the related risks and verification criteria;
- offer a draft without presenting it as an accepted decision.
