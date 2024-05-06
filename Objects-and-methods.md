MDPSolver runs on Python but contains a solver developed in C++. This makes the package ideal for large MDPs.

**The MDPSolver workflow:**

1. Create a model object.
2. Select your MDP model.
3. Derive an epsilon-optimal policy.
4. Get the results.

# Model object

Use `model()` to create a model object. This object is used for defining your MDP model and deriving its policy.

```python
mdl = mdpsolver.model()
```

# Selecting your MDP model

MDPSolver provides several ways to set up your MDP model. We currently provide the following:

* A custom model where users can import any reward structure and transition probability matrix.  
* A time-based maintenance problem (soon available).
* A condition-based maintenance problem (soon available).

## Custom MDP model

Select the custom MDP model with user-specified parameters.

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

* `float discount`: The discount. Should be less than 1 and larger than 0.
* `list rewards`: A 2D-list containing the reward (`float`) of a particular action in a particular state. The first index (rows) defines the states, and the second index (columns) defines the actions, e.g. `r = rewards[sidx][aidx]`. Note that states *do not* need to contain the same number of actions.
* `list rewardsElementwise`: Alternative reward format. A 2D-list where each row corresponds to a combination of a state and an action. The 2D-list always contains three columns. Column 1: State indices (`int`), Column 2: Action indices (`int`), Column 3: Rewards (`float`). For instance, `r = rewardsElementwise[i][2]`, where if all states contain the same number of actions `i = sidx*nActions + aidx`.
* `string rewardsFromFile`: Load the rewards from a comma-separated (`,`) file, e.g. rewardsFromFile = "rewards.csv". This can be useful for several reasons: (1) If you want to generate the reward structure in a different software, (2) if you want to store your reward structure for later use, and (3) if your MDP model is large.
* `list tranMatWithZeros`: ...
* `list tranMatElementwise`: ...
* `list tranMatProbs`: ...
* `list tranMatColumns`: ...
* `string tranMatFromFile`: ...

## Built-in models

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
