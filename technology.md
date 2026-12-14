# Technology and architecture

[Back to overview](README.md)

The Compass grew out of a simple idea: finding the right question before looking for an answer.

TC orchestrates structured case state, user context, deterministic process logic, task-specific AI capabilities and external information retrieval into a controlled workflow.

## From observation to appropriate action

A user begins with an observation in ordinary language. The system guides the investigation through multiple-choice questions, adapting the information it requests to the situation. The resulting information supports a situation summary, appropriate action and a useful handoff.

The central architectural distinction is between acquiring information, interpreting it and deciding what to do next. These need not be delegated to the same AI task.

| Architectural element | Role |
|---|---|
| Structured case state | Carries information about the particular situation through the workflow. |
| User context | Makes the assessment relevant to the user's circumstances and operating environment. |
| Deterministic process logic | Provides structure and control over the progression of the task. |
| Task-specific AI capabilities | Apply AI to defined parts of the problem rather than relying entirely on unrestricted conversation. |
| External information retrieval | Brings relevant existing information into the assessment. |
| Adaptive information acquisition | Adjusts the information requested as the situation becomes clearer. |
| Controlled workflow | Connects investigation and synthesis into a guided service experience. |

Observations, confirmed actions, system interpretations, external information and guidance remain distinct throughout the workflow. The architecture enables lightweight AI models to perform narrowly defined tasks, creating opportunities to optimise both human effort and computational cost.

## Information acquisition as a decision problem

In a guided assessment, the next question has a purpose: it should help establish the situation, determine appropriate action or improve the information passed to the recipient. Knowing the exact technical cause is not always necessary to make the next appropriate decision.

The existing implementation provides a foundation for research into the value of information and mathematical optimisation. For example, the question of whether an observed leak is still active affects the assessment differently from a question about its history. Appliance details can also support relevant source-linked guidance.

## Why the handoff matters

In property maintenance, the person noticing a problem may not be the person who resolves it. The next actor may be a maintenance professional, a property management system or an automated workflow.

TC addresses this boundary. In Resident Guidance, the completed assessment always includes a maintenance request draft. Whether contacting someone is necessary is evaluated separately; the user decides whether to send it.

## Beyond a single interface

The underlying workflow and the way users interact with it are distinct concerns. The web applications provide guided Finnish and English interaction; the December MCP integration work explores how the same problem-solving capability can be delivered through AI environments. International adaptation and broader integration with asset information remain research directions.

The more a system can make use of existing information, the less a person needs to know in order to act.

[Explore the public technical overview](https://thecompass.fi/tekninen-kuvaus/) · [Try Resident Guidance](https://thecompass.fi/aa/?presentation_locale=en-FI)
