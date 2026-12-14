# Insights from building The Compass

[Back to overview](README.md) · [Development Journey](development.md)

## 1. A useful question engine is not necessarily a useful application

In April 2026, I explored TC across domains including devices, clothing, cars, industrial electricity contracts and business strategy. The question engine appeared to generalise beyond its original device-oriented interface, but the final output could still reflect the wrong application context.

A second early test made the distinction particularly visible: a car problem elicited relevant clarification questions, followed by an implausible price for a replacement vehicle.

Sources: [20 April — cross-domain exploration](https://www.linkedin.com/feed/update/urn:li:activity:7451932196828815361/) and [25 April — early public testing](https://www.linkedin.com/feed/update/urn:li:activity:7453675184965873665/). These are historical founder-reported experiments.

### Try this with your own AI application

Take a workflow that performs well in its original domain. Try a fictional case from a neighbouring domain.

| Evaluate separately | What to examine |
|---|---|
| Problem framing | Does the application establish what the user is actually trying to achieve? |
| Information acquisition | Are the questions relevant and answerable by the user? |
| Final output | Does the result fit the new domain and the recipient's task, or does it retain assumptions from the original application? |

A promising result in the first two dimensions is not sufficient evidence that the whole application transfers. This distinction can help identify whether the next development task concerns the question engine or the application surrounding it.

## 2. Optimise before automation

A [June 2026 development note](https://www.linkedin.com/feed/update/urn:li:activity:7467491371612921857/) described the problem of automating work before the task itself is sufficiently understood.

In Resident Guidance, the starting point is not an existing ticket. It is an observation from a person who may not know what should be included in a ticket. The service helps establish relevant information before the next person or system acts.

The transferable design question: where in your workflow does a vague observation first become an actionable task? Improving that transition may be more valuable than accelerating the subsequent automation.

## 3. A completed interaction is not necessarily a completed information handoff

The September 2026 housing-service comparison examined whether relevant information was gathered and whether it reached the recipient. See [the original research announcement](https://www.linkedin.com/feed/update/urn:li:activity:7503103107699089409/).

A practical exercise for developers: take a completed workflow and select one fact the user supplied that matters to the next actor. Ask whether it was acquired, whether its meaning was retained in the final output, and whether the recipient can use it without asking again.

In software support, this might be an attempted recovery step. In a service desk, it might be whether the problem is still occurring. Preserve negative answers and uncertainty rather than replacing them with assumptions.

## 4. Some information has not been collected yet

A [November 2026 note](https://www.linkedin.com/feed/update/urn:li:activity:7525869572231667712/) explored the complementarity of measurements and human observations.

A temperature sensor can provide a room's temperature. A resident can report draughts, a cold radiator or a change in conditions. What does the system still need to ask if it has access to both sources of information?

This is a research question, not a claim of a deployed sensor integration.

## Explore and discuss

Try [TC Resident Guidance](https://thecompass.fi/aa/?presentation_locale=en-FI) using a fictional observation in the Finnish context. Consider what the resulting guidance and maintenance request draft communicate to the next actor.

[Research directions](research.md) · [Technology](technology.md) · [Contact](https://thecompass.fi/yhteystiedot/)
