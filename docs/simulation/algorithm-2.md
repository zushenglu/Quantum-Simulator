# Algorithm 2 · One dense matrix per gate, OpenMP

Algorithm 2 performs the same operation as Algorithm 0 with parallel mechnism. 

Matrix creation, addition, tensor product, and matrix vector multiplication is done in parallel 
[`simulate_parallel`](../../simulator.c)

### Parallized Components


**Build matrix**: For tensor product, appending a two-dimensional factor $F$ to a partial product $A$ gives $B_{2i+a,\,2j+b}=A_{ij}F_{ab}$ for $a,b\in\{0,1\}$. Each output cell needs only its two input values. 

A generializtion of above. Given a matrix $A \in \mathbb{R}^{m \times n}$, and $F \in \mathbb{R}^{p \times q}$. The general calcuation for $B=A \otimes F$ is $B_{pi+a,\,qj+b}=A_{ij}F_{ab}$ for $a\in[0,p)$, $b\in[0,q)$.

The calculation for each $B_{r,c}$, we would have to iterate entire B in a nested for loop, where $row=r$ and $col=q$, then figure out corresponding index in $A$ and $F$ from $r$, $c$.

Plug in the formula above. $r = pi+a$ and $c=qj+b$. Then isolate $i$, $j$. we'd have:
$$r/p=i+a/p$$
and since $a\in[0,p)$, then $i=\lfloor r/p \rfloor$, with $a/p$ being the remainder of $r/p$, therefore 
$$a=r\mod p$$
 Similarly, $j=\lfloor c/q \rfloor$, and $b=c\mod q$

 To build $B$, we substitue $i,j,a,b$ with respect to $r,c$ as described above and simply iterate it for $r, c, p, q$ and calculate $B_{r,c} = A_{\lfloor r/p\rfloor,\lfloor c/q\rfloor} \times F_{(r\mod p),(c \mod q)}$ 

As shown above, calculation of each $B$ grid requres one read from $A$ and $F$ each, and one write to that $B$ grid. This is a perfect case for parallelization since each calculation task does not interfere with one another and the order of process does not matter as well.

```c
#pragma omp parallel for collapse(2) default(none) shared(product, matrix, size, factor)
for (int row = 0; row < 2 * size; row++){
    for (int col = 0; col < 2 * size; col++){
        product[row][col] = matrix[row / 2][col / 2] * factor[row % 2][col % 2];
    }
}
```

OpenMP's `collapse(2)` distributes the row–column iteration space across threads. The next tensor factor depends on the completed product. A CNOT builds its control-zero and control-one terms in sequence, then also parallelizes their cellwise sum. [`tensor_product_parallel`](../../simulator.c) · [`build_controlled_matrix_parallel`](../../simulator.c)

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
