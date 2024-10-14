# `untangle()` Function

## Description

The `untangle()` function in BALTIC is used to minimize y-axis discrepancies between tips of trees in a list. This function is particularly useful for improving the visual consistency of multiple related trees, such as those representing different genomic regions or time points.

## Syntax

```python
def untangle(trees, cost_function=None, iterations=None, verbose=False)
```

## Parameters

- `trees` (list): A list of tree objects to untangle.
- `cost_function` (function or None): A function to calculate the cost of y-axis discrepancies between tips. Default is None, which uses the squared difference between y-axis positions.
- `iterations` (int or None): The number of iterations to perform. Default is None, which sets the iterations to 3.
- `verbose` (bool): If True, prints verbose output during the process. Default is False.

## Return Value

- list: The list of untangled tree objects.

## Functionality

1. Initializes default values for `iterations` and `cost_function` if not provided.
2. Collects the y-positions of all tips in every tree.
3. For each iteration:
   - Compares adjacent pairs of trees.
   - For each internal node in the second tree of the pair:
     - Calculates the cost of different permutations of its children.
     - Reorders the children to minimize the cost.
   - Updates the y-positions of tips in the second tree.
4. Returns the list of trees with optimized layouts.

## Use Cases

1. Improving the visual consistency of multiple trees representing different genomic regions.
2. Preparing sets of trees for comparative visualization.
3. Optimizing the layout of trees in phylogenomic studies.
4. Enhancing the readability of tree ensembles in publications or presentations.

## Example

```python
import baltic as bt

# Assume we have a list of tree objects: tree_list

# Basic usage
untangled_trees = bt.untangle(tree_list)

# With custom settings
def custom_cost(pair):
    return abs(pair[0] - pair[1])

untangled_trees = bt.untangle(tree_list, 
                              cost_function=custom_cost, 
                              iterations=5, 
                              verbose=True)

# Visualize the untangled trees
import matplotlib.pyplot as plt

fig, axes = plt.subplots(1, len(untangled_trees), figsize=(5*len(untangled_trees), 10))
for i, tree in enumerate(untangled_trees):
    tree.plotTree(axes[i])
    axes[i].set_title(f"Tree {i+1}")

plt.tight_layout()
plt.show()
```

## Notes

- This function modifies the tree objects in-place.
- The order of trees in the input list matters, as only adjacent pairs are compared and optimized.
- The trees do not need to have the same number of tips, but tip names should match across trees.
- For large trees or many iterations, this function can be computationally intensive.
- The default cost function uses the squared difference between y-axis positions. Custom cost functions can be provided for different optimization criteria.
- If a node has 10 or more children, a `RuntimeWarning` is raised due to the potentially long computation time for permutations.
- This function is particularly useful when preparing multiple trees for side-by-side comparison or visualization.