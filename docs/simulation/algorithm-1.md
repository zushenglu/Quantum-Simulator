# Algorithm 1 · One dense matrix per depth, serial

Algorithm 1 is optimized on algorithm 0, where it produces one dense matrix per depth rather than per gate.

Gates at the same circuit depth act on disjoint wires. Index 1 combines them into one tensor product, including identity factors for idle wires, and makes one pass over the state with the resulting matrix. A CNOT contributes its local $4\times4$ matrix once. [`simulate2`](../../simulator.c)

### Why reorder the qubits?

Consider a layer with CNOT from wire 0 to wire 2 and $H$ on wire 1. The stored basis order is $(2,1,0)$. Reorder the bits to $(0,2,1)$ and the control and target occupy the first two positions, in the order expected by CNOT. In this basis the entire layer is simply $U'=\mathrm{CNOT}\otimes H$. If $P$ reorders the amplitudes, the update in the original basis is

$$
\psi_{\mathrm{out}}=P^\dagger U'P\psi_{\mathrm{in}}.
$$

For input $|001\rangle$, the reordered bits are $|100\rangle$. CNOT flips the middle bit, and $H$ puts the final bit into superposition. Restoring wire order gives $(|101\rangle+|111\rangle)/\sqrt{2}$.

### How the code implements the equation

`p_ind` lists original wire numbers in the new most-to-least-significant order. `mapping[i]` is the new amplitude index for original index `i`. Both permutations use that same lookup. These statements are taken from the successive stages in `simulate2`. [`generate_depth_p_mapping_`](../../simulator.c) · [`permute_index`](../../simulator.c) · [`simulate2`](../../simulator.c)

```c
float complex **matrix = build_depth_matrix(next_ind, gates);
// Inside the forward permutation loop
temp[mapping[i]] = statevector[i];
float complex *next = MX_MAP(temp, size, matrix, size);
// Inside the inverse permutation loop
next_state[i] = next[mapping[i]];
```

The active builder uses $B_0=[1]$, $B_k=B_{k-1}\otimes F_k$, so previously computed products are reused. With $N=2^n$ and $d$ depths, dense work is $\Theta(dN^2)$. Building the index map costs $O(nN)$ per layer, and each permutation copies $N$ amplitudes. [`build_depth_matrix`](../../simulator.c) · [`tensor_product_direct`](../../simulator.c) · [Timing comparison](../benchmark-analysis/v1/tensor-builders.md#conclusions)
