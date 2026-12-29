# Find your way

This chapter is a map of the project: the folders, the Blueprint that holds each system, and where you set it.
Read it once, then come back to it when you look for a system.

---

## The folders

Everything the template sells is in `Content/MPHorror`. Nothing is at the root of `Content`.

| Folder | What it holds |
|---|---|
| `Blueprints` | All the logic: the systems, the characters, the AI, the menus and the Data Asset classes. |
| `Demo` | The demo content: the UE5 mannequin, the demo characters, the zombie, the stalker, their Data Assets and animations. Epic Games made part of it for demonstration (see [Credits](index.md#credits)). |
| `Maps` | `L_MainMenu`, `L_FeatureShowcase` and `L_Demo_Precinct`. |
| `Inputs` | The input mapping contexts `IMC_Default`, `IMC_Grabbed` and `IMC_Menus`. The input actions are in `Inputs/Inputs`. |
| `Animations`, `Meshes`, `Materials`, `Textures`, `Fonts` | The art. |
| `Audios`, `Effects`, `Physics` | The sounds, the particle effects, and the physical materials of each surface. |

---

## Where each system lives

Each system is a component. You find its settings in the Details panel of the component, under `Settings`.
The values under `No Edit` are the state of the system during the game: you read them, you do not set them.

### On the player character, `BP_HorrorCharacter`

| Component | What it does |
|---|---|
| `BP_LocomotionComponent` | Walk, sprint, crouch and quick turn. |
| `BP_AimComponent` | The aim camera over the shoulder. |
| `BP_InteractionComponent` | Finds what the player looks at, shows the prompt, and sends **Interact**. |
| `BP_HealthComponent` | Health, its states, and healing. |
| `BP_InventoryComponent` | The grid inventory: pick up, use, drop, combine, documents. |
| `BP_InspectComponent` | The 3D view of an item, with its hidden detail. |
| `BP_WeaponComponent` | The weapon in hand: fire, reload, melee. |
| `BP_PushComponent` | The player pushes a body that blocks the way. The speed is `Push Speed` in the Data Asset of the enemy. `Stagger Weight` sets how much the enemy loses its balance. The arm of the player comes from `Push Pose` in the Animation Blueprint. |
| `BP_StruggleComponent` | The escape from an enemy's grab, and the on-screen prompt that tells the grabbed player which key to mash. Leave `Prompt Widget Class` empty to show your own. |
| `BP_ReviveComponent` | Help a teammate who is down. |
| `BP_DownedPhysicsComponent` | The physical fall of a player who goes down. |
| `BP_PuzzleComponent` | The player's side of the puzzles, such as the screen of the code lock. |
| `BP_NoiseEmitterComponent` | The noise of the player's steps, that enemies hear. |
| `BP_FootstepComponent` | The sound of each step, by surface. `Running Footstep Sounds` is a second set for running. Empty: the walking steps play at every speed. |
| `BP_TensionComponent` | The sound of each zone, the stingers and the chase music. |
| `BP_BloodComponent` | Blood when the character is hurt. |
| `BP_BurnComponent` | The flames on a character that fire hurts. |
| `BP_ScreenEffectsComponent` | The screen of a hurt player. |

### On the player controller, `BP_HorrorPlayerController`

| Component | What it does |
|---|---|
| `BP_HUDComponent` | The HUD: health, ammo, teammates. Its event `OnHUDVisibilityChanged` tells your own world widgets when a screen opens or closes. |
| `BP_OptionsComponent` | The player's options: controls, audio, display, keys. |
| `BP_PauseMenuComponent` | The pause screen: Resume, Options and Leave game. Escape, P or Start opens it. |
| `BP_SoundCaptionComponent` | Captions for the sounds that matter, with an arrow toward their source. |

The player controller reads the input actions and calls the components of the pawn.
A component never reads a key, so you can put a component on your own pawn and keep your own controls.

### On the game mode, `BP_HorrorGameMode`

| Component | What it does |
|---|---|
| `BP_SaveComponent` | The save of the host: the world and the profile of each player. A saved game continues from the main menu. |
| `BP_PlayerSessionComponent` | Players who join during the game, and players who leave. |

### On the game state, `BP_HorrorGameState`

| Component | What it does |
|---|---|
| `BP_MapComponent` | The building map: the rooms that the team found and finished. |
| `BP_ItemStorageComponent` | The chest of the safe rooms, shared by the team. |
| `BP_CoopStatusComponent` | Who is down, and the end of the game when the whole team is down. |

### On the enemies, `BP_EnemyCharacterBase`

Each enemy has `BP_HealthComponent`, `BP_BloodComponent`, `BP_FootstepComponent` and `BP_EnemyPresenceComponent`.
`BP_EnemyPresenceComponent` plays the sound around an enemy and the sound of its arrival.
The brain is `BP_EnemyAIController`, in `Blueprints/AI`. [Add an enemy](add_an_enemy.md) covers it.

### In the main menu

`L_MainMenu` uses `BP_MenuGameMode` and `BP_MenuPlayerController`, in `Blueprints/Menu`.
`BP_SessionComponent`, on `BP_MenuPlayerController`, hosts, finds and joins games.

---

## The content: Data Assets

The content of the game is in Data Assets, so you add content without a graph.
Each family is in its own folder of `Blueprints/DataAssets`: the class `BP_<Family>DataAsset`, and its instances in `Childs`.

| Family | One Data Asset is |
|---|---|
| `Item` | One item. See [Add an item](add_an_item.md). |
| `CombineRecipe` | One recipe. See [Add a combine recipe](add_a_combine_recipe.md). |
| `Weapon`, `WeaponAnimSet` | One weapon, and the animations of a way to hold it. See [Add a weapon](add_a_weapon.md). |
| `ImpactSet` | The impact of a shot: `Effects` has one entry for each surface, `Default Effect` covers the others. |
| `Enemy`, `EnemyAttack` | One enemy and one attack. See [Add an enemy](add_an_enemy.md). |
| `Door` | One type of door. |
| `CodeLock`, `ItemPedestal` | One code lock and one item pedestal. |
| `Document` | One document that the player reads. See [Add an item](add_an_item.md#add-a-document). |
| `SurfaceSound` | One set of footstep or shell sounds: `Sounds` has one entry for each surface, `Default Sound` covers the others. `Left Foot Sounds` is a second set for the left foot. Empty: both feet sound the same. |
| `SoundCaption` | The caption of one sound. See [Make your own stalker](make_your_own_stalker.md#caption-its-sounds). |
| `KeyLabels` | The short names of the gamepad buttons in the screen hints, in `Labels`: A, LB, D-PAD. |

---

## The level actors

Drag these Blueprints into a level. They are in `Blueprints/Environments`.

| Folder | Blueprints |
|---|---|
| `Items` | `BP_WorldItem`, an item on the floor. |
| `Doors` | `BP_Door_Single` and `BP_Door_Double`. A locked door and a one-way door are settings of these two. |
| `Interactables` | `BP_CodeLock`, `BP_ItemPedestal`, `BP_SavePoint`, `BP_ItemBox`, `BP_LightSwitch`. |
| `Exploration` | `BP_SafeRoom`, `BP_MapRoom`, `BP_Document`, `BP_SceneInspectable`, `BP_AmbienceZone`. |
| `Breakables` | `BP_BreakableWall` and `BP_BreakableCrate`, that a stalker breaks. |
| `Lighting` | `BP_FlickerLight`, a light that flickers. |
| `Props` | `BP_PhysicsProp`, furniture that players and enemies push. See [Rebuild the demo map](rebuild_the_demo_map.md#add-furniture-that-players-push). |

The AI actors are in `Blueprints/AI`: `BP_PatrolPath`, `BP_StalkerDirector`, `BP_StalkerSpawnPoint`, `BP_StalkerEncounterTrigger`, `BP_AmbushTrigger`.

Chapters 3, 7, 8 and 9 cover the items, the AI actors, the doors and the puzzles. Set the others on the placed actor:

| Blueprint | What to set |
|---|---|
| `BP_SavePoint` | `Respawn Spots`: where the players stand when the game continues from this point. |
| `BP_ItemBox` | Its prompt and its sounds. Every chest of a level opens the same storage. |
| `BP_LightSwitch` | `Controlled Lights`: the lights that it turns on and off. `Is On` is the state at the start. |
| `BP_MapRoom` | `Room Name`. Fit its `Room Bounds` box to the room, from the floor to the ceiling, and the room shows on the building map. The room stays marked as searching while a pickup overlaps this box. |
| `BP_AmbienceZone` | `Ambience Loop`, and `One Shots` for the sounds that play from time to time. Fit its `Zone Bounds` box. |
| `BP_SafeRoom` | `Music`, `Music Volume` and the fades. |
| `BP_BreakableWall`, `BP_BreakableCrate` | `Bash Count` and `Bash Interval`: how many hits break it, and the time between two hits. |
| `BP_FlickerLight` | `Base Intensity`. |

Every actor that a player uses has `Interaction Settings`, under `Settings`, `Interaction`.
Its `Mode` is `Press`, `Hold` or `Mash`. `HoldDuration` is in seconds, and `MashCount` is the number of presses.

![The Interaction Settings of a placed door: the mode, the hold time and the number of presses.](img/find_your_way/01-interaction-settings.png){ width="480" }

---

## The rules of the game

These settings change how the template plays. Set each one on its component.

| Rule | Component | Setting |
|---|---|---|
| The size of the inventory | `BP_InventoryComponent` | `Columns`, `Rows`, and `Max Rows` for the largest size after the pouches |
| The size of the chest | `BP_ItemStorageComponent` | `Columns`, `Rows` |
| The items of a new player | `BP_PlayerSessionComponent` | `Starting Items` |
| A player at 0 health goes down instead of dying | `BP_HealthComponent` | `Can be Downed` |
| The time to save a player who is down | `BP_HealthComponent` | `Bleed Out Time`, in seconds |
| The time to help a teammate, and the health after it | `BP_ReviveComponent`, `BP_HealthComponent` | `Revive Duration`, `Revive Health Fraction` |
| The time between the game over and the last save | `BP_CoopStatusComponent` | `Restart Delay`, in seconds |
| Shots that hurt teammates | `BP_WeaponComponent` | `Allow Friendly Fire` |
| Shots without aiming | `BP_WeaponComponent` | `Fire Requires Aim`, off |
| The reach of **Interact** | `BP_InteractionComponent` | `Interaction Range`, in centimeters |
| The distance of the camera | `BP_AimComponent` | `Explore Arm Length`, `Aim Arm Length` |

---

## The interfaces

The interfaces are in `Blueprints/Interfaces`.
Your own actors can join a system through them, without a change to the template's Blueprints.
For example, an actor that implements `BPI_Interactable` gets the prompt and **Interact**.
Its `GetInteractionSettings` function chooses how the player uses it: one press, a hold, or repeated presses.
A component that implements `BPI_ItemConsumer` receives the items that a player uses.

---

[Join the Discord](https://discord.gg/EqHCtq38jy)
