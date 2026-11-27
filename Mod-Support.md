| Mod | Support | Notes |
|---|---|---|
| C2ME | 🟢 | |
| Continuity | 🟢 | Connected textures connect over the edges. |
| Distant Horizons | 🔴 | Not supported. Use Voxy. |
| Do a Barrel Roll | 🟢 | |
| Entity Culling | 🟡 | It does not cull the entities on other faces. |
| Iris | 🟢 | Shader packs load. Only Complementary Unbound r5.9.3 follows the shape of the cube. |
| Lithium | 🟢 | Cubism turns off some Lithium collision options. |
| More Culling | 🟡 | |
| Sodium | 🟢 | |
| Voxy | 🟢 | Distant terrain shows on all faces. |
| Voxygen | 🟢 | Generates the distant terrain for the whole cube. A pre-generated cube loads from the save. |
| Xaero's Minimap and World Map | 🟡 | The maps show the six faces side by side. Waypoints and teleports work over the edges. |

🟢 works. 🟡 works with limits. 🔴 does not work.

## Distant terrain

For a full view of the planet from space, use Voxy with Voxygen. Voxygen fills the distant terrain of all six faces, and you do not have to walk around the cube.

## Shader packs

Complementary Unbound r5.9.3 follows the shape of the cube. Other shader packs load, but their sky and shadows do not turn with each face.

![An edge with Complementary Unbound](images/complementary-edge.png)

![The planet from space with Complementary Unbound](images/complementary-space.png)

## Other mods

We did not test other mods. Mods that change world generation, gravity or chunk loading can conflict with Cubism. If another mod causes a problem, open an issue on [GitHub](https://github.com/CoolpickB/Cubism/issues).
