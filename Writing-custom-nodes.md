## Notes
+ Blank template at the end of the page.
+ Look for complete examples in **src/nodes**
+ Try to follow the [the official style guide](https://docs.godotengine.org/en/stable/getting_started/scripting/gdscript/gdscript_styleguide.html) if you want to submit a new node.

## Making the tool detect your new node

+ Create your new script somewhere under **addons/concept_graph/src/nodes**
+ Any script under this folder will be automatically detected and added to the available nodes **when the plugin is enabled**
  - Which means simply saving your script won't be enough to see the result
  - You need to reload the plugin each time
  - I strongly suggest you to use [the godot plugin refresher](https://github.com/godot-extended-libraries/godot-plugin-refresher) to quickly reload any plugins.
  - Also, there's a bug that prevents you to reload the plugin when a scene containing a ConceptGraph is opened. This is a known issue but I don't have any leads on how to fix this yet.

## Header
``` gdscript
tool
extends ConceptNode
```

+ Make sure the tool keyword is present
+ Every node MUST inherit from ConceptNode
+ **DO NOT** add a class_name, otherwise it will appear in the scene tree's create node menu and we don't want that

![create_new_node](https://user-images.githubusercontent.com/52043844/81550928-41123d00-9381-11ea-93c3-b451a5df4241.png)

## Setting up the GraphNode properties

``` gdscript
func _init() -> void:
	unique_id = "my_custom_node_unique_id"
	display_name = "My custom node"
	category = "You/Can/Nest/Categories/Like/This"
	description = "A short description of what this does"
       resizable = false

	set_input(0, "Input name", ConceptGraphDataType.NODE)
	set_input(1, "Force vector", ConceptGraphDataType.VECTOR)
	...
	set_output(0, "Output name", ConceptGraphDataType.NODE)
```

The initialization takes place in the **_init** function. set_input and set_output will **not** work in _ready. Same goes for the other 4 variables, they need to be set in **_init**.

### ConceptNode variables

+ **unique_id** : This is the class name, it needs to be unique so it doesn't collide with other ConceptNodes. This id is stored in the template file so once set, never change it again or it will break previous save files.
+ **display_name** : This is displayed in the GraphNode title. You can change this anytime without breaking anything unlike the unique_id. In this example **Make Multimesh** is the display_name.

![node_ex](https://user-images.githubusercontent.com/52043844/81551460-2e4c3800-9382-11ea-9f5b-9679115e7908.png)
+ **category** : The category where this node can be found in the add node panel. Nested categories are separated by a forward slash

![categories](https://user-images.githubusercontent.com/52043844/81552748-4fae2380-9384-11ea-8f19-481ae595fdfd.png)
+ **description** : This is displayed in the add node panel when you select a node before adding it to the graph. Keep it short but descriptive enough.
+ **resizable** : (Optional) Defaults to false, set to true to let the user resize your node. 

### Inputs and Output slots

``` gdscript
set_input(input_id, "input name", input_type)
set_output(output_id, "output name", output_type)
```

Input slots are the slots on the left side of a node. They can only be connected to a single source in the graph editor. 
Output slots are on the right side of a node. They can be connected to multiple inputs.

+ **id** must be an unique number that you never change again once set.
  - Input id and output id are **not** related
  - You **can** have set_input(0) and set_output(0), it doesn't matter
  - You **can't** have set_input(0) twice however, this doesn't work
  - **The id is used in the save file so changing this later will break backward compatibility**
  - Changing slot order afterwards is not supported yet but it's a **planned feature**
  - Make sure your ids starts at 0 and there's no gap between them examples:
    + 0, 1, 2 is allowed
    + 2, 4, 6 is not allowed
+ **name** is a string displayed next to the slot, in the graph editor
+ **type** is one of the types defined in **ConceptGraphDataType**.
  - The full list is defined in **concept_graph/src/data_structures/data_types.gd**, possible values are:
  - **BOOLEAN** - built in bool type
  - **SCALAR** - int, floats, anything that holds a single number
  - **VECTOR** - this is a built in Vector3
  - **NODE** - generic type, it's anything that inherits the Spatial node
  - **CURVE** - built in Path object
  - **NOISE** - built in OpenSimplexNoise for now, will be a custom class later
  - **MATERIAL** - built in Material class
  - **MESH** - built in MeshInstance (Or CSG mesh, this is bound to change sooner or later)
  - **STRING** - built in string type
  - **BOX** - custom class to have a box widget in the editor
  - **VECTOR_CURVE** - custom class that holds a list of chained Vector3
  - **ANY** - Not sure this is used anywhere yet
  - **MATH_CURVE** - built in Curve2D class, should probably be renamed CURVE2D

### Passing parameters to the default node GUI
+ **set_input** accepts a 4th parameter. It's a dictionary where you can adjust the behavior of the default GUI
+ set_input(0, "Seed", ConceptGraphDataType.SCALAR, {"step": 1, "value": 0})
+ Defaults to an empty dictionary
+ The available options depends on the **DataType**

#### Available options:
+ Common options
  - **value** - default value
+ Scalar options
  - **max** - default to 1000
  - **min** - default to 0
  - **step** - the increment between to values, default to 0.001
  - **exp** - spinbox uses exponential edit, default to true
  - **allow_greater** - spinbox ignores the max parameter, default to true
  - **allow_lesser** - spinbox ignores the min parameter, default to false
  - **rounded** - spinbox rounds the value to the closest integer, default to false
+ String options
  - **placeholder** - text to display when the line edit is empty, default to Text
  - **expand** - expands the line edit width to fit the text, default to true


### Using a custom GUI
+ **This section is under construction**
+ Take a look at the [comment node](https://github.com/HungryProton/concept_graph/blob/master/src/nodes/comment.gd) for a working example

## Actually doing something

``` gdscript
func _generate_outputs() -> void:
	var my_input: Array = get_input(0)
	var input_vector: Vector3 = get_input_single(1, default_value)

	for node in my_input:
              var result = do_something(node)
              
              # Define what we get when we access output 0 (defined by set_output(0, ...) )
              outputs[0].append(result)

       # Define what we get on output 1 (defined by set_output(1, ...)
	output[1] = nodes
```

+ Override the function **_generate_outputs**. The plugin will take care of calling it once every time the whole simulation is generated.

### Retrieving inputs
+ Use **get_input(id)** to retrieve the input connected to the slot id
  - This always returns an **Array** that contains object with the same type you defined in set_input.
  - You never know what node generated the input. All you access is the end result.
+ Use **get_input_single(id, default_value=null)** if you're not expecting an array but a single value.
  - Note that if an array was passed to this node, get_input_single will simply return the first value and ignore the rest

### Setting outputs
+ Calling set_output() will populate a member variable called **output** for you.
+ **output** is a 2D **Array**
+ When another node asks for your node output, it will search in this **output** array for the result you created.
+ If you called set_output three times for example, **output[0], output[1] and output[2]** will automatically be initialized with an empty array, so you can call output[0].append() without initializing it yourself.
+ Simply feed output[id] with the appropriate values.

## Blank Template

``` gdscript
tool
extends ConceptNode


func _init() -> void:
	unique_id = ""
	display_name = ""
	category = ""
	description = ""

	set_input(0, "", ConceptGraphDataType.ANY)
 	set_output(0, "", ConceptGraphDataType.ANY)


func _generate_outputs() -> void:
	var input := get_input(0)

	output[0] = nodes
```