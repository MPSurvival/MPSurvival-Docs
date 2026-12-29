# Add a weapon

At the end of this chapter, a player picks up your weapon, equips it, aims, fires, reloads from the inventory and hits with it.
A weapon is two Data Assets: the item in the inventory, and the weapon itself. You do not open a graph.

## Before you start

- The [Add an item](add_an_item.md) chapter, done.
- A weapon mesh: a Skeletal Mesh with its origin at the bone `weapon_r` of the hand, and the barrel along X.

---

## Prepare the weapon mesh

The template finds the parts of a weapon by the names of its bones or sockets.
None of them is required.

| Bone or socket | What it is for |
|---|---|
| `Muzzle` | The flash and the light of a shot. Without it, they come out of the origin of the mesh. |
| `ShellEject` | The ejected shell. Without it, the shell comes out of the origin of the mesh. |
| `Magazine` | The magazine. The game hides this bone while the left hand carries the `Magazine Mesh`. |
| `LeftHand` | The place of the left hand of the character. Without it, the hand keeps the pose of the animation. |

The left hand carries the magazine during the notify state `BP_MagazineInHandNotifyState`.
`Magazine Socket Name` is the socket of the hand that holds it: `LeftHandMagazine` for a magazine, `LeftHandShell` for a shotgun shell.
Add it to the `Reload Animation` of the weapon, as `AS_Weapon_Pistol_Reload` does.

The mesh of `DA_Weapon_Shotgun` has all four.
If your mesh has other names, create a child of `BP_WeaponBase` and change the names under `Settings`, `Weapon`.
Then set `Weapon Class` to your child in the weapon Data Asset.

---

## Create the two Data Assets

1. In `Content/MPHorror/Blueprints/DataAssets/Item/Childs`, duplicate `DA_Item_Pistol`.
2. Set its `Display Name`, `Description`, `Icon` and `World Mesh`. Keep `Item Type` at `Weapon`.
3. In `Content/MPHorror/Blueprints/DataAssets/Weapon/Childs`, duplicate `DA_Weapon_Pistol`.
4. In the weapon copy, set `Item` to your new item.
5. Set the other fields of the weapon.

    ![The main fields of DA_Weapon_Pistol, with its item, its mesh and its ammo.](img/add_a_weapon/01-weapon-fields.png){ width="480" }

| Category | Fields | What they do |
|---|---|---|
| `Weapon` | `Hold Type`, `Weapon Class`, `Weapon Mesh`, `Magazine Mesh`, `Magazine Socket Name`, `Attach Socket Name`, `Attach Offset`, `Melee Only` | How the character holds the weapon, the mesh in the hand, and the magazine that the left hand carries during the reload. |
| `Fire` | `Damage`, `Range`, `Pellet Count`, `Fire Interval` | The damage of one pellet, the reach, the pellets for one shot, the time between two shots. |
| `Fire` | `Min Spread`, `Max Spread`, `Spread Per Shot`, `Spread Recovery Rate`, `Moving Spread` | How the aim opens when the player fires or moves, and how fast it closes. |
| `Fire` | `Death Push` | How hard a killing shot throws the body, in cm per second. 0 lets the body drop where it stands. |
| `Ammo` | `Ammo Item`, `Magazine Size`, `Reload Duration`, `Reloads One by One`, `Reload Open Duration`, `Reload Close Duration` | The ammo item that the reload takes from the inventory, and the reload. |
| `Recoil` | `Recoil Pitch`, `Recoil Yaw`, `Fire Camera Shake`, `Fire Force Feedback` | The kick of the camera and of the gamepad. |
| `Melee` | `Melee Damage`, `Melee Range`, `Melee Arc`, `Melee Radius`, `Melee Hit Delay`, `Melee Hit from Animation`, `Melee Blade Base Socket`, `Melee Blade Tip Socket`, `Melee Death Push` | The hit with the weapon, and how hard a killing strike throws the body. |
| `Audio` | `Fire Sound`, `Dry Fire Sound`, `Reload Sound`, `Equip Sound`, `Melee Sound`, `Sound Attenuation` | The sounds of the weapon. The player who holds the weapon hears them in 2D, the other players hear them from the place of the shooter. |
| `Effects` | `Muzzle Effect`, `Shell Effect`, `Impact Set` | The flash, the ejected shell, and the impact effects of each surface. |
| `Weapon` | `Muzzle Light Intensity` | The light of a shot, in candelas: 260 for the pistol, 620 for the shotgun. |
| `Effects` | `Shell Drop Sounds`, `Shell Drop Delay` | The sound of the ejected shell for each surface, and the time before it lands, in seconds. |
| `Animation` | `Fire Animation`, `Reload Animation`, `Reload Open Animation`, `Reload Close Animation` | The animations of the weapon mesh itself. The last two are for `Reloads One by One`. |
| `Animation` | `Slide Lock Time` | The time in `Fire Animation` where the slide is back. An empty weapon stays in this pose. 0 for a weapon without a slide. |
| `Crosshair` | `Crosshair` | The material of the crosshair. Empty: the weapon has none. |
| `Noise` | `Noise Loudness`, `Noise Range` | The noise of a shot, that enemies hear. |

`Pellet Count` above 1 makes a shotgun. `DA_Weapon_Shotgun` is an example.

With `Reloads One by One`, the reload opens the weapon, loads one round for each `Reload Duration`, then closes the weapon.
Firing stops the reload, and the rounds already loaded stay in the weapon.

### A melee weapon

Turn on `Melee Only` for a weapon that only strikes, like an axe.
The fire button strikes. The weapon has no ammo and no reload.
`DA_Weapon_FireAxe` is an example.

Turn on `Melee Hit from Animation` to take the hit from the animation:

1. Add two sockets or bones to the skeleton of the weapon mesh: one at the base of the blade, one at the tip.
2. In the weapon Data Asset, set `Melee Blade Base Socket` and `Melee Blade Tip Socket` to their names.
3. Open the melee animation of the weapon.
4. Add the notify state `BP_MeleeWindowNotifyState`. Start it when the blade comes in front of the character, and end it with the strike.
5. Add the notify `BP_MeleeSoundNotify`. It plays `Melee Sound`. Place it so that the loudest part of the sound falls when the blade is fastest.

During the window, the server sweeps the blade from one socket to the other. It hits each actor once per strike.
With `Melee Hit from Animation` off, the hit and its sound come `Melee Hit Delay` after the start of the strike, like the butt stroke of the pistol.

What the blade passes through is hit, and `Melee Radius` makes the blade thicker. The strike also hits an enemy in front of
the player, within `Melee Range` and inside `Melee Arc`, even when the enemy lies on the ground. The player turns to face it.
Set `Melee Arc` to 0 to keep only the blade. The window of the demo axe, in `AS_Weapon_Melee_Swing_01`, runs from 0.49 s to 0.98 s, and its sound starts at 0.425 s.

`Death Push` and `Melee Death Push` throw the body of an enemy that dies from the hit. The enemy decides how it takes the push, on its
Blueprint, under `Settings|HitPhysics`: `Death Push Lift`, `Death Push Bone Scale` and `Death Push Anchor Bone`. To push your own actor,
implement `Set Death Push` from `BPI_DamageReceiver`. The call comes just before the damage.

---

## Give the weapon to the character

1. Open the Blueprint of your character and select `BP_WeaponComponent`. The maps of the template play `BP_DemoCharacter`,
   in `Content/MPHorror/Demo/Blueprints/PlayerCharacter`.
2. Under `Settings`, `Weapon`, add your weapon Data Asset to the `Weapons` list.

    ![The Weapons and Anim Sets lists of BP_WeaponComponent, on BP_DemoCharacter.](img/add_a_weapon/02-weapon-list.png){ width="600" }

3. Click **Compile**, then **Save**.

The server lets a player equip only a weapon of this list, and only when its item is in the inventory.

---

## Give the character its poses

The poses of the character depend on `Hold Type`: one set of animations for a handgun, one for a long gun, one for a melee weapon.
A set is a `DA_WeaponAnimSet_*` Data Asset, in the `Anim Sets` list of `BP_WeaponComponent`.

The demo sets are in `Content/MPHorror/Demo/Blueprints/DataAssets/WeaponAnimSet/Childs`.
`BP_DemoCharacter` lists them. A new weapon of an existing `Hold Type` uses the existing set.

| Fields of a set | What they are |
|---|---|
| `Hold Type` | The way to hold that the set is for: `Handgun`, `Long Gun` or `Melee`. |
| `Idle Pose`, `Run Pose`, `Aim Pose`, `Aim Offset` | The poses that hold the weapon. |
| `Fire Recoil`, `Dry Fire Animation` | Additive gestures: a shot, and a shot with an empty magazine. |
| `Reload Animation`, `Reload Open Animation`, `Reload Close Animation` | The reload. The last two are for `Reloads One by One`. |
| `Melee Animations` | A list of strikes. The character plays them in turn. |
| `Equip Animation`, `Unequip Animation` | Optional. When they are empty, the weapon changes at once. |

The `Aim Offset` turns only the upper body, from the bone `spine_01` up. The legs keep walking where the character
goes, whatever the aim, so the planted foot does not slide. An Aim Offset made for the whole body works: the
Animation Blueprint takes only its upper half.

With a bone `LeftHand` in the weapon mesh, the left hand of the character goes on it in every pose.

---

## Place the weapon

1. Drag `BP_WorldItem` into the level.
2. Set `Item` to your weapon item, and `Quantity` to `1`.
3. Place some of its ammo on another `BP_WorldItem`.

---

## Check that it works

1. Play with two players.
2. In the client window, pick up the weapon and its ammo.
3. Press `Tab`, select the weapon and choose **Equip**. The weapon is in the hand in both windows.
4. Aim, fire and reload. The ammo of the inventory goes down after the reload.

    ![The player aims the pistol at a zombie. The ammo is at the bottom right.](img/add_a_weapon/03-aim.jpg){ width="800" }

5. Hit with `F`.

## If it does not work

| What you see | What to check |
|---|---|
| **Equip** does nothing. | The weapon is not in the `Weapons` list of `BP_WeaponComponent`. |
| The reload does nothing. | The inventory holds no `Ammo Item` of the weapon. |
| The flash or the shell comes out of the wrong place. | The weapon mesh has no `Muzzle` or no `ShellEject` bone. |
| The left hand does not hold the weapon. | The weapon mesh has no `LeftHand` bone. Without it, the left hand keeps the pose of the animation. |

---

[Join the Discord](https://discord.gg/EqHCtq38jy)
