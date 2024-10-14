# `tree.plotTree()` Method

## Description

The `plotTree()` method in the BALTIC `tree` class is used to visualize the phylogenetic tree on a given matplotlib axes. It offers various options for customizing the appearance of the tree plot.

## Syntax

```python
def plotTree(self, ax, connection_type=None, target=None, x_attr=None, y_attr=None, width=None, colour=None, **kwargs)
```

## Parameters

- `ax` (matplotlib.axes.Axes): The matplotlib axes to plot the tree on.
- `connection_type` (str or None): The type of connection between nodes. Options are 'baltic', 'direct', or 'elbow'. Default is 'baltic'.
- `target` (function or None): A function to select which branches to plot. Default selects all branches.
- `x_attr` (function or None): A function to determine the x-coordinate for the nodes. Default uses the branch's x attribute.
- `y_attr` (function or None): A function to determine the y-coordinate for the nodes. Default uses the branch's y attribute.
- `width` (int or function or None): The width of the lines. Default is 2.
- `colour` (str or function or None): The color of the lines. Default is 'k' (black).
- `**kwargs`: Additional keyword arguments to pass to the LineCollection.

## Return Value

- matplotlib.axes.Axes: The axes with the tree plot added.

## Functionality

1. The method iterates over all branches in the tree (or those selected by the `target` function).
2. For each branch, it determines the coordinates based on the `x_attr` and `y_attr` functions.
3. It creates line segments for each branch based on the `connection_type`:
   - 'baltic': Each node has a single vertical line to which descendant branches are connected.
   - 'direct': Descendants connect directly to their parents with diagonal lines.
   - 'elbow': Each branch connects to its parent via a right-angled line.
4. It applies colors and widths to the line segments.
5. Finally, it adds the line segments to the provided matplotlib axes.

## Connection Types

1. 'baltic': This style results in a tree where horizontal lines represent time and vertical lines connect parent nodes to their children.
2. 'direct': This style creates a more compact tree where branches directly connect parents to children.
3. 'elbow': This style is similar to 'baltic' but with right-angled connections instead of separate horizontal and vertical lines.

## Use Cases

1. Visualizing the overall structure of the phylogenetic tree
2. Highlighting specific lineages or clades
3. Comparing different trees side by side
4. Creating publication-ready tree figures

## Example

```python
import matplotlib.pyplot as plt

# Create a figure and axes
fig, ax = plt.subplots(figsize=(10, 6))

# Plot the tree with default settings
tree.plotTree(ax)

# Plot the tree with custom settings
tree.plotTree(ax, 
              connection_type='elbow', 
              target=lambda node: node.traits.get('some_trait') == 'value',
              width=lambda node: 1 if node.is_leaf() else 2,
              colour=lambda node: 'red' if node.is_leaf() else 'black')

plt.show()
```

## Notes

- The `plotTree()` method relies on the tree having been previously processed by the `drawTree()` method to set x and y coordinates for each node.
- Custom `x_attr` and `y_attr` functions can be used to create non-standard tree layouts.
- The `target` function is useful for plotting subtrees or specific lineages.
- Color and width can be set dynamically based on node attributes, allowing for complex visual representations of tree properties.