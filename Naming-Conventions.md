## File names
+ Snake case only
+ No capital letters
  - Caps are not handled the same way across different operating systems and should be avoided in files and folders names
+ Try to match the node unique id

## Nodes

### Nodes unique id
+ Snake case only
+ Never change it once it's set
  - This id is stored in the save files
  - Changing them later will break backwards compatibility

### Categories
+ Delimited by slashes
+ Capitalize each words
+ Spaces allowed
+ Start with the purpose of the node
  - **Inputs** - Expose nodes from the editor to the graph editor
  - **Outputs** - Take something from the graph editor to the outside (to the scene tree, files, console output...)
  - **Maths** - Apply math operations on base types
  - **Generators** - Create a new object or data
  - **Modifiers** - Edit existing data
  - **Converters** - Transform existing data in another type
  - **Flow Control** - Conditionals, loops and other nodes affecting the graph flow
  - **Utilities** - Special category for nodes like `Comment` and `Reroute` that only affect the graph edit and not the generation itself
+ Follow with the data type affected by the node
  - **Inspector** - Everything related to the inspector panel (only under inputs)
  - **Transforms** - Edit the nodes transform
  - **Meshes, Curves ...** - Anything else
  - In case of a **converter** node, the data type is the source type from which you convert
+ Add an extra 2D or 3D category if the node needs both variants
  - If the node can only exist under a single domain or exists under both at the same time, it's not necessary to mention it
+ No final slash needed

### Nodes names
+ Keep them short but explicit enough
+ Capitalize important words
  - Words like "of", "a" and so on don't need to be capitalized 
+ In order of priority, use these rules when possible:
  - **Start with the Purpose, then the Target**
    + Use a verb to describe the purpose
    + Mostly applicable with generators and modifiers
  - **Start with the Input, then then Output**
    + Use this with converters nodes
  - **Put the mode in parenthesis**
    + When there's multiple way to do something described with the same verb
    + `Tesselate (Curvature)` for example. There's three different way to tessellate a curve so the specificity is put between parenthesis.
  - Append the 2D or 3D suffix at the end of the name if the node exists for both
