# Biopotential Signal Sensing — Analog Front End

**Enhanced Integrating-Sampler Circuit for Wide-Offset, High-Impedance Biopotential Sensing**

Collaborative academic project | Cadence Virtuoso | 180 nm CMOS | Phase I schematic-level simulation

## Overview

Biopotential acquisition requires conditioning weak electrical signals while limiting electrode loading, low-frequency noise and electrode DC offsets. This project investigates an integrating-sampler analog front end, beginning with simulation of individual circuit blocks.

## Functional architecture

```mermaid
flowchart LR
 A[Biopotential input] --> B[Chopper stage]
 B --> C[Integrating sampler]
 C --> D[Conditioned samples]
 E[Clock booster] -.-> B
 E -.-> C
```

Conceptual signal flow, not a complete circuit implementation.

## Phase I progress

| Block | Status |
| --- | --- |
| Chopper | Functional simulation completed |
| Integrating sampler | Standalone simulation completed |
| Clock booster | Functional simulation completed |
| OTA | Designed and simulated; refinement remains |
| gm cell | Optimisation ongoing |
| Input impedance and offset cancellation | Ongoing investigation |
| Complete AFE | Integration pending |

## Documentation

- [Circuit blocks](circuits/README.md)
- [Architecture](docs/architecture.md)
- [Simulation methodology](simulations/README.md)
- [Results](results/README.md)
- [Roadmap](docs/roadmap.md)
- [References](docs/references.md)

## Scope and confidentiality

This is a team academic project, presented as a public technical portfolio. Results are schematic-level simulations, not fabricated-device measurements. Individual contributions are not separately asserted. Calculations, transistor sizing, internal design parameters, detailed schematics, raw reports, unpublished enhancement designs and proprietary libraries are not distributed.
