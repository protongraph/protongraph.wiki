**This whole page is under construction. There is a lot more nodes than I thought so listing everything here will take a lot of time**

## Nodes types

Available nodes fall in two main categories : 
+ **Positioning** nodes
+ **Mesh generation** nodes

What does that mean? Take a look at this screenshot:

![tree_mesh](https://user-images.githubusercontent.com/52043844/81484940-06f24f80-924a-11ea-9432-330c9b9a4f77.png)

The whole tree (on the right) is made out of a trunk mesh, that was **generated** by the add-on and exactly one small leaves mesh that was authored in Blender, but duplicated and **positioned** by the add-on.

Currently, there's only a few generation nodes. The bulk of the functionality covers the positioning part but that will evolve over time.

Here's a rough overview of what kind of nodes you can find in the addon. If you need specific details, clicking on each nodes will show a small description of what they do in the create node panel.

### Inspector nodes
[See the dedicated page on inspector properties](https://github.com/HungryProton/concept_graph/wiki/Exposing-variables-in-the-Inspector)

### Curves nodes

#### Curve generators
+ These nodes create new path objects with default shapes
+ Line creates a single line, polygon creates a circle with x vertices and so on

#### Curve converters
+ In Godot, a path node is a container for a Curve3D object
+ Some nodes (mostly the mesh generation ones) can't operate on a bezier curve directly, but need a "curve" made of points, so we need the following conversion:

![curve_to_vector_curve](https://user-images.githubusercontent.com/52043844/81486425-03b09100-9255-11ea-809c-4ea3e36708cd.png)

+ In concept graph, the right curve is called a **Vector curve**
+ There's three ways to convert a curve:
  - Based on curvature, creating more points in turns and less points in straight parts
  - Constant sampling conversion, that create new points at regular interval, regardless of the curvature
  - Raw conversion : One bezier control point becomes a vector point. This doesn't work well on smooth curves where the In and Out controls are different that zero.

#### Curve operations
+ Apply special curve algorithm on a curve.
+ There's only Midpoint displacement for now

### Transforms
+ A lot of nodes to edit transforms



