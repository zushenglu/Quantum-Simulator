# Algorithm 0 · One dense matrix per gate

This is the most basic algorithem. The state starts at $|0\ldots0\rangle$. Each time the simulator encounters a gate, it builds a matrix acting on all $n$ qubits, applies it to the current amplitudes, and discards it. Two independent gates at the same depth still cause two full state updates.

### How one gate becomes a full matrix

For a single-qubit gate $G$ on wire $t$, the full operator is $U=F_{n-1}\otimes\cdots\otimes F_0$, with $F_t=G$ and every other factor equal to the identity $I$. Wire 0 is the least significant bit. For example, applying $H$ to wire 1 of a three-qubit state gives $I\otimes H\otimes I$. Applied to $|000\rangle$, it produces $(|000\rangle+|010\rangle)/\sqrt{2}$.

A CNOT from wire 0 to wire 2 has two cases. With $P_b=|b\rangle\langle b|$, its full operator in wire order $(2,1,0)$ is

$$
U=I\otimes I\otimes P_0+X\otimes I\otimes P_1.
$$

The first term preserves amplitudes whose control bit is zero. The second flips the target when the control bit is one. The code builds both terms, adds them entry by entry, then applies the sum once. [`build_controlled_matrix`](../../simulator.c)

### Where the work happens

`build_gate_matrix` starts with the scalar 1 and appends factors from wire $n-1$ down to 0. Each new matrix entry reuses an entry of the previous product. [`build_gate_matrix`](../../simulator.c) · [`tensor_product`](../../simulator.c)

```c
product[row][col] = matrix[row / 2][col / 2] * factor[row % 2][col % 2];
```

For $N=2^n$ amplitudes, `MX_MAP` computes $\psi'_r=\sum_{c=0}^{N-1}U_{rc}\psi_c$. The traversal advances both wire cursors after a CNOT, so it applies the operation once. With $g$ gates, there are $g$ dense matrix–vector products and $\Theta(gN^2)$ dense work. The benchmark circuit makes 40 such updates. [`simulate`](../../simulator.c) · [`MX_MAP`](../../simulator.c)
