# NovaSolve

A from-scratch C++20 numerical library for solving PDEs, classically (finite differences and iterative linear algebra) and through physics-informed neural network (PINN) inference, with direct performance comparisons between the two. Intended for scientific computing and HPC workloads.

**Status: paused after iteration 3 to focus on another project.** Iterations 1–3 (dense linear algebra, LU factorization, CSR sparse storage) are complete and tested; iterations 4–8 are planned.

## Build

Requires C++20 and CMake ≥ 3.15.

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/test_vector    # dense vector tests
./build/test_matrix    # dense matrix tests
./build/test_lu        # LU factorization tests
./build/test_sparse    # sparse matrix tests
```

## LU factorization

`LU.h` implements dense direct solving through the decomposition PA = LU with partial pivoting. At each elimination step, the row with the largest absolute value in the current column is swapped into the pivot position. This prevents small pivots from amplifying rounding errors; in practice it keeps element growth small and the factorization stable.

L and U are stored compactly in place (the unit diagonal of L is implicit), and the permutation is recorded as a `std::vector<size_t>`. Solving Ax = b then reduces to forward substitution through L followed by back substitution through U, both O(n²) after the O(n³) factorization.

## Sparse matrix (CSR)

`SparseMatrix.h` implements CSR (Compressed Sparse Row) storage, built from COO triplets (row indices, column indices, values). Only non-zero entries are stored, which reduces memory from O(n²) to O(nnz + n). The SpMV kernel y = Ax loops only over the stored non-zeros of each row; it is the core operation of the iterative solvers planned in later iterations.

## Iterations

| # | Module | Status |
|---|--------|--------|
| 1 | Dense vector and matrix | ✓ Complete |
| 2 | LU factorization | ✓ Complete |
| 3 | Sparse storage (CSR) | ✓ Complete |
| 4 | Iterative solvers (conjugate gradient) | Planned |
| 5 | PDE discretization (finite differences) | Planned |
| 6 | Time-dependent PDEs | Planned |
| 7 | PINN inference engine | Planned |
| 8 | Benchmarks and OpenMP | Planned |

## License

MIT. See [LICENSE](LICENSE).
 
