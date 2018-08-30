# Impala

## Philosophy 
- **Performance and Parallelism**

        Grasshopper's environment provides an extremely flexible programming model that can be applied to a wide variety of situations. In dealing with geometry, often the problem of scale is encountered - certain geometric calculations just take time, and when being performed in the aggregate can create massive bottlenecks that tank performance and limit the capability of the tool. As a result usability is limited in certain cases where otherwise the speed of development, flexibility, and expressive potential to resolve ideas would be beneficial. A popular example of this nowadays is the role that NumPy plays with respect to Python - allowing the operations that need performance to have performance, while maintaining Python's strengths.

        Single CPU cores have hit the limit at which they can be made faster than they already are - this is imposed by physics, rather than economics. Any performance gain nowadays comes from exploiting parallelism, by processing multiple pieces of data simultaneously (on different cores, via SIMD operations, or a variety of other methods.) As a result, Grasshopper's single-core model is bound to run into bottlenecks. However, the already explicit dependency graph an the embarrassingly data-parallel nature of most of its bottlenecks make it very ideal for applying parallelism. McNeel has acknowledged this by recently releasing certain multi-threaded components in Rhino 6/GH 1.x. Impala takes a slightly more invasive approach, aiming to offer the same benefits to Rhino 5 and to apply them across the board in nearly all operations. The plugin aims primarily to provide performance with flexibility by re-implementing and tuning a variety of bottleneck operations, standard library components, and analysis operations.

- Grasshopper can contain high level abstractions and strange behaviour
- Generative parallel library
- Why no Breps? 
- Extensions
 
## Components and Benchmarking

- QuickMath components
    - Binary Arithmetic
    - Binary Comparison
    - Unary Arithmetic
    - Vector Arithmetic
- Inclusion components
    - Points in Curves
    - Points in Meshes
- Physical components (CP)
    - PCP/MCP/CCCP
- Intersection components
    - MCX/CCX/MRay
    - Isovist components
- Extension components
    - MeshFlow
    - VisCen
- Benchmarking components
    - Stopwatch/GS

## Usage

## Installation