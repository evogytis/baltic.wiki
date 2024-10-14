# `tree.toString()` Method

## Description

The `toString()` method in the BALTIC `tree` class is used to generate a string representation of the tree. This method is essential for exporting trees in various formats, including Newick and NEXUS, and can include branch attributes and annotations.

## Syntax

```python
def toString(self, cur_node=None, traits=None, verbose=False, nexus=False, string_fragment=None, traverse_condition=None, rename=None, quotechar="'", json=False)
```

## Parameters

- `cur_node` (node or None): The starting point for traversal. Default is None, which starts at the root.
- `traits` (list or None): A list of keys to output entries in the traits dictionary of each branch. Default is all available traits.
- `verbose` (bool): If True, prints verbose output during the process. Default is False.
- `nexus` (bool): If True, outputs in NEXUS format. Default is False (Newick format).
- `string_fragment` (list or None): A list of characters that comprise the tree string. Default is None.
- `traverse_condition` (function or None): A function that determines whether a child branch should be traversed. Default is None, which traverses all children.
- `rename` (dict or None): A dictionary to rename tip names. Default is None.
- `quotechar` (str): The character to use for quoting tip names. Default is "'".
- `json` (bool): If True, outputs in auspice JSON format (experimental). Default is False.

## Return Value

- str: The tree string in the specified format (Newick, NEXUS, or JSON).

## Functionality

1. Traverses the tree structure recursively.
2. For each node:
   - Adds opening parenthesis for internal nodes.
   - Adds node name for leaf nodes.
   - Appends traits and annotations as comments.
   - Adds branch length.
3. Constructs the tree string according to the specified format (Newick, NEXUS, or JSON).
4. Handles renaming of tips if a rename dictionary is provided.

## Use Cases

1. Exporting trees for use in other phylogenetic software.
2. Saving tree structures in a standardized format for later analysis or sharing.
3. Generating tree representations with specific traits or annotations included.
4. Converting between different tree string formats (e.g., from internal representation to Newick).

## Example

```python
# Basic Newick string
newick_string = tree.toString()
print("Newick string:", newick_string)

# NEXUS format with specific traits
nexus_string = tree.toString(traits=['posterior', 'date'], nexus=True)
print("NEXUS string:", nexus_string)

# Renaming tips
rename_dict = {'oldName1': 'newName1', 'oldName2': 'newName2'}
renamed_string = tree.toString(rename=rename_dict)
print("Renamed tree string:", renamed_string)

# Custom traversal condition (e.g., only branches with length > 0.1)
custom_string = tree.toString(traverse_condition=lambda node: node.length > 0.1)
print("Custom traversal string:", custom_string)
```

## Notes

- The method is recursive and starts from the root by default. You can specify a different starting node to get a subtree string.
- When `nexus` is True, the method adds appropriate NEXUS headers and footers to the tree string.
- The `traits` parameter allows for selective inclusion of node attributes in the output string.
- Use the `rename` dictionary to change tip names in the output without modifying the original tree.
- The `traverse_condition` can be used to create partial tree strings based on specific criteria.
- JSON output (when `json` is True) is experimental and may not be fully compatible with all JSON-based tree formats.
- Proper quoting of names (using `quotechar`) is important for compatibility with other software.
- For large trees, generating the string can be memory-intensive. The `verbose` option can help monitor progress.