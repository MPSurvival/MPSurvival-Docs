# Use your own character

At the end of this chapter, the players play your character instead of the mannequin.
The character Blueprint holds no logic: every system is a component. So you keep the systems when you change the body.

There are two ways:

- **Your mesh on the template's character.** The fastest way, for a mesh on the skeleton of the UE5 mannequin.
- **The template's components on your own character.** For a character that you already have.

## Before you start

- The [Quick start](quick_start.md) chapter, done.
- The [Find your way](find_your_way.md) chapter, read: it lists the components of the character.

---

## Put your mesh on the template's character

1. Open `Content/MPHorror/Blueprints/PlayerCharacter`.
2. Right-click `BP_HorrorCharacter` and select **Create Child Blueprint Class**.
3. Open the child. Select the `Mesh` component.
4. Set `Skeletal Mesh Asset` to your mesh.
5. Set `Anim Class` to your Animation Blueprint. The next stage shows how to make it.

    ![The Mesh component of BP_DemoCharacter, with its mesh and its Animation Blueprint.](img/use_your_own_character/01-mesh-and-anim-class.png){ width="480" }

6. Click **Compile**, then **Save**.

Your mesh must use the skeleton of the UE5 mannequin, `SK_Mannequin`, in `Content/MPHorror/Demo/Characters/Mannequins/Meshes`.
The montages of the template play on that skeleton: weapons, hits, falls, grabs.

---

## Make the Animation Blueprint

The Animation Blueprint of the template holds the logic, not the animations.
It reads the animations from its settings, so you only change data.

1. Open `Content/MPHorror/Blueprints/PlayerCharacter/Animations`.
2. Right-click `ABP_HorrorCharacter` and select **Create Child Blueprint Class**.
3. Open the child, then open **Class Defaults**.
4. Under `Settings`, `Animation`, set the five animations of this table.

    ![The five animations of ABP_DemoCharacter.](img/use_your_own_character/02-five-animations.png){ width="480" }

| Field | What it is |
|---|---|
| `Stand Idle Sequence` | The idle pose, standing. |
| `Stand Blend Space` | The movement, standing. |
| `Crouch Idle Sequence` | The idle pose, crouched. |
| `Crouch Blend Space` | The movement, crouched. |
| `Fall Sequence` | The fall. |

A blend space uses `Speed` in centimeters per second on its horizontal axis.
Its vertical axis is `Direction`, from -180 to 180. It needs a row of idle samples at speed 0.
A blend space with only the `Speed` axis works too.

### The optional animations

The other animations are empty in `ABP_HorrorCharacter`.
An empty field turns that motion off, and the rest keeps working. Fill them one at a time.

| Field | What it adds | Its axes |
|---|---|---|
| `Aim Offset` | The head and the upper body turn to where the camera looks. | `Yaw` and `Pitch`, in degrees |
| `Stand Start Blend Space`, `Crouch Start Blend Space` | The first steps. | `Speed`, and `Angle` between the movement and the body, from -180 to 180 |
| `Stand Stop Blend Space`, `Crouch Stop Blend Space` | The last steps. | `Speed`, and `Foot`: -1 for the left foot, 1 for the right foot |
| `Stand Turn Blend Space`, `Crouch Turn Blend Space` | The turn on the spot. | `Angle`, from -180 to 180 |
| `Lean Offset` | The body leans in the turns. | One axis, from -1 to 1 |
| `Stand to Crouch Sequence`, `Crouch to Stand Sequence` | The change of pose, on the spot. | None |
| `Sleep Sequence` | The pose of an enemy that starts asleep. | None |
| `Overlay Pose`, `Overlay Aim Offset` | A pose of the upper body over the movement, and its aim. The demo stalker holds its flamethrower with them. | `Yaw` and `Pitch`, in degrees |

The feet follow the ground on steps and slopes. Two nodes at the end of the AnimGraph do it: `Foot Placement`, then `Leg IK`.
In an animation where the body lies on the ground, add a curve named `DisableFootPlacement` with the value 1. It turns the two nodes' effect off.

The `Aim Offset` turns only the upper body, from the bone `spine_01` up: the feet do not slide when the player aims to
the side.

While the character holds a weapon, its upper body keeps a part of the movement of the walk.
To measure it, the Animation Blueprint compares the walk with one frame of it, where the body faces forward.
Set `Stand Motion Reference` and `Crouch Motion Reference` to your walks, and the two `Time` fields to that frame, in seconds.

### The body and the capsule

The Animation Blueprint keeps the body on the capsule. During a fall, and while the character is down or dead, the
body follows the capsule at once. During a montage on the `DefaultSlot` slot, it catches up in
`Montage Root Translation Half Life` seconds, under `Settings`, `Root Offset`. The default is 0.05.

`ABP_DemoCharacter`, in `Content/MPHorror/Demo/Blueprints/PlayerCharacter/Animations`, is a complete example.

---

## Set the speeds and the crouch

1. In your character, select `BP_LocomotionComponent`.
2. Set the walk, sprint and crouch speeds under `Settings`. Match them to the speeds of your animations.
3. Select the `Character Movement` component.
4. Turn on `Can Crouch` if your character has a crouched pose.

---

## Make the game spawn your character

1. Open the game mode of your maps.
2. Set `Default Pawn Class` to your character.
3. Click **Compile**, then **Save**.

`BP_HorrorGameMode` is the game mode of the project.
`L_FeatureShowcase` and `L_Demo_Precinct` use `BP_DemoGameMode`, in
`Content/MPHorror/Demo/Blueprints/PlayerCharacter`.
For your own maps, create a child of `BP_HorrorGameMode`. The child keeps the save and the players who join.

---

## Put the template's components on your own character

1. Open your character Blueprint.
2. Add the components that you need from `Content/MPHorror/Blueprints/ActorComponents`.
3. In **Class Defaults**, under **Replication**, set `Min Net Update Frequency` to `30`, like `BP_HorrorCharacter`.
4. Use `BP_HorrorPlayerController` as the player controller in your game mode, or your own controller.

The controller reads the input actions.
For each action, it finds the component on the pawn by its class and calls a public function of the component.
A component never reads a key.
So your pawn gets a system when you add its component, and loses it when you remove it.

With your own controller, call the same public functions from your own input events.

| Component | Functions |
|---|---|
| `BP_InteractionComponent` | `TryInteract` when the key goes down, `HoldInteract` while it is down, `ReleaseInteract` when it goes up |
| `BP_ReviveComponent` | `StopReviving` when the **Interact** key goes up |
| `BP_AimComponent` | `AddLookInput`, `SetAiming`, `SwitchShoulder` |
| `BP_LocomotionComponent` | `SetSprinting`, `ToggleCrouch`, `TryQuickTurn` |
| `BP_WeaponComponent` | `TryFire`, `TryReload`, `TryMelee`, `UseQuickSlot` |
| `BP_InventoryComponent` | `ToggleInventory` |
| `BP_StruggleComponent` | `TryStruggle` for each press while an enemy holds the player |

`HoldInteract` takes the time that the key has been down, in seconds. Without it, the player cannot unlock a door that asks for a hold.

Then implement the interface `BPI_InputContextOwner` on your controller. It has two functions:

| Function | What your controller does |
|---|---|
| `RefreshInputContexts` | Adds or removes its mapping contexts when an enemy grabs the player, and when the player is free again. |
| `IsUsingGamepad` | Returns true when the last key came from a gamepad. The on-screen prompts then show the gamepad button. |

The picture shows the event of the **Interact** key in `BP_HorrorPlayerController`:

![Started calls Try Interact, Triggered calls Hold Interact, and Completed calls Release Interact.](img/use_your_own_character/03-call-a-component.png){ width="1772" }

---

## Check that it works

1. Play with two players.
2. In the client window, check that both players have your mesh.
3. Walk, sprint, crouch and aim. Each pose plays in both windows.
4. Pick up an item and open the inventory, to check that the components work.

## If it does not work

| What you see | What to check |
|---|---|
| A montage does not play, or the character bends in a wrong way. | The mesh does not use `SK_Mannequin`. |
| The character slides on the floor. | The speeds of `BP_LocomotionComponent` do not match the speeds of your animations. |
| The body jumps when a montage starts. | Raise `Montage Root Translation Half Life` a little. |
| The character starts and stops with no first and last step. | The start and stop blend spaces of your Animation Blueprint are empty. |
| The player cannot unlock a door with your own controller. | Your input event does not call `HoldInteract` while the key is down. |
| The character cannot crouch. | `Can Crouch` is off in `Character Movement`. |
| The game spawns the mannequin. | The map uses another game mode. Check `GameMode Override` in **World Settings**. |

---

[Join the Discord](https://discord.gg/EqHCtq38jy)
