These are block tags used by the datapack, for various reasons or uses.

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

### `rmf:block/heats_baking_pan_always`
Blocks in this tag will always heat the Baking Pan when cooked on it. Putting a block in this tag won't make the Baking Pan work on its own--the block also needs to be in the [[#rmf:block/can_heat_baking_pan|RMF-Block-Tags#rmfblockcan_heat_baking_pan]] tag.
<details> <summary>rmf:block/heats_baking_pan_always</summary>

```
{
  "values": [
    "minecraft:soul_fire",
    "minecraft:magma_block"
  ]
}
```
</details>

### `rmf:block/heats_baking_pan_if_lit`
Blocks in this tag will only heat the Baking Pan if they've been turned on, or "lit". Putting a block in this tag won't make the Baking Pan work on its own--the block also needs to be in the [[#rmf:block/can_heat_baking_pan|RMF-Block-Tags#rmfblockcan_heat_baking_pan]] tag.
<details> <summary>rmf:block/heats_baking_pan_if_lit</summary>

```
{
  "values": [
    "minecraft:soul_campfire",
    "minecraft:furnace",
    "minecraft:smoker",
    "minecraft:blast_furnace"
  ]
}
```
</details>

### `rmf:block/heats_frying_pan_always`
Blocks in this tag will always heat the Frying Pan when cooked on it. Putting a block in this tag won't make the Frying Pan work on its own--the block also needs to be in the [[#rmf:block/can_heat_frying_pan|RMF-Block-Tags#rmfblockcan_heat_frying_pan]] tag.
<details> <summary>rmf:block/heats_frying_pan_if_lit</summary>

```
{
  "values": [
    "minecraft:fire",
    "minecraft:soul_fire",
    "minecraft:magma_block"
  ]
}
```
</details>

### `rmf:block/heats_frying_pan_if_lit`
Blocks in this tag will only heat the Frying Pan if they've been turned on, or "lit". Putting a block in this tag won't make the Frying Pan work on its own--the block also needs to be in the [[#rmf:block/can_heat_frying_pan|RMF-Block-Tags#rmfblockcan_heat_frying_pan]] tag.
<details> <summary>rmf:block/heats_frying_pan_if_lit</summary>

```
{
  "values": [
    "minecraft:campfire",
    "minecraft:soul_campfire",
    "minecraft:furnace",
    "minecraft:smoker",
    "minecraft:blast_furnace"
  ]
}
```
</details>