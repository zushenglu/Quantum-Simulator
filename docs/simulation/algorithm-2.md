# Algorithm 2 · One dense matrix per gate, OpenMP

Algorithm 2 performs the same gate sequence as Algorithm 0 with parallel mechnism. 

Matrix creation, addition, tensor product, and matrix vector multiplication is done in parallel 
[`simulate_parallel`](../../simulator.c)

### Two independent kinds of work

**Build the matrix.** Appending a two-dimensional factor $F$ to a partial product $A$ gives $B_{2i+a,\,2j+b}=A_{ij}F_{ab}$ for $a,b\in\{0,1\}$. Each output cell needs only its two input values. OpenMP's `collapse(2)` distributes the row–column iteration space across threads. The next tensor factor depends on the completed product. A CNOT builds its control-zero and control-one terms in sequence, then also parallelizes their cellwise sum. [`tensor_product_parallel`](../../simulator.c) · [`build_controlled_matrix_parallel`](../../simulator.c)

**Apply the matrix.** For each row $i$, one thread computes the complete dot product $\psi'_i=\sum_j U_{ij}\psi_j$. The parallel loop distributes rows, and the inner sum runs serially in column order. [`MX_MAP_parallel`](../../simulator.c)

```c
#pragma omp parallel for default(none) shared(new, mx, mx_dim, vector)
for (int i=0;i<mx_dim;i++){
    for (int j=0;j<mx_dim;j++){
        new[i] += mx[i][j] * vector[j];
    }
}
```

For $g$ gates on $n$ qubits the total dense work is still $\Theta(g4^n)$. The gate loop, row allocations and frees remain serial. At 16 qubits and 40 threads the recorded time was 151.844 s, giving $2264.001/151.844=14.91\times$ speedup against Algorithm 0. [Benchmark analysis](../benchmark-analysis/v1/strong-algo0.md#conclusions)
