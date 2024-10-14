# `tree.uncollapseSubtree()` Method

## Description

The `uncollapseSubtree()` method in the BALTIC `tree` class is used to restore all previously collapsed subtrees back to their original structure. This method reverses the effect of `collapseSubtree()`, expanding all clade objects back into their constituent nodes and leaves.

## Syntax

```python
def uncollapseSubtree(self)
```

## Parameters

This method doesn't take any parameters.

## Functionality

1. Iterates through all objects in the tree, identifying those of class `clade`.
2. For each identified clade:
   - Retrieves the parent of the clade.
   - Accesses the stored subtree structure from the clade object.
   - Removes the clade from the parent's children and replaces it with the root of the stored subtree.
   - Adds all nodes and leaves from the stored subtree back to the tree's `Objects` list.
   - Removes the clade object from the tree's `Objects` list.
   - If a `tipMap` exists, removes the clade's entry from it.
3. Repeats this process until no more clade objects remain in the tree.
4. Calls `traverse_tree()` to update the tree structure.

## Use Cases

1. Restoring a tree to its full detail after analysis or visualization of a simplified version.
2. Switching between different levels of tree resolution for comparative studies.
3. Verifying results by comparing analyses on collapsed and uncollapsed versions of the tree.
4. Preparing the tree for analyses that require full tree resolution after working with a simplified version.

## Example

```python
# Assuming we have a tree with some collapsed subtrees

# First, let's check if we have any collapsed subtrees
collapsed_clades = [obj for obj in tree.Objects if isinstance(obj, clade)]
print(f"Number of collapsed subtrees: {len(collapsed_clades)}")

# Now, let's uncollapse all subtrees
tree.uncollapseSubtree()

# Verify that all subtrees have been uncollapsed
collapsed_clades_after = [obj for obj in tree.Objects if isinstance(obj, clade)]
print(f"Number of collapsed subtrees after uncollapsing: {len(collapsed_clades_after)}")

# The tree is now fully expanded
```

## Notes

- This method modifies the tree in-place, restoring it to its state before any `collapseSubtree()` operations were performed.
- It's important to note that this method uncollapses all collapsed subtrees in the tree. There's no option to selectively uncollapse specific subtrees.
- After uncollapsing, the tree structure is updated by calling `traverse_tree()`, ensuring that all relationships and attributes are correctly set.
- If you've performed analyses or visualizations on the collapsed tree, you may need to redo these on the uncollapsed version for a full comparison.
- The method assumes that the collapsed clades have correctly stored their original subtree structure. If this information has been altered, the uncollapsing process may not restore the tree to its exact original state.
- If the tree contained collapsed subtrees when it was saved or exported, uncollapsing will restore the full structure, potentially increasing the tree's complexity and memory usage.