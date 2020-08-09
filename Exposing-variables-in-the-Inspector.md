**This page is outdated and needs a rewrite**

## Overview

![inspector_prop](https://user-images.githubusercontent.com/52043844/81484541-60f11600-9246-11ea-831b-034037e09f5c.png)

+ Used to edit some parameters of your template without having to edit the template itself
+ This is like using the export keyword in GDscript.
+ **All the values in the template are shared across all instances**
+ **All the values in the inspector are local to the instance**

This is especially useful when you have multiple ConceptGraph nodes using **the same template** but you still want to tweak each instance individually.

## Steps

+ Open the template
+ Open the create node panel, under the inspector properties

![inspector_nodes](https://user-images.githubusercontent.com/52043844/81484614-22a82680-9247-11ea-972d-81a9f23d8aa2.png)

+ Add a node based on the type of variable you want to expose
+ Name your variable, it will automatically appear in the inspector, under the Template tab

![exposed_scalar](https://user-images.githubusercontent.com/52043844/81484635-626f0e00-9247-11ea-8cbd-14e7fcbc7dcc.png)

+ You can expose as many variables of any types as you want
+ You can access the same variable from multiple places in the template by using the same variable name.
  - Make sure the type matches

![same_var_exposed](https://user-images.githubusercontent.com/52043844/81484680-df9a8300-9247-11ea-8e83-f89d7b261505.png)

