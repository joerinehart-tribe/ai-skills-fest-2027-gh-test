# Business User starter kit: automate a repetitive workflow

A made-up starter kit for the AI Skills Fest Build Challenge 2027, for people in sales, marketing, service and leadership. You build a Copilot Studio agent that takes one repetitive step out of a business workflow.

## Prerequisites

- A Microsoft 365 account with access to Copilot Studio (your own, or your organization's).
- A workflow you know well, such as approving requests, answering the same questions or routing forms.
- No code is needed. Power Platform and low-code tools are enough.

## Setup

1. Unzip this kit and read `agent/instructions.md`. It is a starting set of instructions for an agent.
2. Open Copilot Studio and create an agent. Paste the instructions and edit them for your workflow.
3. Add `sample-data/requests.csv` as a knowledge source, then replace it with your own made-up data.
4. Test the agent with five questions a colleague would ask.

## Project ideas

- A request triage agent that sorts incoming requests and drafts the first reply.
- An approvals helper that explains why a request needs a second review.
- A new starter guide that answers the questions people ask in their first week.
- A weekly summary agent that turns a list of updates into a short status note.

## Sample architecture

```mermaid
flowchart LR
    Person[Colleague] --> Agent[Copilot Studio agent]
    Agent --> Knowledge[Knowledge source]
    Agent --> Flow[Agent flow]
    Flow --> Teams[Microsoft Teams]
```

## What to submit

A public write-up or demo of your workflow, a demo video of five minutes or less, and the submission form. Use made-up data only.
