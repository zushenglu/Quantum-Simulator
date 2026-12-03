# Strong scaling of algorithm 0 Per-gate simulation

## Introduction

This experiment asks how much OpenMP accelerates the simulator when it builds a full-system matrix for every gate. The fixed circuit contains 40 gates, including 16 CNOTs. Each gate triggers a dense matrix–vector product.

## Methodology

At each size (14, 15 and 16 qubits), the one-thread baseline is index 0 (`simulate`). The 2–40-thread measurements use index 2 (`simulate_parallel`). The circuit is fixed within each series. Bash `time` measures the wall time of the entire `test_circuit` executable in seconds, including circuit setup, simulation, output formatting and cleanup. Each setting has one recorded observation. [`main`](../../../test_circuit.c) · [`run_exp`](../../../scripts/simulate_strong.sh)

For a fixed qubit count, let $T_1$ be the serial time and $T_p$ the time with $p$ threads. Calculate observed speedup $S_p=T_1/T_p$ and parallel efficiency $E_p=100S_p/p$ percent. With ideal scaling, $S_p=p$ and efficiency is 100%.

Amdahl's Law assumes a constant serial fraction $f$ and ideal division of the remaining work. Its speedup is $S_A(p)=1/[f+(1-f)/p]$. We estimate an **effective** $f$ separately for each size by solving the equation at 40 threads, then use the estimate to predict speedup at 16 threads. The model ceiling is $1/f$ if that fraction persists as $p$ grows. This endpoint estimate includes the effects of overhead and differences between the serial and parallel implementations. [Cornell Virtual Workshop](https://cvw.cac.cornell.edu/parallel/efficiency/amdahls-law)

$$
f_{40}=\frac{T_{40}/T_1-1/40}{1-1/40}.
$$

### Reproducing the thread sweep

To reproduce it manually on a Teach compute node, run `scripts/simulate_strong.sh n` to run benchmark with n nodes.

```bash
for thread in 1 2 3 4 8 16 24 32 40; do
    if (( thread == 1 )); then
        run_exp "$circuit" "$thread" "0"
    else
        run_exp "$circuit" "$thread" "2"
    fi
```

## Implementation details

### Technical aspects

The gate loop builds the operator for a single-qubit gate by inserting its local matrix between identity factors. A CNOT builds separate control-zero and control-one matrices and adds them. Details see algorithem doc. In Algorithm 2, OpenMP distributes the matrix cells at each tensor expansion. Each iteration writes one unique cell. Allocation of the row pointers and rows takes place before this loop. [`simulate`](../../../simulator.c) · [`tensor_product_parallel`](../../../simulator.c) · [`build_controlled_matrix_parallel`](../../../simulator.c)

```c
#pragma omp parallel for collapse(2) default(none) shared(product, matrix, size, factor)
for (int row = 0; row < 2 * size; row++){
    for (int col = 0; col < 2 * size; col++){
        product[row][col] = matrix[row / 2][col / 2] * factor[row % 2][col % 2];
    }
}
```

The next kernel divides output rows among threads. Each thread accumulates a complete dot product in column order. A new gate starts after the output state is ready. [`MX_MAP_parallel`](../../../simulator.c)

```c
#pragma omp parallel for default(none) shared(new, mx, mx_dim, vector)
for (int i=0;i<mx_dim;i++){

    for (int j=0;j<mx_dim;j++){
        new[i] += mx[i][j] * vector[j];
    }
}
```

## Hardware specifications

All runs used a single node on the SciNet Teaching cluster. The node has two 20-core Intel Cascade Lake CPUs at 2.5 GHz and 188 GB of RAM, giving 40 physical cores. [SciNet Teach](https://docs.scinet.utoronto.ca/index.php/Teach)

## Conclusions

All three gate series reached their lowest recorded time at 40 threads. At 14 and 15 qubits, 40-thread efficiency fell to 18.2% and 20.2%. At 16 qubits it reached 37.3%, yielding 14.91× speedup while still performing all 40 dense state updates.

### Measurements

Each qubit group lists elapsed seconds (s), speedup (×) and parallel efficiency (%). The one-thread row is the matching serial baseline. [14-qubit CSV](../../../benchmark/14qbt_strong_algo0/result.csv) · [15-qubit CSV](../../../benchmark/15qbt_strong_algo0/result.csv) · [16-qubit CSV](../../../benchmark/16qbt_strong_algo0-thread1/result.csv)

| Threads | 14q s | 14q × | 14q % | 15q s | 15q × | 15q % | 16q s | 16q × | 16q % |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 141.861 | 1.00 | 100.0 | 567.157 | 1.00 | 100.0 | 2264.001 | 1.00 | 100.0 |
| 2 | 93.053 | 1.52 | 76.2 | 370.637 | 1.53 | 76.5 | 1627.016 | 1.39 | 69.6 |
| 3 | 70.081 | 2.02 | 67.5 | 276.855 | 2.05 | 68.3 | 1158.412 | 1.95 | 65.1 |
| 4 | 55.684 | 2.55 | 63.7 | 218.064 | 2.60 | 65.0 | 879.686 | 2.57 | 64.3 |
| 8 | 33.982 | 4.17 | 52.2 | 128.035 | 4.43 | 55.4 | 467.098 | 4.85 | 60.6 |
| 16 | 23.101 | 6.14 | 38.4 | 84.993 | 6.67 | 41.7 | 260.324 | 8.70 | 54.4 |
| 24 | 20.212 | 7.02 | 29.2 | 73.141 | 7.75 | 32.3 | 194.793 | 11.62 | 48.4 |
| 32 | 19.483 | 7.28 | 22.8 | 71.983 | 7.88 | 24.6 | 164.080 | 13.80 | 43.1 |
| 40 | 19.458 | 7.29 | 18.2 | 70.323 | 8.07 | 20.2 | 151.844 | 14.91 | 37.3 |

![Measured speedup, modeled speedup and measured parallel efficiency for algorithm 0 at three circuit sizes.](../../figures/strong-algo0.png)

Solid lines connect measurements. Dashed curves use the 40-thread Amdahl estimate. The dotted reference on the efficiency panel marks 100%.

### Amdahl calculation

For 16 qubits, $S_{40}=2264.001/151.844=14.91$ and $E_{40}=100(14.91)/40=37.3\%$. Substituting the unrounded times gives $f_{40}=(40(151.844/2264.001)-1)/39=0.04315$. The implied model ceiling is 23.18×.

| Qubits | Effective serial fraction | Parallel fraction | Model ceiling | 16-thread model | 16-thread measured |
| --- | --- | --- | --- | --- | --- |
| 14 | 11.50% | 88.50% | 8.69× | 5.87× | 6.14× |
| 15 | 10.15% | 89.85% | 9.85× | 6.34× | 6.67× |
| 16 | 4.31% | 95.69% | 23.18× | 9.71× | 8.70× |

### Troubleshooting and interpretation

At 16 qubits the model predicts 9.71× at 16 threads, while the measured speedup is 8.70×. The final eight threads still reduced elapsed time from 164.080 s to 151.844 s (7.5%). At 14 qubits the same step saved just 0.025 s. Larger matrices provide more independent work per parallel region. These runs cannot apportion the remaining time among serial code, synchronization, allocation and memory traffic.

## References

[`workflows`](../../../workflow.c) · [`build_large_circuit`](../../../test_circuit.c) · [Serial implementation notes](../../simulation/algorithm-0.md) · [OpenMP implementation notes](../../simulation/algorithm-2.md) · [Amdahl’s Law](https://cvw.cac.cornell.edu/parallel/efficiency/amdahls-law)
