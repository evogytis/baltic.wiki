# `tree.collapseBranches()` Method

## Description

The `collapseBranches()` method in the BALTIC `tree` class is used to collapse branches in the tree based on a specified condition or a list of designated nodes. This method is particularly useful for simplifying tree structures, removing poorly supported branches, or focusing on specific parts of the phylogeny.

## Syntax

```python
def collapseBranches(self, collapseIf=lambda x: x.traits['posterior'] <= 0.5, designated_nodes=[], verbose=False)
```

## Parameters

- `collapseIf` (function): A function that determines whether a branch should be collapsed. Default is a function that returns True if the posterior probability is <= 0.5.
- `designated_nodes` (list): A list of nodes to be collapsed. If empty, the `collapseIf` function is used to determine nodes to collapse. Default is an empty list.
- `verbose` (bool): If True, prints verbose output during the process. Default is False.

## Return Value

- `tree`: A deep copied version of the tree with the specified branches collapsed.

## Functionality

1. Creates a deep copy of the original tree to work on.
2. Identifies nodes to be collapsed based on either the `collapseIf` function or the `designated_nodes` list.
3. Iteratively collapses identified nodes:
   - Removes the node from the tree structure.
   - Attaches the node's children to its parent.
   - Adjusts branch lengths of affected branches.
4. Continues this process until no more nodes meet the collapse criteria.
5. Sorts the branches of the resulting tree.

## Use Cases

1. Simplifying trees by collapsing poorly supported branches (e.g., based on posterior probability or bootstrap values).
2. Focusing on well-supported clades by collapsing less reliable parts of the tree.
3. Customizing tree structure based on specific research questions or hypotheses.
4. Preparing trees for presentation by reducing complexity in less relevant areas.

## Example

```python
# Collapse branches with posterior probability <= 0.7
collapsed_tree = tree.collapseBranches(collapseIf=lambda x: x.traits.get('posterior', 1) <= 0.7)

# Collapse specific nodes
nodes_to_collapse = [tree.getInternal()[i] for i in [2, 5, 8]]  # Example indices
collapsed_tree = tree.collapseBranches(designated_nodes=nodes_to_collapse)

# Collapse branches based on a custom criterion
def custom_collapse(node):
    return node.length < 0.01 and len(node.children) < 3

collapsed_tree = tree.collapseBranches(collapseIf=custom_collapse, verbose=True)

# Check the number of internal nodes before and after collapsing
original_internal_count = len(tree.getInternal())
collapsed_internal_count = len(collapsed_tree.getInternal())
print(f"Internal nodes before: {original_internal_count}, after: {collapsed_internal_count}")
```

## Notes

- This method returns a new tree object, leaving the original tree unchanged.
- The `collapseIf` function provides great flexibility in defining collapse criteria. It can use any attribute or trait of the nodes.
- When using `designated_nodes`, ensure that all provided nodes are actually part of the tree and are internal nodes (not leaves).
- Collapsing branches can significantly alter the tree structure. Be cautious when interpreting the resulting tree, especially for downstream analyses.
- The method includes safeguards to prevent collapsing the entire tree or the root node.
- After collapsing, branch lengths are adjusted to maintain the overall tree structure as much as possible.
- The `verbose` option can be useful for monitoring the collapsing process, especially for large trees or complex collapse criteria.