# Direct versus recursive tensor-product construction

## Introduction

Can the simulator build a dense layer matrix faster by writing each entry directly and avoiding intermediate allocations? This experiment compares two implementations of index 1 on the same circuits. Both construct the same mathematical operator, a Kronecker product of the gates in a layer and identities on idle wires.

## Methodology

For each of the 14-, 15- and 16-qubit circuits, compare the two one-thread index 1 runs. The 40-gate circuit occupies 9, 6 and 5 depths respectively. Each pair therefore has the same circuit, layer count and thread count. The recorded time covers circuit setup, matrix construction, state evolution, output formatting and cleanup. There is one observation per builder and size. [`main`](../../../test_circuit.c) · [`run_exp`](../../../scripts/simulate_strong.sh)

The builder comparison uses $R=T_{\mathrm{direct}}/T_{\mathrm{recursive}}$. Time saved is $T_{\mathrm{direct}}-T_{\mathrm{recursive}}$, and the percentage saved is $100(1-1/R)$. All six runs used one thread, so each ratio measures the benefit of changing the implementation at fixed concurrency.

### Reproducing the comparison

Check `tensor_product_direct` for implementatoin. All algorithms reverted to recursive method after git revision `2001ef7`. Revert and run `strong_script.sh` with algo1. The 16-qubit direct run alone took 74 min 57.570 s [Builder change](https://github.com/zushenglu/Quantum-Simulator/commit/2001ef7)


## Implementation details

**Direct construction.** For each final entry $(r,c)$, start the accumulator at 1. For every factor, compute the local row and column corresponding to $(r,c)$ and multiply that value into the accumulator. The following inner loop runs once per final entry, even for entries that become zero. [`tensor_product_direct`](../../../simulator.c)

```c
for (int k = 0; k < gates_len; k++) {
    int dims = gates[k]->dimension;
    stride /= dims;

    int ri = (r / stride) % dims;
    int ci = (c / stride) % dims;

    value *= gates[k]->mx[ri][ci];
}
```

**Recursive construction.** Starting from the scalar $B_0=[1]$, form $B_k=B_{k-1}\otimes F_k$. The C implementation iterates over the factors. The previous partial product supplies one operand for every new entry, and its storage is freed after completing the expansion. [`build_depth_matrix`](../../../simulator.c) · [`tensor_product_2`](../../../simulator.c)

```c
for (int row = 0; row < factor_size * size; row++){
    product[row] = malloc(factor_size * size * sizeof(*product[row]));
    for (int col = 0; col < factor_size * size; col++){
        product[row][col] = matrix[row / factor_size][col / factor_size] * factor[row % factor_size][col % factor_size];
    }
}
```

### Technical aspects of partial-product reuse

For $m$ factors and an $N\times N$ output, the direct loop performs $mN^2$ factor multiplications. In the recursive version let $D_k$ be the product of the first $k$ factor dimensions. Construction performs $\sum_k D_k^2$ multiplications. Each factor is at least two-dimensional, so earlier products have at most one quarter as many entries as the next. The sum is less than $4N^2/3$.

For example, one 16-qubit Hadamard layer has eight Hadamards and eight identities. Direct construction makes 16 factor visits for every final entry. Recursive construction makes fewer than 1.34 multiplications per final entry when averaged across all expansion stages. The CNOT layers use fewer factors, and both implementations still pay for the final dense matrix–vector product. These operation counts explain the direction of the result without assuming they predict the elapsed-time ratio. [`build_large_circuit`](../../../test_circuit.c)

## Hardware specifications

All runs used a single node on the SciNet Teaching cluster. The node has two 20-core Intel Cascade Lake CPUs at 2.5 GHz and 188 GB of RAM, giving 40 physical cores. [SciNet Teach](https://docs.scinet.utoronto.ca/index.php/Teach)

## Conclusions

Recursive construction produced the shorter complete simulation at all three sizes. At 16 qubits, the runtime fell from **4497.570 s to 254.212 s**. The direct run took $4497.570/254.212=17.69$ times as long. The recursive path saved **4243.358 s**, or **94.3%** of the direct path's elapsed time.

| Qubits | Direct (s) | Recursive (s) | Direct / recursive | Seconds saved | Time saved |
| --- | --- | --- | --- | --- | --- |
| 14 | 485.175 | 30.866 | 15.72× | 454.309 | 93.6% |
| 15 | 1298.856 | 81.840 | 15.87× | 1217.016 | 93.7% |
| 16 | 4497.570 | 254.212 | 17.69× | 4243.358 | 94.3% |

![Direct and recursive simulator wall times at 14, 15 and 16 qubits.](../../figures/tensor-builders.png)

Each horizontal line connects two runs on the same input. Equal horizontal distances represent equal time ratios on the logarithmic axis.

### Troubleshooting and interpretation

The direct implementation reuses one contiguous matrix and applies it with `MX_MAP2`. The recursive implementation allocates separate rows and uses `MX_MAP`. Consequently, these whole-run measurements include differences in memory layout and matrix application as well as construction. Measuring the builder and matrix–vector kernel separately would quantify their individual contributions. [`simulate2`](https://github.com/zushenglu/Quantum-Simulator/blob/9a20f7afbafe557ae62b702264e83cfa55619cd2/simulator.c) · [`simulate2`](../../../simulator.c)

## References

Direct runs · [14-qubit CSV](../../../benchmark/14qbt_algo1_direct_build/result.csv) · [15-qubit CSV](../../../benchmark/15qbt_algo1_direct_build/result.csv) · [16-qubit CSV](../../../benchmark/16qbt_strong_algo1_direct_build/result.csv)

Recursive runs · [14-qubit CSV](../../../benchmark/14qbt_algo1_tp_build/result.csv) · [15-qubit CSV](../../../benchmark/15qbt_strong_algo1_tp_build/result.csv) · [16-qubit CSV](../../../benchmark/16qbt_strong_algo1_tp_build/result.csv)

[Serial depth algorithm](../../simulation/algorithm-1.md) · [Builder change](https://github.com/zushenglu/Quantum-Simulator/commit/2001ef7)
