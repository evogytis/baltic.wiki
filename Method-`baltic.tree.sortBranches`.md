# `tree.sortBranches()` Method

## Description

The `sortBranches()` method in the BALTIC `tree` class is used to sort the descendants of each node in the tree. This method is particularly useful for organizing the tree structure, which can improve the aesthetics of tree visualizations and the consistency of certain tree-based analyses.

## Syntax

```python
def sortBranches(self, descending=True, sort_function=None, sortByHeight=True)
```

## Parameters

- `descending` (bool): If True, sorts in descending order. Default is True.
- `sort_function` (function or None): A custom sorting function. If None, sorts nodes by number of descendants and length. Default is None.
- `sortByHeight` (bool): If True, sorts nodes by height and groups nodes and leaves together. If False, retains leaves at original positions and only sorts nodes. Default is True.

## Functionality

1. If `sortByHeight` is True:
   - Iterates over all internal nodes in the tree.
   - Sorts the children of each node based on the provided or default sorting criteria.
2. If `sortByHeight` is False:
   - Retains the original positions of leaves.
   - Sorts only the internal nodes based on the sorting criteria.
3. After sorting, calls `drawTree()` to update the x and y positions of each branch.

## Default Sorting Criteria

If no `sort_function` is provided, the default sorting is based on:
1. Whether the child is a node (nodes come first)
2. The number of leaves descended from the child (in descending order if `descending` is True)
3. The length of the child branch

## Use Cases

1. Improving the aesthetics of tree visualizations by consistently ordering branches.
2. Preparing trees for comparisons where branch order matters.
3. Implementing custom sorting schemes for specific analytical purposes.
4. Grouping similar subtrees together for easier interpretation.

## Example

```python
# Basic usage with default settings
tree.sortBranches()

# Sorting in ascending order
tree.sortBranches(descending=False)

# Using a custom sorting function
def custom_sort(node):
    return (node.is_node(), node.height, len(node.traits))

tree.sortBranches(sort_function=custom_sort)

# Sorting only internal nodes, keeping leaves in original positions
tree.sortBranches(sortByHeight=False)
```

## Notes

- This method modifies the tree in-place. If you need to preserve the original order, make a copy of the tree before sorting.
- The `drawTree()` method is called at the end to ensure that the visual representation of the tree is updated to reflect the new order.
- Custom sort functions should return a tuple of values to be used for comparison. The sorting will be based on these values in the order they appear in the tuple.
- When `sortByHeight` is False, it allows for maintaining the order of tip labels while still organizing the internal structure of the tree.
- Sorting can significantly affect the appearance of the tree in visualizations, especially for large or complex trees.
- This method is often used in combination with various tree visualization techniques to produce more readable and interpretable tree diagrams.