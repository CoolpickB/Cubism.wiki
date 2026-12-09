## Install

You'll need:

- Minecraft 26.3
- Fabric Loader 0.20.1 or newer
- Fabric API
- Java 25

Drop Cubism and Fabric API into your `mods` folder. For multiplayer, the server and every player need it too.

## Make a world

1. Hit **Create New World**.
2. On the **World** tab, set **World Type** to **Cubism**.
3. Click **Customize** if you want to pick a seed or change the cube, or just keep the defaults.
4. Hit **Create New World**.

Out of the box you get a Tiny cube, and the game generates all of it before you join. So the first time you fly up and look back, the whole planet's there.

Existing worlds can't be turned into a cube, so you'll need a new one.

## The Customize screen

![The Customize screen](images/customize-screen.png)

The middle shows a preview of the cube for your seed, and you can drag it to spin it. The compass button at the top left turns the **UP**, **WEST** and **NORTH** labels on and off (they're off in the screenshot), so you can tell which face is which. You spawn on UP.

Biomes are on the left and structures on the right, with white rows for what's in this seed and gray for what isn't.

### Hunting for a seed

1. Tick the biomes and structures you want.
2. Hit **Search**, and it starts rolling random seeds.
3. It stops by itself once a seed has everything you ticked. Or hit **Stop** whenever you like, and it keeps the closest seed it found.

The percent next to a ticked row is how many of the tried seeds had it. A red one is stalling the search: either no seed had it, or plenty of seeds had everything else and still missed it. If two of your picks almost never share a cube (say, a frozen river and a warm ocean on a small one), both go red, and unticking either one gets the search moving.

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

These push the climate of the whole cube around: turn up the heat for more desert and savanna, or turn it down for more snow. The **Climate** button on the preview snaps both back to Normal, and cave biomes ignore all of this.

### Pre-generate

| Value | What happens |
|---|---|
| Off | Chunks generate as you explore. |
| Spawn Face | Your starting face is ready before you join. |
| Whole Cube | All six faces are ready before you join. |

Picking a size sets this for you: **Whole Cube** on Tiny and Small, **Spawn Face** on Medium, Large and Huge. You can still change it after. It only covers the overworld, so the Nether generates as you explore it, same as vanilla.

### Extra Item Sources

On by default, it gives the items a small cube might be missing a second way to get them and leaves vanilla loot alone. Details are on the [[Extra Item Sources]] page.

### Edge Rounding (Experimental)

Rounds off the edges of the cube at the surface. The default is 2 blocks, which is what we test with, and going higher breaks a few things:

- Boats can't get over an edge, because water converges at the edge and flows into itself.
- Underground, caves and lakes still meet the edge in a straight cut, since the rounding only happens at the surface.
- The Nether ignores this setting and always uses the smallest rounding.
