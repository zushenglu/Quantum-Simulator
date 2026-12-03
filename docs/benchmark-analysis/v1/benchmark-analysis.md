# Teach benchmark analysis

The three reports analyze 40-gate circuits on 14, 15 and 16 qubits. Each includes the measurements, calculation method, code excerpts and plots.

| Experiment | Implementations | Measurements |
|---|---|---|
| [Strong scaling of algorithm 0](strong-algo0.md) | Per-gate serial index 0 and OpenMP index 2 | 27 elapsed times, speedup, efficiency and Amdahl estimates |
| [Strong scaling of algorithm 1](strong-algo1.md) | Per-depth serial index 1 and OpenMP index 3 | 27 elapsed times, speedup, efficiency, Amdahl estimates and a [gate-versus-depth comparison](strong-algo1.md#gate-versus-depth-at-matched-thread-counts) |
| [Direct versus recursive tensor construction](tensor-builders.md) | Serial index 1 with each builder | Six paired-by-size measurements of whole-simulator runtime |

## Hardware

The benchmark is tested on single node within [SciNet Teaching cluster](https://docs.scinet.utoronto.ca/index.php/Teach). 

The node contains two 20 core Intel CascadeLake CPUs running at 2.5GHz with 188GB of RAM
