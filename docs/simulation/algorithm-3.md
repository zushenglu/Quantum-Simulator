# Index 3 · One dense matrix per depth, OpenMP

Algorithm 3 performs the same gate sequence as Algorithm 1 with parallel mechnism.  

parallelism is applied the same manner as Algorithm 2 [`simulate2_parallel`](../../simulator.c)

### What runs in parallel?

only the tensor product and matrix-vector multiplication are parallelised, everything else stays the same.

[`simulate2_parallel`](../../simulator.c)

```c
float complex **matrix = build_depth_matrix_parallel(next_ind, gates);
// After the index map and forward permutation
float complex *next = MX_MAP_parallel(temp, size, matrix, size);
// Inside the inverse permutation loop
next_state[i] = next[mapping[i]];
```

For $d$ depths on $n$ qubits, total dense work is $\Theta(d4^n)$. At 16 qubits and 40 threads the measured speedup over index 1 was $254.212/15.336=16.58\times$. The fastest recorded run was 15.297 s at 32 threads, only 0.039 s quicker. [Benchmark analysis](../benchmark-analysis/v1/strong-algo1.md#conclusions)
