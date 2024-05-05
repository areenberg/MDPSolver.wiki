MDPSolver runs on Python but contains a solver developed in C++. This makes the package ideal for large MDPs.

**The MDPSolver workflow:**

1. Create a model object.
2. Select your MDP model.
3. Solve the problem (derive an epsilon-optimal policy).
4. Get the results.

# Model object

Use `model()` to create a model object. This object is used for defining your MDP model and deriving its policy.

```python
mdl = mdpsolver.model()
```

# Defining the MDP model

There are several ways to employ an MDP model using MDPSolver. We currently provide the following:

* A generic model where users can import any reward structure and transition probability matrix.  
* A time-based maintenance problem (soon available).
* A condition-based maintenance problem (soon available).

## Generic MDP model

Select the generic MDP model with user-specified parameters.

```python
mdl.mdp(discount=0.99,
        rewards=list(),
        rewardsElementwise=list(),
        rewardsFromFile="rewards.csv",
        tranMatWithZeros=list(),
        tranMatElementwise=list(),
        tranMatProbs=list(),
        tranMatColumns=list(),
        tranMatFromFile="transitions.csv")
```

* `float discount`: ...
* `list rewards`: ...
* `list rewardsElementwise`: ...
* `string rewardsFromFile`: ...
* `list tranMatWithZeros`: ...
* `list tranMatElementwise`: ...
* `list tranMatProbs`: ...
* `list tranMatColumns`: ...
* `string tranMatFromFile`: ...

## Specific MDP models

### Time-based maintenance
*Soon available.*

### Condition-based maintenance
*Soon available.*

# Solve

Derive an epsilon-optimal policy for the selected MDP model.

```python
mdl.solve(algorithm="mpi",
      tolerance=1e-3,
      update="standard",
      parIterLim=100,
      SORrelaxation=1.0,
      initPolicy=list(),
      initValueVector=list(),
      verbose=False,
      postProcessing=True,
      makeFinalCheck=True)
```

* `string algorithm`: ...
* `float tolerance`: ...
* `string update`: ...
* `int parIterLim`: ...
* `float SORrelaxation`: ...
* `list initPolicy`: ...
* `list initValueVector`: ...
* `bool verbose`: ...
* `bool postProcessing`: ...
* `bool makeFinalCheck`: ...

# Output

```python
mdl.getRuntime()
```
Inputs
* *None*.

Output
* `float runtime`: ...

```python
...
```
Inputs
* *None*.

Output
* `float runtime`: ...
