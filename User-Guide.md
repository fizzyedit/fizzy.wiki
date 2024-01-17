
![Banner](https://github.com/foxnne/pixi/assets/49629865/ed765e12-e9b4-489c-83b8-90f2331dab13)
## A note on the current state of Pixi

Pixi is still early on, and I am inexperienced in delivering a project, to be quite honest. When Pixi reaches a point where I feel it is stable and has all expected baseline features of a typical editor, I plan on investigating and learning the best way to package and handle updates for users. 

Pixi uses [mach-core](https://github.com/hexops/mach-core) and currently [mach-sysgpu](https://github.com/hexops/mach-sysgpu). Both of these are also in active development, and at the moment Pixi is not in a very stable state. One of the more recent developments was transitioning away from `zgui` to a generated set of `Dear ImGui` bindings, as well as a `sysgpu` backend. Switching to `sysgpu` as the backend is desirable for a number of reasons:
- `sysgpu` is likely to be the continuously supported backend for `mach-core` as development continues.
- `sysgpu` resolves a long-standing bug on macOS that reduced stability, and could crash the system.
- `sysgpu` is owned by hexops and seems to have a tighter scope, not to mention API improvements over time.

However, due to a few developments not aligning, I've delayed merging the changes until it won't break builds on certain systems, which may take some time. This is a headache for anyone trying to contribute, but I just hoped to avoid having the main branch broken for a decent amount of time. 

### For the time being, all development is taking place on the `sysgpu` branch, which contains the new bindings. As soon as I'm able to merge without breaking anything, these changes will be merged into main.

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

```
zig build run
``` 
(uses Dawn)
`zig build run -Duse_sysgpu=true` (uses `sysgpu`)  

