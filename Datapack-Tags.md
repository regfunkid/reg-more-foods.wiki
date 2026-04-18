Reg's More Foods makes use of some datapack tags for various reasons. Here's all the currently used ones. 
<br>Please note that, even if some vanilla entries have or don't have a `"replace: false"` line in them, none of the entries actually replace anything from the vanilla game. That line is optional, and defaults to false. I'm just bad at coding.

## Minecraft Tags
These tags have been overridden or otherwise changed from vanilla for this datapack.

### `minecraft:block/mineable/hoe`
Blocks that can be mined faster using a hoe.
<details> <summary>minecraft:block/mineable/hoe</summary>

```
{
  "values": [
    "minecraft:melon",
    "minecraft:pumpkin",
    "minecraft:red_mushroom_block",
    "minecraft:brown_mushroom_block"
  ]
}
```
</details>

### `minecraft:block/mineable/sword`
Blocks that are mined faster when using a sword.
<details> <summary>minecraft:block/mineable/sword</summary>

```
{
  "values": [
    "minecraft:cactus"
  ]
}
```
</details>

### `minecraft:cat_food`
Items that can be fed to cats.
<details> <summary>minecraft:cat_food</summary>

```
{
  "replace": false,
  "values": [
    "minecraft:tropical_fish"
  ]
}
```
</details>

## Reg's More Foods Tags
These are tags used by the datapack. A bit obvious now that I write it out...

### `rmf:block/can_heat_baking_pan`
Blocks that are used to heat the [[Baking Pan]].
<details> <summary>rmf:block/can_heat_baking_pan</summary>

```
{
  "values": [
    "minecraft:blast_furnace",
    "minecraft:furnace",
    "minecraft:magma_block",
    "minecraft:smoker",
    "minecraft:soul_campfire",
    "minecraft:soul_fire"
  ]
}
```
</details>

### `rmf:block/can_heat_frying_pan`
Blocks that are used to heat the [[Frying Pan]].
<details> <summary>rmf:block/can_heat_frying_pan</summary>

```
{
  "values": [
    "minecraft:campfire",
    "minecraft:blast_furnace",
    "minecraft:fire",
    "minecraft:furnace",
    "minecraft:magma_block",
    "minecraft:smoker",
    "minecraft:soul_campfire",
    "minecraft:soul_fire"
  ]
}
```
</details>

### `rmf:block/can_roast_on`
Blocks in this tag are used by the [[Marshmallow on a Stick]] for detecting if it can be roasted on it.
<details> <summary>rmf:block/can_roast_on</summary>

```
{
  "values": [
    "minecraft:campfire",
    "minecraft:fire",
    "minecraft:lava",
    "minecraft:magma_block",
    "minecraft:soul_campfire",
    "minecraft:soul_fire"
  ]
}
```
</details>

### `rmf:block/crowbar_mineable`
Blocks in this tag can be mined like a pickaxe when holding a [[Crowbar]].
<details> <summary>rmf:block/crowbar_mineable</summary>

```
{
  "values": [
    "minecraft:iron_bars",
    "minecraft:iron_door",
    "minecraft:iron_trapdoor"
  ]
}
```
</details>

### `rmf:heats_baking_pan_always`
Blocks in this tag will always heat the Baking Pan when cooked on it. Putting a block in this tag won't make the Baking Pan work on its own--the block also needs to be in the [[`a`|Datapack Tags#rmf:canheatbakingpan]]
<details> <summary>rmf:</summary>

```
```
</details>

### 

<details> <summary>rmf:</summary>

```
```
</details>

### 

<details> <summary>rmf:</summary>

```
```
</details>

### 

<details> <summary>rmf:</summary>

```
```
</details>
