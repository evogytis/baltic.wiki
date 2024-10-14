# `tree.subtree()` Method

## Description

The `subtree()` method in the BALTIC `tree` class is used to generate a new tree object representing a subtree of the original tree. This subtree starts from a specified node and includes all its descendants that meet certain criteria.

## Syntax

```python
def subtree(self, starting_node=None, traverse_condition=None, stem=True)
```

## Parameters

- `starting_node` (node or None): The node from which to start the subtree. If None, starts from the root of the original tree.
- `traverse_condition` (function or None): A function that determines whether a child branch should be included in the traversal. If None, all branches are included.
- `stem` (bool): If True, includes the branch leading to the `starting_node` in the subtree. Default is True.

## Return Value

- `tree` or None: A new BALTIC tree instance representing the subtree. Returns None if the subtree is empty or contains no leaves.

## Functionality

1. Determines the starting point for the subtree (either the provided `starting_node` or the root).
2. Traverses the tree from the starting point, collecting branches that meet the `traverse_condition`.
3. If `stem` is True, includes the parent branch of the `starting_node` and prunes unwanted sibling subtrees.
4. Creates a new `tree` object and populates it with the collected branches.
5. Adjusts the structure of the new tree, fixing any hanging nodes resulting from the traversal condition.
6. Copies over relevant tip mappings from the original tree.

## Use Cases

1. Extracting a clade or monophyletic group from a larger tree for focused analysis.
2. Creating a subtree based on specific traits or characteristics of nodes.
3. Simplifying a complex tree by focusing on a particular section.
4. Comparing different parts of a large phylogeny.

## Example

```python
# Assuming we have a tree object and a node of interest
subtree = tree.subtree(starting_node=node_of_interest)

# Create a subtree with only nodes in a certain trait state
subtree = tree.subtree(
    starting_node=some_node,
    traverse_condition=lambda node: node.traits['some_trait'] == 'desired_state'
)

# Create a subtree without the stem branch
subtree = tree.subtree(starting_node=some_node, stem=False)
```

## Notes

- The `traverse_condition` can be used to create complex subtrees based on any node attribute or trait.
- If the resulting subtree doesn't contain any leaves (terminal nodes), the method returns None.
- The `stem` parameter allows flexibility in whether to include the branch leading to the subtree or start strictly at the specified node.
- Custom traversal conditions can result in trees with nodes having only one child. If this is undesired, you may need to call `singleType()` on the resulting subtree.
- The method deep copies the relevant parts of the tree, so modifications to the subtree won't affect the original tree.