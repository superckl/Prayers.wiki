### Needed Textures

- Blessed Obsidian (animated), jeweled quartz, jeweled sandstone, polished dirt
- General Prayer icon
- Ancient tome (icon and guis)
- Exquisite bone meal
- NEI recipe texture for offering tables
- Prayer tome item
- Generic sparkle
- Holy water bottle
- Protect from magic, melee, and ranged icons (16x16?)
- Undead Wizard Priest model (Four different textures for increasing levels)
- Wizard spell/shot texture like wisp from Thaumcraft (similar to fireball in rendering?)
- Background for overhead prayers
- Potion booster prayer icon
- Four levels of melee strength boosting prayers
- Four levels of projectile strength boosting prayers
- Protect items prayer
- Banner
- Prayer boost, restore, raise, instant restore, and drain potion colors

### Planned Features

- Several tiers of altars with defined shapes
- Potion brewing at altars.
- A more aesthetically pleasing display for prayer points.
- More prayers

### Ideas and Theory

- Curses/alternate prayer books
- New dimensions (Olympia-esque?)

### Current Features

- Unlockable prayers through prayer tomes found in loot chests.
- Various Prayer potions, namely one that increases your max points found in loot chests. Will also be able to be brewed at altars.
- Player prayer points system is implemented.
- Lots of prayers. Many are inspired by Runescape.
- Altars can be used to recharge points. Activation ritual is complete and working for tier 1.
- Altar generation in villages.
- The system for crafting at offering tables is implemented. Holy water is currently using it.
- Offering tables can hold items
- Mobs that use prayers (Undead Wizard Priests)
- Bone drops
- Holy water fluid and bottles
- Overhead prayers correctly render above a player's head.
- Players can activate their prayers through a GUI. It can be opened by pressing "P".
- Several commands to make points and altar management easier for server admins.
- Waila integration
- Thaumcraft aspects on items and entities

## Discussion Outlines

### Altars
> Altars will be multi-block structures. The altar must be constructed in a pre-defined shape (undetermined). The altars prayer points and recharge rate will be decided by what blocks are used to construct it. An activation ritual will be required. During this ritual, Undead Wizard Priests may spawn, increasing in strength along with the altar. Every altar must have at least one offering table. Once activated, the blocks will not be able to be broken by normal means. A player must activate a prayer that will let them destroy the altar. If the altar is modified in any way, it will need to be reactivated. The length and danger of the ritual will scale with the altar.

### Potions
> There are four types of potions. They will be brewed by requiring a base potion from vanilla brewing and then some additional steps at an altar. The base potion will be placed on an offering table and several ingredients must be added be also using them on the table. The potion must be exposed to direct moonlight (or something) for a while.

### Undead Wizard Priests
> These mobs may spawn when an altar is activating. There are four different levels, increasing in strength and the prayers they use. They also spawn very rarely in the world.

> - at level 1 it just uses protect from magic
- level 2 will protect range
- level three will also protect melee and use enchance defence 3
- anything above that will also use enhance magic 4
- It's health also increases proportionally to it's level starting at 30 and increasing by 10 every level

### Prayer Points
> A player's max prayer points is increased by consuming a potion that can be brewed at tier 3+ altars or found in dungeons.

### Ancient Tome
> The ancient tome is the book for Prayers. It will contain very vague details and instructions on how to proceed through the mod, which will become more clear as you perform the actions. It is created by placing a book on an offering table.

### Undead Priest AI

> It'll always try to keep its distance from the player. Once it gets x blocks away, it'll fire rapidly. If it doesn't get interrupted, it'll change positions when it's done, keeping distance from the player and fire again. If the player interrupts it, it will either fly x blocks away, or poison/slow the player. If the player is poisoned/slowed, it will remain stationary for 3 seconds after the poison, then fly x blocks away. The 3 second window gives the player enough to get a couple swings off with the debuffs. To make level 3 and 4 more difficult, we'll have the wizard summon mobs via a portal, and fire more rapid, tracking orbs. They could have a shield that must be taken down prior to damaging it, and the shield regens after not being damaged for 7 seconds. And the poison cloud could heal any mobs in it.

> x=10