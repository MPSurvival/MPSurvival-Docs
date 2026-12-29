# Play over Steam

At the end of this chapter, a friend finds your game over the internet and joins it.

The template ships for the local network: you host, find and join a game with no account and no extra plugin.
The menu uses the session nodes of Unreal, so the change to Steam is in the project settings. You do not open a graph.

## Before you start

- The [Quick start](quick_start.md) chapter, done: you hosted and joined a game from the main menu.
- Two computers, two Steam accounts, and Steam open on both.

---

## Turn on the Steam plugin

1. Open **Edit**, **Plugins**.
2. Search for **Online Subsystem Steam** and turn it on.
3. Restart the editor.

---

## Set the project to Steam

1. Close the editor.
2. Open `Config/DefaultEngine.ini` in a text editor.
3. Add these lines at the end of the file, then save it.

```ini
[/Script/Engine.GameEngine]
!NetDriverDefinitions=ClearArray
+NetDriverDefinitions=(DefName="GameNetDriver",DriverClassName="OnlineSubsystemSteam.SteamNetDriver",DriverClassNameFallback="OnlineSubsystemUtils.IpNetDriver")

[OnlineSubsystem]
DefaultPlatformService=Steam

[OnlineSubsystemSteam]
bEnabled=true
SteamDevAppId=480
bInitServerOnClient=true

[/Script/OnlineSubsystemSteam.SteamNetDriver]
NetConnectionClassName="OnlineSubsystemSteam.SteamNetConnection"
```

`480` is the public test application of Valve. Replace it with your own Steam App ID before you publish your game.

### Unreal Engine 5.6 and later

From 5.6, the Steam net driver is in another plugin. Make two changes:

- In **Edit**, **Plugins**, also turn on **Steam Sockets**.
- In `DefaultEngine.ini`, replace the `+NetDriverDefinitions` line with this one:

```ini
+NetDriverDefinitions=(DefName="GameNetDriver",DriverClassName="/Script/SteamSockets.SteamSocketsNetDriver",DriverClassNameFallback="/Script/OnlineSubsystemUtils.IpNetDriver")
```

---

## Set the menu to Steam

1. Open `BP_MenuPlayerController`, in `Content/MPHorror/Blueprints/Menu`.
2. In the **Components** panel, select `BP_SessionComponent`.
3. In the Details panel, under `Settings`, `Session`, set the two fields of this table.

    ![The Use LAN and Use Online Names fields of BP_SessionComponent, with their default values.](img/play_over_steam/01-session-fields.png){ width="480" }

4. Click **Compile**, then **Save**.

| Field | Local network | Steam |
|---|---|---|
| `Use LAN` | On | Off |
| `Use Online Names` | Off: the players are Player 1, Player 2 | On: the players have their Steam names, in the lobby and in the game |

Set them on the component inside `BP_MenuPlayerController`. The component in a Blueprint keeps its own value of each setting.

---

## Know what stays the same

- **Play together** in the main menu asks how many players you want: two, three or four. Each line of `WBP_PartyPage` calls `HostSession` with its number.
- **Play alone** opens `Game Map` at once, with no session.
- The host starts the game from the lobby when every player is ready. `Game Map` of `BP_MenuGameMode` is the map that opens.
- When the host leaves or the connection fails, each client goes back to the main menu with a message.

---

## Check that it works

Steam does not start when you click **Play** in the editor. Test with a packaged game, on two computers.

1. Package the game, as in the [Quick start](quick_start.md#package-the-game) chapter.
2. Copy the packaged game to the second computer.
3. On the first computer, start the game, select **Play together** and choose the number of players.
4. On the second computer, start the game and select **Join a game**. The game of the host is in the list.
5. Join it, and check that both players are in the lobby.

## If it does not work

| What you see | What to check |
|---|---|
| The list of games is empty. | `Use LAN` is still on, or Steam is closed on one of the two computers. |
| The game is in the list, but nobody can join it. | Open the log of the host, in the `Saved/Logs` folder of the packaged game. If it says `IpNetDriver listening on port 7777`, Unreal did not read your net driver line. |
| The players are still Player 1 and Player 2. | `Use Online Names` is off on the component of `BP_MenuPlayerController`. |

---

[Join the Discord](https://discord.gg/EqHCtq38jy)
