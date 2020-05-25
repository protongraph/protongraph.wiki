**Under construction**

This guide assumes you're using Linux. If the steps differs a lot from another OS,
let me know so I can add specific details for each platform

## Dependencies
- git
- scons
- clang++ (for osx cross compilation)
- mingw-w64 (for windows cross compilation)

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