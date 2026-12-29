# Add a combine recipe

At the end of this chapter, a player combines two items of the inventory into a third one.
A recipe is a Data Asset: `A x n` plus `B x m` gives `C x k`, in either order.

The template has three recipes. For example, `DA_Recipe_HandgunAmmo` turns smokeless powder and handgun casings into 12 handgun rounds.

## Before you start

- The [Add an item](add_an_item.md) chapter, done: the three items of your recipe exist.

---

## Create the recipe

1. Open `Content/MPHorror/Blueprints/DataAssets/CombineRecipe/Childs`.
2. Right-click `DA_Recipe_HandgunAmmo` and select **Duplicate**.
3. Name the copy `DA_Recipe_` followed by the name of the result.
4. Double-click the copy to open it.
5. Set the fields.

    ![The fields of DA_Recipe_HandgunAmmo: two ingredients, the result and the sound.](img/add_a_combine_recipe/01-recipe-fields.png){ width="480" }

| Field | What it does |
|---|---|
| `Item A`, `Quantity A` | The first item, and how many units the recipe takes. |
| `Item B`, `Quantity B` | The second item, and how many units the recipe takes. |
| `Result Item`, `Result Quantity` | The item that the recipe gives, and how many units. |
| `Combine Sound` | The sound of this recipe. Empty: the default combine sound. |

---

## Teach the recipe to the player

Each pawn has its own list of recipes, so two characters can know different recipes.

1. Open `BP_HorrorCharacter` in `Content/MPHorror/Blueprints/PlayerCharacter`.
2. In the **Components** panel, select `BP_InventoryComponent`.
3. In the Details panel, under `Settings`, `Inventory`, find `Combine Recipes`.
4. Add an element and set it to your recipe.

    ![The Combine Recipes list of BP_InventoryComponent, with the three recipes of the template.](img/add_a_combine_recipe/02-recipe-list.png){ width="600" }

5. Click **Compile**, then **Save**.

`BP_DemoCharacter`, the character of the demo maps, is a child of `BP_HorrorCharacter`. It gets the same list.
A character of your own needs the list on its `BP_InventoryComponent`.

---

## Combine in the game

The player has two ways to combine:

- Select an item in the inventory and choose **Combine**. The cursor moves to the first item that matches, and the item card shows the result. Confirm.
- Drag one item onto the other.

**Combine** appears only when the inventory holds an item that matches.

![The player combines two items: the cursor is on the match, and the item card shows the result.](img/add_a_combine_recipe/03-combine.jpg){ width="800" }

The server checks the recipe, the quantities and the free space, then makes the change in one step.
If the result does not fit, nothing changes.

---

## Connect your own systems

The inventory component has these event dispatchers. They fire on the machine of the player who owns the inventory.

| Event dispatcher | When it fires |
|---|---|
| `OnItemsCombined` | A combine worked. It sends the recipe and the cell of the result. |
| `OnCombineRefused` | The server refused a combine. |
| `OnInventoryFull` | The result did not fit. |

---

## Check that it works

1. Place the two ingredients in the level, each on a `BP_WorldItem`.
2. Play with two players.
3. In the client window, pick up both ingredients.
4. Press `Tab`, select one ingredient and choose **Combine**, then confirm.
5. Check that both ingredients left the grid and that the result is there.

## If it does not work

| What you see | What to check |
|---|---|
| **Combine** does not appear. | The recipe is not in `Combine Recipes` of the pawn, or the player has fewer units than `Quantity A` or `Quantity B`. |
| The result does not appear and the ingredients stay. | The grid has no free area for the result. |
| You added the recipe to the class, but the character in the level does not know it. | Set `Combine Recipes` on the `BP_InventoryComponent` of the character Blueprint, then compile and save. |

---

[Join the Discord](https://discord.gg/EqHCtq38jy)
