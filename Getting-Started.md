## Install

You need:

- Minecraft 26.3.
- Fabric Loader 0.20.1 or later.
- Fabric API.
- Java 25.

Put the Cubism jar and Fabric API in the `mods` folder. For multiplayer, the server and each player need the mod.

## Make a world

1. Open **Create New World**.
2. On the **World** tab, set **World Type** to **Cubism**.
3. Click **Customize** to change the seed and the cube settings. You can also keep the defaults.
4. Click **Create New World**.

With the defaults, you get a Tiny cube, and the game generates all of it before you join. Then the planet is complete when you first look at it from space.

You cannot change an existing world into a cube.

## The Customize screen

![The Customize screen](images/customize-screen.png)

The center of the screen shows a preview of the cube for the seed. Drag the preview to turn it. The **UP**, **WEST** and **NORTH** markers show the direction of each face. You start on the UP face.

The left list has biomes and the right list has structures. A white row is in this seed. A gray row is not.

### Find a seed

1. Tick the biomes and structures that you want.
2. Click **Search**. The game tries random seeds.
3. When a seed has all the ticked items, the search stops. To stop earlier, click **Stop**. The game keeps the closest seed.

The percent next to a ticked row tells how many of the tried seeds had that item. A red 0% means that the search did not find the item in a seed.

Click a green mark in a list to show where that biome or structure is on the cube.

### Presets

Click **Presets** for ready-made searches, for example **Mushroom Island** or **Temple Tour**. The planet presets (**Desert Planet**, **Frozen Planet**, **Jungle Planet**, **Swamp Planet** and **Badlands Planet**) also change the climate of the whole cube.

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

On a small cube, some structures do not generate at all. See [[Extra Item Sources]].

### Temperature and Humidity

These sliders move the climate of the whole cube. A hot setting gives more deserts and savannas. A cold setting gives more snow. To set the two sliders back to Normal, click the **Climate** button on the preview. Cave biomes do not change with the climate.

### Pre-generate

| Value | Result |
|---|---|
| Off | Chunks generate when you explore. |
| Spawn Face | The face where you start generates before you join. |
| Whole Cube | All six faces generate before you join. |

When you pick a size, Pre-generate changes to fit it. Tiny and Small get **Whole Cube**. Medium, Large and Huge get **Spawn Face**. You can change it after you pick the size.

### Extra Item Sources

On by default. It gives a second source to the items that can be missing from a small cube. Vanilla loot does not change. See [[Extra Item Sources]].

### Edge Rounding (Experimental)

This setting rounds the edges of the cube at the surface. The default is 2 blocks. We test the mod at this value.

Larger values break these things:

- Boats cannot go over an edge. Water on the rounded part flows toward the center of the face.
- Under the surface, caves and lakes meet the edge in a straight cut. The rounding stops at the surface.
- The Nether does not use this setting. Its edges always have the smallest rounding.
