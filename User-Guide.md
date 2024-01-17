
![Banner](https://github.com/foxnne/pixi/assets/49629865/ed765e12-e9b4-489c-83b8-90f2331dab13)
## A note on the current state of Pixi

Pixi is still early on, and I am inexperienced in delivering a project, to be quite honest. When Pixi reaches a point where I feel it is stable and has all expected baseline features of a typical editor, I plan on investigating and learning the best way to package and handle updates for users. 

Pixi uses [mach-core](https://github.com/hexops/mach-core) and currently [mach-sysgpu](https://github.com/hexops/mach-sysgpu). Both of these are also in active development, and at the moment Pixi is not in a very stable state. One of the more recent developments was transitioning away from `zgui` to a generated set of `Dear ImGui` bindings, as well as a `sysgpu` backend. Switching to `sysgpu` as the backend is desirable for a number of reasons:
- `sysgpu` is likely to be the continuously supported backend for `mach-core` as development continues.
- `sysgpu` resolves a long-standing bug on macOS that reduced stability, and could crash the system.
- `sysgpu` is owned by hexops and seems to have a tighter scope, not to mention API improvements over time.

However, due to a few developments not aligning, I've delayed merging the changes until it won't break builds on certain systems, which may take some time. This is a headache for anyone trying to contribute, but I just hoped to avoid having the main branch broken for a decent amount of time. 
 
**For the time being, all development is taking place on the `sysgpu` branch, which contains the new bindings. As soon as I'm able to merge without breaking anything, these changes will be merged into main.**

# Getting started

## Installation and setup

Requirements: `git` and `zig` (Install zig using [zigup](https://github.com/marler8997/zigup) `zigup 0.12.0-dev.1092+68ed78775`)

Then clone `pixi` and checkout the `sysgpu` branch:

```
git clone https://github.com/foxnne/pixi.git
cd pixi
git checkout sysgpu
```

Then you are able to build and run using the following: 

**Dawn** 
```
zig build run
``` 
**sysgpu** 
```
zig build run -Duse_sysgpu=true
```

## Interface Walkthrough

If all is successful you should be presented this:

<img width="1392" alt="image" src="https://github.com/foxnne/pixi/assets/49629865/e5f4ce52-a379-4f45-9115-7920a64830d7">

On the far left, the column of icons is the `sidebar`. Each option on the sidebar corresponds to a different `explorer` pane. The first icon corresponds to the `file explorer` pane. The other panes will be discussed further in the guide.

In the center of the editor is the `artboard`, which contains a menu bar, file tab bar, and canvas. When no file or folder is open, a `Open Folder` button rests beneath the pixi logo. You can also access the `Open Folder...` dialog from the `File` menu.

<img width="453" alt="image" src="https://github.com/foxnne/pixi/assets/49629865/a318790f-702e-4f1e-ba50-a65c675b9201">

Users of VSCode should find many similarities between the interface layout and that of VSCode.

Upon choosing a root folder for a `project`, which can be any folder, the file explorer pane will display the tree of files starting at the root. 

To create a new file or folder, **right-click the base folder and choose `New File...`**. A dialog will open asking the user to specify the dimensions of the new file, which consists of specifying each tile's width and height in pixels, and then the number of tiles wide (rows) and tall (columns). 

<img width="1392" alt="image" src="https://github.com/foxnne/pixi/assets/49629865/9e793d2c-cf09-4ea6-b6b5-2be1e8b3d978">

_It is worth noting that the workflow of Pixi is designed to prioritize minimizing the amount of steps and programs it requires to produce, package and get artwork efficiently into a game engine or framework. The packing process will be covered a bit more in depth later, but for now, choose tile sizes that are plenty large for your artwork. Leave ample room around a character, for instance, to allow room for jumping, swinging weapons, etc. This extra blank space will be automatically trimmed when the project is packed._











