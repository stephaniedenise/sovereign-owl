# Sovereign Owl

Architecture and process models built with [LikeC4](https://likec4.dev/) — a diagram-as-code tool for visualising software systems and business processes.

## What's in here

### `sovereigncalibre/`

| File | Description |
|---|---|
| `processascode.c4` | A reusable LikeC4 specification that defines a vocabulary for modelling business and technical processes — including element kinds (`person`, `trigger`, `process`, `step`, `decision`, `outcome`, `system`, `datastore`, `policy`) and relationship tags. Comes with a worked example of an employee onboarding workflow. |
| `operationbitterpencil.c4` | A C4 model documenting the architecture of a home-grown countermeasure system designed to protect a £129 Apple Pencil Pro from a determined 5-year-old. Includes a static overview, a dynamic sequence view, and a drilldown into the parenting countermeasures subsystem. |

## Getting started

You'll need the LikeC4 CLI to render diagrams locally.

```bash
npx likec4 serve
```

Then open the local URL in your browser to explore the interactive diagrams.

## Element types (processascode vocabulary)

| Kind | Represents |
|---|---|
| `person` | A human role or stakeholder |
| `trigger` | What starts the process (event, schedule, signal) |
| `process` | A top-level end-to-end process |
| `step` | A discrete action or task inside a process |
| `decision` | A branching / conditional gate |
| `outcome` | A terminal result (success or failure path) |
| `system` | An external or internal system |
| `datastore` | Data at rest that is read or written |
| `policy` | A rule, SLA, or compliance constraint |
