# Rebuild the demo map

This chapter explains how `L_Demo_Precinct` is put together, so that you can change it or build your own map the same way.
The map is a police station on one floor. A modular kit makes the building, props furnish the rooms, and the systems of the template sit on top.

## Before you start

- The chapters [Add an enemy](add_an_enemy.md), [Make your own stalker](make_your_own_stalker.md) and [Doors, keys and puzzles](doors_keys_and_puzzles.md), read.

---

## Know the layout

The precinct has one floor. A corridor makes a ring around the squad room, and every other room opens on that ring.

- The front holds the porch, the waiting room and the front desk.
- The ring goes around the squad room. Its windows show the pedestal, the goal of the demo, from every side.

    ![The squad room, in the middle of the ring.](img/rebuild_the_demo_map/01-squad-room.jpg){ width="800" }

- The storage room and the records room are on the west side. The locker room, a safe room, and the captain's office are on the east side.
- The back holds the cells, the garage and the armory. You go in through the cells, and a door that opens from the garage brings you back to the ring.

    ![The garage, at the back of the building.](img/rebuild_the_demo_map/02-garage.jpg){ width="800" }

- The yard behind the garage is the end of the demo.

The ring lets the team lose the stalker: there is no dead end on it.

---

## Find the actors

Every actor of the map has a label that starts with `Precinct_`. The World Outliner sorts them in folders.

| Folder | What it holds |
|---|---|
| `Precinct/Architecture` | The building, made with the kit: the walls, the floors, the ceilings, the cells and the outside. |
| `Precinct/Props` | The furniture, with one folder for each room. |
| `Precinct/Decals` | The marks on the walls and on the floors. |
| `Precinct/Doors` | The doors, with their state and their key. |
| `Precinct/Items` | The items and the documents. |
| `Precinct/Puzzles` | The code lock of the armory and the pedestal of the squad room. |
| `Precinct/SafeRooms` | The safe room of the lockers: the zone, the save point and the chest. |
| `Precinct/Ambience` | One `BP_AmbienceZone` for each room, with its sound loop. |
| `Precinct/Map` | One `BP_MapRoom` for each room. |
| `Precinct/Enemies` | The enemies, and the ambush of the cells. |
| `Precinct/Stalker` | The stalker, its director, its entry points, its two encounters and the wall it breaks. |
| `Precinct/Lighting` | The lights, the fog and the post process volume. `Fixtures` holds the lamps that you see. |
| `Precinct/Navigation` | The navigation links of the open cell doors. |
| `Precinct/Gameplay` | The player starts, the navigation bounds and the exit zone. |


---

## Add furniture that players push

1. Place a `BP_PhysicsProp` from `Blueprints/Environments/Props` in the level.
2. In the **Details** panel, set its `Mesh`. The mesh needs a simple collision: boxes, spheres, capsules or convex shapes.
3. Set its `Mass` in kilograms, and its `Impact Sound`.

The server moves the prop and every player sees it at the same place. Players and enemies push it when they walk into it, and nobody steps on it. The chairs of the demo map use this Blueprint.

---

## Follow the chain of keys

| Step | Where | It opens |
|---|---|---|
| The storage key | On a desk of the squad room | The storage room. The stalker comes in for the first time. |
| The office key | In the storage room | The captain's office. |
| The cell block key and the memo | In the captain's office | The cells. The memo gives the code `0 4 1 7`. |
| The code `0 4 1 7` | On the lock of the armory | The armory. The stalker comes in for the second time. |
| The statuette | In the armory | Placed on the pedestal of the squad room, it unlocks the door of the yard. |

The weapons and their ammo wait along the way.

| What | Where |
|---|---|
| The pistol and its ammo | On the desks behind the counter of the front desk |
| The fire axe | On the bench of the south corridor |
| The smokeless powder and the handgun casings, that combine into ammo | In the squad room and in the records room |
| The shotgun | On the workbench of the armory |
| The shotgun shells | In the storage room and in the armory |

---

## Change a room

The meshes of the building are in `Content/MPHorror/Meshes/Environments/Modular`. The furniture is in `Content/MPHorror/Meshes/Props`.

1. Build each wall with the wall pieces of the kit. A piece with a door leaves the opening for a door Blueprint.
2. Close each outer corner with the corner piece. Two walls that only meet leave a gap.
3. The walls are 260 cm high. For a higher room, add a top piece on each wall, such as `SM_Kit_Wall_Top_200` on a 200 cm wall. The precinct does it: its ceilings are at 320 cm.
4. Put each item on a full piece of furniture, such as a desk or a cabinet. An item inside a shelf is behind the collision of the shelf, and the player cannot look at it.
5. Leave more than 40 cm between two things that the player can use. Closer than that, the prompt can go to the wrong one.
6. Leave a path of more than 70 cm for the enemies. For a smaller opening, add a `NavLinkProxy` with one point on each side, as the open cell doors do.
7. Rebuild the navigation, then save the map.

---

## End the demo

`BP_DemoExit`, in `Content/MPHorror/Demo/Blueprints/Environments`, is the zone in the yard.

1. The demo ends when every player stands in the zone. A player who is down somewhere else stops the end.
2. A player who waits in the zone reads a message until the team arrives.
3. At the end, every machine goes back to the main menu, which shows the end message.

| Field | What it does |
|---|---|
| `End Text` | The message of the main menu after the end. |
| `Waiting Text` | The message for a player who waits in the zone. |
| `Next Map` | The map where the server takes the whole team. Leave it empty to end the demo and go back to the main menu. |
| `Fade Time` | How long the screen takes to go black before the next map, in seconds. |
| `Travel Sound` | The sound that every player hears when the team leaves for the next map. |
| `Menu Map` | The map that opens after the end. |
| `Host Delay` | The host leaves after the clients by this time, in seconds. The clients do not read that the host left. |
| `Check Interval` | How often the server checks the zone, in seconds. |
| `Message Widget Class` | The widget that shows the waiting message. |

The server decides the end once, then tells every machine.

`L_FeatureShowcase` uses the same Blueprint at the end of its hall, with `Next Map` set to `L_Demo_Precinct`.
To chain your own maps, place a `BP_DemoExit` at the end of each one and set its `Next Map`.

---

## Set up the navigation

1. Cover the building and the yard with one `NavMeshBoundsVolume`.
2. Set `Runtime Generation` of the `RecastNavMesh` to `Dynamic`.
3. Rebuild the navigation, then save the map.

The doors and the safe rooms change the navigation during the game.

---

## Light a room

The rule of the precinct: a room is dark, but the floor in front of the player is always readable.

- Each light comes from a lamp that the player sees: a ceiling fixture, a round wall lamp or a desk lamp.
- Cold tubes on the ceiling light the corridors and the large rooms.
- A tube that flickers uses `BP_FlickerLight`, and always has a fixed light on each side. A room never goes black.
- Desk lamps light the offices. Warm, steady lights mark the safe rooms.
- The post process volume of the map fixes the exposure, so the brightness of a room depends only on its lights.

To make a room brighter, raise its lights. Do not change the exposure: it would change every room.

---

## Check that it works

1. Play with two players.
2. Walk the client from the porch to the yard, along the chain of keys.
3. Bring the host into the yard. Both windows go back to the main menu with the end message.

## If it does not work

| What you see | What to check |
|---|---|
| Enemies stand still, or the stalker never reaches a room. | `Runtime Generation` is not `Dynamic`, or the navigation does not cover that room. |
| The demo does not end when both players are in the yard. | A player is down, or a player stands outside the box of `BP_DemoExit`. |

---

[Join the Discord](https://discord.gg/EqHCtq38jy)
