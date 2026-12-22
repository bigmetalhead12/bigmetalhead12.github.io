# Walkthrough 2: Belt Strap Hooks (Multiple Chains)

In this walkthrough, you will set up a physics actor with **two independent chains sharing one single root limb**, attached to the player model's torso (`PLAYER_LIMB_TORSO`).

Compared to the single-chain ponytail in Walkthrough 1, this example introduces four new features of **Player VPhys**:

- **Two chains on one shared root:** A left strap chain and a right strap chain that both branch out from the same root limb that is attached to the player model's torso limb.
- **Loose/hanging attachment (`PHYS_FIRST_BONE_ROTATE_XY`):** Lets the top bone of each chain pivot freely on X and Y axes like a hanging strap or chain, rather than a stationary attachment holding a fixed base angle.
- **Multi-sphere capsule colliders:** Connects two separate thigh spheres into a single capsule collider across the legs alongside a torso sphere collider.
- **Animation-based rotation presets (`PhysChainRotationPresetEntry`):** Automatically swaps swing limits during specific animations like Kamaro's Dance and fast Epona riding.

> **Source Reference:** Every code example on this page is adapted directly from [`z_beltStrapHook.h`](https://github.com/bigmetalhead12/MMJackieModRedux/blob/main/src/z_beltStrapHook.h) and [`z_beltStrapHook.c`](https://github.com/bigmetalhead12/MMJackieModRedux/blob/main/src/z_beltStrapHook.c) in *Jackie Mod Redux*, which was updated to use the standalone [`player_vphys_api.h`](https://github.com/bigmetalhead12/MMPlayerVerletPhysAPI/blob/main/include_in_dependents/player_vphys_api.h) header. The overall file structure and hook order match `z_beltStrapHook.c` directly.

## Step 0: Check your Fast64 export (e.g. `gBeltStrapHookSkel.h` and `gBeltStrapHookSkel.c` for Jackie)

Open the `.h` and `.c` files that Fast64 exported for your multi-chain model (in Jackie's case, `gBeltStrapHookSkel.h` and `gBeltStrapHookSkel.c`).

Notice how **both chains live under one shared root limb** (`ROOTLIMB`), with all left-chain limbs listed sequentially first (`LEFTLIMB1`-`LEFTLIMB11`), followed immediately by all right-chain limbs (`RIGHTLIMB1`-`RIGHTLIMB11`).

From your generated files, you need:

1. **The skeleton symbol and limb count** from your generated `.h` file (in Jackie's case, `gBeltStrapHookSkel.h`):
```c
extern FlexSkeletonHeader gBeltStrapHookSkel;
#define GBELTSTRAPHOOKSKEL_GBELTSTRAPHOOKSKEL_ROOTLIMB_POS_LIMB 0
#define GBELTSTRAPHOOKSKEL_GBELTSTRAPHOOKSKEL_ROOTLIMB_ROT_LIMB 1
#define GBELTSTRAPHOOKSKEL_GBELTSTRAPHOOKSKEL_LEFTLIMB1_LIMB 2
// ... LEFTLIMB2 through LEFTLIMB10 ...
#define GBELTSTRAPHOOKSKEL_GBELTSTRAPHOOKSKEL_LEFTLIMB11_LIMB 12
#define GBELTSTRAPHOOKSKEL_GBELTSTRAPHOOKSKEL_RIGHTLIMB1_LIMB 13
// ... RIGHTLIMB2 through RIGHTLIMB10 ...
#define GBELTSTRAPHOOKSKEL_GBELTSTRAPHOOKSKEL_RIGHTLIMB11_LIMB 23
#define GBELTSTRAPHOOKSKEL_NUM_LIMBS 24
```

2. The `StandardLimb` joint offsets from your generated `.c` file (in Jackie's case, `gBeltStrapHookSkel.c`):
```c
StandardLimb gBeltStrapHookSkelLimb_000 = { { 0, 7, 3626 }, 1, 255, ... };
StandardLimb gBeltStrapHookSkelLimb_001 = { { 174, -34, -364 }, 2, 12, ... };
StandardLimb gBeltStrapHookSkelLimb_002 = { { 0, 0, -230 }, 3, 255, ... };
StandardLimb gBeltStrapHookSkelLimb_003 = { { 0, 0, -191 }, 4, 255, ... };
StandardLimb gBeltStrapHookSkelLimb_004 = { { 0, 0, -234 }, 5, 255, ... };
StandardLimb gBeltStrapHookSkelLimb_005 = { { 0, 0, -254 }, 6, 255, ... };
StandardLimb gBeltStrapHookSkelLimb_006 = { { 0, 0, -254 }, 7, 255, ... };
StandardLimb gBeltStrapHookSkelLimb_007 = { { 0, 0, -254 }, 8, 255, ... };
StandardLimb gBeltStrapHookSkelLimb_008 = { { 0, 0, -254 }, 9, 255, ... };
StandardLimb gBeltStrapHookSkelLimb_009 = { { 0, 0, -254 }, 10, 255, ... };
StandardLimb gBeltStrapHookSkelLimb_010 = { { 0, 0, -254 }, 11, 255, ... };
StandardLimb gBeltStrapHookSkelLimb_011 = { { 0, 0, -252 }, 255, 255, ... };
StandardLimb gBeltStrapHookSkelLimb_012 = { { -174, -34, -364 }, 13, 255, ... };
StandardLimb gBeltStrapHookSkelLimb_013 = { { 0, 0, -230 }, 14, 255, ... };
StandardLimb gBeltStrapHookSkelLimb_014 = { { 0, 0, -191 }, 15, 255, ... };
StandardLimb gBeltStrapHookSkelLimb_015 = { { 0, 0, -234 }, 16, 255, ... };
StandardLimb gBeltStrapHookSkelLimb_016 = { { 0, 0, -254 }, 17, 255, ... };
StandardLimb gBeltStrapHookSkelLimb_017 = { { 0, 0, -254 }, 18, 255, ... };
StandardLimb gBeltStrapHookSkelLimb_018 = { { 0, 0, -254 }, 19, 255, ... };
StandardLimb gBeltStrapHookSkelLimb_019 = { { 0, 0, -254 }, 20, 255, ... };
StandardLimb gBeltStrapHookSkelLimb_020 = { { 0, 0, -254 }, 21, 255, ... };
StandardLimb gBeltStrapHookSkelLimb_021 = { { 0, 0, -254 }, 22, 255, ... };
StandardLimb gBeltStrapHookSkelLimb_022 = { { 0, 0, -252 }, 255, 255, ... };
```

Keeping each chain's limbs in unbroken order in Blender/Fast64 lets Player VPhys walk each chain cleanly using just its starting limb index and limb count.

## Step 1: Create your new physics actor's `.h` file (e.g. `z_beltStrapHook.h` for Jackie)

Create your physics actor's `.h` file in your project's `src` directory (in Jackie's case, it's `src/z_beltStrapHook.h`). Because this actor has 2 chains (11 limbs each) sharing 1 root limb, it defines 23 physics limbs (`BELTSTRAPHOOK_BODYPART_MAX`) and 22 physics bones (`BELTSTRAPHOOK_BONE_MAX`, 11 per chain).

```c
#ifndef Z_BELTSTRAPHOOK_H
#define Z_BELTSTRAPHOOK_H

#include "ultra64.h"
#include "global.h"
#include "gBeltStrapHookSkel.h"
#include "player_vphys_api.h"

#define BELTSTRAPHOOK_CHAIN_COUNT 2         // 2 independent chains (left strap + right strap)
#define BELTSTRAPHOOK_CAPSULE_CAPACITY 2    // Max active capsules (1 torso sphere + 1 cross-thigh capsule)

// Stores the player's velocity and rotation for the belt strap hook's Verlet simulation
extern PhysPlayer gBeltStrapHookPhysPlayer;

// StandardLimbs generated by Fast64 in gBeltStrapHookSkel.c (000 = shared root, 001..022 = belt strap hook limbs)
extern StandardLimb gBeltStrapHookSkelLimb_000;     // Root
extern StandardLimb gBeltStrapHookSkelLimb_001;     // First limb of left chain of limbs
// ... declare every StandardLimb through gBeltStrapHookSkelLimb_012
extern StandardLimb gBeltStrapHookSkelLimb_012;     // First limb of right chain of limbs
// ... declare every StandardLimb through gBeltStrapHookSkelLimb_022
extern StandardLimb gBeltStrapHookSkelLimb_022;

// Enum for every physics limb, matching the exact order in gBeltStrapHookSkel.c:
// 1 shared root limb + 11 left-chain limbs + 11 right-chain limbs = 23 physics limbs
typedef enum BeltStrapHookBodyPart {
    /* 0x00 */ BELTSTRAPHOOK_BODYPART_ROOT,        // Shared root attached to PLAYER_LIMB_TORSO
    /* 0x01 */ BELTSTRAPHOOK_BODYPART_LEFTLIMB1,   // First pinned limb of the left chain
    /* 0x02 */ BELTSTRAPHOOK_BODYPART_LEFTLIMB2,
    /* 0x03 */ BELTSTRAPHOOK_BODYPART_LEFTLIMB3,
    /* 0x04 */ BELTSTRAPHOOK_BODYPART_LEFTLIMB4,
    /* 0x05 */ BELTSTRAPHOOK_BODYPART_LEFTLIMB5,
    /* 0x06 */ BELTSTRAPHOOK_BODYPART_LEFTLIMB6,
    /* 0x07 */ BELTSTRAPHOOK_BODYPART_LEFTLIMB7,
    /* 0x08 */ BELTSTRAPHOOK_BODYPART_LEFTLIMB8,
    /* 0x09 */ BELTSTRAPHOOK_BODYPART_LEFTLIMB9,
    /* 0x0A */ BELTSTRAPHOOK_BODYPART_LEFTLIMB10,
    /* 0x0B */ BELTSTRAPHOOK_BODYPART_LEFTLIMB11,
    /* 0x0C */ BELTSTRAPHOOK_BODYPART_RIGHTLIMB1,  // First pinned limb of the right chain
    /* 0x0D */ BELTSTRAPHOOK_BODYPART_RIGHTLIMB2,
    /* 0x0E */ BELTSTRAPHOOK_BODYPART_RIGHTLIMB3,
    /* 0x0F */ BELTSTRAPHOOK_BODYPART_RIGHTLIMB4,
    /* 0x10 */ BELTSTRAPHOOK_BODYPART_RIGHTLIMB5,
    /* 0x11 */ BELTSTRAPHOOK_BODYPART_RIGHTLIMB6,
    /* 0x12 */ BELTSTRAPHOOK_BODYPART_RIGHTLIMB7,
    /* 0x13 */ BELTSTRAPHOOK_BODYPART_RIGHTLIMB8,
    /* 0x14 */ BELTSTRAPHOOK_BODYPART_RIGHTLIMB9,
    /* 0x15 */ BELTSTRAPHOOK_BODYPART_RIGHTLIMB10,
    /* 0x16 */ BELTSTRAPHOOK_BODYPART_RIGHTLIMB11,
    /* 0x17 */ BELTSTRAPHOOK_BODYPART_MAX
} BeltStrapHookBodyPart;

// Enum for every physics bone (each bone connects two consecutive limbs)
// Each chain starts with a bone from the shared ROOT to its first pinned limb (11 bones per chain = 22 total)
typedef enum BeltStrapHook_BoneIndex {
    BELTSTRAPHOOK_BONE_ROOT_LEFT_LIMB1,
    BELTSTRAPHOOK_BONE_LEFT_LIMB1_LEFT_LIMB2,
    BELTSTRAPHOOK_BONE_LEFT_LIMB2_LEFT_LIMB3,
    BELTSTRAPHOOK_BONE_LEFT_LIMB3_LEFT_LIMB4,
    BELTSTRAPHOOK_BONE_LEFT_LIMB4_LEFT_LIMB5,
    BELTSTRAPHOOK_BONE_LEFT_LIMB5_LEFT_LIMB6,
    BELTSTRAPHOOK_BONE_LEFT_LIMB6_LEFT_LIMB7,
    BELTSTRAPHOOK_BONE_LEFT_LIMB7_LEFT_LIMB8,
    BELTSTRAPHOOK_BONE_LEFT_LIMB8_LEFT_LIMB9,
    BELTSTRAPHOOK_BONE_LEFT_LIMB9_LEFT_LIMB10,
    BELTSTRAPHOOK_BONE_LEFT_LIMB10_LEFT_LIMB11,
    BELTSTRAPHOOK_BONE_ROOT_RIGHT_LIMB1,
    BELTSTRAPHOOK_BONE_RIGHT_LIMB1_RIGHT_LIMB2,
    BELTSTRAPHOOK_BONE_RIGHT_LIMB2_RIGHT_LIMB3,
    BELTSTRAPHOOK_BONE_RIGHT_LIMB3_RIGHT_LIMB4,
    BELTSTRAPHOOK_BONE_RIGHT_LIMB4_RIGHT_LIMB5,
    BELTSTRAPHOOK_BONE_RIGHT_LIMB5_RIGHT_LIMB6,
    BELTSTRAPHOOK_BONE_RIGHT_LIMB6_RIGHT_LIMB7,
    BELTSTRAPHOOK_BONE_RIGHT_LIMB7_RIGHT_LIMB8,
    BELTSTRAPHOOK_BONE_RIGHT_LIMB8_RIGHT_LIMB9,
    BELTSTRAPHOOK_BONE_RIGHT_LIMB9_RIGHT_LIMB10,
    BELTSTRAPHOOK_BONE_RIGHT_LIMB10_RIGHT_LIMB11,
    BELTSTRAPHOOK_BONE_MAX
} BeltStrapHook_BoneIndex;

// Custom actor struct for the belt strap hook
typedef struct BeltStrapHook {
    Actor actor;                                    // Standard MM actor header (world pos, rotation, scale)
    SkelAnime skelAnime;                            // Holds the Fast64 skeleton and animation draw state
    Vec3s jointTable[GBELTSTRAPHOOKSKEL_NUM_LIMBS]; // Per-limb rotations written by Player VPhys each frame
    Vec3s morphTable[GBELTSTRAPHOOKSKEL_NUM_LIMBS]; // Required by SkelAnime_InitFlex
    Vec3f bodyPartsPos[BELTSTRAPHOOK_BODYPART_MAX]; // Saved world positions of each physics limb per frame
    PhysObject physics;                             // Main Player VPhys state object for this actor

    // Reset tracking flags
    u8 wasTransformingIntoGiant;
    u8 wasGiant;
    u8 wasKamaroDancing;

    // Working memory storages for physics-related calculations owned by this actor and handed to Player VPhys during Init
    Vec3f prevPins[BELTSTRAPHOOK_BODYPART_MAX];     // Pinned limb positions from the previous frame
    Vec3f targetPins[BELTSTRAPHOOK_BODYPART_MAX];   // Pinned limb target positions for the current frame
    f32 targetLengths[BELTSTRAPHOOK_BONE_MAX];      // Scaled target length for each bone this frame
    Vec3f outwardDirs[BELTSTRAPHOOK_CHAIN_COUNT];   // Calculated outward direction per chain
    u8 outwardReady[BELTSTRAPHOOK_CHAIN_COUNT];     // Tracks whether each chain's outward direction is valid
    PhysCapsuleCollider preparedCapsules[BELTSTRAPHOOK_CAPSULE_CAPACITY];   // Active capsules rebuilt each frame

    // Actual physics limb/bone structs and pointer tables passed into Player VPhys functions
    PhysLimb limbs[BELTSTRAPHOOK_BODYPART_MAX];
    PhysBone bones[BELTSTRAPHOOK_BONE_MAX];
    PhysLimb* physLimbs[BELTSTRAPHOOK_BODYPART_MAX];
    PhysBone* physBones[BELTSTRAPHOOK_BONE_MAX];
} BeltStrapHook;

void BeltStrapHook_Init(Actor* thisx, PlayState* play);
void BeltStrapHook_Destroy(Actor* thisx, PlayState* play);
void BeltStrapHook_Update(Actor* thisx, PlayState* play);
void BeltStrapHook_Draw(Actor* thisx, PlayState* play);

u8 BeltStrapHook_IsKamaroDancing(Player* player);
u8 BeltStrapHook_IsInFirstPerson(PlayState* play, Player* player);

#endif
```

> Help: If you're using Jackie's belt strap hook as a direct reference for your project, be sure to replace `gBeltStrapHookSkel.h` and `GBELTSTRAPHOOKSKEL_NUM_LIMBS` with your Fast64 header and limb count, and add or remove entries in `BeltStrapHookBodyPart` and `BeltStrapHook_BoneIndex` to match how many bones your model's chain has.

## Step 2: Configure physics, offsets, and colliders in your new multi-chain physics actor's `.c` file (e.g. `z_beltStrapHook.c` for Jackie)

Create your physics actor's `.c` file and place it in your project's `src` directory (in Jackie's case, this is `src/z_beltStrapHook.c`). At this point, you should be taking Fast64 joint offsets. When doing this on a model with 2 chains (like Jackie's belt strap hook), notice how `LEFTLIMB1` (`{ 174, -34, -364 }`) and `RIGHTLIMB1` (`{ -174, -34, -364 }`) mirror each other on the X-axis so both chains start on opposite sides of the same shared root limb on the torso.

In your `.c` file, you should start with your includes, macros, and Fast64 joint offsets.

```c
#include "z_beltStrapHook.h"
#include "proxymm_custom_actor.h"
#include "math.h"

// Physics tuning (lighter mass and higher iteration budget for longer 11-limb straps)
#define GRAVITY                              -5.f
#define LIMB_MASS                            0.3f
#define COLLISION_FACTOR                     50     // Constraint iteration budget
#define BELTSTRAPHOOK_EXIT_SEARCH_STEPS      12
#define BELTSTRAPHOOK_SUBSTEPS               1

// Collider radii
#define BELTSTRAPHOOK_LIMB_COLLIDER_RADIUS   0.3f   // Collider of each phys limb in belt strap hook's phys actor

#define TORSO_COLLIDER_DEFAULT_RADIUS        5.5f   // Player model's torso limb collider
#define LEFTTHIGH_COLLIDER_DEFAULT_RADIUS    4.85f  // Player model's left thigh limb collider
#define RIGHTTHIGH_COLLIDER_DEFAULT_RADIUS   4.85f  // Player model's right thigh limb collider

// Reset & swing angles (in degrees)
#define BELTSTRAPHOOK_RESET_ANGLE_DEFAULT       -60.f
#define BELTSTRAPHOOK_RESET_ANGLE_EPONA_RIDING   30.0f
#define BELTSTRAPHOOK_RESET_ANGLE_KAMARO         30.0f
#define BELTSTRAPHOOK_DEFAULT_ROT_LIMIT          89.f
#define BELTSTRAPHOOK_KAMARO_UPPER_ROT_LIMIT     89.f
#define BELTSTRAPHOOK_KAMARO_LOWER_ROT_LIMIT     89.f
#define BELTSTRAPHOOK_EPONA_UPPER_ROT_LIMIT      0.f
#define BELTSTRAPHOOK_EPONA_LOWER_ROT_LIMIT      0.f
#define BELTSTRAPHOOK_MAX_YAW                    75.f

// Joint table root indices (from gBeltStrapHookSkel.h)
#define BELTSTRAPHOOK_ROOT_POS               0
#define BELTSTRAPHOOK_ROOT_ROT               1

// Rendering flags for actor (used for drawing and removing belt strap hooks during first person view)
#define FLAGS                                ACTOR_FLAG_UPDATE_CULLING_DISABLED

// Link's vanilla animations checked by rotation presets
extern LinkAnimationHeader gPlayerAnim_alink_dance_loop;
extern LinkAnimationHeader gPlayerAnim_link_uma_anim_fastrun;

PhysPlayer gBeltStrapHookPhysPlayer;

// Joint offsets copied from StandardLimb entries in gBeltStrapHookSkel.c
static const Vec3s beltStrapHook_defaultJointPos[BELTSTRAPHOOK_BODYPART_MAX] = {
    // Left strap chain (pinned start offset on the left side of the shared root)
    [BELTSTRAPHOOK_BODYPART_LEFTLIMB1]  = {  174, -34, -364 },
    [BELTSTRAPHOOK_BODYPART_LEFTLIMB2]  = {    0,   0, -230 },
    [BELTSTRAPHOOK_BODYPART_LEFTLIMB3]  = {    0,   0, -191 },
    [BELTSTRAPHOOK_BODYPART_LEFTLIMB4]  = {    0,   0, -234 },
    [BELTSTRAPHOOK_BODYPART_LEFTLIMB5]  = {    0,   0, -254 },
    [BELTSTRAPHOOK_BODYPART_LEFTLIMB6]  = {    0,   0, -254 },
    [BELTSTRAPHOOK_BODYPART_LEFTLIMB7]  = {    0,   0, -254 },
    [BELTSTRAPHOOK_BODYPART_LEFTLIMB8]  = {    0,   0, -254 },
    [BELTSTRAPHOOK_BODYPART_LEFTLIMB9]  = {    0,   0, -254 },
    [BELTSTRAPHOOK_BODYPART_LEFTLIMB10] = {    0,   0, -254 },
    [BELTSTRAPHOOK_BODYPART_LEFTLIMB11] = {    0,   0, -252 },

    // Right strap chain (mirrored X offset on the right side of the same shared root)
    [BELTSTRAPHOOK_BODYPART_RIGHTLIMB1]  = { -174, -34, -364 },
    [BELTSTRAPHOOK_BODYPART_RIGHTLIMB2]  = {    0,   0, -230 },
    [BELTSTRAPHOOK_BODYPART_RIGHTLIMB3]  = {    0,   0, -191 },
    [BELTSTRAPHOOK_BODYPART_RIGHTLIMB4]  = {    0,   0, -234 },
    [BELTSTRAPHOOK_BODYPART_RIGHTLIMB5]  = {    0,   0, -254 },
    [BELTSTRAPHOOK_BODYPART_RIGHTLIMB6]  = {    0,   0, -254 },
    [BELTSTRAPHOOK_BODYPART_RIGHTLIMB7]  = {    0,   0, -254 },
    [BELTSTRAPHOOK_BODYPART_RIGHTLIMB8]  = {    0,   0, -254 },
    [BELTSTRAPHOOK_BODYPART_RIGHTLIMB9]  = {    0,   0, -254 },
    [BELTSTRAPHOOK_BODYPART_RIGHTLIMB10] = {    0,   0, -254 },
    [BELTSTRAPHOOK_BODYPART_RIGHTLIMB11] = {    0,   0, -252 },
};

// Define both independent phys chains in here
// Format: { BeltStrapHookBodyPart's 1st non-root pinned limb, limb count (excluding root limb), startBone, 
// forward direction of belt strap hook's Fast64 model, left direction of belt strap hook's Fast64 model, 
// number of top bones with no inward rotation }
static const PhysLimbChain belt_chains[BELTSTRAPHOOK_CHAIN_COUNT] = {
    { BELTSTRAPHOOK_BODYPART_LEFTLIMB1,  11, BELTSTRAPHOOK_BONE_ROOT_LEFT_LIMB1,  -1.f, 0.f, 0 },
    { BELTSTRAPHOOK_BODYPART_RIGHTLIMB1, 11, BELTSTRAPHOOK_BONE_ROOT_RIGHT_LIMB1, -1.f, 0.f, 0 }
};
```

Next, set up the torso and thigh colliders. Notice how pairing `&leftThighSphereCollider` and `&rightThighSphereCollider` in `beltStrapHook_potentialCapsulePairs` creates a solid capsule across the back of the thighs so the hanging straps do not slip between the legs:

```c
// Torso sphere collider (attached to PLAYER_LIMB_TORSO)
PhysSphereSettings beltStrapHook_torsoDefault = {
    .localOffset = { 0.f, 300.f, 0.f },
    .tempRadius = TORSO_COLLIDER_DEFAULT_RADIUS
};
PhysSphereCollider torsoSphereCollider = { 0 };         // Initialize torso sphere collider

// Left thigh sphere collider
PhysSphereSettings beltStrapHook_leftThighDefault = {
    .localOffset = { 0.f, 100.f, 0.f },
    .tempRadius = LEFTTHIGH_COLLIDER_DEFAULT_RADIUS
};
PhysSphereCollider leftThighSphereCollider = { 0 };     // Initialize left thigh sphere collider

// Right thigh sphere collider
PhysSphereSettings beltStrapHook_rightThighDefault = {
    .localOffset = { 0.f, 100.f, 0.f },
    .tempRadius = RIGHTTHIGH_COLLIDER_DEFAULT_RADIUS
};
PhysSphereCollider rightThighSphereCollider = { 0 };    // Initialize right thigh sphere collider

// Register all 3 constant sphere colliders with their parent player limbs
PhysSphereColliderEntry beltStrapHook_colliderEntries[] = {
    // Register torso collider
    {
        .collider = &torsoSphereCollider,
        .limbIndex = PLAYER_LIMB_TORSO,
        .behavior = PHYS_COLLIDER_CONSTANT,
        .defaultSettings = &beltStrapHook_torsoDefault,
        .altSettingsAndConditions = NULL,
        .altSettingsAndConditionsCount = 0
    },
    // Register left thigh collider
    {
        .collider = &leftThighSphereCollider,
        .limbIndex = PLAYER_LIMB_LEFT_THIGH,
        .behavior = PHYS_COLLIDER_CONSTANT,
        .defaultSettings = &beltStrapHook_leftThighDefault,
        .altSettingsAndConditions = NULL,
        .altSettingsAndConditionsCount = 0
    },
    // Register right thigh collider
    {
        .collider = &rightThighSphereCollider,
        .limbIndex = PLAYER_LIMB_RIGHT_THIGH,
        .behavior = PHYS_COLLIDER_CONSTANT,
        .defaultSettings = &beltStrapHook_rightThighDefault,
        .altSettingsAndConditions = NULL,
        .altSettingsAndConditionsCount = 0
    }
};

// Automatically counts how many colliders are in beltStrapHook_colliderEntries.
// (total array size in bytes / size of one entry), so you don't have to update a hardcoded number
int beltStrapHook_colliderEntryCount = sizeof(beltStrapHook_colliderEntries) / sizeof(beltStrapHook_colliderEntries[0]);

// Setting up capsule colliders.
// Note: Pairing a sphere with itself treats it as a single sphere collider
// 1 standalone torso sphere having itself as a capsule's 2 endpoints + 1 capsule with the left and right thighs as its two endpoints
static PhysSphereCollider* beltStrapHook_potentialCapsulePairs[][2] = {
    { &torsoSphereCollider, &torsoSphereCollider },
    { &leftThighSphereCollider, &rightThighSphereCollider }
};
```

## Step 3: Set your animation-based rotation presets in your `PhysObjectDef`

After this and before finishing setting up your `PhysObjectDef`, you can define the animation-based chain rotation presets and then insert a package of them into your `PhysObjectDef`. Observe closely at these parts in `PhysObjectDef` here that differ from the ponytail example.
- `.playerAttachmentLimb` = `PLAYER_LIMB_TORSO`
- `.rootXOffset` = `-16384` and `.negateRootZ = 1` (aligns the shared root with the torso limb's matrix orientation)
- `.firstBoneRotation = PHYS_FIRST_BONE_ROTATE_XY` (pivots loosely on X and Y like a hanging strap instead of a stationary attachment)

```c
// Default preset used whenever no special animation condition matches
static const PhysChainRotationPreset beltStrapHook_defaultRotation = {
    .resetAngle = BELTSTRAPHOOK_RESET_ANGLE_DEFAULT,        // Starting angle (in degrees) when rebuilding the chains on a reset
    .upperChainLimAngle = BELTSTRAPHOOK_DEFAULT_ROT_LIMIT,  // Max outward/upward swing angle (degrees) for the upper half of each chain
    .lowerChainLimAngle = BELTSTRAPHOOK_DEFAULT_ROT_LIMIT   // Max outward/upward swing angle (degrees) for the lower half of each chain
};

// Preset used while the player is performing Kamaro's Dance
static const PhysChainRotationPreset beltStrapHook_kamaroRotation = {
    .resetAngle = BELTSTRAPHOOK_RESET_ANGLE_KAMARO,             // Reset angle tuned for Kamaro's Dance posture
    .upperChainLimAngle = BELTSTRAPHOOK_KAMARO_UPPER_ROT_LIMIT, // Upper-chain swing limit during Kamaro's Dance
    .lowerChainLimAngle = BELTSTRAPHOOK_KAMARO_LOWER_ROT_LIMIT  // Lower-chain swing limit during Kamaro's Dance
};

// Preset used while riding Epona at full speed (tighter limits prevent clipping into the horse)
static const PhysChainRotationPreset beltStrapHook_fastRideRotation = {
    .resetAngle = BELTSTRAPHOOK_RESET_ANGLE_EPONA_RIDING,       // Reset angle while seated on Epona
    .upperChainLimAngle = BELTSTRAPHOOK_EPONA_UPPER_ROT_LIMIT,  // Upper-chain swing limit while galloping
    .lowerChainLimAngle = BELTSTRAPHOOK_EPONA_LOWER_ROT_LIMIT   // Lower-chain swing limit while galloping
};

// Returns 1 (true) if the player's current skeleton animation is Kamaro's Dance, 0 otherwise
u8 BeltStrapHook_IsKamaroDancing(Player* player) {
    return (player->skelAnime.animation == &gPlayerAnim_alink_dance_loop);
}

// Returns 1 (true) if the player's current skeleton animation is the Epona's fast-run riding animation, 0 otherwise
static u8 BeltStrapHook_IsFastRiding(Player* player) {
    return (player->skelAnime.animation == &gPlayerAnim_link_uma_anim_fastrun);
}

// Ordered lookup table pairing each condition check with its rotation preset.
// Player VPhys checks these from top to bottom and uses the first match (or defaultRotation if none match).
static const PhysChainRotationPresetEntry beltStrapHook_rotationEntries[] = {
    { BeltStrapHook_IsKamaroDancing, &beltStrapHook_kamaroRotation },   // Checked 1st: Kamaro's Dance
    { BeltStrapHook_IsFastRiding,    &beltStrapHook_fastRideRotation }  // Checked 2nd: Fast Epona riding
};

// Physics definition for describing the belt strap hook physics object
static const PhysObjectDef beltStrapHook_physDef = {
    .chains = belt_chains,                                  // Array defining the left and right strap chains
    .chainCount = BELTSTRAPHOOK_CHAIN_COUNT,                // Total number of chains (2 chains sharing 1 root)
    .defaultJointPos = beltStrapHook_defaultJointPos,       // Fast64 limb offsets used to compute each bone's target length
    .limbCount = BELTSTRAPHOOK_BODYPART_MAX,                // Total physics limbs (1 shared root + 22 chain limbs = 23)
    .rootLimb = BELTSTRAPHOOK_BODYPART_ROOT,                // Index of the shared root limb that anchors both chains
    .boneCount = BELTSTRAPHOOK_BONE_MAX,                    // Total bones linking consecutive limbs across both chains (22)
    .rootPosIndex = BELTSTRAPHOOK_ROOT_POS,                 // jointTable index storing the actor's root position (0)
    .rootRotIndex = BELTSTRAPHOOK_ROOT_ROT,                 // jointTable index storing the actor's root rotation (1)
    .baseMass = LIMB_MASS,                                  // Base mass used to scale each limb's weight down the chain
    .collisionRadius = BELTSTRAPHOOK_LIMB_COLLIDER_RADIUS,  // Small sphere radius around each physics limb for collider checks
    .substeps = BELTSTRAPHOOK_SUBSTEPS,                     // Number of simulation slices per frame (1 = full frame, no substeps)
    .iterBudget = COLLISION_FACTOR,                         // Total constraint-solving passes run each frame (higher = firmer chains)
    .exitSearchSteps = BELTSTRAPHOOK_EXIT_SEARCH_STEPS,     // Search steps used to push a trapped limb back outside overlapping colliders
    .maxYawDegrees = BELTSTRAPHOOK_MAX_YAW,                 // Max per-frame Y-axis turn simulated before carrying extra rotation rigidly
    .playerAttachmentLimb = PLAYER_LIMB_TORSO,              // Player skeleton limb that this actor's shared root attaches to (torso limb)
    .rootXOffset = -16384,                                  // -90 deg binary-angle offset so the Fast64 root aligns with the torso limb
    .negateRootZ = 1,                                       // 1 = negate captured limb X rotation when assigning root Z (matches torso orientation)
    .firstBoneRotation = PHYS_FIRST_BONE_ROTATE_XY,         // Loose hanging pivot for the top bone (X and Y pivot freely, Z locked to 0)
    .gravity = GRAVITY,                                     // Downward pull applied to every unpinned limb each frame
    .solveOnResetFrame = 0,                                 // 0 = hold the clean reset pose on the reset frame instead of simulating immediately
    .defaultRotation = &beltStrapHook_defaultRotation,      // Fallback rotation/reset preset when no entry in rotationEntries matches
    .rotationEntries = beltStrapHook_rotationEntries,       // Table of animation-based condition checks and presets
    .rotationEntryCount = sizeof(beltStrapHook_rotationEntries) /
                          sizeof(beltStrapHook_rotationEntries[0]), // Auto-counts how many entries are in beltStrapHook_rotationEntries
};
```

## Step 4: Register and spawn the custom actor

Use ProxySaw's Custom Actor API to register your actor's profile (in Jackie's case, `BeltStrapHook_Profile`) on startup, then spawn your actor whenever the player initializes.

```c
ActorProfile BeltStrapHook_Profile = {
    ACTOR_ID_MAX,
    ACTORCAT_ITEMACTION,
    FLAGS,
    GAMEPLAY_KEEP,
    sizeof(BeltStrapHook),
    BeltStrapHook_Init,
    BeltStrapHook_Destroy,
    BeltStrapHook_Update,
    BeltStrapHook_Draw,
};

s16 CUSTOM_ACTOR_BELTSTRAPHOOK = ACTOR_ID_MAX;
BeltStrapHook* gPlayerBeltStrapHook = NULL;
PlayState* gPlayStateBeltStrapHook = NULL;

// Runs once when the game boots: registers our custom actor profile and saves its new actor ID
RECOMP_CALLBACK("*", recomp_on_init) void BeltStrapHook_OnRecompInit(void) {
    CUSTOM_ACTOR_BELTSTRAPHOOK = CustomActor_Register(&BeltStrapHook_Profile);
}

// Runs whenever the player initializes in a scene: spawns one belt strap hook actor if none exists yet
RECOMP_HOOK("Player_Init") void BeltStrapHook_on_player_init(Actor* thisx, PlayState* play) {
    if (gPlayerBeltStrapHook == NULL) {
        Actor_SpawnAsChildAndCutscene(&play->actorCtx, play, CUSTOM_ACTOR_BELTSTRAPHOOK,
            -367.0f, 0.0f, -245.0f, 0, 0x8000, 0, 0, 0, 0, 0);
    }
}
```

## Step 5: Initialize, update, and reset your physics object

In your actor's `Init` function (in Jackie's case, `BeltStrapHook_Init`), connect your struct's backing arrays to `this->physics`, initialize the Fast64 Flex Skeleton, and call Player VPhys's setup functions:

```c
void BeltStrapHook_Init(Actor* thisx, PlayState* play) {
    Player* player = GET_PLAYER(play);
    BeltStrapHook* this = (BeltStrapHook*)thisx;

    this->actor.room = -1;              // Keep actor alive across room transitions
    this->wasTransformingIntoGiant = 0;
    this->wasGiant = 0;
    this->wasKamaroDancing = 0;

    // Connect this actor's working buffers and collider tables to its PhysObjectDef
    this->physics = (PhysObject){
        .def = &beltStrapHook_physDef,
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
        .colliderEntries = beltStrapHook_colliderEntries,
        .colliderEntryCount = beltStrapHook_colliderEntryCount,
        .potentialPairs = beltStrapHook_potentialCapsulePairs,
        .potentialPairCount = sizeof(beltStrapHook_potentialCapsulePairs) /
            sizeof(beltStrapHook_potentialCapsulePairs[0]),
    };

    // 1. Point this->physics at the actor's limb and bone arrays
    PhysObject_BindLimbsAndBones(&this->physics, this->limbs, this->bones);
    // 2. Load the active rotation preset (default, Kamaro's Dance, or Epona fast-riding)
    PhysObject_UpdateRotationSettings(&this->physics, player,
        player->transformation == PLAYER_FORM_HUMAN, NULL);
    // 3. Apply default offsets and radii to all torso and thigh sphere colliders
    PhysCol_InitSphereColliderEntries(beltStrapHook_colliderEntries, beltStrapHook_colliderEntryCount);

    gPlayerBeltStrapHook = this;
    gPlayStateBeltStrapHook = play;

    // 4. Match Link's 0.01 scale and initialize the Fast64 Flex Skeleton
    Actor_SetScale(&this->actor, 0.01f);
    SkelAnime_InitFlex(play, &this->skelAnime, &gBeltStrapHookSkel, NULL,
        this->jointTable, this->morphTable, GBELTSTRAPHOOKSKEL_NUM_LIMBS);

    // 5. Capture Link's starting position/velocity and initialize both Verlet chains
    Verlet_InitPhysPlayer(&gBeltStrapHookPhysPlayer, player);
    PhysObject_Init(&this->physics, &this->actor, &player->actor, this->skelAnime.jointTable, 
        player->bodyPartsPos[PLAYER_BODYPART_HEAD], gBeltStrapHookPhysPlayer.curr_vel);
}

void BeltStrapHook_Destroy(Actor* thisx, PlayState* play) {
    gPlayerBeltStrapHook = NULL;
}
```

In your actor's `Update` function (in Jackie's case, `BeltStrapHook_Update`), flag `this->physics.needsReset = 1` whenever the player switches forms, opens a door, or goes into first-person view so that the belt strap hook snaps back cleanly instead of stretching across the screen:

```c
// Reset both strap chains when opening a door so they do not stretch across the transition
RECOMP_HOOK("Player_Door_Knob") void BeltStrapHook_ResetOnDoorOpen(PlayState* play, Player* player, Actor* door) {
    if (player != GET_PLAYER(play) || player->transformation != PLAYER_FORM_HUMAN ||
        gPlayerBeltStrapHook == NULL) {
        return;
    }
    gPlayerBeltStrapHook->physics.needsReset = 1;
}

void BeltStrapHook_Update(Actor* thisx, PlayState* play) {
    Player* player = GET_PLAYER(play);
    BeltStrapHook* this = (BeltStrapHook*)thisx;

    // Re-evaluate rotation-limit presets every frame (switches between default, Kamaro, and Epona)
    PhysObject_UpdateRotationSettings(&this->physics, player,
        player->transformation == PLAYER_FORM_HUMAN, NULL);

    // Trigger a clean reset when Kamaro's Dance finishes
    if (this->wasKamaroDancing && !BeltStrapHook_IsKamaroDancing(player)) {
        this->physics.needsReset = 1;
    }
    this->wasKamaroDancing = BeltStrapHook_IsKamaroDancing(player);

    // Keep a reset pending while transformed or in first-person camera
    if (player->transformation != PLAYER_FORM_HUMAN || BeltStrapHook_IsInFirstPerson(play, player)) {
        this->physics.needsReset = 1;
    }

    // Remove the actor while transformed into Deku/Goron/Zora/Fierce Deity
    if (player->transformation != PLAYER_FORM_HUMAN && gPlayerBeltStrapHook != NULL &&
        player->actor.draw == NULL) {
        Actor_Kill(&this->actor);
        gPlayerBeltStrapHook = NULL;
        return;
    }
}
```

> Note: For the full first-person camera check and Giant's Mask scale reset, you can copy `BeltStrapHook_IsInFirstPerson` and the Giant's Mask check directly from [z_beltStrapHook.c](https://github.com/bigmetalhead12/MMJackieModRedux/blob/main/src/z_beltStrapHook.c) in Jackie Mod Redux.

## Step 6: Hook `Player_Draw` to capture, solve, and render
Just like Walkthrough 1, use three hooks around `Player_Draw` so Player VPhys captures the torso and thigh limb matrices on the current frame before solving and drawing both chains:

```c
// 1. Before Player draws: update active collider settings for torso and thighs
RECOMP_HOOK("Player_Draw") void BeltStrapHook_on_Player_Draw(Actor* thisx, PlayState* play) {
    Player* player = GET_PLAYER(play);
    if (thisx != &player->actor || gPlayerBeltStrapHook == NULL) {
        return;
    }
    PhysCol_ApplySphereColliderEntries(beltStrapHook_colliderEntries, beltStrapHook_colliderEntryCount, player);
}

// 2. While Player's limbs draw: capture the torso attachment pose and torso/thigh collider centers
RECOMP_HOOK("Player_PostLimbDrawGameplay") void BeltStrapHook_on_Player_PostLimbDrawGameplay(
    PlayState* play, s32 limbIndex, Gfx** dList1, Gfx** dList2, Vec3s* rot, Actor* actor) {
    Player* player = GET_PLAYER(play);
    if (actor != &player->actor || gPlayerBeltStrapHook == NULL) {
        return;
    }
    PhysObject_OnPlayerLimbDraw(&gPlayerBeltStrapHook->physics, limbIndex);
}

// 3. Right after Player finishes drawing: solve physics for both chains and render the skeleton
RECOMP_HOOK_RETURN("Player_Draw") void main_Draw_BeltStrapHook_with_Physics(void) {
    if (gPlayerBeltStrapHook == NULL || gPlayStateBeltStrapHook == NULL) {
        return;
    }

    Player* player = GET_PLAYER(gPlayStateBeltStrapHook);
    PlayState* play = gPlayStateBeltStrapHook;

    if (player->transformation == PLAYER_FORM_HUMAN && player->actor.draw != NULL &&
        !(player->stateFlags2 & PLAYER_STATE2_20000000)) {
        BeltStrapHook* this = gPlayerBeltStrapHook;

        // Hide and queue a reset during first-person camera
        if (BeltStrapHook_IsInFirstPerson(play, player)) {
            this->physics.needsReset = 1;
            return;
        }

        // Advance physics only while unpaused (while paused, redraw the last solved pose)
        if (play->pauseCtx.state == 0) {
            PhysSphereCollider* activePairs[BELTSTRAPHOOK_CAPSULE_CAPACITY][2];

            // Run Verlet on both chains, resolve torso/thigh collisions, and write jointTable rotations
            PhysObjectFrameResult frameResult = PhysObject_UpdatePose(&this->physics, &this->actor, player,
                &gBeltStrapHookPhysPlayer, this->skelAnime.jointTable, activePairs);

            // Skip drawing this frame if the torso pose was not ready to rebuild the chains yet
            if (frameResult == PHYS_OBJECT_FRAME_SKIPPED) {
                return;
            }
        }

        // Render the Fast64 skeleton with the updated jointTable and Link's hit/jinx effects
        CustomPlayerActor_DrawFlexOpa(play, player, &this->actor, &this->skelAnime);
    }
}

// Intentionally left empty: drawing inside Player_Draw return keeps the belt strap hooks
// visible during Song of Time cutscenes when standard actor draw skips.
void BeltStrapHook_Draw(Actor* thisx, PlayState* play) {
}
```

## Quick tuning reference
- If your actor (in Jackie' case belt strap hook) feels too stiff or too floppy for the straps' length: Adjust `LIMB_MASS` (lower = lighter/more responsive) and `COLLISION_FACTOR` (higher = firmer bone lengths on long 11-limb chains).
- In this case, the belt strap hooks are all located on the player model's behind. For this reason, the torso sphere collider was set to be very large and offset to be located several units at the front of where the player's torso limb actually is. This offset and/or the radius of the torso sphere collider can be adjusted to tune the behavior of the belt strap hooks.
- If you want to add more animation-specific rotation conditions, you can add a new `PhysChainRotationPreset` and a new condition check function to the `beltStrapHook_rotationEntries[]` so Player VPhys switches rotation limits automatically during that player animation.
- If you want your actor here (belt strap hook example in Jackie's case) to have a stationary attachment (like the ponytail) instead of a loose hanging attachment, change `.firstBoneRotation` from `PHYS_FIRST_BONE_ROTATE_XY` to `PHYS_FIRST_BONE_ROTATE_FROM_PINNED`.