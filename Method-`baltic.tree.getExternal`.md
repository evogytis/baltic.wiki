# `tree.getExternal()` Method

## Description

The `getExternal()` method in the BALTIC `tree` class retrieves all leaf-like branches from the tree. This includes objects of classes `leaf`, `clade`, and `reticulation`. The method can also apply an additional filter to further refine the selection of external nodes.

## Syntax

```python
def getExternal(self, secondFilter=None)
```

## Parameters

- `secondFilter` (function or None): An optional function to further filter the leaf branches based on an additional property. Default is None.

## Return Value

- list: A list of leaf-like branches that optionally satisfy the secondFilter condition.

## Functionality

1. Filters the tree's `Objects` list to include only leaf-like branches (instances of `leaf`, `clade`, or `reticulation` classes).
2. If a `secondFilter` function is provided, applies this additional filter to the leaf-like branches.
3. Returns the list of branches that pass all filtering criteria.

## Use Cases

1. Retrieving all tip nodes of the tree for analysis or visualization.
2. Collecting a subset of tips that meet specific criteria (using the `secondFilter`).
3. Enumerating all terminal taxa in the phylogeny.
4. Preparing data for tip-based analyses or annotations.

## Example

```python
# Get all external nodes
all_tips = tree.getExternal()
print(f"Total number of tips: {len(all_tips)}")

# Get tips from a specific time period
recent_tips = tree.getExternal(secondFilter=lambda x: x.absoluteTime >= 2000)
print(f"Number of tips since year 2000: {len(recent_tips)}")

# Get tips with a specific trait
trait_tips = tree.getExternal(secondFilter=lambda x: 'some_trait' in x.traits)
print(f"Number of tips with 'some_trait': {len(trait_tips)}")

# Print names of all tips
tip_names = [tip.name for tip in tree.getExternal()]
print("Tip names:", tip_names)
```

## Notes

- This method considers `clade` and `reticulation` objects as leaf-like, in addition to `leaf` objects. This is useful for trees that have undergone operations like subtree collapsing.
- The `secondFilter` function, if provided, should take a single argument (the leaf-like object) and return a boolean value.
- This method is often used in conjunction with other tree analysis methods, such as when you need to perform operations on all tips of the tree.
- For large trees, consider the performance implications if using complex `secondFilter` functions, especially if called frequently.
- The order of the returned list is not guaranteed to be in any particular sequence (e.g., it's not necessarily in traversal order).
- This method does not modify the tree structure; it only retrieves information.