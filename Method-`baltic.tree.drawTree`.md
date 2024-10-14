# `tree.drawTree()` Method

## Description

The `drawTree()` method in the BALTIC `tree` class is responsible for assigning x and y coordinates to each branch in the tree. This is a crucial step in preparing the tree for visualization, as it determines the layout of the tree in a 2D space.

## Syntax

```python
def drawTree(self, order=None, width_function=None, pad_nodes=None, verbose=False)
```

## Parameters

- `order` (list or None): A list of tips recovered from a tree traversal to ensure they are plotted in the correct order along the vertical tree dimension. If None, performs a pre-order traversal. Default is None.
- `width_function` (function or None): A function to determine the width of each branch. If None, uses default widths (1 unit for leaf objects, width + 1 for clades). Default is None.
- `pad_nodes` (dict or None): A dictionary specifying nodes to be padded with extra space around their descendants (`node` class : float or int). Default is None.
- `verbose` (bool): If True, prints verbose output during drawing. Default is False.

## Functionality

1. If no `order` is provided, performs a pre-order traversal to get the order of tips.
2. Assigns y-coordinates to tips based on their order and width.
3. Assigns x-coordinates to all objects based on their height in the tree.
4. For internal nodes, calculates y-coordinates based on the average of their children's y-coordinates.
5. If `pad_nodes` is provided, adjusts y-coordinates to add padding around specified nodes.
6. Updates the tree's `ySpan` attribute based on the range of y-coordinates.

## Use Cases

1. Preparing the tree for plotting using visualization methods like `plotTree()`.
2. Customizing the layout of the tree by adjusting node spacing or order.
3. Implementing specialized tree layouts for specific analytical or visualization needs.
4. Facilitating the addition of annotations or decorations to the tree plot.

## Example

```python
# Basic usage
tree.drawTree()

# Using a custom width function
def custom_width(node):
    return 2 if node.is_leaf() else 3

tree.drawTree(width_function=custom_width)

# Adding padding around specific nodes
important_nodes = {node1: 0.5, node2: 1.0}  # Add 0.5 and 1.0 units of padding
tree.drawTree(pad_nodes=important_nodes)

# Using a custom order for tips
custom_order = tree.traverse_tree(include_condition=lambda n: n.is_leaf(), traverse_condition=lambda n: 'trait' in n.traits)
tree.drawTree(order=custom_order)
```

## Notes

- This method modifies the tree in-place by adding `x` and `y` attributes to each tree object.
- The x-coordinate typically represents time or evolutionary distance, while the y-coordinate is used for spacing branches vertically.
- The `width_function` can be used to adjust the vertical spacing between branches, which can be useful for emphasizing certain parts of the tree.
- The `pad_nodes` feature is useful for creating space around important nodes or clades, making them stand out in the visualization.
- After calling `drawTree()`, the tree is ready for visualization methods like `plotTree()`.
- The method ensures that the tree layout is consistent and free of overlaps, which is crucial for clear and accurate tree representations.
- For large trees, this method may be computationally intensive. The `verbose` option can be useful for monitoring progress in such cases.