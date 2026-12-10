# Algorithm 1 · One dense matrix per depth, serial

Algorithm 1 is optimized on algorithm 0, where it produces one dense matrix per depth rather than per gate.

Gates at the same circuit depth act on disjoint wires. Algorithm 1 combines them into one tensor product, including identity factors for idle wires, and makes one pass over the state with the resulting matrix. A CNOT contributes its local $4\times4$ matrix once. [`simulate2`](../../simulator.c)

### What is different

Consider a layer with CNOT from wire 0 to wire 2 and $H$ on wire 1. The stored basis order is $(2,1,0)$. Reorder the bits to $(0,2,1)$ and the control and target occupy the first two positions, in the order expected by CNOT. In this basis the entire layer is simply $U'=\mathrm{CNOT}\otimes H$. Compared to Algorithem 0, which we have to construct seperate U for each gate, where $U_1 = \mathrm{CNOT} \otimes H$ and $U_2 = I \otimes I \otimes H$.

### Why does this work
#### Tensor Product
Since the gates act on separate qubits, their combined operation is represented by the tensor product of their respective operators. This follows from the tensor product rule for operators acting on independent quantum systems.

For example, after reordering the qubits:
$$
U'=CNOT\otimes H
$$

See [IBM Quantum's explanation of unitary operations on multiple systems](https://qiskit.qotlabs.org/learning/courses/basics-of-quantum-information/multiple-systems/quantum-information?utm_source=chatgpt.com)

additional reference [TU Delft](https://interactivetextbooks.tudelft.nl/mqp/tensor-products.html?utm_source=chatgpt.com)


#### Conjugation as a Change of Basis
Because quantum gates are unitary operators, a change of basis can be performed using a unitary similarity transformation. A permutation matrix \(P\) is also unitary, meaning $P^{-1}=P^\dagger.$

 Therefore, we can reorder the state-vector representation, apply the gate operation in the new basis, and transform it back without changing the resulting quantum state.

$$
\psi_{\mathrm{out}}=P^\dagger U'P\psi_{\mathrm{in}}.
$$

For input $|001\rangle$, the reordered bits are $|100\rangle$. CNOT flips the middle bit, $|110\rangle$ , and $H$ puts the final bit into superposition $(|110\rangle+|111\rangle)/\sqrt{2}$. Restoring wire order gives $(|101\rangle+|111\rangle)/\sqrt{2}$. 

One big improvement is for multiqubit gates, where in Algorithm 0, we'd have to build one big matrix for each possible combinations (CNOT for example, we'd have to build two $2^n \times 2^n$ matrix and add them up, same applies to toffoli and so on). conjugation allows us to compute them the same was as single qubit gates.

### How the code implements the equation

`p_ind` lists original wire numbers in the new most-to-least-significant order. `mapping[i]` is the new amplitude index for original index `i`. Both permutations use that same lookup. These statements are taken from the successive stages in `simulate2`. [`generate_depth_p_mapping_`](../../simulator.c) · [`permute_index`](../../simulator.c) 

```c
// generate permutation mapping, moving qubits effected by mult-qubit gates together
generate_depth_p_mapping_(cursor, circuit, depth, p_ind);

// generate U'
float complex **matrix = build_depth_matrix(next_ind, gates);

// Inside the forward permutation loop, temp is P|phi>
temp[mapping[i]] = statevector[i];

// applies U', next is U'P|phi>
float complex *next = MX_MAP(temp, size, matrix, size);

// Inside the inverse permutation loop, reverse mapping, next state is P^-1U'P|phi> = U|phi>
next_state[i] = next[mapping[i]];
```

The depth matrix is built via recursive tensor product of gates within the same depth. i.e.  $B_k=B_{k-1}\otimes F_k$, so previously computed products are reused. With $N=2^n$ and $d$ depths, dense work is $\Theta(dN^2)$. Building the index map costs $O(nN)$ per layer, and each permutation copies $N$ amplitudes. [`build_depth_matrix`](../../simulator.c) · [`tensor_product_direct`](../../simulator.c) · [Timing comparison](../benchmark-analysis/v1/tensor-builders.md#conclusions)
