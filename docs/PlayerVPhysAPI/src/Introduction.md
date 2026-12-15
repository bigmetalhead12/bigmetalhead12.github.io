# Player Verlet Physics API

<p align="center">
  <img src="../images/vphys_player_logo.png" alt="Player VPhys Logo" width="200">
</p>

Welcome to the official guide for the **Player Verlet Physics API** (**Player VPhys** for short).
## What is this?
**Player VPhys** is a standalone API mod for *Majora's Mask: Recompiled* that brings **real-time physics** to *custom player models*.

Normally, parts of a custom player model like ponytails, capes, coats, scarves, or hanging belts either stay stiff or follow fixed animations. With Player VPhys, those parts react naturally as you play, where they swing when you turn, trail behind you when you run, and collide with your player model's body instead of clipping straight through it.

As this is an **API mod**, you do not have to write or maintain a physics engine inside your own player model mod. You simply have to install the Player VPhys API mod in your Majora's Mask: Recomp client, and your mod should interact with it to run all the physics for you.

## Who Is This Made For?

This API was built for **Zelda64 player modelers** using the [MM branch for the Fast64 tool](https://github.com/Yanis002/fast64/tree/mm_dev). 

## Why Was This Made?
For *Ocarina of Time* and *Majora's Mask* modding scenes, true real-time physics mods have been an ongoing project. If a modeler wanted flowing hair, a moving coat, or dangling accessories, they usually had to fake the motion with basic tricks. 

Player VPhys was made as a first real attempt to getting real-time physics working, through Majora's Mask: Recomp. The goal is to take care of all the complicated physics math behind the scenes so modelers can focus more on designing player models and easily give them real-time physics.

## Where to Get This API

You can grab the latest version of Player VPhys from either of the links below:

- **Thunderstore:** [Download Player VPhys on Thunderstore](YOUR_THUNDERSTORE_LINK_HERE)
- **GitHub:** [Download Player VPhys on GitHub](YOUR_GITHUB_LINK_HERE)

## What This Guide Will Teach You

This book walks you step-by-step through everything you need to use Player VPhys for your own player model mods. This includes:

- How the physics system works (chains, bones, gravity, and colliders).
- How to set up and rig your physics parts alongside **Fast64**.
- How to connect your player model to the Player VPhys API.
- How to tune the physics settings for your player model.