# Impala

## Benchmarks

The following benchmarks were performed on a 4-Core, 2.5GhZ CPU, with 16GB of DDR3 RAM. Impala's strategy of reducing contention should preserve any speedups due to parallelism linearly with the number of cores. Certain input patterns (grafted trees) are limited by the garbage collector rather than the actual computation - performance is much more variable in these cases.

- **Baseline** (in blue) shows the performance of the native, Rhino implementation
- **Impala** (in red) shows the performance of the Impala plugin implementation

Components are tested on exactly the same inputs.

### QuickMath Components

These components restrain Grasshopper's type checking and casting system for those cases when you just want to do math with numbers (in this case, floating-point doubles and vectors).

On a flat input pattern and randomly generated trees, we observe a huge performance increase:

 Flat | Random 
:-------------------------:|:-------------------------:
![](bench/Flat_BinAdd_Bench.jpg)  |  ![](bench/Random_BinAdd_Bench.jpg)

On a grafted input (tree with branches of length 1) we observe a significant performance hit, reducing Impala to be comparable to the native implementation. This is significantly alleviated by having an average branch-length as low as 5.

Grafted (1) | Grafted (5)
:-------------------------:|:-------------------------:
![](bench/Graft_BinArith_Bench.jpg)  |  ![](bench/Graft5_BinAdd_Bench.jpg)

This is largely due to memory pressure from the garbage collector. Plugins do not have direct access to `GH_Structure<T>`'s internatls. When Impala creates more branches, the (necessarily!) unused references to these arrays produce an enormous amount of garbage. Finding a solution this is a primary target of active development.

### Inclusion components

- Coming soon


### Physical components

Point Closest Point | Closest Curve Closest Point 
:-------------------------:|:-------------------------:
![](bench/parPointCP_Bench_1.jpg)  |  ![](bench/parCCCP_Bench_Baseline.jpg)


### Intersection components

These are direct implementations of their GH counterparts. These usually achieve close to linear speedup on most input sizes, and can outperform existing multithreading components.

Curve-Curve SingleThreaded  | Curve-Curve Multithreaded
:-------------------------:|:-------------------------:
![](bench/r6_ccx_Bench.jpg)  |  ![](bench/r6_mtx_flat_Bench.jpg)

### Extension components

Extension components provide additional composition, chunking out large parallel operations and reducing the time spent copying or casting values around. As a result they usually achieve super-linear speedups compared to their Grasshopper equivalents.


### Benchmarking components

The benchmark components aren't dependent on the size of their input data - rather, the number of components in the document. But hey, while we're being all empirical...
