# Add an enemy

At the end of this chapter, a new enemy patrols your level, hears and sees the players, chases and attacks them.
An enemy is a Data Asset and a pawn. Every enemy uses the same brain, so you write no graph.

The template proves it with two enemies from the same code.
The Wanderer is slow, sees 15 m at 60 degrees on each side, and forgets fast.
The Hunter is fast, sees 25 m at 75 degrees on each side, hears 20 m away and has 150 health.

## Before you start

- The [Quick start](quick_start.md) chapter, done.
- A level with a `NavMeshBoundsVolume` over every room, and its `RecastNavMesh` set to `Dynamic`.
  [Make your own stalker](make_your_own_stalker.md) shows how.

---

## Create the Data Asset

1. Open `Content/MPHorror/Blueprints/DataAssets/Enemy/Childs`.
2. Right-click `DA_Enemy_Wanderer` or `DA_Enemy_Hunter`, and select **Duplicate**.
3. Name the copy `DA_Enemy_` followed by the name of your enemy.
4. Double-click the copy to open it.
5. Change the fields. The chapter [Make your own stalker](make_your_own_stalker.md#all-the-fields) lists them all.

The brain's perception has its own limits: sight 3000 cm, lose sight 3500 cm, hearing 3000 cm.
A range in the Data Asset above these limits has no effect.
To raise a limit for every enemy, select the `AIPerception` component of `BP_EnemyAIController` and open `Senses Config`.

---

## Place the enemy

1. Drag `BP_DemoEnemyCharacter` from `Content/MPHorror/Demo/Blueprints/Characters` into the level.
2. In the Details panel, under `Settings`, `Enemy`, set `Enemy Data` to your Data Asset.

The demo map uses `BP_ZombieCharacter`, a zombie with its own mesh and animations.
Its two Data Assets show the two ways to set a body: `DA_Enemy_Zombie_Hunter_Demo` sets `Character Mesh`, and
`DA_Enemy_Zombie_Wanderer_Demo` keeps the mesh of the Blueprint.

---

## Give it a patrol

1. Drag `BP_PatrolPath` from `Content/MPHorror/Blueprints/AI` into the level.
2. Move the points of its spline along the path.
3. Close the spline for a loop. Leave it open for a walk there and back.

    ![A closed patrol path seen from above, with four points that go through two rooms.](img/add_an_enemy/01-patrol-path.png){ width="640" }

4. Select the enemy and set `Patrol Path` to the path.

    ![A placed enemy with its Enemy Data and its Patrol Path set.](img/add_an_enemy/02-placed-enemy.png){ width="600" }

An enemy with no patrol path waits where it stands.

---

## Give it attacks

1. Open `Content/MPHorror/Blueprints/DataAssets/EnemyAttack/Childs`.
2. Duplicate `DA_EnemyAttack_Strike` and open the copy.
3. Set `Range`, `Damage`, `Hit Delay` and `Duration`.
4. Set `Animation`. The montage must play in the `DefaultSlot` slot.
5. Set `Sound` and `Hit Sound`.
6. Add the attack to the `Attacks` list of your enemy's Data Asset.

The brain picks among the attacks in range.
A grab holds the player until the player presses enough times, or a teammate hits the enemy.
A grab never takes a player who is in the air, for example a player thrown back by a charge.

---

## Give it its own body

The Data Asset holds the body too, so a new mesh needs no new class.

1. Open the Data Asset of your enemy.
2. Under `Settings`, `Appearance`, set `Character Mesh`.
3. Under `Settings`, `Animation`, set `Anim Class` to its Animation Blueprint.

    ![The Data Asset of a zombie: Character Mesh is set, and Anim Class is empty, so it keeps the one of the pawn.](img/add_an_enemy/03-enemy-body.png){ width="600" }

An empty field keeps the mesh or the Animation Blueprint of the pawn.
The mesh must use the skeleton of the UE5 mannequin, because the enemy montages use it.
[Use your own character](use_your_own_character.md#make-the-animation-blueprint) shows how to make the Animation Blueprint.

For another scale or for more components, create a child of `BP_EnemyCharacterBase`, with no graph.
`BP_StalkerCharacter` does it to carry its flamethrower.

Any other pawn works too, if it does three things:

- It implements `BPI_Enemy`.
- Its `AI Controller Class` is `BP_EnemyAIController`.
- It has a `BP_HealthComponent`. The Data Asset sets its health.

---

## Connect your own systems

| What you want | What to use |
|---|---|
| Music or a HUD that reacts to the enemy | The `OnEnemyStateChanged` event dispatcher of the pawn. It sends the new state. |
| A noise that enemies hear: a door, a dropped object | `EmitNoise` of `BP_NoiseEmitterComponent`, or the engine node **Report Noise Event**. |
| Enemies that stop for a cutscene or a test | `SetAIEnabled` on `BP_EnemyAIController`. |

In the console of the host window, `ke * SetAIEnabled false` turns off every enemy.

---

## Check that it works

1. Play with two players.
2. In the client window, watch the enemy walk its patrol.
3. Run near it, out of its sight. The enemy turns and walks to the noise.
4. Let it see the client. It chases and attacks. The client's health drops in the client window.

    ![A zombie grabs the player in the corridor, and a second one comes from behind.](img/add_an_enemy/04-enemy-in-game.jpg){ width="800" }

5. Hide out of its sight. It searches around the last place it saw the client, then goes back to its patrol.

## If it does not work

| What you see | What to check |
|---|---|
| The enemy does not move at all. | The level has no navigation, or the `RecastNavMesh` is not `Dynamic`. Rebuild the navigation. |
| The enemy stands still and never patrols. | `Patrol Path` is empty on the placed enemy. |
| The enemy sees no farther than 30 m, whatever the Data Asset says. | That is the limit of the brain's perception. |
| A change on the Data Asset class does not reach a placed enemy. | Select the placed enemy in the level, check its values, and save the level. |

---

[Join the Discord](https://discord.gg/EqHCtq38jy)
