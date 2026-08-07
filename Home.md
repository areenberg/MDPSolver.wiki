<h1 align="center">
<img src="https://github.com/areenberg/MDPSolver/blob/anders_development/Images/MDPSolver_logo_3_long.png" width="800">
</h1><br>

MDPSolver (`mdpsolver`) is a Python package for large Markov Decision Processes (MDPs) with infinite horizons. This wiki includes details about the documentation of MDPSolver and other information, such as performance tests.       

# Overview

* Fast solver: Our C++-based solver is substantially faster than other CPU-based MDP packages available for Python, depending on the problem size and parameters. See the *Performance tests* section in this wiki.
* Available on PyPI, with prebuilt wheels for Python 3.10–3.14.
* Two optimality criteria: *Discounted* and *Average* reward.
* Three optimization algorithms: *Value iteration*, *Policy iteration*, and *Modified policy iteration*.
* Three value-update methods: *Standard*, *Gauss–Seidel*, and *Successive over-relaxation*.
* Uses *span* norm or *supremum* norm stopping criterion depending on the selected update method.
* Supports sparse matrices and parallel computing.
* Operating systems: Linux, Windows, and macOS (Apple Silicon).

# How to install

Prebuilt wheels are available for Linux, Windows, and macOS (Apple Silicon) across Python 3.10–3.14 — no compiler or extra setup required. Install directly from PyPI with:

```
pip install mdpsolver
```

### macOS

Requires macOS 14 (Sonoma) or newer. On an older macOS, or on an Intel Mac, `pip` falls back to building from source, which requires a C++ toolchain and CMake to be installed.

# Requirements

* Operating system: Linux, Windows, or macOS (Apple Silicon, macOS 14+).
* Python 3.10 or newer.

# How to cite

*Andersen et al., (2025). MDPSolver: An Efficient Solver for Markov Decision Processes. Journal of Open Source Software, 10(109), 7544, https://doi.org/10.21105/joss.07544*

**BibTeX**
```
@article{Andersen2025,
        doi = {10.21105/joss.07544},
        url = {https://doi.org/10.21105/joss.07544},
        year = {2025}, publisher = {The Open Journal},
        volume = {10},
        number = {109},
        pages = {7544},
        author = {Anders Reenberg Andersen and Jesper Fink Andersen},
        title = {MDPSolver: An Efficient Solver for Markov Decision Processes},
        journal = {Journal of Open Source Software} }
```
