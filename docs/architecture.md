# Functional architecture

```mermaid
flowchart LR
 A[Biopotential input] --> B[Chopper stage]
 B --> C[Integrating sampler]
 C --> D[Conditioned samples]
 E[Clock booster] -.-> B
 E -.-> C
```

Conceptual signal path only. Complete system integration, offset cancellation and impedance enhancement remain ongoing.
