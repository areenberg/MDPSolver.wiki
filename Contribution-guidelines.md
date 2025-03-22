Everyone is welcome to contribute to MDPSolver! The following contains a short description of how to add features, raise issues, and contact the authors.

# Adding features

MDPSolver consists of a C++-based optimization module (for deriving the policy and value vector) and a Python-based class for communicating with the optimization module. Features can be added to MDPSolver by modifying the C++ code under `CPP_Source_Code` and/or the Python code under `Python/src/mdpsolver`.

## Compiling the C++ module

Follow these steps to compile the optimization module:

**Linux**

1. Start by creating a Python virtual environment using `conda` (note: replace `python=3.13` with the target Python version):
```
conda create --name myenv python=3.13
conda activate myenv
```
2. Install `python3.13-config` (Ubuntu users: `sudo apt-get install python3.13-dev`).
3. Install pybind11: `pip install pybind11`.
4. Clone MDPSolver: `git clone https://github.com/areenberg/mdpsolver.git`.  
5. Navigate to `CPP_Source_Code` and run:
```
g++ -O3 -fopenmp -shared -std=c++11 -fPIC `python3 -m pybind11 --includes` *.cpp -o solvermodule`python3-config --extension-suffix`
```
6. The above will create an SO-file containing the compiled module. Check that the SO-file exists (e.g. `solvermodule.cpython-313-x86_64-linux-gnu.so`).

**Windows**

1. Install [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/) (17.9) with MSVC C++ compiler and libraries.
2. Install [CMake](https://cmake.org/download/).
3. Install pybind11: `pip install pybind11`.
4. Clone MDPSolver: `git clone https://github.com/areenberg/mdpsolver.git`.
5. Navigate to `CPP_Source_Code` and create a text file named `CMakeLists.txt` containing:
```
cmake_minimum_required(VERSION 3.13)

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
Note: replace `cmake_minimum_required(VERSION 3.13)` with the target Python version.

6. Run the following commands from the command prompt:
```
mkdir build

cd build

cmake ..

cmake --build . --config Release
```
7. This will create a PYD-file containing the compiled module. Check that the PYD-file exists (e.g. `solvermodule.cp313-win_amd64.pyd`).

## Installing the modified C++ module

To install the modified module in MDPSolver (cf. [Compiling the C++ module](https://github.com/areenberg/MDPSolver/wiki/Contribution-guidelines#compiling-the-c-module)): 

**Option 1**
1. Install the uploaded version of MDPSolver with `pip install mdpsolver`.
2. Use `pip show mdpsolver` to locate the package directory (e.g. `.local/lib/python3.13/site-packages/mdpsolver/`).
3. Copy the SO-file (PYD-file for Windows users) to the directory.

**Option 2**
1. Copy the SO-file (PYD-file for Windows users) to the directory `Python/src/mdpsolver/` in the MDPSolver clone.
2. The folder `mdpsolver` (located in `Python/src/`) is a Python package containing the modified module. Test this by opening Python in the `Python/src/` directory and running the `import mdpsolver` command.
 

## Testing your code

Follow [these guidelines](https://github.com/areenberg/MDPSolver/wiki/Validating-MDPSolver) to test your code.

# Contributing to MDPSolver

[Contact the authors](mailto:andersra@live.dk) if you want your modifications to be available in the official release of MDPSolver.

# Issues and support

Bugs and issues can be raised in the [Issues](https://github.com/areenberg/MDPSolver/issues) tab. Before creating a new issue, make sure to (1) check the [installation instructions](https://github.com/areenberg/MDPSolver/wiki#how-to-install) for your operating system, and (2) that your issue has not already been raised.

Should you have any questions about how to add features, perform other modifications, or ideas for the direction of MDPSolver, you can always contact the authors:
* [andersra@live.dk](mailto:andersra@live.dk)
* [jesperfinkandersen@gmail.com](jesperfinkandersen@gmail.com)