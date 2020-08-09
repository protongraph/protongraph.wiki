There's **three** types of curves in use in ConceptGraph

- **Bezier curves**
- **2D curves**
  + They work like a math function, if you plot it you get exactly one y value for each x value.
- **Vector curves**
  + Nothing more than a set of 3D points.
  + Could use a better name.


Some nodes (mostly the mesh generation ones) can't operate on bezier curves directly, they need a simple set of points.

![curve_to_vector_curve](https://user-images.githubusercontent.com/52043844/81486425-03b09100-9255-11ea-809c-4ea3e36708cd.png)

+ Because there is different ways to get this result, we create a new data type called **Vector Curve**.
+ There's three ways to get one from a Bezier curve:
  - **Based on curvature**: Creates more points in turns and less points in straight parts.
  - **Constant sampling**: Creates points at regular interval, regardless of the curvature.
  - **Raw conversion**: One bezier control point becomes a vector point. 
    + This doesn't work well on smooth curves where the In and Out controls are different than zero.