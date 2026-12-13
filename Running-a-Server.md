Cubism works on a dedicated Fabric or NeoForge server. The server and every player need the same version of Cubism, plus Fabric API on Fabric.

## Set up the world

The easiest way is to design the cube in singleplayer and copy it over:

1. Hit **Create New World**, set **World Type** to **Cubism** and click **Customize**.
2. Pick a seed and change the cube however you like, same as on [[Getting Started]].
3. Click **Cube Settings...**, then **Copy Server Settings**. That puts three lines on your clipboard.
4. Open `server.properties` and paste them over the `level-type`, `level-seed` and `generator-settings` lines that are already there.
5. Start the server.

You don't have to make the singleplayer world. Cancel out once you've copied.

The lines look like this:

```properties
level-type=cubism:cube
level-seed=12345
generator-settings={"diameter_chunks":24,"edge_rounding":2,"spawn_face":"up","pregen":"whole_cube","extra_item_sources":true}
```

These lines only count when the server makes a new world. A world keeps the settings it was made with, so to change them you'll need a fresh world: delete the world folder or set a new `level-name`.

## Writing the settings by hand

With only `level-type=cubism:cube` you get the default Tiny cube. In `generator-settings` you only need the settings you want to change, and the rest keep their defaults. For a Medium cube that only generates the spawn face up front:

```properties
generator-settings={"diameter_chunks":48,"pregen":"spawn_face"}
```

| Setting | Values | Default |
|---|---|---|
| `diameter_chunks` | Edge length in chunks: 24 is Tiny, 32 Small, 48 Medium, 80 Large, 128 Huge. Anything from 7 works. | 24 |
| `spawn_face` | `up`, `down`, `north`, `south`, `east` or `west` | `up` |
| `pregen` | `off`, `spawn_face` or `whole_cube` | `whole_cube` |
| `edge_rounding` | 2 to 96 blocks | 2 |
| `temperature`, `humidity`, `land` | -100 to 100 | 0 |
| `climate` | `even` or `poles` | `even` |
| `extra_item_sources` | `true` or `false` | `true` |

On a server, `pregen` doesn't change with the size the way it does on the Customize screen. Turn it down yourself on a big cube, or players will wait a long time before they can join. Biome picks, layers and the rest are easier to set on the Customize screen and copy.

## Check the log

When the server starts, it logs the settings of the cube it's running:

```
Cube world settings: {"diameter_chunks":24,"edge_rounding":2,"spawn_face":"up","pregen":"whole_cube","extra_item_sources":true}
```

If that line doesn't match your `server.properties`, the world was made before you changed them. If the server can't use your `generator-settings` (say the size is too small), it logs `Ignoring generator-settings` with the reason and makes the default cube.
