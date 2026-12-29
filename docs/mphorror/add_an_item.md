# Add an item

At the end of this chapter, a new item lies in your level.
A player picks it up, sees it in the grid inventory, uses it and drops it.
You do not open a graph: an item is a Data Asset.

## Before you start

- The [Quick start](quick_start.md) chapter, done.

---

## Create the Data Asset

1. In the Content Browser, open `Content/MPHorror/Blueprints/DataAssets/Item/Childs`.
2. Find the item closest to yours, for example `DA_Item_FirstAidSpray` for a healing item.
3. Right-click it and select **Duplicate**.
4. Name the copy `DA_Item_` followed by the item name, for example `DA_Item_Bandage`.
5. Double-click the copy to open it.

Every item is an instance of `BP_ItemDataAsset`, in `Content/MPHorror/Blueprints/DataAssets/Item`.
A new empty item works too: right-click, **Miscellaneous**, **Data Asset**, then pick `BP_ItemDataAsset`.

---

## Fill in the fields

All the fields are in the Details panel of the Data Asset, under `Settings`.

![The fields of the first aid spray, under Settings, in the Item, Grid and Use categories.](img/add_an_item/01-item-fields.png){ width="480" }

| Category | Field | What it does |
|---|---|---|
| `Item` | `Display Name` | The name in the inventory, in the item card and in the pickup prompt. |
| `Item` | `Description` | The text in the item card. |
| `Item` | `Icon` | The picture of the item in the grid. |
| `Item` | `World Mesh` | The mesh on the floor and in the 3D view of **Examine**. |
| `Item` | `Item Type` | The kind of item: `Healing`, `Ammo`, `Key`, `Weapon`, `Document`, `Valuable` or `Upgrade`. |
| `Item` | `Can Drop` | When it is off, the player cannot drop the item. The keys of the demo use this. |
| `Grid` | `Grid Width`, `Grid Height` | How many cells the item takes in the grid. The player can rotate it. |
| `Grid` | `Max Stack` | How many units one stack holds. Handgun ammo holds 30. |
| `Use` | `Heal Amount` | The health that **Use** gives back. Keep it at `0` for an item that does not heal. |
| `Use` | `Use Sound` | The sound the owner hears when the item is used. |
| `Use` | `Extra Rows` | Rows that the item adds to the grid when it is used, like the utility pouch. |
| `Inspect` | `Revealed Item`, `Revealed Quantity` | An item hidden inside this one. The player finds it with **Examine**. |
| `Inspect` | `Reveal Direction`, `Reveal Prompt` | The side that the player turns to the camera to find it, and the text of the prompt. |

The four `Inspect` fields are optional.
`DA_Item_WornAmmoBox` uses them: the player turns the box over and finds a key inside.

---

## Place the item in a level

1. Open `Content/MPHorror/Blueprints/Environments/Items`.
2. Drag `BP_WorldItem` into the level.
3. In the Details panel, under `Settings`, `Item`, set `Item` to your Data Asset.
4. Set `Quantity`.

    ![A placed BP_WorldItem with its Item and its Quantity set.](img/add_an_item/02-placed-item.png){ width="480" }

`BP_WorldItem` is one Blueprint for every item.
The server removes it when a player picks up the whole stack, so a player who joins later does not see it.

The player who picks up the item sees its icon, its name and the quantity at the bottom left of the screen.
This is `WBP_PickupNotice`, inside `WBP_HUD`. It listens to `OnItemAdded` on `BP_InventoryComponent`.
The server sends `OnItemAdded` only to the owner of the inventory: for a pickup, an item from a teammate, a combine
result or a revealed item. To show pickups in your own HUD, bind your widget to `OnItemAdded` of the player's pawn.

---

## Give the item an effect

**Use** does not know any system.
When a player uses an item, the inventory asks each component of the player's pawn that implements `BPI_ItemConsumer`.

- A healing item needs nothing more. `BP_HealthComponent` implements `BPI_ItemConsumer` and reads `Heal Amount`.
- For another effect, write your own component.

To write your own component:

1. Create an Actor Component Blueprint.
2. In **Class Settings**, add the interface `BPI_ItemConsumer`.
3. Implement `CanConsumeItem`. Return `true` for the items that your component accepts.
4. Implement `ConsumeItem`. Apply the effect there.
5. Add your component to your character Blueprint.

The server runs `ConsumeItem`, then removes one unit from the stack.

Some item types connect to other systems through a field of that system:

| Item type | Where to connect it |
|---|---|
| Ammo | The `Ammo Item` field of the weapon's Data Asset, in `Blueprints/DataAssets/Weapon/Childs`. |
| Key | The `Required Item` field of a locked door, under `Settings`, `Door`. |

---

## Add a document

A document is a text that the player reads, then finds again in the **Files** tab of the inventory. It takes no room in the grid.

1. Open `Content/MPHorror/Blueprints/DataAssets/Document/Childs` and duplicate `DA_Document_ArmoryMemo`.
2. In the copy, set `Title` and `Pages`. Each entry of `Pages` is one page.
3. Drag `BP_Document` from `Blueprints/Environments/Exploration` into the level, and set its `Document` field.

    ![In the game, the memo of the captain open on the screen.](img/add_an_item/03-document.jpg){ width="800" }

For a line of text about something in the level, with nothing to keep, use `BP_SceneInspectable` and its `Inspect Text`.

---

## Check that it works

1. Play with two players.
2. In the client window, walk to the item. The prompt shows the `Display Name`, and the quantity above 1.

    ![The prompt of an item: the key to press and the name of the item.](img/add_an_item/04-pickup-prompt.jpg){ width="800" }

3. Press `E`. The item leaves the floor in both windows. In the client window, its name shows at the bottom left.
4. Press `Tab`. The item is in the grid, with its icon and its size.

    ![The inventory: each item takes its own number of cells, and the item card shows its description.](img/add_an_item/05-inventory.jpg){ width="800" }

5. Select the item and use **Use**, then **Drop**.
6. Check in the host window that the dropped item lies on the floor.

## If it does not work

| What you see | What to check |
|---|---|
| The item is a small cube on the floor. | `World Mesh` is empty. |
| The item has no picture in the grid. | `Icon` is empty. |
| **Use** does nothing. | No component of the pawn accepts the item. Check `Heal Amount`, or `CanConsumeItem` in your component. |
| You hear the full inventory sound and the item stays on the floor. | The grid has no free area of the item's size. |
| You added a field to `BP_ItemDataAsset` and the client no longer sees items. | Restart the editor before you test in multiplayer again. |

---

[Join the Discord](https://discord.gg/EqHCtq38jy)
