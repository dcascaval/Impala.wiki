# Impala

## Components

### QuickMath Components

These components restrain Grasshopper's type checking and casting system for those cases when you just want to do math with numbers (in this case, floating-point doubles and vectors). This offers on average 22x speedup for randomly generated trees, 16x speedup for flat lists, and about comparable performance for grafted lists over a variety of input sizes ranging up to 200k numbers. If you have lots of 1 or 2 item lists, it is recommended to flatten and unflatten when piping into QuickMath components - the cost of doing this is often made up many times over by the speed gains the components provide. Active development is focusing on speeding these up for all input patterns. The following components are implemented:

- Binary Arithmetic
    - `QuickAdd`
    - `QuickSubtract`
    - `QuickMultiply`
    - `QuickDivide`
    - `QuickModulus`
- Binary Comparison
    - `QuickEquals`
    - `QuickAlmostEquals`
    - `QuickLessThan`
    - `QuickGreaterThan`
- Unary Arithmetic
    - `QuickAbsoluteValue`
    - `QuickNegative`
    - `QuickAverage`
    - `QuickBounds`
- Vector Arithmetic
    - `VectorAdd`
    - `VectorSubtract`
    - `VectorBounds`
    - `VectorAverage`

### Inclusion components

These components test for point containment within **closed** multi-dimensional geometry such as curves and meshes. In the case of curves, an input plane is required - both the curve and the point will be projected to the plane for the inclusion test. It is recommended to extract the discontinuities or an even curve division and get the Fit-Plane of these to use for any non-planar input curves. Additional support is provided for inclusion within a set of curves or meshes. The following components exist:

- Points in Curves
    - `ParPointInCurve`
    - `ParPointInCurves`
- Points in Meshes
    - `ParMeshInclusion`
    - `ParMMeshInclusion`

### Physical components

Physical components test for physical geometric relationships (distance in Euclidean space) between points and the nearest point on a piece of geometry. These are merely parallel or aggregate versions of the existing Grasshopper components. Additionally, they expose a threshold beyond which points will not be projected - this is particularly useful when attempting to cull out all points within a radius, as the result of the projection can be used as a cull pattern directly, with much faster results. These achieve approximately linear speedups - some data structural differences with the GH implementation can boost this in certain cases. They include the following:

- Curve Closest Point (`ParCurveCP`)
- Closest Curve Closest Point (`ParCCP`)
    - Finds the closest point on the closest curve in a list of curves.
- Point Closest Point (`ParPointCP`)
    - Finds the closest K points in a list of points.
- Mesh Closest Point (`ParMeshCP`)


### Intersection components

Intersection components test for geometric intersections between geometry. They are direct implementations of their GH counterparts. These usually achieve close to linear speedup on most input sizes.

- Mesh | Curve Intersect (`ParMCX`)
- Curve | Curve Intersect (`ParCCX`)
- Mesh | Ray Intersect (`ParMRay`)

### Extension components

Extension components provide additional composition, chunking out large parallel operations and reducing the time spent copying or casting values around. As a result they usually achieve super-linear speedups.

- Mesh Flow (`ParMeshFlow`)
    - Flows down points along a mesh according to a gravity vector. This is useful for simulating particles, forces, etc.
- Visual Center (`ParVisCen`)
    - Finds the weighted center of a closed curve. This provides an approximation of 'Center of Gravity', and can be very useful for things that require labels to be associated with irregularly shaped geometry.
- IsoVist Components
    - `IsoVist2D` 
        - Casts a 2D arc of sample points along a plane and a sampling domain. 
    - `IsoVist3D`
        - Casts an evenly-spaced 3D sphere of points around it, outputting a mesh which can be analysed for view areas or decomposed.


### Benchmarking components

Benchmarking components are convenient for tuning and seeing the results of different implementations side-by-side in a repeatable, programmable way.

- Stopwatch
    - Measure the aggregate runtime of all of its input components.
- GroupStopwatch
    - Measure the aggregate runtime of all components within its group which are upstream from its input.
