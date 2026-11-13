The following shows how to get quickly started with `mdpsolver`.

# A small example

The following is an example of a simple MDP containing **three states** and **two actions in each state**. Note however that MDPSolver does not require all states to contain the same number of actions.

```python
#Import packages
import numpy as np
import mdpsolver

#Rewards (3 states x 2 actions), one row per state and action: [state,action,reward]
#e.g. choosing second action in first state gives reward=-1
rewardsElementwise = np.array([[0,0,5],
                               [0,1,-1],
                               [1,0,1],
                               [1,1,-2],
                               [2,0,50],
                               [2,1,0]])

#Transition probabilities (3 from_states x 2 actions x 3 to_states),
#e.g. choosing first action in third state gives a probability of 0.6 of staying in the third state.
#Note that we also provide support for sparse matrices.
tranMatWithZeros = np.array([[[0.9,0.1,0.0],[0.1,0.9,0.0]],
                             [[0.4,0.5,0.1],[0.3,0.5,0.2]],
                             [[0.2,0.2,0.6],[0.5,0.5,0.0]]])
```

The rewards can also be given as a matrix (states x actions), e.g. `rewards = np.array([[5,-1],[1,-2],[50,0]])`, and every format also accepts Python lists. In the elementwise format, and as lists, states may have different numbers of actions.

Now, create the model object and insert the problem parameters.

```python
#Create model object
mdl = mdpsolver.model()

#Insert the problem parameters
mdl.mdp(discount=0.8,
        rewardsElementwise=rewardsElementwise,
        tranMatWithZeros=tranMatWithZeros)
```

We can now optimize the policy. MDPSolver uses *modified policy iteration* as the default optimization algorithm. The optimization algorithm can, however, be easily changed to *policy iteration* or *value iteration*.

```python
mdl.solve()
```

The optimized policy can be returned in a variety of ways. Here, we return the policy as a NumPy array and print it directly in the terminal.

```python
print(mdl.getPolicy())
#[1 1 0]
```

# Sparse transition matrix

`mdpsolver` has three alternative formats for large and sparse transition probability matrices. A model object holds one model, so each example below creates its own.

Recall the complete matrix from the example above.

```python
tranMatWithZeros = np.array([[[0.9,0.1,0.0],[0.1,0.9,0.0]],
                             [[0.4,0.5,0.1],[0.3,0.5,0.2]],
                             [[0.2,0.2,0.6],[0.5,0.5,0.0]]])
```

**(1) Elementwise representation**

```python
#[from_state,action,to_state,probability]
tranMatElementwise = np.array([[0,0,0,0.9],
                               [0,0,1,0.1],
                               [0,1,0,0.1],
                               [0,1,1,0.9],
                               [1,0,0,0.4],
                               [1,0,1,0.5],
                               [1,0,2,0.1],
                               [1,1,0,0.3],
                               [1,1,1,0.5],
                               [1,1,2,0.2],
                               [2,0,0,0.2],
                               [2,0,1,0.2],
                               [2,0,2,0.6],
                               [2,1,0,0.5],
                               [2,1,1,0.5]])

mdl = mdpsolver.model()
mdl.mdp(discount=0.8,
        rewardsElementwise=rewardsElementwise,
        tranMatElementwise=tranMatElementwise)
```

**(2) Probabilities and column indices in separate arrays**

```python
#As arrays, every state-action pair needs the same number of entries,
#so pairs with fewer are padded with the probability 0 (and the column 0)
tranMatProbs = np.array([[[0.9,0.1,0.0],[0.1,0.9,0.0]],
                         [[0.4,0.5,0.1],[0.3,0.5,0.2]],
                         [[0.2,0.2,0.6],[0.5,0.5,0.0]]])

tranMatColumns = np.array([[[0,1,0],[0,1,0]],
                           [[0,1,2],[0,1,2]],
                           [[0,1,2],[0,1,0]]])

mdl = mdpsolver.model()
mdl.mdp(discount=0.8,
        rewardsElementwise=rewardsElementwise,
        tranMatProbs=tranMatProbs,
        tranMatColumns=tranMatColumns)
```

As lists, the pairs may have different numbers of entries, without padding:

```python
tranMatProbs = [[[0.9,0.1],[0.1,0.9]],
                [[0.4,0.5,0.1],[0.3,0.5,0.2]],
                [[0.2,0.2,0.6],[0.5,0.5]]]

tranMatColumns = [[[0,1],[0,1]],
                  [[0,1,2],[0,1,2]],
                  [[0,1,2],[0,1]]]
```

**(3) Load the elementwise representation from a file**

The rows can be loaded from a NumPy `.npy` file (see *Loading models from NPY files*), or from a comma-separated file:

**transitions.csv**
```
stateFrom,action,stateTo,probability
0,0,0,0.9
0,0,1,0.1
0,1,0,0.1
0,1,1,0.9
1,0,0,0.4
1,0,1,0.5
1,0,2,0.1
1,1,0,0.3
1,1,1,0.5
1,1,2,0.2
2,0,0,0.2
2,0,1,0.2
2,0,2,0.6
2,1,0,0.5
2,1,1,0.5
```

```python
mdl = mdpsolver.model()
mdl.mdp(discount=0.8,
        rewardsElementwise=rewardsElementwise,
        tranMatFromFile="transitions.csv")
```