# `tree.getParameter()` Method

## Description

The `getParameter()` method in the BALTIC `tree` class retrieves a specific parameter or trait value across all branches or a subset of branches in the tree. This method is particularly useful for collecting data for statistical analysis or visualization of branch-specific properties.

## Syntax

```python
def getParameter(self, statistic, use_trait=False, which=None)
```

## Parameters

- `statistic` (str): The name of the attribute or trait to retrieve.
- `use_trait` (bool): If True, retrieves the value from the branch's traits dictionary. If False, retrieves it as a direct attribute of the branch. Default is False.
- `which` (function or None): A function that determines which branches to include. Default is None, which includes all branches in the tree.

## Return Value

- list: A list of values for the specified attribute or trait across the selected branches.

## Functionality

1. If `which` is provided, filters the tree's branches based on this function.
2. For each selected branch:
   - If `use_trait` is False, retrieves the value of the attribute named by `statistic`.
   - If `use_trait` is True, retrieves the value from the branch's `traits` dictionary using `statistic` as the key.
3. Collects all retrieved values into a list.
4. Returns the list of values.

## Use Cases

1. Collecting branch lengths across the tree for distribution analysis.
2. Retrieving specific trait values (e.g., mutation rates, geographic locations) for all tips.
3. Gathering support values (e.g., bootstrap values, posterior probabilities) for internal nodes.
4. Extracting custom annotations added during tree construction or analysis.

## Example

```python
# Get all branch lengths
branch_lengths = tree.getParameter('length')
print(f"Average branch length: {sum(branch_lengths) / len(branch_lengths)}")

# Get posterior probabilities for internal nodes
posteriors = tree.getParameter('posterior', use_trait=True, which=lambda x: x.is_node())
print(f"Number of internal nodes with posterior > 0.95: {sum(1 for p in posteriors if p > 0.95)}")

# Get a custom trait for all tips
tip_locations = tree.getParameter('location', use_trait=True, which=lambda x: x.is_leaf())
print(f"Unique locations: {set(tip_locations)}")

# Get absolute times for branches in a specific time range
recent_times = tree.getParameter('absoluteTime', which=lambda x: 2000 <= x.absoluteTime <= 2020)
print(f"Number of branches between 2000 and 2020: {len(recent_times)}")

# Calculate the tree height (maximum root-to-tip distance)
heights = tree.getParameter('height', which=lambda x: x.is_leaf())
tree_height = max(heights)
print(f"Tree height: {tree_height}")
```

## Notes

- If `use_trait` is False, the method looks for an attribute of the branch object. If True, it looks in the `traits` dictionary of the branch.
- Branches that do not have the specified attribute or trait are skipped silently.
- The `which` function, if provided, should take a single argument (a branch object) and return a boolean value.
- This method is particularly useful for trees with additional annotations or when analyzing specific properties across the phylogeny.
- For large trees or when using complex `which` functions, consider the performance implications, especially if called frequently.
- The order of values in the returned list corresponds to the order of branches in the tree's `Objects` list that meet the criteria.
- This method does not modify the tree structure; it only retrieves information.