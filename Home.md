# DjehutiRoute

DjehutiRoute is a mixed-license electronics design and PCB routing research
project.

The project has two connected tracks:

- **Djehuti Electronics Lab**: a research electronics design tool for schematic
  capture, component databases, sourcing, simulation backends, instruments, and
  agent-assisted engineering workflows. This track is GPL-3.0 because it is the
  SPICE/Xyce-oriented electronics tool.
- **DjehutiRoute**: a planned clean-room MIT PCB routing library and demo app
  that can grow toward multi-layer routing and manufacturing-file output.

Repository:

https://github.com/wwestlake/DjehutiRoute

Local research checkout:

```text
D:\DjehutiRoute
```

## Project Direction

DjehutiRoute should eventually support the path from idea to manufacturable
board:

```text
schematic
-> component database
-> simulation
-> PCB layout
-> routing
-> manufacturing files
```

The near-term focus is research quality and correct architecture, not pretending
the full electronics CAD stack exists on day one.

## Electronics Lab

The electronics design tool lives in:

```text
apps/DjehutiElectronicsLab
```

Current research areas:

- schematic graph model
- component archetypes, part families, manufacturer parts, and placed instances
- editable component properties
- local seed component database
- sourcing records for hobby/distributor/marketplace ordering
- Xyce simulation backend planning
- Frust math/workbench integration direction
- agent-assisted workflows

## Simulation Strategy

Xyce is the first reference SPICE-class simulation backend.

The intended boundary is:

```text
electronics graph JSON
-> circuit IR
-> Xyce netlist
-> run Xyce as an external process
-> parse results into normalized datasets
-> instruments and analysis tools
```

This keeps GPLv3 Xyce isolated as an external research backend while the app
owns the graphical model, dataset model, instruments, agent, and future Frust
compiled simulation path.

## Routing Strategy

The router should be MIT from the beginning.

Initial routing goals:

- board/layer/pad/via/net data model
- design rules
- ratsnest display
- route a selected net
- multi-layer routing research
- manufacturing export planning

Longer-term manufacturing outputs:

- Gerber X2/X3
- Excellon drill
- BOM
- pick-and-place
- design-rule reports
- IPC-2581 research

Existing GPL autorouters may be studied conceptually, but implementation code
must remain clean-room MIT.

## Licensing Strategy

The repository is intentionally mixed-license:

- `libs/djehuti_route` and router demos are MIT.
- `apps/DjehutiElectronicsLab` is GPL-3.0.

The MIT router may be used by the GPL electronics tool, but router code should
remain independently useful and independently licensed. GPL implementation code
from existing routers or EDA tools must not be copied into the MIT router.

## First Useful Wiki Pages To Add

- Licensing
- Architecture Overview
- Component Database
- Parts Sourcing
- Xyce Backend
- Router Requirements
- Manufacturing Outputs
- Agent Workflow
- Roadmap
