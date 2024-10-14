# `tree.reduceTree()` Method

## Description

The `reduceTree()` method in the BALTIC `tree` class is used to create a new tree that includes only a specified set of tips and the necessary branches to connect them to the root. This method is useful for focusing on specific taxa or clades within a larger phylogeny.

## Syntax

```python
def reduceTree(self, keep, verbose=False)
```

## Parameters

- `keep` (list): A list of tip branches to retain in the reduced tree.
- `verbose` (bool): If True, prints verbose output during the process. Default is False.

## Return Value

- `tree`: A new tree object containing only the specified tips and the necessary branches to connect them to the root.

## Functionality

1. Verifies that the input list contains at least one tip and that all elements are leaf-like branches.
2. Creates a deep copy of the original tree.
3. Identifies all branches in the paths from the specified tips to the root.
4. Removes all branches that are not in these paths.
5. Updates the tree structure, including parent-child relationships and the list of tree objects.
6. Calls `fixHangingNodes()` to remove any remaining internal nodes without children.
7. Performs a final traversal and branch sorting on the reduced tree.

## Use Cases

1. Focusing analysis on a specific subset of taxa within a larger phylogeny.
2. Creating smaller, more manageable trees for visualization or specific analyses.
3. Extracting clades or groups of interest from a comprehensive tree.
4. Comparing relationships among a select group of taxa without the complexity of the full tree.

## Example

```python
# Assuming we have a tree with many tips
all_tips = tree.getExternal()

# Select a subset of tips to keep (e.g., every 5th tip)
tips_to_keep = all_tips[::5]

# Create a reduced tree
reduced_tree = tree.reduceTree(tips_to_keep, verbose=True)

# Compare the number of tips and internal nodes in the original and reduced trees
print(f"Original tree: {len(tree.getExternal())} tips, {len(tree.getInternal())} internal nodes")
print(f"Reduced tree: {len(reduced_tree.getExternal())} tips, {len(reduced_tree.getInternal())} internal nodes")

# Verify that all kept tips are in the reduced tree
kept_tip_names = set(tip.name for tip in tips_to_keep)
reduced_tip_names = set(tip.name for tip in reduced_tree.getExternal())
print(f"All kept tips in reduced tree: {kept_tip_names == reduced_tip_names}")
```

## Notes

- This method creates a new tree object, leaving the original tree unchanged.
- The reduced tree maintains the original branch lengths and relationships between the kept tips.
- Internal nodes that are not needed to connect the kept tips are removed, which can result in nodes with single children in the reduced tree.
- The `verbose` option can be useful for monitoring the reduction process, especially for large trees or when keeping a small subset of tips.
- After reduction, the tree structure is updated and sorted to ensure consistency.
- This method can significantly simplify complex phylogenies, but care should be taken to ensure that the reduced tree still represents the relationships of interest accurately.
- The reduced tree may have a different root than the original if the kept tips are all from one clade of the original tree.