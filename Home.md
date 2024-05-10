![logo](https://github.com/areenberg/MDPSolver/blob/anders_development/Images/MDPSolver_logo_3_no_background.png)

//<h1 align="center">
//<img src="https://github.com/areenberg/MDPSolver/blob/anders_development/Images/MDPSolver_logo_3_long_eggshell.png" width="800">
//</h1><br>

MDPSolver (`mdpsolver`) is a Python package for Markov Decision Processes (MDPs) with discounted rewards and infinite-horizon. This wiki includes details about the documentation of MDPSolver and other information, such as performance tests.       

# Overview

* Fast solver-engine: Our *Modified policy iteration* algorithm is up to **100x faster** than other Python-based solvers, depending on the problem size and parameters.  
* Available on PyPI.
* Three optimization algorithms: *Value iteration*, *Policy iteration*, and *Modified policy iteration* (default).
* Three value-update methods: *Standard* (default), *Gauss–Seidel*, *Successive over-relaxation*.
* Uses *span* norm or *supremum* norm stopping criterion (depending on the chosen update method).
* Includes support for sparse matrices.
* Operating systems: Windows and Linux.

# How to install

```
pip install mdpsolver
```

# How to cite

[![DOI](https://zenodo.org/badge/294063917.svg)](https://zenodo.org/badge/latestdoi/294063917)