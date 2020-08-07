## Overview

**After opening a template**, the user interface is split in 3 main areas and looks like this:

![interface_1](https://user-images.githubusercontent.com/52043844/89623880-af3da180-d895-11ea-89b6-1bf9b3171cbc.png)

![ui_breakdown](https://user-images.githubusercontent.com/52043844/89626056-1872e400-d899-11ea-9ab5-08bd10d84e80.png)

---

## Graph Editor

This is where you create and connect the different nodes of your template.

### Adding new nodes

+ **Right click** anywhere in the graph editor to bring up the **GraphNode Creation** panel
  - You can also click the " **+** " button in the toolbox

![create_node_panel](https://user-images.githubusercontent.com/52043844/89628050-ffb7fd80-d89b-11ea-8851-1f6a7f14a0fe.png)

+ Select a node from the list and click on **Create node** to add it to the editor.
+ Drag and drop a socket to create connections between sockets of the same type.

### Connecting nodes together

+ Sockets on the **left side** of a node is an **Input**
+ Sockets on the **right side** of a node is an **Output**

**Drag and drop a socket to another one to create a connection**


#### Connection types

Here's all the socket types you may find in ConceptGraph:

![color_palette](https://user-images.githubusercontent.com/52043844/89633719-8d97e680-d8a4-11ea-9921-9fe52c35c5ae.png)

+ You can only connect sockets of the same color together, but there's a few exceptions to this rule.
  - The **Any** type in white can accept everything.
  - The **Node** type in red is a generic type for all the 3D data types.
    + Anything that's 3D data can be connected to this node, including:
      - Meshes
      - Bezier Curves
      - Polygon Curves
    + If you try to connect something that's not 3D (like a number), it won't work.

+ **Output** sockets can be connected to different places at once

![output_multiple](https://user-images.githubusercontent.com/52043844/89634955-8a055f00-d8a6-11ea-8751-1251753e6b07.png)

+ **Input** sockets can only have one source 
+ **Square shaped inputs** however can have multiple connections

![image](https://user-images.githubusercontent.com/52043844/89635132-d2248180-d8a6-11ea-9f88-1e429a1e12ac.png)


### Minimap

+ Minimap is displayed on the bottom right of the graph editor.
+ Each solid square represent a node. The white transparent one represents the camera.
+ You can **click on the minimap** to navigate.
+ Toggle the minimap on and off with this button in the top left corner ![minimap_toggle](https://user-images.githubusercontent.com/52043844/89642692-8bd61f00-d8b4-11ea-8b91-2b5dfedd0dfa.png)


## Inspector

The inspector allows you to group all your variables at the same place to quickly edit their values without having to look for their associated node in the whole graph.

To display a variable in the inspector, create a **Property** node and give it a name.  
You can also group variables together if you fill the `Section` property on the node.

You can reuse the same variables at multiple places by giving it the same name on the property nodes.

## Viewport

### 3D view

Everything connected to **Preview** nodes is shown here.  

+ Controls are as follow:
  - Middle click: Orbit
  - Shift + Middle click: Pan
  - Scroll up or down: Zoom 

+ Click the camera icon to recenter the view on the origin.
+ First light button attach the light to the camera so the objects are always lit no matter from where you look at them.
+ Second light button fixes the light in space so you can see shadowed areas when rotating the camera.


### Scene Tree
The scene tree is on the left of the viewport. It displays every object shown in the 3D view split in two categories, **Input** and **Output**.

Everything under the Input section can be manipulated directly from the 3D view. It includes most of the 3D nodes found under the Input section in the create node window.

Everything under the Output section are nodes connected to **Preview** nodes. You can has as many preview nodes as you want in a single graph.


## Toolbox

![toolbox_1](https://user-images.githubusercontent.com/52043844/89647640-271fc200-d8be-11ea-8cc1-9bd785209970.png)

+ Display the create node window
+ Save the current template
+ Force the software to recalculate everything

![toolbox_2](https://user-images.githubusercontent.com/52043844/89647719-46b6ea80-d8be-11ea-8708-a72660bce8d0.png)

+ Force the template to re-import every external assets
  - Useful when using nodes like `Import GLFT` or `Import Godot Scenes`
  - In order to save time, these nodes only load their resources once as they don't usually change.
  - If your external resources changed on disk, click this button to force them to re-import.
+ Force the template to export the relevant data.
  - Useful when using nodes like `Export GLTF` or `Export Godot Scene`
  - ConceptGraph doesn't export the result to disk every single time it changes because it can take a lot of time depending on your configuration and what's exported.
  - Click this button to force every export nodes to save their data on disk.
