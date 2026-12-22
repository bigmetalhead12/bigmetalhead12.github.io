# Why Verlet Integration?
This page explains how real-time game physics generally runs in games, how *Ocarina of Time* and *Majora's Mask* originally handled movement, and why Verlet integration is a strong fit for Zelda64 player models.

## How Real-Time Game Physics Works
Generally speaking, real-time physics systems simplify the math and run a four-step loop every frame on a physics actor (or part of the player model that is to operate with real-time physics):

1. **Apply Forces:** Add up everything pushing or pulling on each point, such as gravity and player movement.
2. **Update Positions:** Move each point forward based on its current motion.
3. **Solve Constraints:** Fix anything that moved out of bounds. For example, if your physics actor is a player model's ponytail, make sure a ponytail's chain of points stays attached to the head and maintains its original length.
4. **Resolve Collisions:** Check if any point moved inside a solid shape (like the player model's torso or head) and push it back outside so it does not clip through the model.

Games also avoid testing hair or cloth against every single triangle of a 3D character. Instead, they place simple invisible shapes, such as usually **spheres** and **capsules**, around the body and check collisions against those shapes.

## Common Ways Games Simulate Hair and Cloth

Here are some of the most notable physics systems that can be used in a game codebase:

- **Full Physics Engines (Jolt, PhysX, etc.):** These external engines are built to simulate whole worlds of solid objects, vehicles, ragdolls, etc. I avoided using external physics engines to prevent unnecessary setup and preformance overheads.
- **Spring-Mass System:** This is a system where points of a physics actor are linked by virtual springs that pull back harder the farther they stretch. A common example case for this would be for hair.
<div style="text-align: center;">
    <iframe width="560" height="315" src="https://www.youtube.com/embed/BXRIQHvU9Fs" title="Spring-Mass System Explanation" frameborder="0" allowfullscreen></iframe>
</div>

- **Position-Based and Bone-Chain Solvers (Verlet, PBD, etc.):** Instead of relying on stiff spring forces, these methods directly adjust point positions to keep lengths and collisions valid. They are cheap, effective, and easy to tie to a player model's skeleton.
<div style="text-align: center;">
    <iframe width="560" height="315" src="https://www.youtube.com/embed/-GWTDhOQU6M" title="Spring-Mass System Explanation" frameborder="0" allowfullscreen></iframe>
</div>

## Why Adding Physics to Ocarina of Time and Majora's Mask Was Difficult
Even after modding moved from N64 hardware to PC ports like *Ship of Harkinian* and *Majora's Mask: Recompiled*, getting real-time physics onto custom player models remained a difficult hurdle in Zelda64 modding.

### The 21-Limb Hurdle

Even when observing the more classic method of using `.zobj` to mod player models of Link, all player model modding methods are limited to Link's original 21-limb skeleton.

All of Link's vanilla animations expect those exact 21 limbs to be in the player model's skeleton. On top of that, the game's animation system (`SkelAnime`) only plays back pre-made keyframe rotations. It has no built-in cloth, hair, or spring-bone physics system. Even in vanilla *Majora's Mask*, the closest thing to reactive movement on Link is the physics on the Bunny Hood and Great Fairy Mask. There is no general-purpose physics or framework that modelers can easily rely on to attach custom physics-based actors to existing player models.

### How Modders Tried to Fake Physics

Because the base engine offered no reliable physics solver and no room for extra bones on Link's main skeleton, modelers had to rely on workarounds:

- **Rigging everything solid:** Modelers were generally limited to attaching long hair, capes, coats, and straps directly to Link's skeleton's head, torso, or waist limbs. This kept models compatible with every vanilla animation, but soft parts stayed completely rigid.
- **Using the Hat Limb (`PLAYER_LIMB_HAT`):** Link's cap already has its own dedicated limb with baked fake-physics animations. Many modelers rigged body parts like a ponytail to the `PLAYER_LIMB_HAT` so they would move automatically. While useful, this only gave you **one** moving bone, which forces the attached model part to move like a short pointed cap.
- **Splitting coats and skirts across the legs:** For long coats, dresses, or tunics, modelers often split or weighted the lower fabric onto Link's different limbs (like torso and thigh limbs) so the cloth would open up when Link ran. This prevented (or came close to preventing) the legs from poking through a solid clothing mesh, but the fabric mesh still moved stiffly with the thighs instead of swinging with momentum. Said fabric also tended to stretch or clip during different animations like climbing or rolling anyway.

### Why True Real-Time Physics Took Extra Work

PC ports removed the N64's CPU and memory limits, yet adding true real-time physics to a player model still meant solving several additional math and coding problems:

- **Bypassing the 21-limb limit:** Multi-bone ponytails, flowing cloth, and hanging straps cannot live inside Link's fixed 21-limb skeleton without breaking vanilla animations. They have to be exported as separate skeletons or custom actors, anchored to Link's skeleton's limbs during drawing function calls, and rotated every frame to match Link's skeleton's orientation in the world space.
- **20 FPS gameplay vs. high-FPS rendering:** Even on modern PC ports, *Majora's Mask* runs its core gameplay loop at 20 FPS while renderers like RT64 interpolates the framerate up to 60 FPS or higher. This 20 FPS system is a limitation because physics are very frame-reliant, where having more native frames would provide a more accurate physics display. Conversely, having less native frames means that the physics would become less accurate. This rule means that custom physics code has to update the physics of target models smartly with its given 20 FPS while trying to simulate physics in a 60 FPS game so that physics-based movements do not behave improperly (e.g. unexpected clipping).
- **Gameplay edge cases:** Real-time physics has to work with sudden room warps, cutscenes, and actions that suddenly change the orientation of the player model.

Although originally baked into my [Jackie player model mod](https://github.com/bigmetalhead12/MMJackieModRedux)'s code, the physics codebase was extracted and generalized into a single API, called the [**Player VPhys API**](https://github.com/bigmetalhead12/MMPlayerVerletPhysAPI), that other modelers can utilize for their own physics-based player models. With this API, modelers can set up and tune physics-based player models without having to build a physics engine or codebase themselves.

# Okay, so What is Verlet Integration Anyway and Why Use It?
**Verlet integration** is an old math method created in *1967* by physicist Loup Verlet to simulate moving particles. In *2000*, programmer Thomas Jakobsen popularized it in game development for *Hitman: Codename 47*, showing how it could run real-time ragdolls and cloth on modest hardware.

Verlet stands out because it ignores the more complex and unstable parts of traditional physics while still producing nearly-accurate physics.

## 1. Simplified Usage of Velocity
Traditional physics code manipulates both the affected point's **position** and its **velocity** simultaneously. For example, every time a rope pulls a point or a collision stops it, you have to update both values at the same time, or the math can drift and go wrong.

Verlet does not rely on the point's inherent velocity, as it only primarily relies on the point's position:
- Where the point is **this frame** (current position)
- Where the point was **last frame** (previous position)

The difference between those two spots (current position - previous position) *is* the point's velocity. That keeps the core physics movement steps down to about **three parts**:

- **Momentum** carries over naturally from frame to frame.
- **Net force** is just multiplying or dividing that movement by a single value.
- **Loading new scenes** are easy to handle, as it only really requires setting the previous position as the current position in a new scene.

## 2. Simple Distance Constraints
To build a player model's physics actor (e.g. ponytail or loose cloth), Verlet physics connects a chain of the physics actor's points (or limbs) with fixed assigned lengths. If two limbs in that chain drift too far apart or too close together, the solver directly moves them back to their exact assigned length.

Running that short adjustment loop a few times per frame keeps the chain of limbs stable without using additional components such as stiff spring forces, even in a low frame-rate game like Ocarina of Time or Majora's Mask.

To make a wide coat or cape instead of separate strands, you simply link neighboring chains side-by-side with horizontal distance constraints (or lateral ties) so the whole surface moves together.

## 3. Implementation with Colliders
When a physics actor's limb moves inside the actor's sphere or capsule collider, Verlet physics does not need complex bounce equations. It simply pushes the limb straight out to the collider's surface. Because velocity is calculated from the limb's new position on the next frame, the limb naturally stops moving inward and slides cleanly along the surface.

## 4. Manipulating 3D Skeleton Bones
Players never see the simulated limbs of the physics actors themselves. After Verlet updates the point positions each frame, **Player VPhys** rotates your player model's physics actor's actual 3D bones so each bone aims from its starting point to the next point in the chain.

## Why Verlet Was Used Player VPhys
- **Relatively Low Computational Cost** Each chain is just a small array of 3D points updated with basic vector math, which involves no heavy engine to exeucte the physics math.
- **Stable at Low FPS:** Directly correcting positions of physics actors' limbs keeps chains predictable even with large frame steps or fast player animations.
- **Easy to Implement:** The math is short, readable in plain C, and controlled by a small set of clear settings, such as gravity, solver iterations, and collider sizes.