## Quick Links
* [Home](https://github.com/evogytis/baltic/wiki)
* [Explore the code](https://github.com/evogytis/baltic/)
* [BALTIC gallery](https://phylo-baltic.github.io/baltic-gallery/)
* [Basic code examples (Austechia)](https://github.com/evogytis/baltic/blob/master/docs/notebooks/austechia.ipynb)

## Documentation
* Core `baltic` classes:
  * [Class `tree`](https://github.com/evogytis/baltic/wiki/Class-%60baltic.tree%60)
    * Tree Construction and Manipulation methods
      * [`add_reticulation(name)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.add_reticulation%60)
      * [`add_node(i)`](#)
      * [`add_leaf(i, name)`](#)
      * [`subtree(starting_node, traverse_condition, stem)`](#)
      * [`singleType()`](#)
      * [`setAbsoluteTime(date)`](#)
      * [`renameTips(d)`](#)
      * [`sortBranches(descending, sort_function, sortByHeight)`](#)
      * [`collapseSubtree(cl, givenName, verbose, widthFunction)`](#)
      * [`uncollapseSubtree()`](#)
      * [`collapseBranches(collapseIf, designated_nodes, verbose)`](#)
      * [`fixHangingNodes()`](#)

Tree Analysis

    treeStats(): Provides information about the tree.
    traverse_tree(cur_node, include_condition, traverse_condition, collect, verbose): Traverses the tree and collects nodes based on conditions.
    allTMRCAs(): Calculates the time to the most recent common ancestor for all pairs of tips.
    countLineages(t, attr, condition): Counts the number of lineages present at a specific time point.
    commonAncestor(descendants): Finds the most recent common ancestor of given descendants.

Tree Conversion and Output

    toString(cur_node, traits, verbose, nexus, string_fragment, traverse_condition, rename, quotechar, json): Outputs the tree topology to a string.
    reduceTree(keep, verbose): Reduces the tree to include only specified tips and necessary branches.

Tree Visualization

    drawTree(order, width_function, pad_nodes, verbose): Assigns x and y coordinates to each branch for plotting.
    drawUnrooted(rotate, n, total): Calculates coordinates for an unrooted tree arrangement.
    plotTree(ax, connection_type, target, x_attr, y_attr, width, colour, **kwargs): Plots the tree on a given matplotlib axes.
    plotCircularTree(ax, target, x_attr, y_attr, width, colour, circStart, circFrac, inwardSpace, normaliseHeight, precision, **kwargs): Plots the tree in a circular layout.
    addText(ax, target, x_attr, y_attr, text, zorder, **kwargs): Adds text annotations to the tree plot.
    addTextUnrooted(ax, target, x_attr, y_attr, text, zorder, **kwargs): Adds text annotations to an unrooted tree plot.
    addTextCircular(ax, target, text, x_attr, y_attr, circStart, circFrac, inwardSpace, normaliseHeight, zorder, **kwargs): Adds text annotations to a circular tree plot.
    plotPoints(ax, x_attr, y_attr, target, size, colour, zorder, outline, outline_size, outline_colour, **kwargs): Plots points on the tree plot.
    plotCircularPoints(ax, x_attr, y_attr, target, size, colour, circStart, circFrac, inwardSpace, normaliseHeight, zorder, outline, outline_size, outline_colour, **kwargs): Plots points on a circular tree plot.

Utility Methods

    getExternal(secondFilter): Gets all leaf-like branches.
    getInternal(secondFilter): Gets all branches belonging to the node class.
    getBranches(attrs, warn): Gets branches that satisfy a specified condition.
    getParameter(statistic, use_trait, which): Returns a list of either branch trait or attribute states across branches.



  * [Class `leaf`](https://github.com/evogytis/baltic/wiki/Class-%60baltic.leaf%60)
  * [Class `node`](https://github.com/evogytis/baltic/wiki/Class-%60baltic.node%60)

## Roadmap and TODOs

## Changelog