# Set up an ambush

At the end of this chapter, enemies sleep in a room of your level and wake up when a player walks in.
A sleeping enemy perceives nothing and does not move, but the players can see it and kill it.
You set the ambush on the placed actors, with no graph.

## Before you start

- The [Add an enemy](add_an_enemy.md) chapter, done: you know how to place an enemy.

---

## Put the enemies to sleep

1. Place the enemies of the ambush in the level.
2. Select each one. In the Details panel, under `Settings`, `AI`, turn on `Start Asleep`.

    ![A placed enemy with Start Asleep on.](img/set_up_an_ambush/01-start-asleep.png){ width="600" }

`Start Asleep` is a setting of each placed enemy. The other enemies of the same Data Asset stay awake.

The demo map uses `BP_ZombieCharacter` for its sleeping enemies. It sleeps against a wall and takes about 4.7 seconds to get up.

---

## Place the trigger

1. Drag `BP_AmbushTrigger` from `Content/MPHorror/Blueprints/AI` into the level.
2. Select its `TriggerBox` component and fit the box to the area that starts the ambush.

    ![The box of an ambush trigger, in front of three sleeping enemies.](img/set_up_an_ambush/02-trigger-box.png){ width="640" }

3. In the Details panel, under `Settings`, `Ambush`, add the sleeping enemies to the `Enemies` list.
4. Keep `Once` on, so that the ambush happens one time only.

    ![The fields of the trigger, with three enemies in the list and Once on.](img/set_up_an_ambush/03-trigger-fields.png){ width="600" }

| Field | What it does |
|---|---|
| `Enemies` | The enemies that wake up. |
| `Once` | When it is on, the trigger works one time only. |
| `Wake Noise Loudness` | The loudness of the noise at the player who started the ambush. 2 by default: each woken enemy hears it at twice its `Hearing Range`. |

When a player enters the box, the server wakes up every enemy of the list.
Each enemy gives its alert cry, on every machine.
Then the trigger makes a noise where the player stands.
A woken enemy that faces a wall still hears the noise. It goes to find the player as soon as it is on its feet.

---

## Start the ambush from another event

`TriggerAmbush` is a public function of `BP_AmbushTrigger`, in the category `Ambush`.
Call it from any event of your level: a door that opens, an item that a player picks up.

- `TriggerAmbush` with a pawn in `Triggering Pawn` wakes the enemies and makes the noise at that pawn.
- `TriggerAmbush` with no pawn only wakes the enemies.

Call it on the server.

To wake one enemy without a trigger, call `WakeUp` of the interface `BPI_Enemy` on that enemy, on the server.
`IsAsleep` of the same interface tells if an enemy still sleeps.

---

## Check that it works

1. Play with two players.
2. In the client window, walk close to a sleeping enemy, outside the box. It does not move.

    ![A zombie sleeps against the wall of a cell.](img/set_up_an_ambush/04-sleeping-enemy.jpg){ width="800" }

3. Walk the client into the box. Every enemy of the list gives its cry, then comes to the client.
4. Check in the host window that the enemies move to the same places.

## If it does not work

| What you see | What to check |
|---|---|
| The enemies wake up but stay in place. | `Wake Noise Loudness` is too low for their `Hearing Range`, or the navigation does not reach them. |

---

[Join the Discord](https://discord.gg/EqHCtq38jy)
