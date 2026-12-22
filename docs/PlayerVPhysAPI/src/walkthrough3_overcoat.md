# Walkthrough 3: Overcoat 

In this walkthrough, you will set up a physics actor with **21 vertical chains sharing one single root limb**, attached to the player model's torso (`PLAYER_LIMB_TORSO`).

Compared to the two-chain belt strap hooks in Walkthrough 2, this example has many more chains and sets them up differently: instead of hanging down the back of the player model in one direction, the 21 chains wrap all the way around the waist and legs (from the front-left opening, around the left hip, across the back, around the right hip, to the front-right opening). Because there are 196 limbs across 21 chains, filling out the enums and offset arrays is more tedious, but the underlying code structure is the exact same pattern used in Walkthroughs 1 and 2.

Compared to the belt strap hooks in Walkthrough 2, this example introduces five new features of Player VPhys:
- Per-chain outward directions (`cloth_chains`): Because the chains surround the waist and legs rather than only hanging off the back, each chain sets its own outward direction (forward, left, backward, or right) so it bends away from the body instead of clipping inward into the legs.
- Sideways cloth connections (`PhysSideConnection`): This ties neighboring chains together row by row (160 lateral connections in total) so the 21 chains move as one continuous sheet of cloth instead of 21 separate strips, while leaving the front opening untied.
- Substeps with interpolated colliders (`OVERCOAT_SUBSTEPS`): The substeps feature splits each frame into 3 physics substeps and smoothly moves all 8 sphere colliders between frames so fast leg swings do not pass through the cloth. Considering that Majora's Mask is a 20 FPS game, having 3 physics substeps in each frame would make the physics be like the one in a 60 FPS environment.
- Conditional sphere colliders (`SWITCH_SETTINGS_WHEN`, `DISAPPEAR_WHEN`, `APPEAR_WHEN`): Resizes, disables, or spawns specific colliders during specific, chosen animations (e.g. fast Epona riding, Kamaro's Dance, spin attacks, rolling, and forward sword stabs).
- Animation-end resets (`pendingResetPreset`) and rigid yaw bypass (`OVERCOAT_MAX_YAW`): Resets the coat cleanly right after extreme animations finish (rolling, ledge climbing, sword rebounds, mounting Epona) and carries turns faster than 75 degrees per frame rigidly so sudden spins (e.g. directly turning back) do not tangle the cloth.

> **Source Reference**: Every code example on this page is adapted directly from [z_overcoat.h](https://github.com/bigmetalhead12/MMJackieModRedux/blob/main/src/z_overcoat.h) and [z_overcoat.c](https://github.com/bigmetalhead12/MMJackieModRedux/blob/main/src/z_overcoat.c) in Jackie Mod Redux, which was updated to use the standalone [`player_vphys_api.h`](https://github.com/bigmetalhead12/MMPlayerVerletPhysAPI/blob/main/include_in_dependents/player_vphys_api.h) header. The overall file structure and hook order match `z_overcoat.c` directly.

> Note: Because the overcoat has 196 limbs, repetitive middle entries in the tables are shortened with `// ...` comments here. Check [z_overcoat.h](https://github.com/bigmetalhead12/MMJackieModRedux/blob/main/src/z_overcoat.h) and [z_overcoat.c](https://github.com/bigmetalhead12/MMJackieModRedux/blob/main/src/z_overcoat.c) in the Jackie Mod Redux repo for the full lists.


## Step 0: Check your Fast64 export (e.g. `gOvercoatSkel.h` and `gOvercoatSkel.c` for Jackie)

Open the `.h` and `.c` files that Fast64 exported for your multi-chained cloth model (in Jackie's case, `gOvercoatSkel.h` and `gOvercoatSkel.c`).

Notice how all 21 chains live under one shared root limb (`ROOTLIMB`). In Jackie's export, the chains are listed sequentially in three groups:
- `BACKLIMB` (`A`-`I`, 9 limbs)
- `LEFTLIMB0` through `LEFTLIMB9` (9 limbs `A` through `I` each, except the longer left hip panel `LEFTLIMB5`, which has 12 limbs `A` through `L`)
- `RIGHTLIMB0` through `RIGHTLIMB9` (9 limbs `A` through `I` each, except the longer right hip panel `RIGHTLIMB5`, which also has 12 limbs `A` through `L`)

From your generated files, you need:
1. **The skeleton symbol and limb count** from your generated `.h` file (in Jackie's case, `gOvercoatSkel.h`):

```c
extern FlexSkeletonHeader gOvercoatSkel;
#define GOVERCOATSKEL_GOVERCOATSKEL_ROOTLIMB_POS_LIMB 0
#define GOVERCOATSKEL_GOVERCOATSKEL_ROOTLIMB_ROT_LIMB 1
#define GOVERCOATSKEL_GOVERCOATSKEL_BACKLIMBA_LIMB 2
#define GOVERCOATSKEL_GOVERCOATSKEL_BACKLIMBB_LIMB 3
// ... through GOVERCOATSKEL_GOVERCOATSKEL_BACKLIMBI_LIMB (10)
#define GOVERCOATSKEL_GOVERCOATSKEL_LEFTLIMB0A_LIMB 11
// ... through GOVERCOATSKEL_GOVERCOATSKEL_LEFTLIMB9I_LIMB
// ... through GOVERCOATSKEL_GOVERCOATSKEL_RIGHTLIMB9I_LIMB (196)
#define GOVERCOATSKEL_NUM_LIMBS 197
```

2. The `StandardLimb` joint offsets from your generated `.c` file (in Jackie's case, `gOvercoatSkel.c`):
```c
StandardLimb gOvercoatSkelLimb_000 = { { 0, 7, 3626 },     1, 255, NULL }; // Shared root
StandardLimb gOvercoatSkelLimb_001 = { { 0, -32, -319 },   2,  10, ... };  // BackLimba (pinned)
StandardLimb gOvercoatSkelLimb_002 = { { 0, 0, -224 },     3, 255, ... };  // BackLimbb
// ...
StandardLimb gOvercoatSkelLimb_010 = { { -144, -32, 317 }, 11, 19, ... };  // LeftLimb0a (pinned)
StandardLimb gOvercoatSkelLimb_011 = { { 0, 0, -224 },     12, 255, ... }; // LeftLimb0b
// ... through gOvercoatSkelLimb_195 (RightLimb9i)
```

Notice how each chain's first (`A`) limb has a different `{ x, y, z }` offset around the waist (for example, `{ 0, -32, -319 }` in the back, `{ -144, -32, 317 }` at the front-left opening, and `{ 395, -32, -44 }` at the outer left hip), while every limb below `A` hangs downward along -Z (`{ 0, 0, -224 }`). Player VPhys uses these offsets both for bone lengths and to compute the resting width between neighboring chains.

## Step 1: Create your new physics actor's `.h` file (e.g. `z_overcoat.h` for Jackie)

Create your physics actor's `.h` file and place them in your project's `src` directory (in Jackie's case, it's `src/z_overcoat.h`). `z_overcoat.h` follows the exact same layout as `z_beltStrapHook.h`, with two notable additions in the Overcoat struct:
- `prevSpheres` and `targetSpheres` arrays so Player VPhys can interpolate the colliders across substeps.
- `pendingResetPreset` for handling different types of resets for different animations.

```c
#ifndef Z_OVERCOAT_H
#define Z_OVERCOAT_H

#include "ultra64.h"
#include "global.h"
#include "gOvercoatSkel.h"
#include "player_vphys_api.h"   // Standalone Player VPhys API header

#define OVERCOAT_CHAIN_COUNT 21             // Number of vertical chains surrounding the waist
#define OVERCOAT_CAPSULE_CAPACITY 10        // Max active capsules (Define after making your capsule colliders)
#define OVERCOAT_SUBSTEP_COLLIDER_COUNT 8   // Number of sphere colliders interpolated across substeps (Define after making your sphere colliders)

// Stores the player's velocity and rotation for the overcoat's Verlet simulation
PhysPlayer gOvercoatPhysPlayer;

// StandardLimbs generated by Fast64 in gOvercoatSkel.c (000 = shared root, 001..195 = cloth limbs)
extern StandardLimb gOvercoatSkelLimb_000;
extern StandardLimb gOvercoatSkelLimb_001;
// ... declare every StandardLimb through gOvercoatSkelLimb_195
extern StandardLimb gOvercoatSkelLimb_195;

// Enum for every physics limb, matching the exact order in gOvercoatSkel.c:
// 1 shared root limb -> BackLimb (A-I) -> LeftLimb0..9 -> RightLimb0..9
typedef enum OvercoatBodyPart {
    OVERCOAT_BODYPART_ROOT,             // Shared root limb attached to PLAYER_LIMB_TORSO
    OVERCOAT_BODYPART_BACKLIMB_A,       // Back chain first limb (pinned)
    OVERCOAT_BODYPART_BACKLIMB_B,
    // ... through OVERCOAT_BODYPART_BACKLIMB_I
    OVERCOAT_BODYPART_LEFTLIMB0_A,      // Left chain 0 first limb (front-left opening, pinned)
    // ... through OVERCOAT_BODYPART_LEFTLIMB0_I
    // ... repeat for LEFTLIMB1 through LEFTLIMB9 (LEFTLIMB5 runs A through L)
    OVERCOAT_BODYPART_RIGHTLIMB0_A,     // Right chain 0 first limb (front-right opening, pinned)
    // ... through OVERCOAT_BODYPART_RIGHTLIMB9_I (RIGHTLIMB5 runs A through L)
    OVERCOAT_BODYPART_MAX               // Total physics limbs (196)
} OvercoatBodyPart;

// Enum for every physics bone (each bone connects two consecutive limbs)
// Each chain starts with a bone from the shared ROOT to its first pinned limb (195 total)
typedef enum Overcoat_BoneIndex {
    OVERCOAT_BONE_ROOT_BACKLIMB_A,      // Shared root -> BackLimb A
    OVERCOAT_BONE_BACKLIMB_A_BACKLIMB_B,
    // ... through OVERCOAT_BONE_BACKLIMB_H_BACKLIMB_I
    OVERCOAT_BONE_ROOT_LEFTLIMB0_A,     // Shared root -> LeftLimb0 A
    OVERCOAT_BONE_LEFTLIMB0_A_LEFTLIMB0_B,
    // ... repeat for all 21 chains through OVERCOAT_BONE_RIGHTLIMB9_H_RIGHTLIMB9_I
    OVERCOAT_BONE_MAX                   // Total physics bones (195)
} Overcoat_BoneIndex;

// Custom actor struct for the overcoat
typedef struct Overcoat {
    Actor actor;                                // Standard MM actor header (world pos, rotation, scale)
    SkelAnime skelAnime;                        // Holds the Fast64 skeleton and animation draw state
    Vec3s jointTable[GOVERCOATSKEL_NUM_LIMBS];  // Per-limb rotations written by Player VPhys each frame
    Vec3s morphTable[GOVERCOATSKEL_NUM_LIMBS];  // Required by SkelAnime_InitFlex
    Vec3f bodyPartsPos[OVERCOAT_BODYPART_MAX];  // Saved world positions of each physics limb per frame
    PhysObject physics;                         // Main Player VPhys state object for this actor

    // Previous-frame and current-frame sphere collider snapshots; used for substep interpolation
    PhysSphereCollider prevSpheres[OVERCOAT_SUBSTEP_COLLIDER_COUNT];
    PhysSphereCollider targetSpheres[OVERCOAT_SUBSTEP_COLLIDER_COUNT];

    // Preset to use for the next shape rebuild
    const PhysChainRotationPreset* pendingResetPreset;

    // Reset tracking flags
    u8 wasTransformingIntoGiant;
    u8 wasGiant;
    u8 wasKamaroDancing;

    // Working memory storages for physics-related calculations owned by this actor and handed to Player VPhys during Init
    Vec3f prevPins[OVERCOAT_BODYPART_MAX];      // Pinned limb positions from the previous frame
    Vec3f targetPins[OVERCOAT_BODYPART_MAX];    // Pinned limb target positions for the current frame
    f32 targetLengths[OVERCOAT_BONE_MAX];       // Scaled target length for each bone this frame
    Vec3f outwardDirs[OVERCOAT_CHAIN_COUNT];    // Calculated outward direction per chain
    u8 outwardReady[OVERCOAT_CHAIN_COUNT];      // Tracks whether each chain's outward direction is valid
    PhysCapsuleCollider preparedCapsules[OVERCOAT_CAPSULE_CAPACITY];    // Active capsules rebuilt each frame

    // Actual physics limb/bone structs and pointer tables passed into Player VPhys functions
    PhysLimb limbs[OVERCOAT_BODYPART_MAX];
    PhysBone bones[OVERCOAT_BONE_MAX];
    PhysLimb* physLimbs[OVERCOAT_BODYPART_MAX];
    PhysBone* physBones[OVERCOAT_BONE_MAX];
} Overcoat;

void Overcoat_Init(Actor* thisx, PlayState* play);
void Overcoat_Destroy(Actor* thisx, PlayState* play);
void Overcoat_Update(Actor* thisx, PlayState* play);
void Overcoat_Draw(Actor* thisx, PlayState* play);

u8 Overcoat_IsFastRidingOrSpurring(Player* player);
u8 Overcoat_IsKamaroDancing(Player* player);
u8 Overcoat_IsMountingEpona(Player* player);
u8 Overcoat_IsInFirstPerson(PlayState* play, Player* player);
u8 Overcoat_IsRolling(Player* player);
u8 Overcoat_IsClimbingFromLedge(Player* player);
u8 Overcoat_IsSpinAttacking(Player* player);
u8 Overcoat_IsSpinAttackCanceling(Player* player);

#endif
```

> Help: If you're using Jackie's overcoat as a direct reference for your project, be sure to replace `gOvercoatSkel.h` and `GOVERCOATSKEL_NUM_LIMBS` with your Fast64 header and limb count, and add or remove entries in `OvercoatBodyPart` and `Overcoat_BoneIndex` to match how many bones your model's chain has.

## Step 2: Configure physics, offsets, and colliders in your new multi-chain physics actor's `.c` file (e.g. `z_overcoat.c` for Jackie)

Create your physics actor's `.c` file and place it in your project's `src` directory (in Jackie's case, this is `src/z_overcoat`).c`. At this point, you should be taking Fast64 joint offsets from `gOvercoatSkel.c`.

In your `.c` file, you should start with your includes, macros, and Fast64 joint offsets.

```c
#include "z_overcoat.h"
#include "proxymm_custom_actor.h"
#include "math.h"

// Set macros here
#define GRAVITY     -5.f                // Downward gravity force applied each frame
#define LIMB_MASS   0.2f                // Base mass for each cloth limb
#define COLLISION_FACTOR    50          // Total constraint/collision solver iterations per frame

// Cloth & substep settings
#define OVERCOAT_SIDE_ROW_COUNT 8       // Number of unpinned rows tied sideways (B through I)
#define OVERCOAT_SIDE_CONNECTION_COUNT ((OVERCOAT_CHAIN_COUNT - 1) * OVERCOAT_SIDE_ROW_COUNT)   // 20 pairs * 8 rows = 160 sideways connections
#define OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT 3 // Top 3 bones of each chain cannot bend inward into the body
#define OVERCOAT_EXIT_SEARCH_STEPS 10   // Steps used to push a clipped limb back outside a collider
#define OVERCOAT_SUBSTEPS 3             // Split each frame into 3 physics substeps to simulate 60 fps physics in 20 fps game
#define OVERCOAT_SIDE_BASE_SLACK  0.05f // Base 5% stretch allowed between neighboring chains
#define OVERCOAT_SIDE_ROW_SLACK   0.15f // +15% extra stretch per row down so the lower hem can flare out

// Player turns larger than 75 degrees in one frame are carried rigidly instead of flinging the coat
#define OVERCOAT_MAX_YAW    75.f

// Sphere collider radii (for default and various temporary anim-specific collider settings e.g. fast Epona riding, and roll/stab)
#define OVERCOAT_LIMB_COLLIDER_RADIUS            0.3f
#define LEFTTHIGH_COLLIDER_DEFAULT_RADIUS        3.9f
#define RIGHTTHIGH_COLLIDER_DEFAULT_RADIUS       3.9f
#define LEFTTHIGH_FRONT_COLLIDER_DEFAULT_RADIUS  3.75f
#define RIGHTTHIGH_FRONT_COLLIDER_DEFAULT_RADIUS 3.75f
#define LEFTLEG_COLLIDER_DEFAULT_RADIUS          3.3f
#define RIGHTLEG_COLLIDER_DEFAULT_RADIUS         3.3f
#define LEFTTHIGH_COLLIDER_FAST_RIDE_RADIUS      4.f
#define RIGHTTHIGH_COLLIDER_FAST_RIDE_RADIUS     4.f
#define LEFTLEG_COLLIDER_FAST_RIDE_RADIUS        2.f
#define RIGHTLEG_COLLIDER_FAST_RIDE_RADIUS       2.f
#define TORSO_COLLIDER_DEFAULT_RADIUS            4.0f
#define TORSO_COLLIDER_SMALL_RADIUS              2.f
#define ROLL_COLLIDER_DEFAULT_RADIUS             4.5f

// Rendering setting and root jointTable indices
#define MIN_CAMERA_DISTANCE 10.0f
#define FIRST_PERSON_VIEW_MODE 6
#define FLAGS ACTOR_FLAG_UPDATE_CULLING_DISABLED
#define OVERCOAT_ROOT_POS 0             // Overcoat root bone position index in jointTable
#define OVERCOAT_ROOT_ROT 1             // Overcoat root bone rotation index in jointTable

// Joint offsets copied directly from gOvercoatSkel.c, indexed by OvercoatBodyPart in z_overcoat.h
static const Vec3s overcoat_defaultJointPos[OVERCOAT_BODYPART_MAX] = {
    [OVERCOAT_BODYPART_BACKLIMB_A] = { 0, -32, -319 },
    [OVERCOAT_BODYPART_BACKLIMB_B] = { 0, 0, -224 },
    // ... copy all 195 non-root limb offsets from gOvercoatSkel.c
    [OVERCOAT_BODYPART_RIGHTLIMB9_I] = { 0, 0, -224 },
};
```

Next, phys chains need to be set up to represent the phys limbs of the overcoat. In Jackie's case, this overcoat should have 21 phys chains (called `cloth_chains` here) that wrap around Jackie's hips and legs. But in the case of this overcoat, pay close attention to how `cloth_chains` is ordered and directed.
1. Take note of the order of the phys chains' definitions. Even though `OvercoatBodyPart` starts with `BACKLIMB`, `cloth_chains` lists the chains in continuous order around the waist: `LEFTLIMB0` (front-left edge) → around the left hip → `BACKLIMB` (center back) → around the right hip → `RIGHTLIMB0` (front-right edge). `PhysObject_InitSideConnections()` relies on this exact order to tie each chain to its physical neighbor.
2. Take note of how every chain's outward directions (`outwardForward` and `outwardSide`) are defined. In Jackie's overcoat's case...
    - the front panel's phys chains (`LEFTLIMB0`-`LEFTLIMB4`, `RIGHTLIMB4`-`RIGHTLIMB0`) point forward (`1.f`, `0.f`). 
    - the side hip panels' phys chains (`LEFTLIMB5`, `RIGHTLIMB5`) point to the left or right respectively (`0.f`, `1.f` and `0.f` and `-1.f`). 
    - the back panel's phys chains (`LEFTLIMB6`-`LEFTLIMB9`, `BACKLIMB`, `RIGHTLIMB9`-`RIGHTLIMB6`) all point backward (`-1.f`, `0.f`).

```c
// Define all independent phys chains in here
// Format: { OvercoatBodyPart's 1st non-root pinned limb, limb count (excluding root limb), startBone, 
// forward direction of overcoat's Fast64 model, left direction of overcoat's Fast64 model, 
// number of top bones with no inward rotation }
static const PhysLimbChain cloth_chains[OVERCOAT_CHAIN_COUNT] = {
    // Front-left panels (outward = forward away from thighs)
    { OVERCOAT_BODYPART_LEFTLIMB0_A,   9, OVERCOAT_BONE_ROOT_LEFTLIMB0_A,   1.f,  0.f, OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT },
    { OVERCOAT_BODYPART_LEFTLIMB1_A,   9, OVERCOAT_BONE_ROOT_LEFTLIMB1_A,   1.f,  0.f, OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT },
    { OVERCOAT_BODYPART_LEFTLIMB2_A,   9, OVERCOAT_BONE_ROOT_LEFTLIMB2_A,   1.f,  0.f, OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT },
    { OVERCOAT_BODYPART_LEFTLIMB3_A,   9, OVERCOAT_BONE_ROOT_LEFTLIMB3_A,   1.f,  0.f, OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT },
    { OVERCOAT_BODYPART_LEFTLIMB4_A,   9, OVERCOAT_BONE_ROOT_LEFTLIMB4_A,   1.f,  0.f, OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT },

    // Left hip side panel (12 limbs long; outward = directly left)
    { OVERCOAT_BODYPART_LEFTLIMB5_A,  12, OVERCOAT_BONE_ROOT_LEFTLIMB5_A,   0.f,  1.f, OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT },

    // Back-left panels -> Center back -> Back-right panels (outward = backward)
    { OVERCOAT_BODYPART_LEFTLIMB6_A,   9, OVERCOAT_BONE_ROOT_LEFTLIMB6_A,  -1.f,  0.f, OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT },
    { OVERCOAT_BODYPART_LEFTLIMB7_A,   9, OVERCOAT_BONE_ROOT_LEFTLIMB7_A,  -1.f,  0.f, OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT },
    { OVERCOAT_BODYPART_LEFTLIMB8_A,   9, OVERCOAT_BONE_ROOT_LEFTLIMB8_A,  -1.f,  0.f, OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT },
    { OVERCOAT_BODYPART_LEFTLIMB9_A,   9, OVERCOAT_BONE_ROOT_LEFTLIMB9_A,  -1.f,  0.f, OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT },
    { OVERCOAT_BODYPART_BACKLIMB_A,    9, OVERCOAT_BONE_ROOT_BACKLIMB_A,   -1.f,  0.f, OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT },
    { OVERCOAT_BODYPART_RIGHTLIMB9_A,  9, OVERCOAT_BONE_ROOT_RIGHTLIMB9_A, -1.f,  0.f, OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT },
    { OVERCOAT_BODYPART_RIGHTLIMB8_A,  9, OVERCOAT_BONE_ROOT_RIGHTLIMB8_A, -1.f,  0.f, OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT },
    { OVERCOAT_BODYPART_RIGHTLIMB7_A,  9, OVERCOAT_BONE_ROOT_RIGHTLIMB7_A, -1.f,  0.f, OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT },
    { OVERCOAT_BODYPART_RIGHTLIMB6_A,  9, OVERCOAT_BONE_ROOT_RIGHTLIMB6_A, -1.f,  0.f, OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT },

    // Right hip side panel (12 limbs long; outward = directly right)
    { OVERCOAT_BODYPART_RIGHTLIMB5_A, 12, OVERCOAT_BONE_ROOT_RIGHTLIMB5_A,  0.f, -1.f, OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT },

    // Front-right panels (outward = forward away from thighs)
    { OVERCOAT_BODYPART_RIGHTLIMB4_A,  9, OVERCOAT_BONE_ROOT_RIGHTLIMB4_A,  1.f,  0.f, OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT },
    { OVERCOAT_BODYPART_RIGHTLIMB3_A,  9, OVERCOAT_BONE_ROOT_RIGHTLIMB3_A,  1.f,  0.f, OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT },
    { OVERCOAT_BODYPART_RIGHTLIMB2_A,  9, OVERCOAT_BONE_ROOT_RIGHTLIMB2_A,  1.f,  0.f, OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT },
    { OVERCOAT_BODYPART_RIGHTLIMB1_A,  9, OVERCOAT_BONE_ROOT_RIGHTLIMB1_A,  1.f,  0.f, OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT },
    { OVERCOAT_BODYPART_RIGHTLIMB0_A,  9, OVERCOAT_BONE_ROOT_RIGHTLIMB0_A,  1.f,  0.f, OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT }
};
```

Declare the array that holds your sideways ties between neighboring phys chains. In Jackie's case, it would be 160 neighboring connections between overcoat phys chains. You do not need to fill this array by hand, as `PhysObject_InitSideConnections()` populates it automatically later from `cloth_chains` and the Fast64 joint offsets.

```c
// This is to carry the sideways connections between the involved phys chains.
static PhysSideConnection overcoat_sideConnections[OVERCOAT_SIDE_CONNECTION_COUNT];
```

## Step 3: Set up conditional colliders, capsule pairs, rotation presets, and `PhysObjectDef`

In Walkthroughs 1 and 2, every collider used `PHYS_COLLIDER_CONSTANT`, meaning each sphere stayed active with the same offset and radius across every animation. On a wrap-around cloth model that surrounds the player model's waist and legs, a single fixed collider layout is not always enough, as certain animations (like riding Epona, rolling, or spinning) move the player model's limbs into extreme poses where a fixed collider can pinch the cloth or let phys limbs of the physics actor clip through.

To handle this exceptional case, Player VPhys supports three conditional collider behaviors alongside `PHYS_COLLIDER_CONSTANT`:
- `PHYS_COLLIDER_SWITCH_SETTINGS_WHEN`: Collider stays active on every frame, but switches to an alternate offset and radius whenever a condition (like when a certain animation is currently playing) check returns true.
- `PHYS_COLLIDER_DISAPPEAR_WHEN`: Collider stays active by default, but turns off completely whenever a condition (like when a certain animation is currently playing) check returns true.
- `PHYS_COLLIDER_APPEAR_WHEN`: Collider stays off by default (`defaultSettings = NULL`), and turns on only when a condition (like when a certain animation is currently playing) check returns true.

In Jackie's case, the overcoat uses 8 sphere colliders across the player model's thighs, shins, and torso, covering all three conditional behaviors:
- The back thigh, shin, and torso colliders use `PHYS_COLLIDER_SWITCH_SETTINGS_WHEN` to shift and resize during fast Epona riding, Kamaro's Dance, or spin attacks.
- The front thigh colliders use `PHYS_COLLIDER_DISAPPEAR_WHEN` so they turn off during fast Epona riding and spurring.
- An extra torso-area collider uses `PHYS_COLLIDER_APPEAR_WHEN` so it only turns on during rolling or forward sword stabs.

```c
// Example 1 (SWITCH_SETTINGS_WHEN): Left back thigh shifts and resizes during fast Epona riding
PhysSphereSettings overcoat_leftBackThighDefault = {
    .localOffset = { 0.f, 175.f, -40.f },
    .tempRadius = LEFTTHIGH_COLLIDER_DEFAULT_RADIUS
};
PhysSphereSettings overcoat_leftBackThighRiding = {
    .localOffset = { -550.f, 200.f, -50.f },
    .tempRadius = LEFTTHIGH_COLLIDER_FAST_RIDE_RADIUS
};
PhysColliderCondition overcoat_fastRidingCondition = {
    .customCheck = Overcoat_IsFastRidingOrSpurring
};
PhysSphereAltSettingsAndCondition overcoat_leftBackThighAlternatives[] = {
    { .settings = &overcoat_leftBackThighRiding, .condition = &overcoat_fastRidingCondition }
};
PhysSphereCollider overcoat_leftThighBackCollider = { 0 };

// Example 2 (DISAPPEAR_WHEN): Left front thigh turns off during fast Epona riding
PhysSphereSettings overcoat_leftFrontThighDefault = {
    .localOffset = { 0.f, -100.f, -30.f },
    .tempRadius = LEFTTHIGH_FRONT_COLLIDER_DEFAULT_RADIUS
};
PhysSphereAltSettingsAndCondition overcoat_frontThighDisableConditions[] = {
    // settings = NULL because disappearing does not need alternate settings
    { .settings = NULL, .condition = &overcoat_fastRidingCondition }
};
PhysSphereCollider overcoat_leftThighFrontCollider = { 0 };

// Example 3 (APPEAR_WHEN): Extra torso collider spawns only while rolling or forward stabbing
PhysSphereSettings overcoat_rollSettings = {
    .localOffset = { -600.f, 0.f, 0.f },
    .tempRadius = ROLL_COLLIDER_DEFAULT_RADIUS
};
PhysColliderCondition overcoat_rollingCondition     = { .customCheck = Overcoat_IsRolling };
PhysColliderCondition overcoat_forwardStabCondition = { .customCheck = Overcoat_IsForwardStabbing };
PhysSphereAltSettingsAndCondition overcoat_rollAlternatives[] = {
    { .settings = &overcoat_rollSettings, .condition = &overcoat_rollingCondition },
    { .settings = &overcoat_rollSettings, .condition = &overcoat_forwardStabCondition }
};
PhysSphereCollider overcoat_rollCollider = { 0 };

// (Define right back thigh, right front thigh, left/right shin, and torso colliders the same way)

// Register all sphere colliders with their parent player limbs along with their behavior
PhysSphereColliderEntry overcoat_colliderEntries[] = {
    {
        .collider = &overcoat_leftThighBackCollider,
        .limbIndex = PLAYER_LIMB_LEFT_THIGH,
        .behavior = PHYS_COLLIDER_SWITCH_SETTINGS_WHEN,
        .defaultSettings = &overcoat_leftBackThighDefault,
        .altSettingsAndConditions = overcoat_leftBackThighAlternatives,
        .altSettingsAndConditionsCount = sizeof(overcoat_leftBackThighAlternatives) /
                                         sizeof(overcoat_leftBackThighAlternatives[0])
    },
    // ... rightThighBackCollider (PLAYER_LIMB_RIGHT_THIGH, PHYS_COLLIDER_SWITCH_SETTINGS_WHEN)
    {
        .collider = &overcoat_leftThighFrontCollider,
        .limbIndex = PLAYER_LIMB_LEFT_THIGH,
        .behavior = PHYS_COLLIDER_DISAPPEAR_WHEN,
        .defaultSettings = &overcoat_leftFrontThighDefault,
        .altSettingsAndConditions = overcoat_frontThighDisableConditions,
        .altSettingsAndConditionsCount = sizeof(overcoat_frontThighDisableConditions) /
                                         sizeof(overcoat_frontThighDisableConditions[0])
    },
    // ... rightThighFrontCollider (PLAYER_LIMB_RIGHT_THIGH, DISAPPEAR_WHEN)
    // ... leftLegCollider / rightLegCollider (PLAYER_LIMB_LEFT_SHIN / RIGHT_SHIN, PHYS_COLLIDER_SWITCH_SETTINGS_WHEN)
    // ... torsoCollider (PLAYER_LIMB_TORSO, PHYS_COLLIDER_SWITCH_SETTINGS_WHEN)
    {
        .collider = &overcoat_rollCollider,
        .limbIndex = PLAYER_LIMB_TORSO,
        .behavior = PHYS_COLLIDER_APPEAR_WHEN,
        .defaultSettings = NULL,        // Off by default until rolling or forward stabbing
        .altSettingsAndConditions = overcoat_rollAlternatives,
        .altSettingsAndConditionsCount = sizeof(overcoat_rollAlternatives) /
                                         sizeof(overcoat_rollAlternatives[0])
    }
};

// Automatically counts how many colliders are in overcoat_colliderEntries.
// (total array size in bytes / size of one entry), so you don't have to update a hardcoded number
int overcoat_colliderEntryCount = sizeof(overcoat_colliderEntries) /
                                  sizeof(overcoat_colliderEntries[0]);

// Capsule connections built from the 8 spheres above.
// Note: A capsule is only active on frames where both endpoint spheres are enabled.
static PhysSphereCollider* overcoat_potentialCapsulePairs[][2] = {
    // Across the thighs
    { &overcoat_leftThighBackCollider,   &overcoat_rightThighBackCollider },
    { &overcoat_leftThighFrontCollider,  &overcoat_rightThighFrontCollider },

    // Left thigh to left shin, and right thigh to right shin
    { &overcoat_leftThighFrontCollider,  &overcoat_leftLegCollider },
    { &overcoat_leftThighBackCollider,   &overcoat_leftLegCollider },
    { &overcoat_rightThighFrontCollider, &overcoat_rightLegCollider },
    { &overcoat_rightThighBackCollider,  &overcoat_rightLegCollider },

    // Diagonal thigh-to-opposite-shin capsules (stops cloth from slipping between the legs)
    { &overcoat_rightThighFrontCollider, &overcoat_leftLegCollider },
    { &overcoat_leftThighFrontCollider,  &overcoat_rightLegCollider },

    // Standalone spheres (identical endpoints)
    { &overcoat_torsoCollider,           &overcoat_torsoCollider },
    { &overcoat_rollCollider,            &overcoat_rollCollider }
};

// Spheres whose positions and radii are smoothly interpolated across the 3 substeps
static PhysSphereCollider* overcoat_interpolatedSpheres[OVERCOAT_SUBSTEP_COLLIDER_COUNT] = {
    &overcoat_leftThighBackCollider,
    &overcoat_rightThighBackCollider,
    &overcoat_leftThighFrontCollider,
    &overcoat_rightThighFrontCollider,
    &overcoat_leftLegCollider,
    &overcoat_rightLegCollider,
    &overcoat_torsoCollider,
    &overcoat_rollCollider,
};

// Active-animation rotation presets (resetAngle, upperChainLimAngle, lowerChainLimAngle)
static const PhysChainRotationPreset overcoat_defaultRotation       = { -15.0f,  0.f,  0.f };
static const PhysChainRotationPreset overcoat_kamaroRotation        = {  30.0f, 89.f, 89.f };
static const PhysChainRotationPreset overcoat_spinRotation          = { -15.0f, 89.f, 89.f };
static const PhysChainRotationPreset overcoat_fastRideRotation      = {  30.0f, 30.f, 30.f };
static const PhysChainRotationPreset overcoat_giantMaskOffRotation  = {  -5.0f, 89.f, 89.f };

// Pending reset animation-end presets (assigned to this->pendingResetPreset in Overcoat_Update)
static const PhysChainRotationPreset overcoat_eponaMountEndRotation = { -25.0f,  30.f,  30.f };
static const PhysChainRotationPreset overcoat_rollEndRotation       = { -30.0f, -30.f, -30.f };
static const PhysChainRotationPreset overcoat_reboundEndRotation    = { -15.0f,   0.f,   0.f };
static const PhysChainRotationPreset overcoat_ledgeEndRotation      = { -15.0f, -15.f, -15.f };

// (See the definitions for the animation condition functions in z_overcoat.c)

// Condition checks paired with active-animation presets (checked in order every frame)
static const PhysChainRotationPresetEntry overcoat_rotationEntries[] = {
    { Overcoat_IsKamaroDancing,       &overcoat_kamaroRotation },
    { Overcoat_IsSpinAttacking,       &overcoat_spinRotation },
    { Overcoat_IsSpinAttackCanceling, &overcoat_spinRotation },
    { Overcoat_IsFastRiding,          &overcoat_fastRideRotation },
    { Overcoat_IsTakingGiantMaskOff,  &overcoat_giantMaskOffRotation }
};

//  Physics definition for describing the overcoat physics object
static const PhysObjectDef overcoat_physDef = {
    .chains = cloth_chains,                                 // Array defining the overcoat's 21 phys chains
    .chainCount = OVERCOAT_CHAIN_COUNT,                     // Total number of chains (21 chains sharing one root)
    .defaultJointPos = overcoat_defaultJointPos,            // Fast64 limb offsets used to compute each bone's target length
    .limbCount = OVERCOAT_BODYPART_MAX,                     // Total physics limbs (196 physics limbs)
    .rootLimb = OVERCOAT_BODYPART_ROOT,                     // Index of the shared root limb that anchors all 21 phys chains
    .boneCount = OVERCOAT_BONE_MAX,                         // Total bones linking consecutive limbs across all 21 chains (195)
    .rootPosIndex = OVERCOAT_ROOT_POS,                      // jointTable index storing the actor's root position (0)
    .rootRotIndex = OVERCOAT_ROOT_ROT,                      // jointTable index storing the actor's root rotation (1)
    .baseMass = LIMB_MASS,                                  // Base mass used to scale each limb's weight down the chain
    .collisionRadius = OVERCOAT_LIMB_COLLIDER_RADIUS,       // Small sphere radius around each physics limb for collider checks
    .substeps = OVERCOAT_SUBSTEPS,                          // Number of simulation slices per frame (3 = three substeps per frame, 1 = no substeps)
    .iterBudget = COLLISION_FACTOR,                         // Total constraint-solving passes run each frame (higher = firmer chains)
    .exitSearchSteps = OVERCOAT_EXIT_SEARCH_STEPS,          // Search steps used to push a trapped limb back outside overlapping colliders
    .maxYawDegrees = OVERCOAT_MAX_YAW,                      // Max per-frame Y-axis turn simulated before carrying extra rotation rigidly
    .playerAttachmentLimb = PLAYER_LIMB_TORSO,              // Player skeleton limb that this actor's shared root attaches to torso limb
    .rootXOffset = -16384,                                  // -90 deg binary-angle offset so the Fast64 root aligns with the torso limb
    .negateRootZ = 1,                                       // 1 = negate captured limb X rotation when assigning root Z (matches torso orientation)
    .firstBoneRotation = PHYS_FIRST_BONE_ROTATE_FROM_PINNED,    // Stationary base attachment mode
    .gravity = GRAVITY,                                     // Downward pull applied to every unpinned limb each frame
    .solveOnResetFrame = 1,                                 // Run one solver pass on reset frames
    .defaultRotation = &overcoat_defaultRotation,           // Fallback rotation/reset preset when no entry in rotationEntries matches
    .rotationEntries = overcoat_rotationEntries,            // Table of animation-based condition checks and presets
    .rotationEntryCount = sizeof(overcoat_rotationEntries) /
                          sizeof(overcoat_rotationEntries[0]),
};
```

## Step 4: Register and spawn the custom actor

Use ProxySaw's Custom Actor API to register your actor's profile (in Jackie's case, `Overcoat_Profile`) on startup, then spawn your actor whenever the player initializes.

```c
ActorProfile Overcoat_Profile = {
    ACTOR_ID_MAX,
    ACTORCAT_ITEMACTION,
    FLAGS,
    GAMEPLAY_KEEP,
    sizeof(Overcoat),
    Overcoat_Init,
    Overcoat_Destroy,
    Overcoat_Update,
    Overcoat_Draw,
};

s16 CUSTOM_ACTOR_OVERCOAT = ACTOR_ID_MAX;
Overcoat* gPlayerOvercoat = NULL;
PlayState* gPlayStateOvercoat = NULL;

// Runs once when the game boots: registers our custom actor profile and saves its new actor ID
RECOMP_CALLBACK("*", recomp_on_init) void Overcoat_OnRecompInit() {
    CUSTOM_ACTOR_OVERCOAT = CustomActor_Register(&Overcoat_Profile);
}

// Runs whenever the player initializes in a scene: spawns one overcoat actor if none exists yet
RECOMP_HOOK("Player_Init") void Overcoat_on_player_init(Actor* thisx, PlayState* play) {
    if (gPlayerOvercoat == NULL) {
        Actor_SpawnAsChildAndCutscene(&play->actorCtx, play, CUSTOM_ACTOR_OVERCOAT,
                                      -367.0f, 0.0f, -245.0f, 0, 0x8000, 0, 0, 0, 0, 0);
    }
}
```

## Step 5: Hook Player_Draw and update/reset your physics object

In your actor's `Init` function (in Jackie's case, `Overcoat_Init`), connect your struct's backing arrays to `this->physics`, initialize the Fast64 Flex Skeleton, and call Player VPhys's setup functions.

Unlike in the first two walkthroughs, however, there are two other things to note for the overcoat actor specifically. Inside your actor's `Init` function, a multi-chain actor wires up two extra sets of fields on `this->physics`:
- **Substep collider interpolation (`interpolated`, `prevSpheres`, `targetSpheres`, `interpolatedCount`)**: This tells Player VPhys which sphere colliders to smoothly move between frames across your substeps.
- **Sideways connections (`connections`, `connectionCount`)**: This links your sideways connections array, then calls `PhysObject_InitSideConnections()` right after `PhysObject_Init()` so every neighboring chain pair gets its rest distance and stretch limit automatically. Pass `0` for `wrapAround` to leave an opening (e.g. open coat or cape), or `1` to connect the last chain back to the first (e.g. closed skirt or dress).

In Jackie's case, `Overcoat_Init` connects all 8 interpolated spheres and calls `PhysObject_InitSideConnections()` with `wrapAround = 0` so the front of the overcoat stays open:

```c
void Overcoat_Init(Actor* thisx, PlayState* play) {
    Player* player = GET_PLAYER(play);
    Overcoat* this = (Overcoat*)thisx;

    thisx->room = -1;                   // Keep actor alive across room transitions
    this->wasTransformingIntoGiant = 0;
    this->wasGiant = 0;
    this->wasKamaroDancing = 0;

    // Connect this overcoat's buffers, substep colliders, and sideways ties to PhysObject
    this->physics = (PhysObject){
        .def = &overcoat_physDef,
        .needsReset = 1,
        .physLimbs = this->physLimbs,
        .physBones = this->physBones,
        .bodyPartsPos = this->bodyPartsPos,
        .simHistory.ready = 0,
        .attachment.axesReady = 0,
        .prevPins = this->prevPins,
        .targetPins = this->targetPins,
        .targetLengths = this->targetLengths,
        .outwardDirs = this->outwardDirs,
        .outwardReady = this->outwardReady,
        .preparedCapsules = this->preparedCapsules,
        .interpolated = overcoat_interpolatedSpheres,       // Spheres interpolated across substeps
        .prevSpheres = this->prevSpheres,
        .targetSpheres = this->targetSpheres,
        .interpolatedCount = OVERCOAT_SUBSTEP_COLLIDER_COUNT,
        .connections = overcoat_sideConnections,            // 160 lateral cloth ties
        .connectionCount = OVERCOAT_SIDE_CONNECTION_COUNT,
        .colliderEntries = overcoat_colliderEntries,
        .colliderEntryCount = overcoat_colliderEntryCount,
        .potentialPairs = overcoat_potentialCapsulePairs,
        .potentialPairCount = sizeof(overcoat_potentialCapsulePairs) /
                              sizeof(overcoat_potentialCapsulePairs[0]),
    };

    // 1. Point this->physics at the actor's limb and bone arrays
    PhysObject_BindLimbsAndBones(&this->physics, this->limbs, this->bones);
    // 2. Clear pending reset preset and apply initial rotation limits
    this->pendingResetPreset = NULL;
    PhysObject_UpdateRotationSettings(&this->physics, player, player->transformation == PLAYER_FORM_HUMAN,
        this->pendingResetPreset);
    // 3. Apply default offsets and radii to the active colliders
    PhysCol_InitSphereColliderEntries(overcoat_colliderEntries, overcoat_colliderEntryCount);

    gPlayerOvercoat = this;
    gPlayStateOvercoat = play;

    // 4. Match Link's 0.01 scale and initialize the Fast64 Flex Skeleton
    Actor_SetScale(&this->actor, 0.01f);
    SkelAnime_InitFlex(play, &this->skelAnime, &gOvercoatSkel, NULL,
        this->jointTable, this->morphTable, GOVERCOATSKEL_NUM_LIMBS);

    // 5. Capture Link's starting position/velocity and initialize all 21 Verlet chains
    Verlet_InitPhysPlayer(&gOvercoatPhysPlayer, player);
    PhysObject_Init(&this->physics, &this->actor, &player->actor, this->skelAnime.jointTable,
        player->bodyPartsPos[PLAYER_BODYPART_HEAD], gOvercoatPhysPlayer.curr_vel);

    // 6. Calculate the 160 sideways connections between neighboring phys chains.
    // 0 = leave the front opening untied (open coat); 1 = close front part (e.g. closed skirt/dress)
    PhysObject_InitSideConnections(&this->physics, overcoat_sideConnections,
        OVERCOAT_SIDE_CONNECTION_COUNT, OVERCOAT_SIDE_ROW_COUNT, OVERCOAT_SIDE_BASE_SLACK, 
        OVERCOAT_SIDE_ROW_SLACK, 0);
}

void Overcoat_Destroy(Actor* thisx, PlayState* play) {
    gPlayerOvercoat = NULL;
}
```

## Step 6: Hook `Player_Draw` to capture and solve every frame

The `Player_Draw` and `Player_PostLimbDrawGameplay` hooks in here work the exact same way as in Walkthroughs 1 and 2. Inside your actor's Update function, a wrap-around cloth model typically needs more than a single basic reset check because sudden full-body animations can leave the cloth wrapped around the legs. 

Player VPhys supports three reset patterns you can combine as needed:

1. **Animation-end soft resets (`PHYS_RESET_SOFT`)**: This tracks whether an animation was playing on the previous frame. When said animation ends, assign a pending `pendingResetPreset` and set `needsReset = PHYS_RESET_SOFT` so the phys chains rebuild smoothly around the player model.
2. **Animation-start soft resets (`PHYS_RESET_SOFT`)**: This triggers a soft reset on the first frame when a specific animation starts so the phys chains immediately match the new pose.
3. **Short hard-reset windows (`PHYS_RESET_HARD`)**: This holds `PHYS_RESET_HARD` for a couple of frames when the player model snaps to a new position. This type of reset also ignores colliders and sideways limits of the physics object on those reset frames so the snap does not fling the cloth into the legs.

In Jackie's case, `Overcoat_Update` has the following reset scenarios:
- Animation-end resets for:
    - rolling
    - ledge climbing 
    - sword rebounds
- Animation-start resets for:
    - Kamaro's Dance
    - Epona fast riding
    - taking off the Giant's Mask
- Hard reset window for:
    - 2 frames after mounting Epona finishes

```c
// Select active, disabled, or alternate collider settings before the player draws
RECOMP_HOOK("Player_Draw") void Overcoat_on_Player_Draw(Actor* thisx, PlayState* play) {
    Player* player = GET_PLAYER(play);
    if (thisx != &player->actor || gPlayerOvercoat == NULL) {
        return;
    }

    PhysCol_ApplySphereColliderEntries(overcoat_colliderEntries, overcoat_colliderEntryCount, player);
}

// Capture the torso attachment pose and all thigh/shin/torso collider world positions
RECOMP_HOOK("Player_PostLimbDrawGameplay") void Overcoat_on_Player_PostLimbDrawGameplay(
    PlayState* play, s32 limbIndex, Gfx** dList1, Gfx** dList2, Vec3s* rot, Actor* actor) {
    Player* player = GET_PLAYER(play);
    if (actor != &player->actor || gPlayerOvercoat == NULL) {
        return;
    }

    PhysObject_OnPlayerLimbDraw(&gPlayerOvercoat->physics, limbIndex);
}

void Overcoat_Update(Actor* thisx, PlayState* play) {
    Player* player = GET_PLAYER(play);
    Overcoat* this = (Overcoat*)thisx;

    // 1. Soft reset when target animation ends (rolling)
    u8 currRolling = Overcoat_IsRolling(player);
    if (Overcoat_WasRollingInPrevFrame && !currRolling) {
        this->pendingResetPreset = &overcoat_rollEndRotation;
        this->physics.needsReset = PHYS_RESET_SOFT;
    }
    Overcoat_WasRollingInPrevFrame = currRolling;

    // 2. Soft reset when target animation starts (Kamaro Dance)
    u8 currKamaro = Overcoat_IsKamaroDancing(player);
    if (!Overcoat_WasKamaroDancingInPrevFrame && currKamaro) {
        this->physics.needsReset = PHYS_RESET_SOFT;
    }
    Overcoat_WasKamaroDancingInPrevFrame = currKamaro;

    // 3. Hard reset when animation target animation ends (Mount Epona, 2 frame delay)
    u8 currMountingEpona = Overcoat_IsMountingEpona(player);
    if (Overcoat_WasMountingEponaInPrevFrame && !currMountingEpona &&
        (player->stateFlags1 & PLAYER_STATE1_800000)) {
        Overcoat_EponaMountResetFrames = 2;
    }
    if (Overcoat_EponaMountResetFrames > 0) {
        this->pendingResetPreset = &overcoat_eponaMountEndRotation;
        this->physics.needsReset = PHYS_RESET_HARD;
        Overcoat_EponaMountResetFrames--;
    }
    Overcoat_WasMountingEponaInPrevFrame = currMountingEpona;

    // (Add matching start/end checks for ledge climbing, Epona fast riding, sword rebounds, and Giant's 
    // Mask transformations. See z_overcoat.c for full function)

    // Keep a reset queued during first-person view or non-human forms
    if (player->transformation != PLAYER_FORM_HUMAN || Overcoat_IsInFirstPerson(play, player)) {
        this->physics.needsReset = PHYS_RESET_SOFT;
    }

    // Despawn the overcoat when the player finishes transforming into a non-human form
    if (player->transformation != PLAYER_FORM_HUMAN && gPlayerOvercoat != NULL &&
        player->actor.draw == NULL) {
        Actor_Kill(&this->actor);
        gPlayerOvercoat = NULL;
        return;
    }

    // Apply either the pending reset preset or the active animation preset
    PhysObject_UpdateRotationSettings(&this->physics, player, player->transformation == PLAYER_FORM_HUMAN,
        this->pendingResetPreset);
}
```
> Note: For some of the functions omitted from this block, you can copy the functions directly from [z_overcoat.c](https://github.com/bigmetalhead12/MMJackieModRedux/blob/main/src/z_overcoat.c) in Jackie Mod Redux.

## Step 7: Update and render

Just like in Walkthroughs 1 and 2, run the physics update and draw your skeleton inside `RECOMP_HOOK_RETURN("Player_Draw")` (leaving the actor's own `Draw` function empty so the cloth model still renders during Song of Time cutscenes). If your actor uses `pendingResetPreset` in Step 6, check `frameResult` right after `PhysObject_UpdatePose()`. Once `PhysObject_UpdatePose()` returns `PHYS_OBJECT_FRAME_RESET_AND_SOLVED`, set `this->pendingResetPreset = NULL` so the pending reset preset does not keep overriding normal rotation limits on later frames.

In Jackie's case, `main_Draw_Overcoat_with_Physics` runs the overcoat's physics update, clears `pendingResetPreset` after a reset succeeds, and draws the skeleton with `CustomPlayerActor_DrawFlexOpa` like this:

```c
RECOMP_HOOK_RETURN("Player_Draw") void main_Draw_Overcoat_with_Physics(void) {
    if (gPlayerOvercoat == NULL || gPlayStateOvercoat == NULL) {
        return;
    }

    Player* player = GET_PLAYER(gPlayStateOvercoat);
    PlayState* play = gPlayStateOvercoat;

    // Only draw when human and not mid-transformation
    if (player->transformation == PLAYER_FORM_HUMAN &&
        player->actor.draw != NULL &&
        !(player->stateFlags2 & PLAYER_STATE2_20000000)) {
        Overcoat* this = gPlayerOvercoat;

        // Hide the overcoat in first-person view and queue a reset for when exiting
        if (Overcoat_IsInFirstPerson(play, player)) {
            this->physics.needsReset = 1;
            return;
        }

        // Advance physics only when the game is not paused
        if (play->pauseCtx.state == 0) {
            PhysSphereCollider* activePairs[OVERCOAT_CAPSULE_CAPACITY][2];

            // Run Verlet on overcoat chains, resolve collisions against colliders, and write jointTable rotations
            PhysObjectFrameResult frameResult = PhysObject_UpdatePose(&this->physics, &this->actor, player,
                &gOvercoatPhysPlayer, this->skelAnime.jointTable, activePairs
            );

            // Skip drawing this frame if the torso pose was not ready to rebuild the chains yet
            if (frameResult == PHYS_OBJECT_FRAME_SKIPPED) {
                return;
            }

            // Clear the pending animation-end reset preset once the coat has rebuilt
            if (frameResult == PHYS_OBJECT_FRAME_RESET_AND_SOLVED) {
                this->pendingResetPreset = NULL;
            }
        }

        // Render the Fast64 skeleton with the updated jointTable and Link's hit/jinx effects
        CustomPlayerActor_DrawFlexOpa(play, player, &this->actor, &this->skelAnime);
    }
}

// Unused: drawing is handled in main_Draw_Overcoat_with_Physics()
void Overcoat_Draw(Actor* thisx, PlayState* play) {
}
```

## Quick tuning reference
- Higher values of `OVERCOAT_SUBSTEPS` (set to `3` by default) prevent Jackie's fast leg swings from clipping through the cloth at a small CPU cost (while `1` disables substepping) 
- Changing `COLLISION_FACTOR` (`iterBudget`) (currently set to `50`) changes the total constraint and collision iterations split across substeps. Raise this value if limbs stretch or dip into capsules more than you're willing to tolerate.
- `OVERCOAT_SIDE_BASE_SLACK` (currently set to `0.05f`) and `ROW_SLACK` (currently set to `0.15f`) controls how tightly neighboring chains stay together vs. how widely the lower hem can flare out. Change these values to alter how much the overcoat can spread out.
- `OVERCOAT_NUM_BONES_WITH_NO_INWARD_ROT` (set to `3` by default) keeps the upper part of the cloth from easily bending inward through Jackie's hips and thighs. It's a bit of a naive and crude way of preventing the cloth from inwardly bending too much to the point of clipping into Jackie's body colliders. Change this value to change how many upper limbs of the overcoat would be prevented from bending inward.
- `OVERCOAT_MAX_YAW` (set to `75.f` by default) is written in degrees per frame where any turns with a degree wider than this are carried rigidly instead of flinging the coat around. This also means, however, that any turn greater than `OVERCOAT_MAX_YAW` would just have the turn physics of `OVERCOAT_MAX_YAW`; this does not mean any turn greater than `OVERCOAT_MAX_YAW` would just have rigid physics period.
- `OVERCOAT_EXIT_SEARCH_STEPS` (currently set to `10`) describes binary-search steps used to place a colliding limb right outside the collider surface. Raising this value keeps the cloth closer to the collider (although raising this too much will give diminishing returns with more computation). Lowering it pushes the cloth farther out than needed.