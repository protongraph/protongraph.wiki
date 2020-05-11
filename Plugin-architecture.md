**This whole page is under construction**

## Class Overview

![class_diagram](https://user-images.githubusercontent.com/52043844/81505370-0233a700-92ef-11ea-84fe-21f71f79460b.png)

**ConceptGraph** is a custom node your add to your scene tree. It holds a reference to one **Template** object.
A Template is a GraphEdit node as well, so the interface is the same as the one used for visual scripting or visual shaders. It can hold any ConceptNodes objects. The graph itself is not stored in the scene but in a separate text file so it can be reused accross different objects in different scenes.

![shared_template](https://user-images.githubusercontent.com/52043844/81504811-aa477100-92eb-11ea-8229-2bac54ec48fc.png)

## Execution overview

