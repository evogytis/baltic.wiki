# `tree.add_node()` Method

## Description

The `add_node()` method in the BALTIC `tree` class is used to attach a new internal node to the current node in the tree. This method is fundamental in building the structure of the phylogenetic tree.

## Syntax

```python
def add_node(self, i)
```

## Parameters

- `i` (int): The index of the new node, representing its position along the tree string.

## Functionality

1. Creates a new `node` object.
2. Sets the index of the new node to the provided value `i`.
3. If this is the first node being added (i.e., the root doesn't exist yet):
   - Sets this node as the root of the tree.
   - Sets the root's length to 0.0.
4. Sets the parent of the new node to the current node (`self.cur_node`).
5. Adds the new node as a child of the current node.
6. Updates the current node to be this new node.
7. Appends the new node to the tree's `Objects` list.

## Use Cases

1. Building a tree structure from a Newick string or similar representation.
2. Manually constructing a tree by adding nodes and branches.
3. Modifying an existing tree by inserting new nodes.

## Example

```python
# Assuming we have a tree object
tree.add_node(1)  # Adds the first node (root) with index 1
tree.add_node(2)  # Adds a child node with index 2 to the previous node
tree.add_node(3)  # Adds another child node with index 3 to the previous node
```

## Notes

- This method assumes that nodes are being added in a logical order (e.g., as they would appear in a Newick string).
- The method includes an assertion to ensure that you're not attempting to add a child to a non-node object (e.g., a leaf). This helps prevent structural errors in the tree.
- After adding a node, it becomes the new current node, allowing for children to be added to this new node in subsequent operations.
- The index `i` is typically used to keep track of the node's position in the original tree representation (e.g., a Newick string) and serves as a unique identifier for the node.