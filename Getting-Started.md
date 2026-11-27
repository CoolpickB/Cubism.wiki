## Install

You'll need:

- Minecraft 26.3
- Fabric Loader 0.20.1 or newer
- Fabric API
- Java 25

Drop Cubism and Fabric API into your `mods` folder. For multiplayer, the server and every player need it.

## Make a world

1. Hit **Create New World**.
2. On the **World** tab, set **World Type** to **Cubism**.
3. Click **Customize** if you want to pick a seed or change the cube. The defaults are fine too.
4. Hit **Create New World**.

Out of the box you get a Tiny cube, and the game generates all of it before you join. So the first time you fly up and look back, the whole planet's there.

You can't turn an existing world into a cube. It has to be a new one.

## The Customize screen

![The Customize screen](images/customize-screen.png)

The middle shows a preview of the cube for your seed. Drag it to spin it. The **UP**, **WEST** and **NORTH** labels tell you which face is which, and you spawn on UP.

Biomes are on the left, structures on the right. White rows are in this seed, gray ones aren't.

### Hunting for a seed

1. Tick the biomes and structures you want.
2. Hit **Search**, and it starts rolling random seeds.
3. It stops by itself once a seed has everything you ticked. Or hit **Stop** whenever you like, and it keeps the closest seed it found.

The percent next to a ticked row is how many of the tried seeds had it. A red 0% means none of them did (yet).

Click a green mark in either list to see where that biome or structure sits on the cube.

### Presets

**Presets** has ready-made searches like **Mushroom Island** and **Temple Tour**. The planet ones (**Desert Planet**, **Frozen Planet**, **Jungle Planet**, **Swamp Planet**, **Badlands Planet** and **Savanna Planet**) also shift the climate of the whole cube.

## Cube Settings

Click **Cube Settings...** on the Customize screen.

![The Cube Settings screen](images/cube-settings.png)

### Cube Size

| Size | Edge length | Strongholds, fortresses and bastions |
|---|---|---|
| Tiny | 24 chunks (384 blocks) | 1 of each |
| Small | 32 chunks (512 blocks) | 1 of each |
| Medium | 48 chunks (768 blocks) | 1 of each |
| Large | 80 chunks (1280 blocks) | 2 of each |
| Huge | 128 chunks (2048 blocks) | 3 of each |

Smaller cubes don't have room for every structure. That's what [[Extra Item Sources]] is for.

### Temperature and Humidity

These push the climate of the whole cube around. Turn up the heat for more desert and savanna, or turn it down for more snow. The **Climate** button on the preview snaps both back to Normal. Cave biomes ignore all of this.

### Pre-generate

| Value | What happens |
|---|---|
| Off | Chunks generate as you explore. |
| Spawn Face | Your starting face is ready before you join. |
| Whole Cube | All six faces are ready before you join. |

Picking a size sets this for you: **Whole Cube** on Tiny and Small, **Spawn Face** on Medium, Large and Huge. You can still change it after.

### Extra Item Sources

On by default. It gives the items a small cube might be missing a second way to get them, and leaves vanilla loot alone. Details on the [[Extra Item Sources]] page.

### Edge Rounding (Experimental)

Rounds off the edges of the cube at the surface. The default is 2 blocks, and that's what we test with. Go higher and some things break:

- Boats can't get over an edge, because water on the rounded part flows back toward the middle of the face.
- Underground, caves and lakes still meet the edge in a straight cut. The rounding only happens at the surface.
- The Nether ignores this setting and always uses the smallest rounding.
