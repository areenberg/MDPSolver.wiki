Everyone is welcome to contribute to MDPSolver! The following contains a short description of how to add features, raise issues, and contact the authors.

# Adding features

MDPSolver consists of a C++-based optimization module (for deriving the policy and value vector) and a Python-based class for communicating with the optimization module. Features can be added to MDPSolver by modifying the C++ code under `CPP_Source_Code` and/or the Python code under `Python/src/mdpsolver`.

## Building and testing your changes locally

MDPSolver's C++ module is built with CMake and exposed to Python via [pybind11](https://pybind11.readthedocs.io/), which is installed automatically from PyPI as a build dependency.

1. Clone MDPSolver with `git clone https://github.com/areenberg/MDPSolver.git` and run `cd MDPSolver`.
2. Install the build prerequisites into your Python environment.
```
pip install cmake pybind11 numpy
```
3. Configure and build the C++ module.
```
cmake -S CPP_Source_Code -B CPP_Source_Code/build \
  -DCMAKE_PREFIX_PATH=$(python3 -m pybind11 --cmakedir) \
  -DPYTHON_EXECUTABLE=$(which python3)
cmake --build CPP_Source_Code/build --config Release
```
On Windows, use `python` instead of `python3` (and `where python` instead of `which python3`); the compiled module ends up under `CPP_Source_Code\build\Release`.

On macOS, Apple's compiler does not include OpenMP. Install it with `brew install libomp`, and add it to the prefix path in the `cmake -S` command, i.e. `-DCMAKE_PREFIX_PATH="$(python3 -m pybind11 --cmakedir);$(brew --prefix)/opt/libomp"`.

4. Run the tests from the repository root (on Windows with `python` and `\`).
```
python3 Python/tests/test_imports.py
python3 Python/tests/test_vi.py
python3 Python/tests/test_pi.py
python3 Python/tests/test_mpi.py
python3 Python/tests/test_random.py
python3 Python/tests/test_large.py
python3 Python/tests/test_reuse.py
python3 Python/tests/test_order.py
python3 Python/tests/test_output.py
python3 Python/tests/test_checkmodel.py
python3 Python/tests/test_arrays.py
python3 Python/tests/test_threads.py
python3 Python/tests/test_average.py
python3 Python/tests/test_evaluate.py
```
The tests run the Python code in `Python/src` and find the compiled module themselves, so it does not need to be copied anywhere. They look in `Python/src/mdpsolver`, then in `CPP_Source_Code/build` (`CPP_Source_Code\build\Release` on Windows) unless the module there is older than the C++ sources, and last in an installed `mdpsolver`. A test that passes prints `test_x: All tests passed.`, followed by where the compiled module came from if it was not `Python/src`. A test that fails stops with `Validation test failed at case n:` and a description of what went wrong.

*Alternatively, install as a package.* Instead of steps 3–4, you can build and install MDPSolver as an actual pip package with your changes, from the repository root (where `pyproject.toml` is).
```
pip install .
```
Then copy the folder `Python/tests` to a location outside the repository and run the tests there. Away from `Python/src`, the tests import the installed package as a whole, which is how the build workflow tests every wheel.

# Contributing to MDPSolver

[Contact the authors](mailto:andersra@live.dk) if you want your modifications to be available in the official release of MDPSolver.

# Issues and support

Bugs and issues can be raised in the [Issues](https://github.com/areenberg/MDPSolver/issues) tab. Before creating a new issue, make sure to (1) check the [installation instructions](https://github.com/areenberg/MDPSolver/wiki#how-to-install) for your operating system, and (2) that your issue has not already been raised.

Should you have any questions about how to add features, perform other modifications, or ideas for the direction of MDPSolver, you can always contact the authors:
* [andersra@live.dk](mailto:andersra@live.dk)
* [jesperfinkandersen@gmail.com](jesperfinkandersen@gmail.com)
