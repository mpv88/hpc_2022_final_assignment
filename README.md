# Foundations of High Performance Computing – Final Assignment

This repository contains the work developed for the final assignment of the Foundations of High Performance Computing (FHPC) course, part of the MSc in Data Science and Scientific Computing at the University of Trieste.

The assignment consists of two exercises covering parallel programming and performance analysis on high-performance computing architectures.

## Repository structure

```text
README.md
report.pdf
exercise1/
    README.md
    ...
exercise2/
    README.md
    ...
```

- [`report.pdf`](report.pdf) contains the report describing the implementations, experiments and performance analysis carried out for both exercises.
- [`exercise1/README.md`](exercise1/README.md) provides an overview of the first exercise, including its source code, compilation requirements, execution scripts and experimental results.
- [`exercise2/README.md`](exercise2/README.md) describes the second exercise and provides the relevant information about its implementation and execution.

## Exercise 1: Game of Life parallel programming

Implementation and performance analysis of a parallel version of Conway's Game of Life. The project explores different evolution strategies and investigates their scalability using hybrid MPI and OpenMP parallelism.

The experiments are conducted on the ORFEO HPC cluster, considering both EPYC and THIN architectures and different parallel configurations. The analysis focuses on the behaviour of the implemented strategies under OpenMP, strong MPI and weak MPI scaling, as well as the impact of additional mechanisms and I/O operations.

## Exercise 2: Performance comparison of BLAS libraries

Performance comparison of mathematical libraries for dense matrix multiplication, focusing on the level-3 BLAS routine GEMM. The study considers MKL, OpenBLAS and BLIS, evaluating their performance under different matrix sizes, processor configurations and floating-point precisions.

The experiments investigate both the scalability with respect to problem size and the effect of increasing the number of computational resources, considering different architectures and thread-placement policies.