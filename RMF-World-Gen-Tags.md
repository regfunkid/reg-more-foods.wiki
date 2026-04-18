Tags that are used for world gen/biome detection.

### `rmf:has_blackberries`
Biomes in this tag will allow [[Blackberries]] to appear when the player is [[Punnet Gathering|Punnet#Punnet-Gathering]].
<details> <summary>rmf:has_blackberries</summary>

```
{
  "values": [
    "minecraft:snowy_plains",
    "minecraft:snowy_taiga",
    "minecraft:snowy_slopes",
    "minecraft:snowy_beach",
    "minecraft:frozen_river"
  ]
}
```
</details>

### `rmf:has_blueberries`
Biomes in this tag will allow [[Blueberries]] to appear when the player is [[Punnet Gathering|Punnet#Punnet-Gathering]].
<br>Also shares entries with [[#rmf:has_taiga_beans|RMF-World-Gen-Tags#rmfhas_taiga_beans]].
<details> <summary>rmf:has_blueberries</summary>

```
{
  "values": [
    "minecraft:old_growth_pine_taiga",
    "minecraft:old_growth_spruce_taiga",
    "minecraft:taiga"
  ]
}
```
</details>

### `rmf:has_coffee_beans`
Biomes in this tag will allow [[Coffee Beans]] to appear when the player is [[Punnet Gathering|Punnet#Punnet-Gathering]].
<details> <summary>rmf:has_coffee_beans</summary>

```
{
  "values": [
    "#minecraft:is_jungle"
  ]
}
```
</details>

### `rmf:has_pale_berries`
Biomes in this tag will allow [[Pale Berries]] to appear when the player is [[Punnet Gathering|Punnet#Punnet-Gathering]].
<details> <summary>rmf:has_pale_berries</summary>

```
{
  "values": [
    "minecraft:pale_garden"
  ]
}
```
</details>

### `rmf:has_raspberries`
Biomes in this tag will allow [[Raspberries]] to appear when the player is [[Punnet Gathering|Punnet#Punnet-Gathering]].
<details> <summary>rmf:has_raspberries</summary>

```
{
  "values": [
    "#minecraft:is_savanna"
  ]
}
```
</details>

### `rmf:has_strawberries`
Biomes in this tag will allow [[Strawberries]] to appear when the player is [[Punnet Gathering|Punnet#Punnet-Gathering]].
<details> <summary>rmf:has_strawberries</summary>

```
{
  "values": [
    "minecraft:plains",
    "minecraft:sunflower_plains",
    "minecraft:birch_forest",
    "minecraft:old_growth_birch_forest",
    "minecraft:dark_forest",
    "minecraft:river",
    "minecraft:forest",
    "minecraft:meadow"
  ]
}
```
</details>

### `rmf:has_taiga_beans`
Biomes in this tag will allow [[Taiga Beans]] to appear when the player is [[Punnet Gathering|Punnet#Punnet-Gathering]].
<br>Also shares entries with [[#rmf:has_blueberries|RMF-World-Gen-Tags#rmfhas_blueberries]].
<details> <summary>rmf:has_taiga_beans</summary>

```
{
  "values": [
    "minecraft:old_growth_pine_taiga",
    "minecraft:old_growth_spruce_taiga",
    "minecraft:taiga"
  ]
}
```
</details>

### `rmf:has_wild_crops`
Biomes in this tag will allow the player to find either [[Wild Carrots|Wild Carrot]] or [[Wild Potatoes|Wild Potato]] when [[Punnet Gathering|Punnet#Punnet-Gathering]].
<details> <summary>rmf:has_wild_crops</summary>

```
{
  "values": [
    "#rmf:has_blackberries",
    "#rmf:has_blueberries",
    "#rmf:has_raspberries",
    "#rmf:has_strawberries"
  ]
}
```
</details>