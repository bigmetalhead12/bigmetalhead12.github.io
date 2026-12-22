# Prerequisites and Mod Setup

Before you rig a physics model or write any actor code, make sure your tools, mod template, and dependencies are set up properly. Once you have these things set up, you will be ready to start on your physics-based player model project.

## What You Need Before Starting
Make sure you have the following installed and working on your setup:

- **[Majora's Mask: Recompiled](https://github.com/Zelda64Recomp/Zelda64Recomp/releases/tag/v1.2.2)** (v1.2.2 or newer)
- **Blender** with the [MM branch of Fast64](https://github.com/Yanis002/fast64/tree/mm_dev) installed
- **A working player model mod project** based on [MMRecompModTemplate](https://github.com/Zelda64Recomp/MMRecompModTemplate) (with `make` and `RecompModTool` already able to compile a `.nrm` file)

## Required Mod Dependencies

Player VPhys works alongside **ProxySaw's Custom Actor API** so your physics parts can spawn as standalone custom skeletons next to Link's skeleton. Your mod needs both of these APIs:

1. **Player VPhys API** (`mm_player_vphys_api`): [Thunderstore] | [GitHub]
2. **ProxySaw's Custom Actor API** (`ProxyMM_CustomActor`): [Thunderstore](https://thunderstore.io/c/zelda-64-recompiled/p/ProxyMM/CustomActor/)

## Step 1: Install the API Mods in Your Game Client

Players will need both API mods installed in *Majora's Mask: Recompiled*:

1. Download the `.nrm` files for **Player VPhys API** and **ProxySaw's Custom Actor API**.
2. Open *Majora's Mask: Recompiled* and go to the **Mods** menu.
3. Drag and drop both `.nrm` files into the window and make sure they are enabled.

## Step 2: Add the API Headers to Your Mod Project

To let your C code call functions from both APIs, place their public header files inside your mod's `include/` folder:

- `player_vphys_api.h` (from the Player VPhys API's [`include_in_dependents` folder](https://github.com/bigmetalhead12/MMPlayerVerletPhysAPI/blob/main/include_in_dependents/player_vphys_api.h))
- `proxymm_custom_actor.h` (from [ProxySaw's Custom Actor API codebase](https://github.com/garrettjoecox/ProxyMM_RecompMods/blob/main/include/proxymm_custom_actor.h))

Your project folder should look similar to this:

```text
YourPlayerMod/
├── mod.toml
├── Makefile
├── include/
│   ├── player_vphys_api.h
│   └── proxymm_custom_actor.h
└── src/
    └── (your character and custom actor (.c/.h) files)
```

## Step 3: Add Both Dependencies to `mod.toml`

Open your mod's `mod.toml` file and add both mod IDs to the dependencies list:

```
dependencies = [
    ...,
    "mm_player_vphys_api",
    "ProxyMM_CustomActor",
]
```

*(If your mod already lists other dependencies, such as `MM_EZ_Text_Replacer_API`, keep them in the list and just add those two lines anywhere on the list.)*

Listing them in `mod.toml` tells Majora's Mask: Recompiled to load both API mods before your mod starts, so every imported physics and custom-actor function is ready when the game runs.

## Step 4: Include the Headers in Your Custom Actor Code

When you create a new `.c` file for your physics-based custom actor (for example, src/z_ponytail.c), include both headers at the top:

```
#include "proxymm_custom_actor.h"
#include "player_vphys_api.h"
```

Because `player_vphys_api.h` automatically declares all of Player VPhys's structs and `RECOMP_IMPORT` functions, you do not need to copy any physics `.c` files into your own mod.

## Step 5: Run a Quick Build Check

Before moving on to actually implementing physics with the API, do a quick check if you have everything set up properly.

In your project directory, open up your terminal and run `make` and `RecompModTool` on your mod project:

- If it compiles with zero errors, your headers and mod.toml dependencies are wired up correctly.

- If you get a message saying your player_vphys_api.h or proxymm_custom_actor.h cannot be found, double-check that both files are inside `include/` and spelled exactly as written above.

At this point, if nothing went wrong, you should be ready to move on to the real thing. The next step is rigging and exporting your physics model in Blender with Fast64.