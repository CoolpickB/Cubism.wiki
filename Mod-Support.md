| Mod | Support | Tested with | Notes |
|---|---|---|---|
| C2ME | 🟢 | 0.4.2 alpha | |
| Chunky | 🟢 | 1.5.66 | `/chunky start` generates the whole cube, all six faces. `/chunky worldborder` picks the whole cube again if you changed the selection. Needs Cubism 0.4.0. On a hard drive, the first save after a big pregen can take a minute or more. `sync-chunk-writes=false` in server.properties makes it quick, but you'll lose some crash safety. |
| Continuity | 🟢 | 3.0.1 | Connected textures connect over the edges. |
| Distant Horizons | 🔴 | | Not supported. Use Voxy. |
| Do a Barrel Roll | 🟢 | 3.8.5 | |
| Ecologics | 🟢 | 2.7.3 | |
| Entity Culling | 🟡 | 1.11.3 | Doesn't cull entities on other faces. |
| Flashback | 🟢 | 0.50.0 | Replays show the whole cube. |
| Geophilic | 🟢 | 3.7 | |
| Iris | 🟢 | 1.11.7, 1.12.3 | Shader packs load. Only Complementary Unbound r5.10.1 follows the shape of the cube. |
| LambdaBetterGrass | 🟢 | 2.9.1 | Better grass also covers the steps at the edges, so the grass runs on around them. |
| Lithium | 🟢 | 0.26.3 | Cubism turns off a few of Lithium's collision, hopper and redstone options. |
| Lithostitched | 🟢 | 2.0.6 | Village houses stay off the edges, same as vanilla villages. |
| MCA Reborn | 🟡 | 8.2.0 beta 1 | Needs Cubism 0.4.0. Pillagers and piglins can't aim their crossbows across an edge. |
| More Culling | 🟡 | 1.9.1 | |
| Nvidium | 🔴 | | Not supported. |
| ServerReplay | 🟢 | 3.6.0 | Recordings show the whole cube. |
| Simple Voice Chat | 🟢 | 2.6.27 | You hear players on another face from the direction where they are. |
| Sodium | 🟢 | 0.9.4 | |
| Sound Physics Remastered | 🟢 | 1.5.5 | Blocks on the other side of an edge muffle and echo sounds too. |
| Voxy | 🟢 | 0.2.20 | Distant terrain shows on all faces. With a shader pack, Voxy needs Iris 1.11.7. |
| Voxygen | 🟢 | 3.0.0 | Generates the distant terrain for the whole cube. A pre-generated cube loads from the save. On cubes bigger than Huge, it only generates around you. |
| Xaero's Minimap and World Map | 🟡 | 26.6.2 and 1.47.2 | The maps show the six faces side by side. Waypoints and teleports work over the edges. |

🟢 works. 🟡 works with limits. 🔴 does not work.

"Tested with" is the version of each mod that we play Cubism with. Cubism hooks deep into some of these mods, Sodium, Iris and Voxy most of all, so a different version can crash on launch or draw the cube wrong. Most bug reports with other mods come down to a version mismatch. If something breaks, try the version from the table first, and give your versions in the issue.

## Distant terrain

To see the whole planet from space, run Voxy with Voxygen. Voxygen generates the distant terrain on all six faces, so you don't have to walk around the cube first.

## Shader packs

Complementary Unbound r5.10.1 is the only pack that follows the shape of the cube. Other packs load fine but don't follow it.

![An edge with Complementary Unbound](images/complementary-edge.png)

![The planet from space with Complementary Unbound](images/complementary-space.png)

## Other mods

Anything not on this list is untested, and mods that change world generation, gravity or chunk loading are the likeliest to clash. If something breaks, open an issue on [GitHub](https://github.com/CoolpickB/Cubism/issues).
