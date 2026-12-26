# The item shop and starting items

Players buy items with their credits in the main menu, keep them for good, and equip one. When a run starts, the equipped item drops on the ground in front of each player. Each entry is one Data Asset that points at an inventory item, and one list on the game instance decides what is for sale.

The item itself must exist first. If it does not, see [Add an inventory item](add_an_item.md).

- The entries: `Content/MPFriendslop/Blueprints/DataAssets/StartingItem/Childs/`
- The screen: `Content/MPFriendslop/Blueprints/Widgets/ItemShop/WBP_ItemShopPage`
- The component: `Content/MPFriendslop/Blueprints/ActorComponents/BP_StartingItemComponent`

---

## How it works

`ITEM SHOP` in the main menu opens `WBP_ItemShopPage`, and so does the `ITEM SHOP` button in the lobby. The screen shows the credits and one tile per item. The player holds `BUY` to pay, and the item is equipped at once. To switch, pick another item you own and click `EQUIP`. The equipped tile is drawn in the accent colour.

A player owns an item forever and equips one at a time. The equipped item stays equipped, run after run, until the player picks another one. It is saved in the profile with the credits, in `SG_FriendslopProfile`.

Each player gets their own item, so four players with four different items get four items on the ground. The item arrives with its full `Max Charge`: a flashlight is charged, a shotgun is loaded. A player who joins a run already in progress gets theirs when they arrive. `RESTART` gives everyone their item again.

The credits are the same as for cosmetics. Where they come from is on [How cosmetics work](../crew/how_cosmetics_work.md).

---

## Who decides what

The owned items and the equipped item live on each player's machine, like the credits. When a map loads, `BP_StartingItemComponent` on the player state sends the equipped item to the server with `Server_SetStartingItem`. The server refuses an item that is not in its own `Starting Item Catalog`, and accepts one item per player per run.

The server spawns the pickup. `StartRun` on `BP_FriendslopGameMode` calls `GiveStartingItems`, which asks every player's component to drop its item. A request that arrives after the run has started, from a player who joined late, is dropped straight away.

The pickup is the item's own `Pickup Class`, the same one the inventory drops. It falls at `Spawn Distance` in front of the player, or against the wall if one is closer.

---

## The recipe

1. In `Blueprints/DataAssets/StartingItem/Childs/`, duplicate `DA_StartingItem_Medkit`.
2. Name it `DA_StartingItem_<Name>`.
3. Set `Item` and `Price`.
4. Open `BP_FriendslopGameInstance` and add your Data Asset to `Starting Item Catalog`.

Step 4 is the one people forget. The screen only draws what is in `Starting Item Catalog`, and the server refuses anything else.

Every `DA_StartingItem_*` is a `BP_StartingItemDataAsset`. To start from an empty entry instead of a copy, right click in `Childs/`, then **Miscellaneous**, then **Data Asset**, and pick `BP_StartingItemDataAsset`.

---

## The fields

All in `Settings|StartingItem`.

| Field | What it does | Shipped in DA_StartingItem_Medkit |
|---|---|---|
| `Item` | The `DA_Item_*` that drops at the start of a run. The tile shows its `Display Name` and `Icon` | `DA_Item_Medkit` |
| `Price` | What it costs in credits, once | `250` |

The three shipped entries:

| Entry | Item | Price |
|---|---|---|
| `DA_StartingItem_Flashlight` | `DA_Item_Flashlight` | `150` |
| `DA_StartingItem_Medkit` | `DA_Item_Medkit` | `250` |
| `DA_StartingItem_Shotgun_SawedOff` | `DA_Item_Shotgun_SawedOff` | `500` |

The prices are starting values. Balance them for your game.

| Field | Where | What it does | Default |
|---|---|---|---|
| `Spawn Distance` | `BP_StartingItemComponent`, `Settings\|StartingItem` | How far in front of the player the item drops, in centimetres | `100` |

---

## On your own framework

The profile side is five functions of `BPI_PlayerProfile`: `GetStartingItemCatalog`, `IsStartingItemOwned`, `TryPurchaseStartingItem`, `GetEquippedStartingItem` and `SetEquippedStartingItem`. `BP_FriendslopGameInstance` implements them. A game instance of your own implements them too, and saves the two values wherever it keeps its profile.

On your own player state, add `BP_StartingItemComponent`. On your own game mode, once the run has started, call `TrySpawnStartingItem` on each player's `BP_StartingItemComponent`, as `GiveStartingItems` does. The component checks the rest itself: the run is on, the player has a pawn, the item was not given yet. See [Use your own game framework classes](../ui/use_your_own_framework.md).

---

[Join the Discord](https://discord.gg/EqHCtq38jy)
