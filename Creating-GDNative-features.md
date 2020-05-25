**Under construction**

## Clone all submodules
``` bash
cd src/native/
git submodule init
git submodule update godot-cpp
cd godot-cpp
git submodule init
git submodile update godot-headers
```

## Compile
```
# In godot-cpp directory
scons platform=linux generate-bindings=yes -j8 