# Doors, keys and puzzles

At the end of this chapter, your level has locked doors, keys, a code lock and an item pedestal.
You set them on the placed actors and in Data Assets, with no graph.

A player who joins during the game sees every door, lock and pedestal in its current state.

## Before you start

- The [Add an item](add_an_item.md) chapter, done: a key is an item.

---

## Place a door

1. Open `Content/MPHorror/Blueprints/Environments/Doors`.
2. Drag `BP_Door_Single` or `BP_Door_Double` into an opening of a wall.
3. In the Details panel, set the fields under `Settings`.

| Field | What it does |
|---|---|
| `Door Type` | A `DA_Door_*` Data Asset: the sounds, the time to open, the angle, and how the player unlocks it. |
| `Door State` | The state at the start, for example `Closed`, `Open` or `Locked`. |
| `Required Item` | The item that unlocks the door. Empty on a locked door: the door has no key. |
| `Unlock from Front Only` | For a door with no `Required Item`: a player opens it from its front. The front is the side that its X axis points to. |
| `Discard Key when Unneeded` | The key leaves the inventory when no other door waits for it. |
| `Interaction Settings` | How the player opens and closes the door: press, hold or mash. |

The texts of the prompt are under `Settings`, `Text`.

A locked door opens in one of three ways:

| `Required Item` | `Unlock from Front Only` | What opens the door |
|---|---|---|
| Set | On or off | The item, from both sides. |
| Empty | On | A player at the front. This is a one-way door. |
| Empty | Off | Only a puzzle that has the door in its `Solve Targets`. |

A `DA_Door_*` Data Asset is a type of door. To make your own, duplicate `DA_Door_Interior` in
`Content/MPHorror/Blueprints/DataAssets/Door/Childs`.

`DA_Door_Reinforced`, in the same folder, is a door that no enemy breaks. Use it for a door that a puzzle opens.

| Fields of a door type | What they do |
|---|---|
| `Open Duration`, `Open Angle` | The time to open, in seconds, and how far the leaf turns, in degrees. |
| `Open Sound`, `Close Sound`, `Locked Sound`, `Unlock Sound` | The sounds of the door. |
| `Unlock Interaction`, `Unbar Interaction` | How the player unlocks the door with its key, and how the player opens a one-way door: press, hold or mash. |
| `Can be Broken` | An enemy that breaks doors can break this type when it is barred: locked, with no `Required Item`. A door that needs a key never breaks. |
| `Bash Count`, `Bash Interval` | How many hits break the door, and the time between two hits. |
| `Break Impulse`, `Break Camera Shake` | How hard the leaves fly off when the door gives way, and the camera shake for the players nearby. The leaves then fall and stay on the floor. |
| `Bash Sound`, `Break Sound`, `Break Effect` | The sound of each hit, then the sound and the effect when the door gives way. |
| `Debris Mesh`, `Debris Transforms` | The pieces left on the ground: one mesh, placed once for each transform. |

`OnDoorStateChanged` tells your own systems that the door changed state.

---

## Make a locked door and its key

1. Place a door and set `Door State` to `Locked`.
2. Set `Required Item` to the key, for example `DA_Item_StorageKey`.

    ![A placed door that is locked and needs the storage key.](img/doors_keys_and_puzzles/01-locked-door.png){ width="600" }

3. Place the key in the level on a `BP_WorldItem`.

Any item can be a key. A new key is a new item: see [Add an item](add_an_item.md).
Turn off `Can Drop` on the key, so that a player cannot lose it.

The player uses the key from the door: hold **Interact** until the ring is full. The door unlocks and opens.
The `Unlock Interaction` of the door's Data Asset sets this: `Press`, `Hold` or `Mash`, and for how long.
Without the key, the prompt says what the door needs.

![Without the key, the prompt of the door names the key that it needs.](img/doors_keys_and_puzzles/02-locked-prompt.jpg){ width="640" }

---

## Make a one-way door

1. Place a door and set `Door State` to `Locked`.
2. Leave `Required Item` empty.
3. Turn on `Unlock from Front Only`, and turn the door so that its front faces the side that opens it.

    ![A one-way door: locked, with no Required Item, and with Unlock from Front Only on.](img/doors_keys_and_puzzles/03-one-way-door.png){ width="600" }

At the front, the player presses **Interact** until the ring is full. The `Unbar Interaction` of the door's Data Asset sets this.
From the back, the prompt says that the door is locked from the other side.
This is a shortcut that opens once the team has gone around.

---

## Add a code lock

1. Open `Content/MPHorror/Blueprints/DataAssets/CodeLock/Childs` and duplicate `DA_CodeLock_Armory`.
2. In the copy, set `Title` and `Code`.
3. Drag `BP_CodeLock` from `Blueprints/Environments/Interactables` into the level.
4. Set its `Code Lock` field to your Data Asset.
5. Add the locked door to its `Solve Targets` list.

    ![A placed code lock with its Data Asset and one door in Solve Targets.](img/doors_keys_and_puzzles/04-code-lock.png){ width="600" }

6. Set the `Door Type` of that door to `DA_Door_Reinforced`, so that no enemy breaks it.
7. Place the code where the players can find it, for example in a document.

| Fields of a code lock | What they do |
|---|---|
| `Symbols` | What each dial shows: a list of labels, each with an optional icon. The digits 0 to 9 in the example. |
| `Code` | The right position of each dial, as an index in `Symbols`. Its length sets the number of dials. |
| `Lock Mesh`, `Shackle Mesh`, `Dial Mesh` | The body of the lock, its shackle and one dial. The body needs a socket `Shackle`, and one socket for each dial: `Dial_1`, `Dial_2` and so on. With only a `Lock Mesh`, the body moves in one piece. |
| `Dial Sound`, `Wrong Sound`, `Open Sound` | The sounds of a dial that turns, of a wrong code and of the right code. |
| `Use Text`, `Wrong Text` | The text of the prompt, and the text of the screen after a wrong code. |

The screen of dials opens only for the player who uses the lock.

![The screen of the code lock, with four dials.](img/doors_keys_and_puzzles/05-code-screen.jpg){ width="691" }

The server checks the code. A right code opens the lock for every player, and the doors in `Solve Targets` unlock.
The dials turn to the code, the shackle comes out with the `Open Sound`, and the lock stays open on its hasp.

---

## Add an item pedestal

1. Open `Content/MPHorror/Blueprints/DataAssets/ItemPedestal/Childs` and duplicate `DA_ItemPedestal_Statuette`.
2. In the copy, set the item that the pedestal waits for.
3. Drag `BP_ItemPedestal` from `Blueprints/Environments/Interactables` into the level.
4. Set its `Pedestal` field to your Data Asset.
5. Add the door to its `Solve Targets` list.
6. Set the `Door Type` of that door to `DA_Door_Reinforced`.

The item leaves the inventory of the player who places it, and every player sees it on the pedestal.

![The pedestal of the demo map, in the middle of the squad room, with its statuette in place.](img/doors_keys_and_puzzles/06-pedestal.jpg){ width="800" }

| Fields of a pedestal | What they do |
|---|---|
| `Required Item` | The item that the pedestal waits for. |
| `Pedestal Mesh` | The pedestal in the level. |
| `Placed Offset` | Where the item stands, from the origin of the pedestal, in centimeters. |
| `Place Sound`, `Refuse Sound` | The sound when the item goes in place, and the sound when the player does not have it. |
| `Place Text`, `Requires Text` | The two texts of the prompt: with the item, and without it. |

A target can be any actor that implements `BPI_PuzzleTarget`. The doors implement it.
For your own systems, each code lock and each pedestal also has the event dispatcher `OnPuzzleSolved`.

---

## Check that it works

1. Play with two players.
2. In the client window, use the locked door without the key. The prompt says what the door needs.
3. Pick up the key, then use the door again. The door unlocks and opens in both windows.
4. Use the code lock and enter a wrong code. The screen says that the code is wrong.
5. Enter the right code. The lock opens, and its door unlocks in both windows.

## If it does not work

| What you see | What to check |
|---|---|
| Enemies find no path through the doors of a new level. | The `RecastNavMesh` of the level must be `Dynamic`. Rebuild the navigation after you place a door. |
| A one-way door unlocks from the wrong side. | Turn the door by 180 degrees. |
| A door with a key opens from both sides, and `Unlock from Front Only` is on. | The door has a `Required Item`. The field works only without one. |
| An enemy breaks a door that a puzzle must open. | The door has no `Required Item`, so it counts as barred. Set its `Door Type` to `DA_Door_Reinforced`, or to a type with `Can be Broken` off. |

---

[Join the Discord](https://discord.gg/EqHCtq38jy)
