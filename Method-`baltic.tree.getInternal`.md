# `tree.getInternal()` Method

## Description

The `getInternal()` method in the BALTIC `tree` class retrieves all internal nodes (branches belonging to the `node` class) from the tree. This method can also apply an additional filter to further refine the selection of internal nodes.

## Syntax

```python
def getInternal(self, secondFilter=None)
```

## Parameters

- `secondFilter` (function or None): An optional function to further filter the internal nodes based on an additional property. Default is None.

## Return Value

- list: A list of internal nodes that optionally satisfy the secondFilter condition.

## Functionality

1. Filters the tree's `Objects` list to include only instances of the `node` class.
2. If a `secondFilter` function is provided, applies this additional filter to the internal nodes.
3. Returns the list of nodes that pass all filtering criteria.

## Use Cases

1. Accessing all internal nodes for tree structure analysis.
2. Collecting a subset of internal nodes that meet specific criteria (using the `secondFilter`).
3. Performing operations that require manipulation of internal tree structure.
4. Analyzing properties of internal nodes, such as support values or traits.

## Example

```python
# Get all internal nodes
all_internals = tree.getInternal()
print(f"Total number of internal nodes: {len(all_internals)}")

# Get internal nodes with high support
high_support_nodes = tree.getInternal(secondFilter=lambda x: x.traits.get('posterior', 0) > 0.95)
print(f"Number of high support nodes: {len(high_support_nodes)}")

# Get internal nodes at a certain depth
mid_depth_nodes = tree.getInternal(secondFilter=lambda x: 0.4 <= x.height/tree.treeHeight <= 0.6)
print(f"Number of nodes at mid-depth: {len(mid_depth_nodes)}")

# Print heights of all internal nodes
node_heights = [node.height for node in tree.getInternal()]
print("Node heights:", node_heights)
```

## Notes

- This method only returns objects of the `node` class, excluding leaf-like objects (`leaf`, `clade`, `reticulation`).
- The `secondFilter` function, if provided, should take a single argument (the node object) and return a boolean value.
- This method is often used in conjunction with other tree analysis and manipulation methods, particularly when you need to perform operations on the internal structure of the tree.
- For large trees, consider the performance implications if using complex `secondFilter` functions, especially if called frequently.
- The order of the returned list is not guaranteed to be in any particular sequence (e.g., it's not necessarily in traversal order).
- This method does not modify the tree structure; it only retrieves information.
- When working with the returned nodes, be cautious about modifying their properties, as this can affect the overall tree structure.