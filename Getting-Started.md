## Install

You'll need:

- Minecraft 26.3 or 26.4
- Fabric Loader 0.20.1 or newer with Fabric API, or NeoForge (26.3.0.119 or newer on 26.3, 26.4.0.19-beta or newer on 26.4)
- Java 25

There's a Cubism jar for each loader and Minecraft version, like `cubism-0.5.1-fabric-26.3.jar` or `cubism-0.5.1-neoforge-26.4.jar`, so grab the one that matches your game. Drop it into your `mods` folder, plus Fabric API if you're on Fabric. For multiplayer, the server and every player need it too. [[Running a Server]] covers the server side.

## Make a world

1. Hit **Create New World**.
2. On the **World** tab, set **World Type** to **Cubism**.
3. Click **Customize** if you want to pick a seed or change the cube, or just keep the defaults.
4. Hit **Create New World**.

Out of the box you get a Tiny cube, and the game generates all of it before you join. So the first time you fly up and look back, the whole planet's there.

Existing worlds can't be turned into a cube, so you'll need a new one.

## The Customize screen

![The Customize screen](images/customize-screen.png)

The middle shows a preview of the cube for your seed, and you can drag it to spin it. The compass button at the top left turns the face labels (**UP**, **NORTH** and the rest) on and off, so you can tell which face is which. You spawn on UP.

Biomes are on the left and structures on the right, with white rows for what's in this seed and gray for what isn't.

### Hunting for a seed

1. Tick the biomes and structures you want.
2. Hit **Search**, and it starts rolling random seeds.
3. It stops by itself once a seed has everything you ticked. Or hit **Stop** whenever you like, and it keeps the closest seed it found.

The percent next to a ticked row is how many of the tried seeds had it. A red one is why the search is slow, often because it rarely shows up on the same cube as another pick (a frozen river and a warm ocean on a small one, say). Untick a red row and the search goes faster.

Click a green mark in either list to see where that biome or structure sits on the cube.

### Size

The **Size** slider picks how big the cube is:

| Size | Edge length | Strongholds |
|---|---|---|
| Pocket Edition | 7 chunks (112 blocks) | 1 |
| Dwarf Planet | 12 chunks (192 blocks) | 1 |
| Tiny | 24 chunks (384 blocks) | 1 |
| Small | 32 chunks (512 blocks) | 1 |
| Medium | 48 chunks (768 blocks) | 1 |
| Large | 80 chunks (1280 blocks) | 2 |
| Huge | 128 chunks (2048 blocks) | 3 |
| Giant | 256 chunks (4096 blocks) | more |
| Colossal | 512 chunks (8192 blocks) | more |
| Absurd | 4096 chunks (65,536 blocks) | more |
| Basically Infinite | 62,500 chunks (1,000,000 blocks) | more |

Past Huge, the stronghold count grows with the surface of the cube, up to 128. Fortresses and bastions match the stronghold count up to Huge. Smaller cubes don't have room for every structure, and that's what [[Extra Item Sources]] is for.

### Climate

The climate row changes the climate of the whole cube. Cave biomes don't change.

- **Climate: Even** spreads the climate the same way over every face. Switch it to **Climate: Poles** and the two corners where the sun stays low get cold, with the warm places in between.
- **Temp** turns up the heat for more desert and savanna, or turns it down for more snow.
- **Humidity** works the same way for wet and dry biomes.
- **Land** gives you more land or more ocean.

Drag a slider close to what you want, then use the arrow keys to move it 1 at a time. Right-click a slider to set it back to Normal.

### Presets

**Presets** has ready-made searches like **Mushroom Island** and **Temple Tour**. The planet ones (**Desert Planet**, **Frozen Planet**, **Jungle Planet**, **Swamp Planet**, **Badlands Planet** and **Savanna Planet**) also shift the climate of the whole cube, **Polar Planet** uses the Poles climate, and **Ocean World** and **Archipelago** change how much land there is.

## Cube Settings

Click **Cube Settings...** on the Customize screen.

![The Cube Settings screen](images/cube-settings.png)

### Pre-generate

| Value | What happens |
|---|---|
| Off | Chunks generate as you explore. |
| Spawn Face | Your starting face is ready before you join. |
| Whole Cube | All six faces are ready before you join. |

Picking a size sets this for you: **Whole Cube** up to Small, and **Off** on anything bigger. You can still change it after. It only covers the overworld, so the Nether generates as you explore it, same as vanilla.

### Extra Item Sources

On by default, it gives the items a small cube might be missing a second way to get them. Details are on the [[Extra Item Sources]] page.

### Edge Rounding (Experimental)

Rounds off the edges of the cube at the surface. The default is 2 blocks. Go higher and boats can't get over an edge anymore. Underground the edge stays sharp either way, and the Nether always uses the smallest rounding.

### Copy Server Settings

Copies your cube as lines for a server's `server.properties`. See [[Running a Server]].
