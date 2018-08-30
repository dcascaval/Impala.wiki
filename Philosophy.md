# Impala

## Philosophy 

### Performance and Parallelism

Grasshopper's environment provides an extremely flexible programming model that can be applied to a wide variety of situations. In dealing with geometry, often the problem of scale is encountered - certain geometric calculations just take time, and when being performed in the aggregate can create massive bottlenecks that tank performance and limit the capability of the tool. As a result usability is limited in certain cases where otherwise the speed of development, flexibility, and expressive potential to resolve ideas would be beneficial. A popular example of this nowadays is the role that NumPy plays with respect to Python - allowing the operations that need performance to have performance, while maintaining Python's strengths.

Single CPU cores have hit the limit at which they can be made faster than they already are - this is imposed by physics, rather than economics. Any performance gain nowadays comes from exploiting parallelism, by processing multiple pieces of data simultaneously (on different cores, via SIMD operations, or a variety of other methods.) As a result, Grasshopper's single-core model is bound to run into bottlenecks. However, the already explicit dependency graph an the embarrassingly data-parallel nature of most of its bottlenecks make it very ideal for applying parallelism. McNeel has acknowledged this by recently releasing certain multi-threaded components in Rhino 6/GH 1.x. Impala takes a slightly more invasive approach, aiming to offer the same benefits to Rhino 5 and to apply them across the board in nearly all operations. The plugin aims primarily to provide performance with flexibility by re-implementing and tuning a variety of bottleneck operations, standard library components, and analysis operations.

### Generative Parallel Library

Impala provides a library of generated, generic methods that support a variety of input patterns and quantities - as a developer manipulate in a component. The generated nature of these makes it extremely simple to implement a parallel component (with a little bit of care regarding data-dependency) without the casting overhead that would otherwise be placed on the .NET JIT compiler. This includes the following methods:

- `ZipNxM` iterates Grasshopper's tree looping logic over N inputs, producing M outputs in each case. This is the same as writing a component that uses `GH_ParamAccess.Item` with the same # of inputs and outputs, but set to compute in parallel.
- `RedNxM` loops through inputs where the whole list is considered each solution item, as one would with `GH_ParamAccess.List`. This is a "Reduction" of the list to a value. 
- `ZipKRedNxM` takes K `Zip` inputs and N `Reduce` inputs and produces M values.
- `ZipNxGraftM` takes N items and produces M lists of values. This is used in an operation like curve division.
- `ZipKRedNxGraftM` takes K items, N lists, and produces M lists of values.

These functions are called with their **inputs** (in order), an **action function**, and an **error checker**. The error check is called on each computation unit to validate the input before performing the action function. The developer defines this in the component. Several components also make use of **granularity control** in order to divide work to do in parallel, and tuning this dynamically is a focus of future development.

This library is intended to be used by developers interested in implementing performant operations. Developers implement the `Action` functions with the desired type of inputs and outputs. This function solves one computational unit of your problem - it's the function you would write if you were implementing the sequential component using `GH_ParamAccess.Item`. Additionally, developers must implement the `ErrorChecker` object for their component by passing it several delegates that check the validity of an input, and provide a handle for invalid state. This can be created in the constructor and reused.

Examples coming soon.

### Why no BReps?

Please see [current issue.](https://github.com/dcascaval/Impala/issues/4) In addition to not being fully safe, BReps aren't great for performative applications in general.

### Extensions

Impala offers a couple of extensions (`MeshFlow`, `Visual Center`, `IsoVist`s) of highly parallelisable operations that don't have a native Rhino implementation. This is intended to help analytics, and is a primary focus of ongoing development.