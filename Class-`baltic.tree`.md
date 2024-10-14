# BALTIC `tree` Class

The `tree` class is the core component of BALTIC, representing an entire phylogenetic tree. This class provides methods for constructing, manipulating, analyzing, and visualizing phylogenetic trees.

## Class Overview

The `tree` class contains attributes that define the structure of the phylogenetic tree and numerous methods for tree manipulation and analysis.

## Key Attributes

- `cur_node`: The current node in the tree.
- `root`: The root of the tree.
- `Objects`: A flat list of all branches (nodes, leaves, reticulations) in the tree.
- `tipMap`: A mapping of tip numbers to names (used when importing trees in NEXUS format).
- `treeHeight`: The height of the tree (distance between the root and the most recent tip).
- `mostRecent`: The most recent node in the tree.
- `ySpan`: The vertical span of the tree for plotting.

## Methods

### Tree Construction and Manipulation

1. `add_reticulation(name)`: Adds a reticulate branch to the tree.
2. `add_node(i)`: Attaches a new node to the current node.
3. `add_leaf(i, name)`: Attaches a new leaf (tip) to the current node.
4. `subtree(starting_node, traverse_condition, stem)`: Generates a subtree from a tree traversal.
5. `singleType()`: Removes branches with a single child (multitype nodes) from the tree.
6. `setAbsoluteTime(date)`: Places all objects in absolute time.
7. `renameTips(d)`: Renames each tip using a provided dictionary.
8. `sortBranches(descending, sort_function, sortByHeight)`: Sorts descendants of each node.
9. `collapseSubtree(cl, givenName, verbose, widthFunction)`: Collapses an entire subtree into a clade object.
10. `uncollapseSubtree()`: Uncollapses all collapsed subtrees in the tree.
11. `collapseBranches(collapseIf, designated_nodes, verbose)`: Collapses branches that satisfy a given condition.
12. `fixHangingNodes()`: Removes internal nodes without any children.

### Tree Analysis

1. `treeStats()`: Provides information about the tree.
2. `traverse_tree(cur_node, include_condition, traverse_condition, collect, verbose)`: Traverses the tree and collects nodes based on conditions.
3. `allTMRCAs()`: Calculates the time to the most recent common ancestor for all pairs of tips.
4. `countLineages(t, attr, condition)`: Counts the number of lineages present at a specific time point.
5. `commonAncestor(descendants)`: Finds the most recent common ancestor of given descendants.

### Tree Conversion and Output

1. `toString(cur_node, traits, verbose, nexus, string_fragment, traverse_condition, rename, quotechar, json)`: Outputs the tree topology to a string.
2. `reduceTree(keep, verbose)`: Reduces the tree to include only specified tips and necessary branches.

### Tree Visualization

1. `drawTree(order, width_function, pad_nodes, verbose)`: Assigns x and y coordinates to each branch for plotting.
2. `drawUnrooted(rotate, n, total)`: Calculates coordinates for an unrooted tree arrangement.
3. `plotTree(ax, connection_type, target, x_attr, y_attr, width, colour, **kwargs)`: Plots the tree on a given matplotlib axes.
4. `plotCircularTree(ax, target, x_attr, y_attr, width, colour, circStart, circFrac, inwardSpace, normaliseHeight, precision, **kwargs)`: Plots the tree in a circular layout.
5. `addText(ax, target, x_attr, y_attr, text, zorder, **kwargs)`: Adds text annotations to the tree plot.
6. `addTextUnrooted(ax, target, x_attr, y_attr, text, zorder, **kwargs)`: Adds text annotations to an unrooted tree plot.
7. `addTextCircular(ax, target, text, x_attr, y_attr, circStart, circFrac, inwardSpace, normaliseHeight, zorder, **kwargs)`: Adds text annotations to a circular tree plot.
8. `plotPoints(ax, x_attr, y_attr, target, size, colour, zorder, outline, outline_size, outline_colour, **kwargs)`: Plots points on the tree plot.
9. `plotCircularPoints(ax, x_attr, y_attr, target, size, colour, circStart, circFrac, inwardSpace, normaliseHeight, zorder, outline, outline_size, outline_colour, **kwargs)`: Plots points on a circular tree plot.

### Utility Methods

1. `getExternal(secondFilter)`: Gets all leaf-like branches.
2. `getInternal(secondFilter)`: Gets all branches belonging to the `node` class.
3. `getBranches(attrs, warn)`: Gets branches that satisfy a specified condition.
4. `getParameter(statistic, use_trait, which)`: Returns a list of either branch trait or attribute states across branches.

## Usage

The `tree` class is the main interface for working with phylogenetic trees in BALTIC. Users typically create a `tree` object, populate it with data (either by parsing a tree file or constructing the tree programmatically), and then use its methods for analysis and visualization.

Example of basic usage:

```python
# Create a new tree
my_tree = tree()

# Populate the tree (e.g., by parsing a Newick string)
# ... (tree construction code)

# Perform some analysis
my_tree.treeStats()

# Visualize the tree
import matplotlib.pyplot as plt
fig, ax = plt.subplots(figsize=(10, 6))
my_tree.plotTree(ax)
plt.show()
```

For more detailed information on each method and its parameters, refer to the method docstrings in the source code.