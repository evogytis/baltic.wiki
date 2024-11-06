# BALTIC TODO list

* Add roadmap page
* Add installation guide
* Write `baltic` conventions into homepage (e.g. `import baltic as bt` and `ll` for the tree). Also, why is `ll` the tree?
* Make sure there aren't AI hallucinations for each content page:
  * I guess just ~~cross each one of these out~~ when they are checked by a human:
    * [Class `tree`](https://github.com/evogytis/baltic/wiki/Class-%60baltic.tree%60)
    * Tree Construction and Manipulation methods
      * [`add_reticulation`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.add_reticulation%60)
      * [`add_node`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.add_node%60)
      * [`add_leaf`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.add_leaf%60)
      * [`subtree`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.subtree%60)
      * [`singleType`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.singleType%60)
      * [`setAbsoluteTime`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.setAbsoluteTime%60)
      * [`renameTips`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.renameTips%60)
      * [`sortBranches`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.sortBranches%60)
      * [`collapseSubtree`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.collapseSubtree%60)
      * [`uncollapseSubtree`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.uncollapseSubtree%60)
      * [`collapseBranches`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.collapseBranches%60)
      * [`fixHangingNodes`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.fixHangingNodes%60)
    * Tree Analysis methods
      * [`treeStats`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.treeStats%60)
      * [`traverse_tree`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.traverse_tree%60)
      * [`allTMRCAs`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.allTMRCAs%60)
      * [`countLineages`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.countLineages%60)
      * [`commonAncestor`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.commonAncestor%60)
    * Tree Conversion and Output methods
      * [`toString`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.toString%60)
      * [`reduceTree`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.reduceTree%60)
    * Tree Visualization
      * [`drawTree`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.drawTree%60)
      * [`drawUnrooted`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.drawUnrooted%60)
      * [`plotTree`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.plotTree%60)
      * [`plotCircularTree`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.plotCircularTree%60)
      * [`addText`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.addText%60)
      * [`addTextUnrooted`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.addTextUnrooted%60)
      * [`addTextCircular`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.addTextCircular%60)
      * [`plotPoints`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.plotPoints%60)
      * [`plotCircularPoints`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.plotCircularPoints%60)
    * Utility Methods
      * [`getExternal`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.getExternal%60)
      * [`getInternal`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.getInternal%60)
      * [`getBranches`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.getBranches%60)
      * [`getParameter`](https://github.com/evogytis/baltic/wiki/Method-%60baltic.tree.getParameter%60)
  * [Class `leaf`](https://github.com/evogytis/baltic/wiki/Class-%60baltic.leaf%60)
  * [Class `node`](https://github.com/evogytis/baltic/wiki/Class-%60baltic.node%60)
  * [Class `clade`](https://github.com/evogytis/baltic/wiki/Class-%60baltic.node%60)
  * [Class `reticulation`](https://github.com/evogytis/baltic/wiki/Class-%60baltic.reticulation%60)
* Move class methods to separate pages:
  * leaf
  * node
  * clade
  * reticulation
* test rewritten `commonAncestor`
* write tests for multiple possible input formats (e.g. geoBEARS output, BEAST2, BEAST1, etc)
* optimise allTMRCAs function
* hide some functions from the user (e.g. `add_node`, `fixHangingNodes`, etc)
* double-check `uncollapseSubtree` correctly does what it says
* submodule to do fancy visualisations (publication ready, limited customisation)
* submodule to do posterior trees analyses (user-defined function is used to extract parameters from a `.trees` file)
* Canonical example tree(s) to show off each function:
  * ~8 taxa (Baltic tribes, simulated in piBuss)
  * both time and substitution space
  * with traits (including typical BEAST annotations, like HPDs)
  * geographic information (discrete and continuous)
  * a modified version of the same tree (for tanglegrams)

Random ideas:
* consider renaming `drawTree`, since it has a confusing name?
* include double plotting of tips (to give them backgrounds) as a single function call (innersize/color, outersize/color)


### Submodule for data viz:
With the idea of how to extract information from massive phylogenies for interpretation
* tree + trait matrix/heatmap
* tree + SNP alignment (nothing fancy, takes tree file and fasta file and can plot states at either polymorphic sites or custom list of sites)
* Muller plots
* tree + map with connecting lines
* map with Bezier swoops
* root-to-tip plots
* skygrid/skyline plots (see mers figure)
* gradient clade