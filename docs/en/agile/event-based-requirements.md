# Event-based approaches to requirements discovery

Event-based workshops help a team build a shared understanding of a business process and the system that supports it. Event Storming and Event Modeling are related, but they have different goals and levels of detail.

## Event Storming

Event Storming is a collaborative workshop format involving people with relevant business and technical knowledge. Participants map domain events and use the discussion to uncover workflows, policies, questions, and areas of disagreement.

Depending on the workshop's scope, the group may identify:

- **Domain events**: facts that have happened
- **Commands**: requests to perform an action
- **Policies**: rules that react to events or guide decisions
- **Aggregates**: consistency boundaries and the state they protect
- **External systems and actors**: participants that influence the flow

The result is often a visual model that can be photographed or transcribed, plus decisions and open questions for follow-up. The exact artifacts depend on the session; they are not automatically a complete system design.

## Event Modeling

Event Modeling uses a structured timeline of user interactions, commands, events, and resulting views to describe how a system behaves over time. It can help a team examine a workflow end to end and identify the information needed at each step.

Useful outputs may include:

- A shared domain vocabulary and process model
- User interactions, commands, and events
- Read models or views needed by users
- Business rules, dependencies, and unanswered questions

Domain models, entity definitions, and use cases may complement this work, but they are not guaranteed outputs of every Event Modeling session.

## Choosing an approach

Use Event Storming to explore a domain collaboratively and surface unknowns. Use Event Modeling when the team needs a more structured, end-to-end account of interactions and information flow. They can complement each other; select the format based on the question the team needs to answer.

## Reference

- Dino Esposito, *Clean Architecture with .NET*, Chapter 4
