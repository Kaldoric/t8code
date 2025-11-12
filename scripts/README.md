# t8code Scripts

This folder contains several utility scripts that are useful for `t8code` users and developers. They help with code formatting, quality checks, and other development tasks.

---

## Code Formatting and Style

These scripts help enforce the `t8code` [coding and indentation guidelines](https://github.com/DLR-AMR/t8code/wiki/Coding-Guideline#indentation). They primarily use `clang-format` with a project-specific configuration.

- **`t8indent.sh`**: Formats a given C/C++ or header file according to the project's style. You can also pass a list of files.
- **`indent_all_files.sh`**: Applies `t8indent.sh` to all source files in the project. Use with care.
- **`check_if_file_indented.sh`**: Checks if a single file is correctly formatted without modifying it.
- **`check_if_all_files_indented.sh`**: Runs the format check on all source files in the project. Useful for CI checks.
- **`t8spell_check_and_indent.sh`**: A convenience script that runs both a spell checker and the code formatter.
- **`pre-commit`**: A git hook script. If you copy this to your local `.git/hooks/` directory, it will automatically check for correct formatting before you commit your changes, preventing style violations.
- **`remove-all-windows-carriage-return-characters.sh`**: A utility script to convert line endings from Windows-style (`\r\n`) to Unix-style (`\n`).

---

## Code Analysis and Quality Checks

These scripts are used to perform various checks on the codebase, such as searching for memory leaks or specific code patterns.

- **`check_valgrind.sh`**: Runs the [Valgrind](https://valgrind.org/) memory analysis tool on a given executable. It can take a suppression file as an argument to ignore known, benign issues.
- **`check_all_test_binaries_valgrind.sh`**: A wrapper script that finds all compiled test binaries and runs `check_valgrind.sh` on each one. This is a comprehensive way to check for memory errors in the test suite.
- **`valgrind_suppressions_file.supp`**: The suppression file for Valgrind, listing errors that should be ignored during checks.
- **`check_macros.sh`**: A script to check for specific macro usage patterns or violations in the codebase.
- **`create_todo_list.sh`**: Parses the source code and collects all comments containing the `TODO` keyword, generating a to-do list.
- **`find_disabled_tests.sh`**: Searches the test files for any disabled tests, which can be useful for tracking the testing status.

---

## Build and Utility Scripts

These scripts assist with the build process or other miscellaneous tasks.

- **`find_all_source_files.sh`**: A helper script that lists all source files (`.c`, `.cxx`, `.h`, `.hxx`) in the project. This is used by other scripts to know which files to operate on.
- **`find_all_test_binary_paths.sh`**: Finds and lists the paths to all compiled test executables in the build directory. This is used by the Valgrind wrapper script.
- **`configure_for_rtd.sh`**: A script to help configure the project for building on [Read the Docs](https://readthedocs.org/), a documentation hosting service.
- **`su2_mesh_to_gmsh.py`**: A Python script to convert coarse meshes from the SU2 format into the Gmsh (`.msh`) format, which is widely used in `t8code`.
- **`remove-all-if-zero-pragmas.sh`**: A utility script to remove `#pragma` directives associated with `#if 0` blocks, likely used for code cleanup.