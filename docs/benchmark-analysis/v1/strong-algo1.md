# Strong scaling of algorithm 1 · Per-depth simulation

## Introduction

This experiment asks how much OpenMP accelerates a simulator that groups disjoint gates into one matrix per circuit depth. It also compares the depth-based and gate-based implementations at equal thread counts. Both serial and OpenMP depth-based runs here use the recursive tensor builder.

## Methodology

At each size (14, 15 and 16 qubits), the one-thread baseline is index 1 (`simulate2`). The 2–40-thread measurements use index 3 (`simulate2_parallel`). The circuit is fixed within each series. Bash `time` measures the wall time of the entire `test_circuit` executable in seconds, including circuit setup, simulation, output formatting and cleanup. Each setting has one recorded observation. [`main`](../../../test_circuit.c) · [`run_exp`](../../../scripts/simulate_strong.sh)

For a fixed qubit count, let $T_1$ be the serial time and $T_p$ the time with $p$ threads. Calculate observed speedup $S_p=T_1/T_p$ and parallel efficiency $E_p=100S_p/p$ percent. With ideal scaling, $S_p=p$ and efficiency is 100%.

Amdahl's Law assumes a constant serial fraction $f$ and ideal division of the remaining work. Its speedup is $S_A(p)=1/[f+(1-f)/p]$. We estimate an **effective** $f$ separately for each size by solving the equation at 40 threads, then use the estimate to predict speedup at 16 threads. The model ceiling is $1/f$ if that fraction persists as $p$ grows. This endpoint estimate includes the effects of overhead and differences between the serial and parallel implementations. [Cornell Virtual Workshop](https://cvw.cac.cornell.edu/parallel/efficiency/amdahls-law)

$$
f_{40}=\frac{T_{40}/T_1-1/40}{1-1/40}.
$$

### Reproducing the thread sweep

To reproduce it manually on a Teach compute node, run `scripts/simulate_strong.sh n` to run benchmark with n nodes.

Before the run change 0, 2 to 1, 3 respectively in the script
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

Each layer contributes one factor for each active gate and an identity on every idle wire. The simulator permutes wire indices so that a multi-qubit gate occupies consecutive positions in its required operand order. In that basis the full layer is a tensor product. If $P$ permutes the amplitudes and $U'$ is the layer matrix, the update is $P^\dagger U'P\psi$. [`simulate2_parallel`](../../../simulator.c)

The builder extends the previous partial product by a factor of dimension 2 or 4. In index 3 the following kernel distributes its output cells across threads. [`build_depth_matrix`](../../../simulator.c) · [`tensor_product_2_parallel`](../../../simulator.c)

```c
#pragma omp parallel for collapse(2) default(none) shared(factor_size, size, matrix, product, factor)
for (int row = 0; row < factor_size * size; row++){
    for (int col = 0; col < factor_size * size; col++){
        product[row][col] = matrix[row / factor_size][col / factor_size] * factor[row % factor_size][col % factor_size];
    }
}
```

The following excerpt shows the forward permutation and multiplication. The permutation loop runs serially. Inside `MX_MAP_parallel` OpenMP distributes the output rows, then a second serial permutation restores the original wire order. Factor selection, row allocations and frees also run serially. [`simulate2_parallel`](../../../simulator.c) · [`MX_MAP_parallel`](../../../simulator.c)

```c
for (int i = 0; i < size; i++)
    temp[mapping[i]] = statevector[i];

// apply U', next = U'P|phi>
float complex *next = MX_MAP_parallel(temp, size, matrix, size);
free_matrix(matrix, size);
```

## Hardware specifications

All runs used a single node on the SciNet Teaching cluster. The node has two 20-core Intel Cascade Lake CPUs at 2.5 GHz and 188 GB of RAM, giving 40 physical cores. [SciNet Teach](https://docs.scinet.utoronto.ca/index.php/Teach)

## Conclusions

At 16 qubits, grouping 40 gates into five depths reduced serial runtime to 254.212 s. Parallelizing that implementation brought the time to 15.336 s at 40 threads (16.58× speedup, 41.4% efficiency). The lowest observed times were at 32 threads for 14 and 16 qubits and at 40 for 15 qubits. At 16 qubits the difference between 32 and 40 threads was only 0.039 s, too small to rank the settings reliably from one run each.

### Measurements

Each qubit group lists elapsed seconds (s), speedup (×) and parallel efficiency (%). The one-thread row is the matching serial baseline. [14-qubit CSV](../../../benchmark/14qbt_algo1_tp_build/result.csv) · [15-qubit CSV](../../../benchmark/15qbt_strong_algo1_tp_build/result.csv) · [16-qubit CSV](../../../benchmark/16qbt_strong_algo1_tp_build/result.csv)

| Threads | 14q s | 14q × | 14q % | 15q s | 15q × | 15q % | 16q s | 16q × | 16q % |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 30.866 | 1.00 | 100.0 | 81.840 | 1.00 | 100.0 | 254.212 | 1.00 | 100.0 |
| 2 | 20.696 | 1.49 | 74.6 | 54.420 | 1.50 | 75.2 | 94.345 | 2.69 | 134.7 |
| 3 | 14.880 | 2.07 | 69.1 | 38.986 | 2.10 | 70.0 | 88.014 | 2.89 | 96.3 |
| 4 | 11.927 | 2.59 | 64.7 | 30.843 | 2.65 | 66.3 | 53.519 | 4.75 | 118.7 |
| 8 | 6.914 | 4.46 | 55.8 | 17.864 | 4.58 | 57.3 | 36.520 | 6.96 | 87.0 |
| 16 | 4.502 | 6.86 | 42.9 | 11.239 | 7.28 | 45.5 | 18.513 | 13.73 | 85.8 |
| 24 | 3.689 | 8.37 | 34.9 | 8.965 | 9.13 | 38.0 | 15.814 | 16.08 | 67.0 |
| 32 | 3.346 | 9.22 | 28.8 | 8.219 | 9.96 | 31.1 | 15.297 | 16.62 | 51.9 |
| 40 | 3.388 | 9.11 | 22.8 | 8.046 | 10.17 | 25.4 | 15.336 | 16.58 | 41.4 |

![Measured speedup, modeled speedup and measured parallel efficiency for algorithm 1 at three circuit sizes.](../../figures/strong-algo1.png)

Solid lines connect measurements. Dashed curves use the 40-thread Amdahl estimate. The dotted reference on the efficiency panel marks 100%.

### Amdahl calculation

For 16 qubits, $S_{40}=254.212/15.336=16.58$ and $E_{40}=100(16.58)/40=41.4\%$. Substituting the unrounded times gives $f_{40}=(40(15.336/254.212)-1)/39=0.03623$. The implied model ceiling is 27.60×.

| Qubits | Effective serial fraction | Parallel fraction | Model ceiling | 16-thread model | 16-thread measured |
| --- | --- | --- | --- | --- | --- |
| 14 | 8.69% | 91.31% | 11.50× | 6.94× | 6.86× |
| 15 | 7.52% | 92.48% | 13.30× | 7.52× | 7.28× |
| 16 | 3.62% | 96.38% | 27.60× | 10.37× | 13.73× |

### Troubleshooting and interpretation

At 16 qubits the endpoint model predicts 10.37× at 16 threads, while the measurement gives 13.73×. At two and four threads the measured speedups of 2.69× and 4.75× even exceed the thread counts. A fixed serial fraction between zero and one cannot reproduce these points. The baseline runs a distinct serial implementation, and the dataset contains one timing per setting. Isolating the cause would require repeated runs plus index 3 at one thread.

### One matrix per gate or per layer

In each row, both simulators run the same 40-gate circuit. Circuit depth is the number of layers. Gates in the same layer act on different qubits, so the per-layer simulator can combine them into a single matrix. For example, both simulators see the same 5 layers at 16 qubits. The per-gate simulator updates the state vector 40 times, once per gate. The per-layer simulator updates it 5 times, once per layer. [Circuit generator](../../../test_circuit.c#L4) · [Per-gate simulator](../../../simulator.c#L310) · [Per-layer simulator](../../../simulator.c#L542)

Each speedup divides the per-gate runtime by the per-layer runtime at the same thread count. For example, at 16 qubits and 40 threads, the per-layer run took 15.336 s and the per-gate run took 151.844 s, a 9.90× speedup. These are total runtimes, including differences in how the two simulators build their matrices. [Per-gate measurements](strong-algo0.md#conclusions)

| Qubits | Circuit layers | Per gate, serial (s) | Per layer, serial (s) | Serial speedup | Per gate, 40 threads (s) | Per layer, 40 threads (s) | 40-thread speedup |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 14 | 9 | 141.861 | 30.866 | 4.60× | 19.458 | 3.388 | 5.74× |
| 15 | 6 | 567.157 | 81.840 | 6.93× | 70.323 | 8.046 | 8.74× |
| 16 | 5 | 2264.001 | 254.212 | 8.91× | 151.844 | 15.336 | 9.90× |

The smaller circuits reuse some qubits sooner because wire indices wrap at the qubit count. This spreads the same 40 gates across more layers. Both qubit count and layer count change across rows, so the table measures how the two implementations compare on each circuit. [Circuit generator](../../../test_circuit.c#L4) · [Gate scheduling](../../../circuit.c#L174)

## References

[`workflows`](../../../workflow.c) · [`build_large_circuit`](../../../test_circuit.c) · [Serial implementation notes](../../simulation/algorithm-1.md) · [OpenMP implementation notes](../../simulation/algorithm-3.md) · [Amdahl’s Law](https://cvw.cac.cornell.edu/parallel/efficiency/amdahls-law)
