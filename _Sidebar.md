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
      * [`add_node(i)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.add_node%60)
      * [`add_leaf(i, name)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.add_leaf%60)
      * [`subtree(starting_node, traverse_condition, stem)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.subtree%60)
      * [`singleType()`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.singleType%60)
      * [`setAbsoluteTime(date)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.setAbsoluteTime%60)
      * [`renameTips(d)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.renameTips%60)
      * [`sortBranches(descending, sort_function, sortByHeight)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.sortBranches%60)
      * [`collapseSubtree(cl, givenName, verbose, widthFunction)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.collapseSubtree%60)
      * [`uncollapseSubtree()`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.uncollapseSubtree%60)
      * [`collapseBranches(collapseIf, designated_nodes, verbose)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.collapseBranches%60)
      * [`fixHangingNodes()`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.fixHangingNodes%60)
    * Tree Analysis methods
      * [`treeStats()`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.treeStats%60)
      * [`traverse_tree(cur_node, include_condition, traverse_condition, collect, verbose)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.traverse_tree%60)
      * [`allTMRCAs()`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.allTMRCAs%60)
      * [`countLineages(t, attr, condition)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.countLineages%60)
      * [`commonAncestor(descendants)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.commonAncestor%60)
    * Tree Conversion and Output methods
      * [`toString(cur_node, traits, verbose, nexus, string_fragment, traverse_condition, rename, quotechar, json)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.toString%60)
      * [`reduceTree(keep, verbose)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.reduceTree%60)
    * Tree Visualization
      * [`drawTree(order, width_function, pad_nodes, verbose)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.drawTree%60)
      * [`drawUnrooted(rotate, n, total)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.drawUnrooted%60)
      * [`plotTree(ax, connection_type, target, x_attr, y_attr, width, colour, **kwargs)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.plotTree%60)
      * [`plotCircularTree(ax, target, x_attr, y_attr, width, colour, circStart, circFrac, inwardSpace, normaliseHeight, precision, **kwargs)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.plotCircularTree%60)
      * [`addText(ax, target, x_attr, y_attr, text, zorder, **kwargs)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.addText%60)
      * [`addTextUnrooted(ax, target, x_attr, y_attr, text, zorder, **kwargs)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.addTextUnrooted%60)
      * [`addTextCircular(ax, target, text, x_attr, y_attr, circStart, circFrac, inwardSpace, normaliseHeight, zorder, **kwargs)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.addTextCircular%60)
      * [`plotPoints(ax, x_attr, y_attr, target, size, colour, zorder, outline, outline_size, outline_colour, **kwargs)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.plotPoints%60)
      * [`plotCircularPoints(ax, x_attr, y_attr, target, size, colour, circStart, circFrac, inwardSpace, normaliseHeight, zorder, outline, outline_size, outline_colour, **kwargs)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.plotCircularPoints%60)
    * Utility Methods
      * [`getExternal(secondFilter)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.getExternal%60)
      * [`getInternal(secondFilter)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.getInternal%60)
      * [`getBranches(attrs, warn)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.getBranches%60)
      * [`getParameter(statistic, use_trait, which)`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.getParameter%60)
  * [Class `leaf`](https://github.com/evogytis/baltic/wiki/Class-%60baltic.leaf%60)
  * [Class `node`](https://github.com/evogytis/baltic/wiki/Class-%60baltic.node%60)

## Roadmap and TODOs

## Changelog