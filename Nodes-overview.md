## Nodes types

Most of the available nodes fall under these three main categories:

- **Generators**
  + Creates data from a set of parameters. You probably want to start from one of these.
- **Modifiers**
  + Takes data in input and transform it into something else.
  + The modified data retains the same type as the input data.
    - Example: Nodes that move things around fall under this category
- **Converters**
  + These nodes convert the input data in another data type
  + Example: Nodes that convert Bezier Curves into Vector Curve

The other nodes are more about 

- **Math**
  + These nodes perform mathematical operations between numbers or vectors.

- **Flow Control**
  + Change the execution flow of the graph.
  + This is where you find condition nodes (equivalent `if` in programming).
  + Loops will be available from there when they will be implemented.

- **Input**
  + Take something from outside of the graph editor and expose it to other nodes.
  + This include loading external resources or accessing global variables.

- **Output**
  + Take something from the graph editor and expose it to the outside.
  + Includes exporting meshes to a portable format or simply displaying your result in another part of the application.

- **Utilities**
  + Anything that doesn't impact the generation logic but help you as a designer fall under this category.
  + Includes `Comments` nodes or anything that helps you clean and organize your graph.

## Alternative grouping

When opening the create node panel, you'll notice that the nodes follow the same organization. If you prefer to group everything by type instead, so all the mesh related nodes are together no matter if its for creating new mesh or converting them into something else, tick the `Group by type` button.

![image](https://user-images.githubusercontent.com/52043844/89680475-50a71080-d8f3-11ea-8f2d-6e47224bf39a.png)


