# BALTIC `node` Class

The `node` class is a fundamental component of BALTIC, representing a node in a phylogenetic tree. This class provides the structure and methods necessary for building and manipulating tree structures.

## Class Overview

```python
class node:
    def __init__(self):
        # ... (initialization of attributes)

    def is_leaflike(self):
        return False

    def is_leaf(self):
        return False

    def is_node(self):
        return True
```

## Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `branchType` | str | The type of branch. Default is 'node'. |
| `length` | float | The length of the branch. Assigned in `make_tree()`. |
| `height` | float | The height of the branch. Assigned in `traverse_tree()`. |
| `absoluteTime` | float or None | The branch endpoint in absolute time. Assigned in `setAbsoluteTime()`. |
| `parent` | node | The parent node. Assigned in `make_tree()`. |
| `children` | list | A list of descendant branches of this node. Assigned in `make_tree()`. |
| `traits` | dict | Dictionary containing annotations from the tree string. Assigned in `make_tree()`. |
| `index` | int | The index of the character designating this object in the tree string. A unique identifier. |
| `childHeight` | float or None | The height of the youngest (last) descendant tip of this node. Assigned in `traverse_tree()`. |
| `x` | float or None | The x-coordinate for plotting. Default is None. |
| `y` | float or None | The y-coordinate for plotting. Default is None. |
| `leaves` | set | A set of tips that are descended from this node. Assigned in `traverse_tree()`. |

## Methods

### `is_leaflike()`

```python
def is_leaflike(self):
    return False
```

Indicates whether the node is leaf-like. Always returns `False` for `node` objects.

### `is_leaf()`

```python
def is_leaf(self):
    return False
```

Indicates whether the node is a leaf. Always returns `False` for `node` objects.

### `is_node()`

```python
def is_node(self):
    return True
```

Indicates whether the object is a node. Always returns `True` for `node` objects.

## Usage

The `node` class is typically used internally by BALTIC to construct and manipulate phylogenetic trees. Users generally don't need to create `node` objects directly, but understanding their structure can be helpful when working with BALTIC's tree manipulation and analysis functions.

Example of accessing node attributes after tree construction:

```python
# Assuming 'tree' is a BALTIC tree object
for node in tree.Objects:
    if node.is_node():
        print(f"Node {node.index}:")
        print(f"  Branch length: {node.length}")
        print(f"  Number of children: {len(node.children)}")
        print(f"  Traits: {node.traits}")
```

## Notes

- The `node` class is part of BALTIC's internal tree representation and is used in conjunction with other classes like `leaf` to form complete phylogenetic structures.
- Many attributes are populated by other BALTIC functions during tree construction and analysis, rather than being set manually.
- The `traits` dictionary can contain various annotations depending on the input tree format and additional data provided.

For more information on how `node` objects are used in tree construction and manipulation, refer to the BALTIC documentation on tree building and traversal functions.

Page written with the assistance of claude.ai 3.5 "Sonnet".