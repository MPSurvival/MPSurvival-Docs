# Quick start

At the end of this chapter, you play the template with two players in the editor.
You also know the three maps and the default controls.

## Before you start

- Unreal Engine 5.5, or the later version you bought the template for.
- The project opened once, so that the shaders are compiled.

---

## Open the project

1. Open `MPHorror.uproject`.
2. Wait for the editor to open `L_Demo_Precinct`. This map is the start map of the editor.

The template has three maps, all in `Content/MPHorror/Maps`:

| Map | What it is |
|---|---|
| `L_MainMenu` | The main menu. The game starts here: play alone, play together, join a game, continue a saved game, options. |
| `L_FeatureShowcase` | One numbered zone for each feature, with panels that explain it. The main menu starts here. The doors at the far end of the hall lead to the demo. |
| `L_Demo_Precinct` | The demo: a small police station on one floor. You go in through the porch and leave through the yard, behind the garage. |

---

## Play with two players

1. In the toolbar, open the menu next to the **Play** button.
2. Under **Multiplayer Options**, set **Number of Players** to `2`.
3. Set **Net Mode** to **Play As Listen Server**.
4. Select **New Editor Window (PIE)**, then click **Play**.

    ![The Play options: New Editor Window (PIE) is selected, and Number of Players is 2.](img/quick_start/01-play-options.png){ width="271" }

Two windows open. The first window is the host, and the host is also a player. The second window is a client.

![The client window of the demo: your character in front, and the host beside it in the corridor.](img/quick_start/02-two-players.jpg){ width="800" }

Always check your changes from the client window.
The host runs the server, so a mistake in a multiplayer system often shows only on a client.

---

## Learn the controls

The controls ship in QWERTY. Each player can change them in **Options**.

| Action | Keyboard and mouse | Gamepad |
|---|---|---|
| Move | `W` `A` `S` `D` | Left stick |
| Look | Mouse | Right stick |
| Sprint | `Left Shift` | Left stick click |
| Crouch | `C` | Left shoulder |
| Aim | Right mouse button | Left trigger |
| Fire | Left mouse button | Right trigger |
| Reload | `R` | Left face button |
| Melee | `F` | Right shoulder |
| Interact | `E` | Bottom face button |
| Quick turn | `X` | Right face button |
| Inventory | `Tab` | Top face button |
| Switch shoulder | `V` | Right stick click |
| Weapon shortcuts | `1` `2` `3` `4` | D-pad |
| Pause | `Escape` or `P` | Start |

The pause screen has **Resume**, **Options** and **Leave game**.
The game does not stop behind it: your teammates keep playing.
To stop it for a player who is alone, turn on `Should Pause when Alone` on `BP_PauseMenuComponent`.

---

## Try the demo

1. Open `L_Demo_Precinct`.
2. Play with two players.
3. In the client window, walk to the front door and press `E`.

The demo is a chain of keys and two puzzles.
The stalker appears at two scripted moments, and its director can bring it back at other times.
The demo ends when every player stands in the yard behind the garage.
A player who is down somewhere else stops the end: the team must go back for that player.
Then both windows go back to the main menu, with a message.

---

## Play from the main menu

The main menu creates its own session, so each window must start alone.

1. Open `L_MainMenu`.
2. In the Play options, keep **Number of Players** at `2` and set **Net Mode** to **Play Standalone**.
3. Click **Play**.
4. In the first window, select **Play together**, then **Two players**.

    ![The main menu, with Continue, Play alone, Play together, Join a game, Options and Quit.](img/quick_start/03-main-menu.jpg){ width="800" }

5. In the second window, select **Join a game**, then select the game in the list.
6. In both windows, select **Ready**.
7. In the first window, select **Start Game**. The host can start only when every player is ready.

**Play together** asks how many players the game accepts, from two to four. **Play alone** starts the game at once.
**Continue** loads the last saved game of the host. **Join a game** finds games on the local network.
To play over the internet, see [Play over Steam](play_over_steam.md).

---

## Package the game

1. In the toolbar, open **Platforms**, **Windows**, then select **Package Project**.
2. Pick a folder, and wait for the end of the packaging.

The packaged game starts on `L_MainMenu`. The menu starts `L_FeatureShowcase`, and the last doors of that map lead to `L_Demo_Precinct`, so the package holds the three maps.
Unreal leaves out the maps that nothing refers to.

To add a map to the package:

1. Open **Project Settings**, **Packaging**.
2. Open the advanced settings, and add the map to **List of maps to include in a packaged build**.
3. Add `L_MainMenu`, `L_FeatureShowcase` and `L_Demo_Precinct` to the same list. When the list is not empty, Unreal starts from this list.

To start another map from the menu, open `BP_MenuGameMode` and change `Game Map`.

The template uses the Animation Warping plugin of the engine, so Unreal compiles a small program the first time.
You need Visual Studio 2022 with the C++ tools on the machine that packages the game.

---

## Check that it works

1. In the client window, find the host player.
2. Pick up an item with `E`.
3. Press `Tab`. The item is in the client's inventory.

---

[Join the Discord](https://discord.gg/EqHCtq38jy)
