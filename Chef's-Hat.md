**Chef's Hats** are an item that can be worn on the player. They serve no other gameplay purposes.
<br>They were added in [[Version 1.2|v1.2]].

### Overview
|Chef's Hat|
|:-:|
|![chef's hat big icon](https://github.com/user-attachments/assets/51f33302-5a75-4cf1-9f95-14f77dc34c7b)|
|Rarity Color: Common|
|Stackable: No|

### Obtaining
#### Crafting
|Ingredients|Recipe|
|-|-|
|5x Any Wool, 1x Leather Helmet|![hat recipe](https://github.com/user-attachments/assets/d43c10b3-c8af-4aa8-aab1-f4993cd79cd6)|

### Usage
**Chef's Hats** can be equipped to look cool. Can't be a chef in a kitchen without a **Chef's Hat** on, right?

Despite only being equippable on players (and armor stands), some mobs like Skeletons and Zombies are actually able to wear **Chef's Hats** if done so through commands. Here's one you can use to make the nearest mob attempt to wear one, just make sure you're holding a **Chef's Hat**.
<br>`/item replace entity @n[type=!player] armor.head from entity @s weapon.mainhand`

### Advancements
|Icon|Advancement Name|In-Game Description|Parent|Actual Requirements|Resource Location|
|:-:|:-:|:-:|:-:|:-:|:-:|
|![chef kitchen icon](https://github.com/user-attachments/assets/307137fb-fe07-4dee-89c0-65bb04ce49dc)|[[Chef's Kitchen\|Advancements#chef-kitchen]]|Obtain a Mortar & Pestle, a Shaker Cup, a Cleaver, a Frying Pan, a Baking Pan, a Mixing Bowl, a Chef's Hat, and a Chef's Apron|[[Kitchen Essencials\|Advancements#kitchen-essencials]]|Have one of each item in the list in your inventory. It doesn't have to be all at once--obtaining one of the items will keep that item logged.|`rmf:chef_kitchen`

### Data
|Icon|Name|Item ID|
|:-:|:-:|:-:|
|![chef's hat small icon](https://github.com/user-attachments/assets/f9d7ce9d-9d9c-4f3d-b176-a6af70d74cd3)|Chef's Hat|`rmf:chef_hat`|
### History
|Version|Changes|
|:-:|-|
|[[v1.2]]|- Added Chef's Hats|
|[[v1.3.0a\|v1.3a]]|- Chef's Hats can now be crafted with any color Wool<br>- Added a `give_item` entry for Chef's Hats (they didn't have one before?)<br>- Fixed a bug where Chef's Hats could stack up to 64|