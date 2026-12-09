| Mod | Support | Notes |
|---|---|---|
| C2ME | 🟢 | |
| Chunky | 🟢 | `/chunky start` generates the whole cube, all six faces. `/chunky worldborder` picks the whole cube again if you changed the selection. Needs Cubism 0.4.0. On a hard drive, the first save after a big pregen can take a minute or more. `sync-chunk-writes=false` in server.properties makes it quick, but you'll lose some crash safety. |
| Continuity | 🟢 | Connected textures connect over the edges. |
| Distant Horizons | 🔴 | Not supported. Use Voxy. |
| Do a Barrel Roll | 🟢 | |
| Ecologics | 🟢 | |
| Entity Culling | 🟡 | Doesn't cull entities on other faces. |
| Geophilic | 🟢 | |
| Iris | 🟢 | Shader packs load. Only Complementary Unbound r5.9.3 follows the shape of the cube. |
| LambdaBetterGrass | 🟢 | Better grass also covers the steps at the edges, so the grass runs on around them. |
| Lithium | 🟢 | Cubism turns off a few of Lithium's collision, hopper and redstone options. |
| Lithostitched | 🟢 | Village houses stay off the edges, same as vanilla villages. |
| MCA Reborn | 🟡 | Needs Cubism 0.4.0. Pillagers and piglins can't aim their crossbows across an edge. |
| More Culling | 🟡 | |
| Nvidium | 🔴 | Not supported. |
| Sodium | 🟢 | |
| Voxy | 🟢 | Distant terrain shows on all faces. |
| Voxygen | 🟢 | Generates the distant terrain for the whole cube. A pre-generated cube loads from the save. On cubes bigger than Huge, it only generates around you. |
| Xaero's Minimap and World Map | 🟡 | The maps show the six faces side by side. Waypoints and teleports work over the edges. |

🟢 works. 🟡 works with limits. 🔴 does not work.

## Distant terrain

To see the whole planet from space, run Voxy with Voxygen. Voxygen generates the distant terrain on all six faces, so you don't have to walk around the cube first.

## Shader packs

Complementary Unbound r5.9.3 is the only pack that follows the shape of the cube. Other packs load fine but don't follow it.

![An edge with Complementary Unbound](images/complementary-edge.png)

![The planet from space with Complementary Unbound](images/complementary-space.png)

## Other mods

Anything not on this list is untested, and mods that change world generation, gravity or chunk loading are the likeliest to clash. If something breaks, open an issue on [GitHub](https://github.com/CoolpickB/Cubism/issues).
