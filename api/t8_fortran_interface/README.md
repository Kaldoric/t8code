# Fortran Interface

This directory contains the source code for the `t8code` Fortran interface. This interface allows developers to call `t8code`'s core functionalities from Fortran applications, enabling the use of `t8code`'s powerful AMR capabilities in a Fortran-based workflow.

## Building the Interface

To build the Fortran interface, you must enable the `T8CODE_BUILD_FORTRAN_INTERFACE` option in your CMake configuration. This requires a working Fortran compiler.

## How it Works

The interface acts as a bridge between Fortran and the `t8code` C/C++ library.
- Fortran code calls the functions defined in the `t8_fortran_interface_mod` module.
- These Fortran functions, through language interoperability features, call wrapper functions written in C.
- The C wrapper functions then call the actual `t8code` C API functions.

This layered approach handles the differences between the two languages, such as how they pass arguments or manage memory.

## Files

- **`t8_fortran_interface_mod.f90`**: The Fortran module file. This is the file that Fortran developers will `use` in their own code. It defines the Fortran-callable functions and subroutines that mirror the `t8code` C API.
- **`t8_fortran_interface.c`**: The C source file containing the wrapper functions. These functions translate the calls from Fortran into calls that the `t8code` C library can understand.
- **`t8_fortran_interface.h`**: The header file for the C wrapper functions.
- **`CMakeLists.txt`**: The build script that compiles the Fortran module and the C wrappers and links them together correctly.

## Developer Entry Points

A Fortran developer wishing to use `t8code` would:
1.  `use t8_fortran_interface_mod` in their Fortran source files.
2.  Call the functions provided by the module (e.g., `t8_initialize`, `t8_cmesh_new_from_msh_file`, etc.).
3.  Link their application against the `t8code` library, which must have been compiled with the Fortran interface enabled.