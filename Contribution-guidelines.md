Everyone is welcome to contribute to MDPSolver! The following contains a short description of how to add features, raise issues, and contact the authors.

# Adding features

MDPSolver consists of a C++-based optimization module (for deriving the policy and value vector) and a Python-based class for communicating with the optimization module. Features can be added to MDPSolver by modifying the C++ code under `CPP_Source_Code` and/or the Python code under `Python/src/mdpsolver`.

## Compiling the C++ module

Follow these steps to compile the optimization module:

**Linux**

1. Install `python3.10-config` by running `sudo apt-get install python3.10-dev`.
2. Install pybind11: `pip install pybind11`.
3. Navigate to `CPP_Source_Code` and run:
```
g++ -O3 -fopenmp -shared -std=c++11 -fPIC `python3 -m pybind11 --includes` *.cpp -o solvermodule`python3-config --extension-suffix`
```
4. Move the SO-file (e.g. `solvermodule.cpython-310-x86_64-linux-gnu.so`) to `Python/src/mdpsolver`.

**Windows**

1. Install [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/) (17.9) with MSVC C++ compiler and libraries.
2. Install [CMake](https://cmake.org/download/).
3. Install pybind11: `pip install pybind11`.
4. Navigate to `CPP_Source_Code` and create a text file named `CMakeLists.txt` containing:
```
cmake_minimum_required(VERSION 3.12)

project(solvermodule)

add_subdirectory(pybind11)

file(GLOB SOURCES "*.cpp")

pybind11_add_module(solvermodule ${SOURCES})

set_target_properties(solvermodule PROPERTIES CXX_STANDARD 11)

#Include OpenMP
find_package(OpenMP)
if(OpenMP_CXX_FOUND)
    target_compile_options(solvermodule PRIVATE "$<$<CXX_COMPILER_ID:MSVC>:/openmp:llvm>")
    target_link_libraries(solvermodule PUBLIC OpenMP::OpenMP_CXX)
endif()
```
5. Run the following commands from the command prompt:
```
mkdir build

cd build

cmake ..

cmake --build . --config Release
```
6. This will create a PYD-file containing the compiled module. Move the PYD-file to `Python/src/mdpsolver`.

## Testing your code

Follow [these guidelines](https://github.com/areenberg/MDPSolver/wiki/Validating-MDPSolver) to test your code.

# Contributing to MDPSolver

[Contact the authors](mailto:andersra@live.dk) if you want your modifications to be available in the official release of MDPSolver.

# Issues and support

Bugs and issues can be raised in the [Issues](https://github.com/areenberg/MDPSolver/issues) tab. Before creating a new issue, make sure to (1) check the [installation instructions](https://github.com/areenberg/MDPSolver/wiki#how-to-install) for your operating system, and (2) that your issue has not already been raised.

Should you have any questions about how to add features, perform other modifications, or ideas for the direction of MDPSolver, you can always contact the authors:
* [andersra@live.dk](mailto:andersra@live.dk)
* [jesperfinkandersen@gmail.com](jesperfinkandersen@gmail.com)