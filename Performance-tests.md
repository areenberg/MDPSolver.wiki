We used *pymdptoolbox* as a benchmark for the performance of MDPSolver. Our tests included three optimization algorithms: *Value Iteration* (VI), *Policy Iteration* (PI), and *Modified Policy Iteration* (MPI) with standard value-updates. We did not test the other value-update methods since, in the pymdptoolxbox, successive over-relaxation was not available and Gauss-Seidel was only available for VI. Moreover, in pymdptoolxbox, the Gauss-Seidel VI employs the span norm stopping criterion, whereas MDPSolver reserves the span norm for standard value-updates. Thus, we only compared algorithms employing identical update methods and stopping criteria.

We tested the three algorithms on randomly generated MDP problems with exponentially distributed transition probabilities and normally distributed rewards. The column indices (next states) were sampled from a uniform distribution. Each randomly sampled MDP problem employed a constant action space which was the only option for pymdptoolbox. The size of the (constant) action space was uniformly sampled between 2 and 10. The tests included three levels of state space sizes (2500, 5000, and 10000) and three levels of transition matrix sparsities (80%, 90%, and 99%). We sampled 20 MDP problems for each combination of a state space size and sparsity.

**Test Configuration Overview**
* State space sizes: 2500, 5000, 10000.
* Sparsities: 80%, 90%, 99%.
* Action space sizes: 2-10 (uniformly sampled).
* Sampled MDP problems for each state space size and sparsity: 20.
* Discount: 0.99.
* Tolerance ($\epsilon$): $1 \cdot 10^{-3}$ ($1 \cdot 10^{-4}$ for PI).
* Partial evaluation limit: 100 (only used by MPI).

# Results


# Test Environment

* Operating System: Windows 11.
* Processor: AMD Ryzen 9 5900X 12-Core Processor 3.70 GHz.
* Memory (RAM): 32GB
* Python version: 3.12.3.
* MDPSolver version: 0.9.5.
* pymdptoolbox version: 4.0b3.