# `tree.drawUnrooted()` Method

## Description

The `drawUnrooted()` method in the BALTIC `tree` class calculates x and y coordinates for each branch in the tree to create an unrooted, circular layout. This method is crucial for visualizing trees in a radial or star-like arrangement, which can be useful for certain types of phylogenetic analyses and presentations.

## Syntax

```python
def drawUnrooted(self, rotate=0.0, n=None, total=None)
```

## Parameters

- `rotate` (float): The initial rotation angle in radians. Default is 0.0.
- `n` (node or None): The current node being processed. If None, starts from the root. Default is None.
- `total` (int or None): The total number of tips or the sum of widths for clades. Default is None.

## Functionality

1. If starting from the root (n is None):
   - Calculates the total angle based on the number of tips or clade widths.
   - Initializes the `tau` (angle) attribute for all objects in the tree.
2. Recursively calculates the position of each node:
   - Determines the angle span for the current node based on its number of descendants.
   - Calculates x and y coordinates using trigonometric functions.
   - Recursively processes child nodes, adjusting their angles accordingly.

## Use Cases

1. Creating circular or radial tree visualizations.
2. Presenting trees where the root is not emphasized or known.
3. Visualizing trees with complex branching patterns that may be unclear in a traditional rooted layout.
4. Comparing evolutionary distances between taxa in a radial format.

## Example

```python
# Basic usage
tree.drawUnrooted()

# Rotating the tree by 45 degrees (π/4 radians)
import math
tree.drawUnrooted(rotate=math.pi/4)

# Drawing a subtree as unrooted
subtree_root = tree.getInternal()[10]  # Some internal node
tree.drawUnrooted(n=subtree_root)
```

## Notes

- This method modifies the tree in-place by adding `x` and `y` attributes to each tree object, as well as a `tau` attribute representing the angle.
- The resulting layout places the root (or starting node) at the center, with branches radiating outwards.
- The `rotate` parameter can be used to adjust the overall orientation of the tree, which can be useful for aesthetic purposes or to highlight certain relationships.
- This method is based on a recursive algorithm, which efficiently calculates positions for all nodes in the tree.
- After calling `drawUnrooted()`, the tree is ready for visualization using appropriate plotting methods designed for unrooted layouts.
- The unrooted layout can sometimes reveal relationships that are not as apparent in a rooted layout, especially for trees with many taxa.
- This method is particularly useful for trees where the true root is unknown or for visualizing networks rather than strictly bifurcating trees.