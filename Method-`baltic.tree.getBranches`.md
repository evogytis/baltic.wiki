# `tree.getBranches()` Method

## Description

The `getBranches()` method in the BALTIC `tree` class retrieves branches from the tree that satisfy a specified condition. This method offers a flexible way to select branches based on any criteria that can be expressed as a Python function.

## Syntax

```python
def getBranches(self, attrs=lambda x: True, warn=True)
```

## Parameters

- `attrs` (function): A function that determines whether a branch should be included. Default is a function that always returns True, selecting all branches.
- `warn` (bool): If True, raises an exception if no branches satisfying the condition are found. Default is True.

## Return Value

- list or object: A list of branches that satisfy the condition. If only one branch satisfies the condition, returns that branch object directly. Returns an empty list if no branches are found and `warn` is False.

## Functionality

1. Applies the `attrs` function to filter the tree's `Objects` list.
2. If no branches are found and `warn` is True, raises an exception.
3. If exactly one branch is found, returns that branch object.
4. Otherwise, returns a list of all branches that satisfy the condition.

## Use Cases

1. Retrieving branches with specific properties or trait values.
2. Finding branches that meet complex criteria involving multiple attributes.
3. Isolating specific parts of the tree for focused analysis.
4. Collecting branches for custom calculations or manipulations.

## Example

```python
# Get all branches (equivalent to not using any filter)
all_branches = tree.getBranches()
print(f"Total number of branches: {len(all_branches)}")

# Get branches with a specific trait
trait_branches = tree.getBranches(attrs=lambda x: 'location' in x.traits)
print(f"Branches with 'location' trait: {len(trait_branches)}")

# Get branches within a specific time range
time_range_branches = tree.getBranches(attrs=lambda x: 2000 <= x.absoluteTime <= 2010)
print(f"Branches between 2000 and 2010: {len(time_range_branches)}")

# Get a specific branch by its index
specific_branch = tree.getBranches(attrs=lambda x: x.index == 'node_42', warn=False)
if specific_branch:
    print(f"Found branch with index 'node_42': {specific_branch}")
else:
    print("Branch with index 'node_42' not found")

# Complex query: internal nodes with high support and at least 3 children
complex_query = tree.getBranches(attrs=lambda x: x.is_node() and 
                                                 x.traits.get('posterior', 0) > 0.95 and 
                                                 len(x.children) >= 3)
print(f"Branches satisfying complex query: {len(complex_query)}")
```

## Notes

- The `attrs` function should take a single argument (a branch object) and return a boolean value.
- This method is very flexible and can be used to implement complex queries on the tree structure.
- If `warn` is True and no branches are found, it raises an exception, which can be useful for detecting unexpected results in scripts.
- When only one branch is expected to be returned, the method conveniently returns the branch object directly instead of a list.
- For large trees or complex `attrs` functions, consider the performance implications, especially if called frequently.
- This method does not modify the tree structure; it only retrieves information.
- The order of branches in the returned list (when multiple branches are returned) is not guaranteed to be in any particular sequence.