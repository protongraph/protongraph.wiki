**This page is outdated and need a rewrite**

## Class Overview

![class_diagram](https://user-images.githubusercontent.com/52043844/81505370-0233a700-92ef-11ea-84fe-21f71f79460b.png)

**ConceptGraph** is a custom node your add to your scene tree. It holds a reference to one **Template** object.
A Template is a GraphEdit node as well, so the interface is the same as the one used for visual scripting or visual shaders. It can hold any ConceptNodes objects. The graph itself is not stored in the scene but in a separate text file so it can be reused accross different objects in different scenes.

![shared_template](https://user-images.githubusercontent.com/52043844/81504811-aa477100-92eb-11ea-8229-2bac54ec48fc.png)

## Memory management
**Under construction**

## Execution flow and Multithreading

/!\ This part is outdated /!\

![execution_flow_general](https://user-images.githubusercontent.com/52043844/81615707-553a5680-93e2-11ea-9925-65900b3dc7a0.png)
(**Right click** > **View Image** to see that in a better resolution)

If you came this far : **Congratulations!** I just assume you enjoy suffering with me!

+ See the part where the ConceptNode submits a task to the thread pool? This is how I want it to be, but right now it doesn't call the thread pool at all, it just calls _run_background_simulation in deferred. 

+ If we try going through the thread pool, it works the first time and completely crashes the editor during the next generation. I'm not sure what's causing that, I assume there are some caching issues, or previous threads still running and not properly cancelled. I don't know.