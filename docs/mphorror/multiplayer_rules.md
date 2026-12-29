# Write your own system for multiplayer

Every system of the template answers three questions before its first node.
Answer them for your own system, and it works for every player, also for a player who joins during the game.

## Before you start

- The [Find your way](find_your_way.md) chapter, read.

---

## Who owns the state?

The server owns the state, nearly always.
A client asks the server, and the server decides.
A state that a client computes alone is a state that a client can fake.

In the template, the server writes the inventory, the doors, the puzzles, the health and the enemies.
An enemy's brain exists only on the server. The clients see only its pawn.

---

## How does the state travel?

| What you send | Use | Example in the template |
|---|---|---|
| A state that lasts | A `Replicated` or `RepNotify` variable | `Door State` of a door, `Enemy Data` of an enemy |
| A state for one player only | A variable replicated to the owner only | The inventory of each player |
| A moment: a sound, a hit, an effect | A `Multicast` event, often not reliable | The sound of a door that is locked, the cry of an enemy |
| A request from a player | A `Run on Server` event | `Server_UseItem`, `Server_CombineItems` |

Never send a lasting state with a `Multicast` event.
A player who joins later does not receive it, and sees the door closed when it is open.

A door also replicates the time of its last change.
A player who joins sees an open door already open, with no sound and no movement.

---

## Who may ask?

A `Run on Server` event is a door that any client can open. Check everything it receives.

`Server_UseItem` is an example. It receives only a cell of the grid. Then the server:

1. finds the stack in that cell, in its own copy of the inventory;
2. refuses everything when the inventory is locked, for example when the player is down;
3. checks that a component of the pawn accepts the item;
4. applies the effect, then removes one unit.

The client never sends an item, a quantity or a result: the server finds them itself.

---

## Leave a game

A player leaves from the pause screen, with **Leave Game**.
The screen asks to confirm. For the host, it says that the game closes for every player.

- A client goes back to the main menu. Its items drop where it stood, and the others keep playing.
- The host closes the game. Each client goes back to the main menu with the message "The host left the game.".

The pause screen, the options and the sound captions are local to each player. They do not replicate.

---

## Check from a client

1. Play with two players, and watch from the client window.
2. For a system with a lasting state, turn on **Allow late joining** in **Editor Preferences**, under **Experimental**.

    ![Allow late joining, turned off by default, in Editor Preferences.](img/multiplayer_rules/01-late-joining.png){ width="480" }

3. While the game runs, click **Add Client** in the toolbar. A new player joins the game.
4. Check that the new player sees the same state: an open door, a picked-up item, a dead enemy.

On a listen server, the host is the server and a player at the same time.
`Has Authority` and `Is Locally Controlled` are both true on the host. A mistake in a multiplayer system often shows only on a client.

---

## Name the events

| Prefix | Event |
|---|---|
| `Server_` | Run on Server |
| `Client_` | Run on Owning Client |
| `Multicast_` | Multicast |

---

[Join the Discord](https://discord.gg/EqHCtq38jy)
