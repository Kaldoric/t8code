# t8code Examples

This folder contains a collection of examples demonstrating the usage of the `t8code` library. These examples are designed to showcase various features and to serve as a starting point for new users and developers.

## Building the Examples

To build the examples, you need to enable the `T8_ENABLE_EXAMPLES` option in your CMake configuration. The examples will be built as separate executables.

## Subfolders

The examples are organized into subfolders based on the `t8code` module or functionality they demonstrate.

- [**IO/**](IO/README.md): Contains examples for reading and writing cmeshes and forests from/to files.
- [**advect/**](advect/README.md): A complete finite volume advection solver. This is a great example of how to use `t8code` in a real application. It supports 2D and 3D, all element types, and hybrid meshes.
- [**cmesh/**](cmesh/README.md): Provides examples for creating, manipulating, and querying coarse meshes (`cmesh`).
- [**common/**](common/README.md): Contains common utility functions and data structures used across the different examples. This is not an example itself but provides shared code.
- [**forest/**](forest/README.md): Shows advanced usage of the adaptive forest, including adaptation, partitioning, and ghost element exchange.
- [**geometry/**](geometry/README.md): Contains examples of how to use `t8code` with different geometries, including analytic and CAD-based geometries.
- [**remove/**](remove/README.md): Examples demonstrating element removal.
- [**version/**](version/README.md): A simple program that illustrates how to query the `t8code` version at runtime.

## Main Entry Points

Each subfolder (except `common`) contains one or more executables that demonstrate a specific feature. After building, you can run these executables to see `t8code` in action. For example, the advection example can be run with `./t8_advection -h` to see its usage details.

## Related Wiki Articles

For more detailed explanations and tutorials, please refer to the [t8code wiki](https://github.com/DLR-AMR/t8code/wiki). The examples here often serve as practical implementations of the concepts described in the wiki.