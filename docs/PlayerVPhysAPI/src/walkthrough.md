# Walkthrough
This section walks through **three** types of physics actors you can build with **Player VPhys**, using *[Jackie Mod Redux](https://github.com/bigmetalhead12/MMJackieModRedux)* as the reference project.

<div style="display: flex; justify-content: center; align-items: center; gap: 16px; flex-wrap: wrap; margin: 1.5em 0;">
  <img src="images/jackie_example.png" alt="Physics actor model preview" style="max-width: 46%; min-width: 240px; height: auto;">
  <img src="images/jackie_phys.gif" alt="Physics actor in-game demo" style="max-width: 46%; min-width: 240px; height: auto;">
</div>

> **Before you start:**
> - Finish the [Prerequisites & Setup](./RereqAndSetup.md) page first. Make sure `player_vphys_api.h` is in your mod's `include/` folder and **Player VPhys** is listed as a dependency in your `mod.toml`.
> - These guides assume you already know how to rig and export a custom Flex Skeleton using **Fast64** in Blender. They do not cover modeling or basic Fast64 exporting, though each walkthrough points out the exact limb names and values you need from your exported `.h` and `.c` files.

Each walkthrough builds on the last, so start with Walkthrough 1 even if your goal is a cape or coat:

1. **[Walkthrough 1: Ponytail](./walkthrough1_ponytail.md)**: This walkthrough covers a **single chain** attached to the player model's head (`PLAYER_LIMB_HEAD`). This is the simplest place to start, as it covers basic custom actor creation, stationary attachment to the head (`PHYS_FIRST_BONE_ROTATE_FROM_PINNED`), and simple neck colliders. Use this design for ponytails, braids, scarves, ribbons, tails, etc.
2. **[Walkthrough 2: Belt Strap Hook](./walkthrough2_beltstraphooks.md)**: This walkthrough covers **two independent hanging chains** attached to Link's torso (`PLAYER_LIMB_TORSO`). This introduces managing multiple chains in one actor. This type of attachment also shows when to create a physics object that is not a stationary attachment but a chain-like/loose attachment (`PHYS_FIRST_BONE_ROTATE_XY`) instead. Use this pattern for loose straps hanging by a chain, pouches, or other hanging accessories.
3. **[Walkthrough 3: Overcoat](./walkthrough3_overcoat.md)**: This walkthrough covers a **multi-chain cloth setup** (in Jackie's overcoat's case, 21 chains attached to the player model's torso (`PLAYER_LIMB_TORSO`)). This type of physics object also adds sideways distance limits to keep neighboring chains connected, substeps for smoother and more accurate collisions to reduce clipping, rotation-limit presets, and conditional colliders for animations like rolling, climbing, and riding Epona. Use this pattern for coats, capes, cloaks, and skirts.