<h1 align="center">
<img src="https://github.com/areenberg/MDPSolver/blob/anders_development/Images/MDPSolver_logo_3_long.png" width="800">
</h1><br>

MDPSolver (`mdpsolver`) is a Python package for Markov Decision Processes (MDPs) with discounted rewards and infinite-horizon. This wiki includes details about the documentation of MDPSolver and other information, such as performance tests.       

# Overview

* Fast solver: Our C++-based solver is substantially faster than other MDP packages available for Python, depending on the problem size and parameters. See the *Performance tests* section in this wiki.
* Available on PyPI.
* Three optimization algorithms: *Value iteration*, *Policy iteration*, and *Modified policy iteration* (default).
* Three value-update methods: *Standard* (default), *Gauss–Seidel*, *Successive over-relaxation*.
* Uses *span* norm or *supremum* norm stopping criterion (depending on the chosen update method).
* Supports sparse matrices and parallel computing.
* Operating systems: Windows and Linux.

# How to install

## Linux

Works *out of the box* with Python 3.10.

```
pip install mdpsolver
```

## Windows

Requires [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/) (17.9) with MSVC C++ compiler and libraries installed.

After installing Visual Studio (incl. MSVC compiler and libraries), run

```
pip install mdpsolver
```

# How to cite

[![DOI](https://zenodo.org/badge/294063917.svg)](https://zenodo.org/badge/latestdoi/294063917)