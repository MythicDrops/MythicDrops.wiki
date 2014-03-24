## Item Generation
### How does item generation work?
Item generation in MythicDrops is rather complex. We first check if the item can be an unidentified item, an identity tome, or a socket gem. If it can be one of those, we make the item one of those and give it to the mob. If not, we continue on with the item generation. We then choose a tier out of the list that the mob is allowed to use (configurable in the creatureSpawning.yml). After that, we choose a random material out of the allowed materials for that tier and give it a name, lore, and enchantments based on your configuration. We then give the item to the mob and let it loose.

## Socketting
### How do I use a Socket Gem?
In order to use a Socket Gem, you must look at the type of the Socket Gem. If it says "TOOL" on the last line of the gem, you can only use that gem on tools. It's the same for armor, but it obviously says "ARMOR." You can use gems that say "ANY" on either tools or armor. After acquiring a Socket Gem and an item that has a "(Socket)" on it, you need to right click with the Socket Gem in your hand. You then right click with the item with the open socket in your hand. Voila! You have socketted an item.

## Identifying
### How do I use an Identity Tome?
You must first acquire an Identity Tome and an Unidentified Item. Once you do so, right click with the Identity Tome in your hand and then right click again with the Unidentified Item in your hand. It will then be identified.