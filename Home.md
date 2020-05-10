**This wiki is still under construction**

## Overview

Concept Graph is a free node based content creation tool integrated in the Godot game engine.
The node graph is composed of many small independent nodes connected together to create a complex result.

![concept_graph_0 2](https://user-images.githubusercontent.com/52043844/81483494-f092c680-923e-11ea-81c1-31032ddc58a6.png)

## Current status

This add-on is still **in alpha**. It's not considered production ready, but if you want to play around with it, I'd love to hear your feedback on the UI, general usability, features or anything else. If you want to contribute to the code, head oven to the **Advanced topics** section to get familiar with the code-base architecture.

## Roadmap

+ Make it work
+ Make it user friendly
+ Make it fast

Right now, we're still at the first phase, but it's moving along nicely.

## IMPORTANT NOTE
+ The larger the graph, the more memory it consumes.
+ If you're facing a bug that freezes the whole editor, with a message like "Object deleted while awaiting callback" or similar looping in the console, go to your **project settings**, under **Memory** -> **Limits**, increase the **Message queue max size**.
+ This issue might disappear once I figure out why the multi-threading system doesn't work.
