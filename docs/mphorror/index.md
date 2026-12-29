# MPHorror

Welcome to the documentation for **MPHorror**, a third person survival horror template for Unreal Engine. You play it alone or with up to four players.

The team walks through a dark police station with little ammo. Items take their real size in a grid inventory, so you choose what you carry. The infected patrol, listen and grab, and some of them only sleep. The stalker hunts the whole team with a flamethrower: it comes in out of sight, breaks through barred doors and walls, and leaves after a long chase. Keys, a code lock and a pedestal open the way to the exit, and the safe rooms hold the save point and the shared chest.

The player character holds no logic of its own: everything it does is a component that can go on your own pawn too. Almost everything you will want to change is a **Data Asset** or a field in the **Details panel**, not a graph.

---

## How do I...

| I want to | Page |
|---|---|
| Play with two players in the editor | [Quick start](quick_start.md#play-with-two-players) |
| Find the Blueprint that holds a system | [Find your way](find_your_way.md#where-each-system-lives) |
| Change a rule: friendly fire, bleed out, inventory size | [The rules of the game](find_your_way.md#the-rules-of-the-game) |
| Add an item | [Add an item](add_an_item.md) |
| Make two items combine | [Add a combine recipe](add_a_combine_recipe.md) |
| Add a gun or a melee weapon | [Add a weapon](add_a_weapon.md) |
| Add an enemy and its patrol | [Add an enemy](add_an_enemy.md) |
| Make a stalker of my own | [Make your own stalker](make_your_own_stalker.md) |
| Wake sleeping enemies with a trigger | [Set up an ambush](set_up_an_ambush.md) |
| Lock a door and place its key | [Doors, keys and puzzles](doors_keys_and_puzzles.md) |
| Play my own character | [Use your own character](use_your_own_character.md) |
| Change the demo map or chain my own maps | [Rebuild the demo map](rebuild_the_demo_map.md) |
| Write a system that works for every player | [Write your own system for multiplayer](multiplayer_rules.md) |
| Play over the internet with Steam | [Play over Steam](play_over_steam.md) |

---

## Where to start

1. [Quick start](quick_start.md)
2. [Find your way](find_your_way.md)
3. [Add an item](add_an_item.md)

---

## Credits

Epic Games made part of `Content/MPHorror/Demo` for demonstration:

- the UE5 mannequin, Manny and Quinn, with its materials and its corrective Control Rigs, in `Demo/Characters/Mannequins`;
- the locomotion clips, from the Game Animation Sample;
- the hit reactions and the strike and grab of the demo enemies, from Lyra Starter Game.

The clips are retargeted to the UE5 mannequin. They show the systems; you replace them with your own, see [Use your own character](use_your_own_character.md).

---

[Join the Discord](https://discord.gg/EqHCtq38jy)
