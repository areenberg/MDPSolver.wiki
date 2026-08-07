Everyone is welcome to contribute to MDPSolver! The following contains a short description of how to add features, raise issues, and contact the authors.

# Adding features

MDPSolver consists of a C++-based optimization module (for deriving the policy and value vector) and a Python-based class for communicating with the optimization module. Features can be added to MDPSolver by modifying the C++ code under `CPP_Source_Code` and/or the Python code under `Python/src/mdpsolver`.

## Building and testing your changes locally

MDPSolver's C++ module is built with CMake and exposed to Python via [pybind11](https://pybind11.readthedocs.io/), which is installed automatically from PyPI as a build dependency (it is no longer vendored in the repository).

1. Clone MDPSolver: `git clone https://github.com/areenberg/MDPSolver.git` and `cd MDPSolver`.
2. Install the build prerequisites into your Python environment:
```
pip install cmake pybind11 numpy
```
3. Configure and build the C++ module. `-DPYTHON_EXECUTABLE` pins the build to the Python environment you just installed `pybind11` into — without it, CMake can silently pick up a different Python on your system:
```
cmake -S CPP_Source_Code -B CPP_Source_Code/build \
  -DCMAKE_PREFIX_PATH=$(python3 -m pybind11 --cmakedir) \
  -DPYTHON_EXECUTABLE=$(which python3)
cmake --build CPP_Source_Code/build --config Release
```
On Windows, use `python` instead of `python3` (and `where python` instead of `which python3`); the compiled module ends up under `CPP_Source_Code\build\Release`.

4. Copy the compiled module into the Python package so it can be imported. The exact filename depends on your platform and Python version:
```
cp CPP_Source_Code/build/solvermodule.*.so Python/src/mdpsolver/          # Linux/macOS
copy CPP_Source_Code\build\Release\solvermodule*.pyd Python\src\mdpsolver\   # Windows
```
5. Run the tests, which import directly from `Python/src`:
```
cd Python/tests
python3 test1.py
python3 test2.py
```

*Alternative: install as a package.* Instead of steps 3–5, you can build and install MDPSolver as an actual pip package with your changes:
```
pip install ./Python
```
then run `test1_pip.py`/`test2_pip.py` from `Python/tests`, which import the installed package rather than `Python/src` directly. This is closer to what an end user experiences, and what MDPSolver's CI runs against on every platform.

## Automated cross-platform testing

Every pull request automatically triggers a GitHub Actions workflow ([`.github/workflows/build-wheels.yml`](https://github.com/areenberg/MDPSolver/blob/anders_development/.github/workflows/build-wheels.yml)) that builds and tests MDPSolver on Linux, Windows, and macOS across Python 3.10–3.14 using [cibuildwheel](https://cibuildwheel.pypa.io/). You don't need access to every platform yourself to know whether a change works everywhere — check the checks on your pull request.

# Contributing to MDPSolver

[Contact the authors](mailto:andersra@live.dk) if you want your modifications to be available in the official release of MDPSolver.

# Issues and support

Bugs and issues can be raised in the [Issues](https://github.com/areenberg/MDPSolver/issues) tab. Before creating a new issue, make sure to (1) check the [installation instructions](https://github.com/areenberg/MDPSolver/wiki#how-to-install) for your operating system, and (2) that your issue has not already been raised.

Should you have any questions about how to add features, perform other modifications, or ideas for the direction of MDPSolver, you can always contact the authors:
* [andersra@live.dk](mailto:andersra@live.dk)
* [jesperfinkandersen@gmail.com](jesperfinkandersen@gmail.com)
