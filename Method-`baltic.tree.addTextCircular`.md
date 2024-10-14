# `tree.addTextCircular()` Method

## Description

The `addTextCircular()` method in the BALTIC `tree` class is used to add text annotations to a circular tree plot. This method provides fine-grained control over text placement and orientation in circular tree layouts, allowing for customized and readable annotations.

## Syntax

```python
def addTextCircular(self, ax, target=None, text=None, x_attr=None, y_attr=None, circStart=0.0, circFrac=1.0, inwardSpace=0.0, normaliseHeight=None, zorder=None, **kwargs)
```

## Parameters

- `ax` (matplotlib.axes.Axes): The matplotlib axes to add the text to.
- `target` (function or None): A function to select which branches to annotate. Default is None, which selects all `leaf` nodes.
- `text` (function or None): A function to determine the text content. Default is None, which uses the `leaf` name attribute.
- `x_attr` (function or None): A function to determine the x-coordinate for the text. Default is None, which uses the branch's x attribute.
- `y_attr` (function or None): A function to determine the y-coordinate for the text. Default is None, which uses the branch's y attribute.
- `circStart` (float): The starting angle (in fractions of 2*pi) for the circular layout. Default is 0.0.
- `circFrac` (float): The fraction of the full circle to use for the layout. Default is 1.0.
- `inwardSpace` (float): Amount of space to leave in the middle of the tree. Default is 0.0.
- `normaliseHeight` (function or None): A function to normalize the x-coordinates. Default is None.
- `zorder` (int or None): The z-order for the text. Default is None, which sets the z-order to 4.
- `**kwargs`: Additional keyword arguments to pass to the `ax.text` method.

## Return Value

- matplotlib.axes.Axes: The axes with the text annotations added.

## Functionality

1. Calculates the circular layout parameters based on `circStart` and `circFrac`.
2. Normalizes x-coordinates if a `normaliseHeight` function is provided.
3. Iterates through branches that satisfy the `target` condition.
4. For each selected branch:
   - Calculates the position in the circular layout.
   - Determines the appropriate text rotation for readability.
   - Generates the text content using the `text` function.
   - Adds the rotated and positioned text to the plot using matplotlib's `ax.text` method.
5. Returns the modified axes object.

## Use Cases

1. Creating circular phylogenetic trees with readable tip labels.
2. Adding annotations to specific parts of a circular tree layout.
3. Customizing the layout of circular trees, including partial circles or inward-facing labels.
4. Enhancing circular tree plots with additional information like support values or traits.

## Example

```python
import matplotlib.pyplot as plt
import math

# Create a figure and axes
fig, ax = plt.subplots(figsize=(12, 12))

# Plot the circular tree
tree.plotCircularTree(ax)

# Add tip labels
tree.addTextCircular(ax, 
                     target=lambda n: n.is_leaf(), 
                     x_attr=lambda n: n.x * 1.1,  # Slightly outside the tips
                     fontsize=8)

# Add support values to internal nodes
tree.addTextCircular(ax,
                     target=lambda n: n.is_node() and 'posterior' in n.traits,
                     x_attr=lambda n: n.x * 0.9,  # Slightly inside the nodes
                     text=lambda n: f"{n.traits['posterior']:.2f}",
                     fontsize=6,
                     color='red')

# Example of a partial circular layout
tree.addTextCircular(ax,
                     target=lambda n: n.is_leaf(),
                     circStart=0.25,  # Start at 90 degrees
                     circFrac=0.5,    # Use half of the circle
                     inwardSpace=0.2, # Leave space in the center
                     fontsize=8)

plt.axis('equal')  # Ensure the plot is circular
plt.axis('off')    # Hide axes
plt.tight_layout()
plt.show()
```

## Notes

- This method provides more control over the circular layout compared to `addTextUnrooted`, allowing for partial circles and customized spacing.
- The `circStart` and `circFrac` parameters allow you to create partial circular layouts or rotate the entire annotation set.
- Use `inwardSpace` to adjust the inner radius of the text annotations, useful for creating space for additional visualizations in the center.
- The `normaliseHeight` function can be used to adjust the radial position of annotations, allowing for non-linear scaling if desired.
- For best results, adjust the x and y attributes to position text slightly inside or outside the tree circle as needed.
- The method automatically handles text rotation and alignment to ensure readability in the circular layout.
- Consider using the `target` parameter to selectively annotate in dense trees to avoid overcrowding.
- This method assumes that the tree has been drawn in a circular layout (e.g., using `plotCircularTree`).
- The method does not modify the tree structure; it only adds visual elements to the plot.