# Make your own stalker

At the end of this chapter, a second stalker hunts the team in your level.
A stalker is a Data Asset. The brain shared by every enemy reads it, and a pawn carries it.
You write no graph and you create no class: the Data Asset also holds the mesh.

The template proves it with the Hound, `DA_StalkerHound_Demo`.
The Hound is a plain `BP_DemoEnemyCharacter` that gets this Data Asset on its instance, and nothing else.

## Before you start

- The [Quick start](quick_start.md) chapter, done.
- A level with a `NavMeshBoundsVolume` over every room.

---

## Know the parts

| Asset | What it is | What you change |
|---|---|---|
| `BP_EnemyDataAsset` | What an enemy is: speeds, health, senses, prey, attacks, sounds. | Nothing. You make instances of it. |
| `DA_Stalker_Demo`, `DA_StalkerHound_Demo` | The two demo stalkers. | You duplicate one and change the copy. |
| `BP_EnemyAttackDataAsset` | One attack: range, damage, timing, animation, sounds, grab. | You add its instances to the `Attacks` list. |
| `BP_EnemyCharacterBase` | The pawn of every enemy. It applies its Data Asset. | `Enemy Data` on the placed instance. |
| `BP_EnemyAIController` | The brain of every enemy: perception, prey, states, doors, safe rooms. | Almost nothing. |
| `BP_StalkerDirector` | Decides when the stalker comes in and when it leaves. | One per directed stalker. |
| `BP_StalkerSpawnPoint`, `BP_StalkerEncounterTrigger` | The entry points and the scripted encounters. | You place them. |
| `BP_SafeRoom` | A room that no enemy enters, where no player is a target. | You place it. |

The demo Data Assets are in `Content/MPHorror/Demo/Blueprints/DataAssets/Enemy/Childs`.
The director, the points and the triggers are in `Content/MPHorror/Blueprints/AI`.

---

## Create the Data Asset

1. Open `Content/MPHorror/Demo/Blueprints/DataAssets/Enemy/Childs`.
2. Right-click `DA_Stalker_Demo` and select **Duplicate**.
3. Name the copy `DA_` followed by the name of your stalker.
4. Double-click the copy to open it.

---

## Make it different

The table shows what sets the Hound apart from the stalker. Distances are in centimeters, speeds in centimeters per second.

| Field | Stalker | Hound | Result |
|---|---|---|---|
| `Max Health`, `Can Die` | 600, off | 250, on | The stalker never dies. The Hound dies. |
| `Knockdown Bones` | empty | thighs | Shots to the legs knock the Hound down. |
| `Speed by State`, Chase | 260 | 420 | The stalker walks. The Hound runs. |
| `Catch Up Speed` | 450 | 0 | Out of sight, the stalker speeds up to catch up. The Hound does not need to. |
| `Sight Range` | 2500 | 1200 | The Hound sees only what is close. |
| `Noise Priority Distance` | 800 | 1500 | The Hound goes first to the player who made noise. |
| `Hunt Uncertainty`, `Hunt Refresh Time` | 800, 12 | 300, 5 | The Hound hunts closer and more often. |
| `Target Switch Delay`, `Attacker Takes Priority` | 8, on | 2, off | The Hound changes prey fast. A hit on the stalker draws its anger. |
| `Can Break Through` | on | off | A barred door stops the Hound. |

All the fields are listed at the end of this chapter.

---

## Put it in the level

To place it:

1. Drag `BP_DemoEnemyCharacter` from `Content/MPHorror/Demo/Blueprints/Characters` into the level, or your own enemy pawn.
2. In the Details panel, under `Settings`, `Enemy`, set `Enemy Data` to your Data Asset.

To spawn it during the game:

1. Use **Spawn Actor from Class** with the class of your pawn.
2. Set the `Enemy Data` pin of the node to your Data Asset.

`Enemy Data` replicates. Each machine applies the same Data Asset, also a client that joins later.

To give it its own mesh, set `Character Mesh` and `Anim Class` in its Data Asset.
For another scale or for more components, create a child of `BP_EnemyCharacterBase` with no graph.
[Add an enemy](add_an_enemy.md#give-it-its-own-body) shows both.

---

## Set up the navigation

1. Select the `RecastNavMesh` actor of the level.
2. Set `Runtime Generation` to `Dynamic`.
3. Rebuild the navigation.

Doors and safe rooms change the navigation during the game.
With a static navigation, enemies find no path through doors.

---

## Direct it

One director drives one stalker.

1. Drag `BP_StalkerDirector` into the level.
2. Set `Stalker` to your placed stalker.
3. Set the other fields of the director.

    ![The fields of a placed BP_StalkerDirector.](img/make_your_own_stalker/01-director.png){ width="480" }

| Field | What it does |
|---|---|
| `Director Enabled` | Turns the director on or off. In the game, `SetDirectorEnabled(false)` also sends the stalker away. |
| `Start Dormant` | The stalker starts away from the level. |
| `Rest Time` | After this time away, the director brings the stalker in. |
| `Max Chase Time` | After this time out without hitting anyone, the stalker leaves. This gives the team a break. |
| `Min Appear Distance` | The stalker never comes in closer than this to the nearest player. |
| `Check Interval` | How often the director decides. |

Then place the entry points and the encounters:

1. Drag `BP_StalkerSpawnPoint` where the stalker may come in. Its arrow sets the direction.
2. Turn off `Usable by Director` on a point kept for an encounter.
3. Set `Entry Breakable` when the stalker breaks a barred door or a wall to come in.
4. Drag `BP_StalkerEncounterTrigger` where a player must start an encounter.
5. Set its `Director`, its `Spawn Point` and `Once`.

    ![A placed BP_StalkerEncounterTrigger with its Director, its Spawn Point and Once.](img/make_your_own_stalker/02-encounter-trigger.png){ width="600" }

The director uses the point that is out of every player's sight, far enough, outside safe rooms, and closest to the team.
A trigger brings the stalker in only when it is away and the director is on. Otherwise the trigger stays armed.

`GetPressure()` on the director returns a value from 0 to 1: the progress toward its next move.
Read it on the server, for music or a HUD.

---

## Add a safe room

1. Drag `BP_SafeRoom` into the room.
2. Fit its `Room Bounds` box to the walls.

No enemy enters the box, and a player inside is not a target.
The enemy searches outside, then goes back to its patrol or hunts another player.

---

## Caption its sounds

**Sound Captions** are off by default. A player can turn them on in the options.
A caption shows a short text and an arrow toward the sound, so the team knows where the stalker is.

1. Open `Content/MPHorror/Blueprints/DataAssets/SoundCaption/Childs`.
2. Duplicate `DA_SoundCaption_StalkerSteps`.
3. Set `Caption`, `Range`, `Duration` and `Show Direction`. `Range` is measured from the camera of the player.
4. Open `BP_HorrorPlayerController` and select `BP_SoundCaptionComponent`.
5. Under `Settings`, `Captions`, add a row to the `Captions` map: your sound, then your caption.

The steps and the presence sounds of an enemy already ask for their caption.
For a sound that you play yourself, call `Show Sound Caption` from `BPFL_SoundCaptions`, with the sound and its source.

---

## Check that it works

1. Play with two players.
2. In the client window, check that the stalker is not in the level at the start.
3. Walk the client into an encounter trigger. The stalker comes in at the trigger's point.

    ![The stalker comes down the corridor and burns the ground with its flamethrower.](img/make_your_own_stalker/03-stalker-in-game.jpg){ width="800" }

4. Let the stalker chase the client, then hide the client in the safe room. The stalker does not come in.
5. Wait for `Max Chase Time`. The stalker leaves, then comes back after `Rest Time`.

## If it does not work

| What you see | What to check |
|---|---|
| A change on the Data Asset class does not reach a placed enemy. | Select the placed enemy in the level, check its values, and save the level. |
| The stalker comes in during your tests. | Call `SetDirectorEnabled(false)` on the director at the start of the test. |
| Enemies walk through a new door or into a new safe room. | Rebuild the navigation. |
| The stalker never leaves after a chase. | Its entry points must stand on the navigation. |
| A safe room has no effect. | On its box, `Use System Default Obstacle Area Class` must be off. |
| An enemy spawned during the game ignores its Data Asset. | Set `Enemy Data` on the spawn node, or with a **Set** node. Both apply it on every machine. |

---

## All the fields

### AI, health and life

| Field | What it does |
|---|---|
| `Behavior Tree` | The tree that the brain runs. `BT_Enemy` is shared by every enemy. |
| `Max Health` | The health points. For an enemy that cannot die, it is the damage before it gets stunned. |
| `Can Die` | When it is off, health stops at 1 and the enemy never dies. |

### Body

| Field | What it does |
|---|---|
| `Character Mesh` | The mesh of the enemy. Empty: the mesh of its pawn. |
| `Anim Class` | The Animation Blueprint of the enemy. Empty: the one of its pawn. |

### Movement

| Field | What it does |
|---|---|
| `Speed by State` | The speed in each state: Idle, Patrol, Investigate, Chase, Attack, Search, Hunting, Retreating. A missing state keeps the current speed. Keep Knockdown, Stunned, Dead and Dormant at 0. |

### Perception

| Field | What it does |
|---|---|
| `Sight Range`, `Lose Sight Range` | The enemy sees up to the first distance, and loses sight past the second. |
| `Sight Half Angle` | Half the angle of the view cone, in degrees. |
| `Hearing Range` | How far the enemy hears a noise: steps, shots, doors. A louder noise carries farther. |
| `Lose Target Time` | The time without seeing its target before the enemy loses it. |
| `Search Duration`, `Search Radius` | How long the enemy searches, and how far from the last known position. |

The brain limits the sight to 3000 cm, the loss of sight to 3500 cm and the hearing to 3000 cm.
[Add an enemy](add_an_enemy.md#create-the-data-asset) shows where to raise these limits.

### Targeting and pursuit

| Field | What it does |
|---|---|
| `Target Switch Delay` | The shortest time before the enemy changes target, unless it lost sight of it. |
| `Attacker Priority Distance`, `Noise Priority Distance` | A player who hit the enemy, or made noise, counts as closer by this distance. |
| `Priority Memory Time` | How long this bonus lasts. |
| `Attacker Takes Priority` | When it is on, a hit draws the enemy's anger at once. |
| `Catch Up Distance`, `Catch Up Speed` | When the prey is out of sight and farther than the distance, the enemy speeds up. 0 turns it off. The enemy never teleports. |

### Hunting

| Field | What it does |
|---|---|
| `Hunts` | When it is on, an enemy with no prey and no noise walks toward the nearest standing player. |
| `Hunt Uncertainty` | The enemy aims at a random point in this radius around its prey: it comes to your area without knowing where you are. |
| `Hunt Refresh Time` | How often the enemy picks a new point. |

### Combat

| Field | What it does |
|---|---|
| `Attacks` | The attacks of the enemy. It picks among those in range. |
| `Special Cooldown` | The shortest time between two special attacks. |

An attack has `Attack Kind`, `Range`, `Damage`, `Hit Delay`, `Duration`, `Animation`, `Sound`, `Hit Sound` and `Cooldown`.
A grab adds `Grab Duration`, `Grab Damage`, `Escape Taps` and `Release Damage`.
`Escape Taps` is the number of presses the player needs to break free.
`Grab Distance` is how close the enemy moves to its prey when it grabs it. `Grab Loop Animation` plays while it holds the prey.
`Grab Release Animation` plays once when it lets go, and `Victim Animation` loops on the player who is held.
`Victim Release Animation` plays on the player after the bite. When the player breaks free, `Victim Shove Animation` plays on the player and `Grab Shoved Animation` plays on the enemy. Author each pair face to face, at `Grab Distance`.
`Grab Bite Time` is the moment of `Grab Release Animation` when the bite hurts. Three sounds follow the grab: `Grab Loop Sound` plays
while the enemy holds its prey, `Grab Bite Sound` plays at `Grab Bite Time`, and `Grab Shove Sound` plays when the player breaks free.
The voice of the player is on `BP_StruggleComponent`, under `Settings|Audio`: `Struggle Sound` and `Bitten Sound`.
During a grab, the weapon of the player is put away and the camera frames both characters. Tune this view on `BP_AimComponent`, under `Settings|Camera`: the `Grab` settings.
A grab never takes a prey that is in the air: `CanGrab`, in `BP_EnemyAIController`, refuses a falling prey. This
holds for every grab, yours too.

### Special attacks

An attack with `Is Special` on is a special attack. It waits for `Special Cooldown`.
Under `Settings`, `Tell`, an attack can have a tell: `Tell Time`, `Tell Animation` and `Tell Sound`. The enemy plays
it before it strikes, so the player can read it and dodge. A `Tell Time` of 0 means no tell.
`Min Range` is the shortest distance for the attack. `Knockback Distance` throws the player back when the attack hits.

Three special attacks have a class of their own, with their own fields:

| Class | Fields | What it does |
|---|---|---|
| `BP_EnemyChargeAttackDataAsset` | `Charge Speed`, `Charge Distance`, `Wall Stun Time`, `Recovery Time` | The enemy runs at its prey. A wall stuns it for `Wall Stun Time`. After a charge that hits, it waits `Recovery Time` before any other attack. |
| `BP_EnemySlamAttackDataAsset` | `Slam Radius`, `Slam Inner Damage`, `Slam Outer Damage` | A blow on the ground that hurts each player in the radius: `Slam Inner Damage` near the enemy, `Slam Outer Damage` at the edge. |
| `BP_EnemyThrowAttackDataAsset` | `Projectile Class`, `Projectile Speed` | The enemy throws a projectile. `BP_EnemyProjectile` is the one of the demo. |

The demo enemies do not use these three classes. To try one, right-click in the Content Browser, select **Miscellaneous**,
**Data Asset**, pick the class, set its fields, then add the attack to the `Attacks` list of your enemy.

### The flamethrower

The demo stalker has one attack: `DA_EnemyAttack_Flamethrower_Demo`, in
`Content/MPHorror/Demo/Blueprints/DataAssets/EnemyAttack/Childs`. It stands away from its prey, aims and burns the ground.
Its class is `BP_EnemyFlameAttackDataAsset`, and any enemy can use it.

| Field | What it does |
|---|---|
| `Range`, `Hit Delay`, `Duration` | How far the enemy starts, the time before the first burn, and the length of the jet. |
| `Damage`, `Damage Interval` | The damage of one burn, and the time between two burns. |
| `Flame Reach`, `Flame Radius` | The length of the jet, and its width at the end. A wall stops it. |
| `Aim Turn Rate` | How fast the jet follows the prey, in degrees per second. A low value lets the player run out of it. |
| `Muzzle Socket` | The socket the jet comes out of. The game takes the first component of the pawn that has it. |
| `Flame Effect`, `Flame Loop Sound`, `Flame End Sound` | The jet and its sounds. |
| `Ground Fire Class`, `Ground Fire Interval`, `Ground Fire Spacing` | The fire that the jet leaves on the ground. |

To give it to your enemy, add a component with a weapon mesh to its pawn. The mesh needs a socket with the name in `Muzzle Socket`.

### Damage and reactions

| Field | What it does |
|---|---|
| `Zone Damage Multipliers` | A damage multiplier for each bone. The head is 2.5. |
| `Stagger Damage` | The smallest damage that makes the enemy react. |
| `Hit React Front`, `Hit React Back`, `Hit React Left`, `Hit React Right` | The reaction to a hit from each side. |
| `Wake Up Montage` | For an enemy that starts asleep: how it gets up. Its brain waits for the end of the montage. Empty: it wakes up at once. |
| `Heavy Hit Damage`, `Heavy Hit Animation` | Past this damage, the enemy plays the heavy reaction. |
| `Can be Knocked Down` | Uncheck it for an enemy that never falls. |
| `Push Speed` | How fast a player who walks into the enemy pushes it, in cm/s. At 0, the enemy does not move. |
| `Knockdown Bones`, `Knockdown Damage`, `Knockdown Duration`, `Knockdown Montage`, `Get Up Montage` | Shots on these bones, added up to this damage, knock the enemy down for this time. The first montage plays the fall, the second one the way back up. |

### Doors

| Field | What it does |
|---|---|
| `Can Break Through` | The enemy breaks walls, crates, and locked doors with no `Required Item` when their type has `Can be Broken` on. It never breaks a door that needs a key. |
| `Break Attack` | The attack whose gesture and sound the enemy plays at each blow on a barred door, a wall or a crate. It deals no damage there. Empty: its first attack. |

### Phases

An enemy that cannot die has phases: a stun, a faster return, then a retreat.

| Field | What it does |
|---|---|
| `Stun Montage` | Empty: the enemy is never stunned. Set: at 1 health, the enemy is stunned for the length of this montage, then stands up with full health. |
| `Stun Drop Item` | The item the enemy drops when it is stunned. |
| `Enrage Speed Factor` | Each stun multiplies the speeds by this factor. |
| `Retreat After Stuns` | After this number of stuns, the director sends the enemy away. 0 turns it off. |

### Audio

| Field | What it does |
|---|---|
| `Alert Sound`, `Investigate Sound`, `Pain Sound`, `Death Sound` | The voice of the enemy. |
| `Sound Attenuation` | How far its sounds carry. |
| `Presence Loop`, `Appear Sound` | The sound around the enemy, and the sound when it comes in. |
| `Footstep Sounds` | Its steps for each surface. Empty: the default steps. |

---

[Join the Discord](https://discord.gg/EqHCtq38jy)
