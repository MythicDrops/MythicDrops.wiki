## Configuration
### I keep changing the configs, but when I shutdown the server, the changes don't stick! How do I fix that?
Make sure to shut down the server first, make your changes, and then restart the server.

### Is there a reload command? That'd solve the problem from the first question!
Yes. It's not guaranteed to work the way you want it to, so please refer to the answer from the first question.

### What are safe enchantments?
Safe enchantments are enchantments that can be put on items in vanilla Minecraft.

## Mob Drops
### I added new tiers. Why don't mobs drop them?
In order for mobs to drop the new tiers, you need to go into the creatureSpawning.yml and add them to the mobs you want to drop. If you look for the "tierDrops" section of the creatureSpawning.yml, you'll see the lists of tiers for different mobs. Add the new tier names to that list and you'll be good to go.

### Why aren't mobs from [insert plugin name here] spawning with items?
They might be overriding the way that mobs spawn with items. If you make a ticket here on GitHub, I'll try and sort it out for you.

## Item Generation
### How does item generation work?
Item generation in MythicDrops is rather complex. We first check if the item can be an unidentified item, an identity tome, or a socket gem. If it can be one of those, we make the item one of those and give it to the mob. If not, we continue on with the item generation. We then choose a tier out of the list that the mob is allowed to use (configurable in the creatureSpawning.yml). After that, we choose a random material out of the allowed materials for that tier and give it a name, lore, and enchantments based on your configuration. We then give the item to the mob and let it loose.

### How do I insert a random number into my item's lore?
Use %rand firstnumber-secondnumber% to generate a random number between firstnumber and secondnumber.

## Custom Items
### How do I add enchantments to custom items?
```YAML
socketsword:
  materialName: WOOD_SWORD
  displayName: '&2Socket Sword (Unique)'
  lore:
  - '&7This sword has sockets!'
  - '&2(Socket)'
  - '&2(Socket)'
  - '&2(Socket)'
  - '&7Find a &2Socket Gem&7 to fill a &2(Socket)'
  enchantments:
    DAMAGE_ALL: 5
  spawnOnMonsterWeight: 100
  chanceToDropOnMonsterDeath: 1.0
  broadcastOnFind: true
```

## Socketting
### How do I use a Socket Gem?
In order to use a Socket Gem, you must look at the type of the Socket Gem. If it says "TOOL" on the last line of the gem, you can only use that gem on tools. It's the same for armor, but it obviously says "ARMOR." You can use gems that say "ANY" on either tools or armor. After acquiring a Socket Gem and an item that has a "(Socket)" on it, you need to right click with the Socket Gem in your hand. You then right click with the item with the open socket in your hand. Voila! You have socketted an item.
### Aura Gems
```YAML
Healing Aura:
    type: WEAPON
    potion-effects:
      REGENERATION:
        intensity: 1
        duration: 10000 
        target: AURA 
        radius: 11 
        affectsWielder: true 
        affectsTarget: true
    weight: 50
    suffix: of Healing Aura
    lore:
    - 'armour healing aura'
```

## Identifying
### How do I use an Identity Tome?
You must first acquire an Identity Tome and an Unidentified Item. Once you do so, right click with the Identity Tome in your hand and then right click again with the Unidentified Item in your hand. It will then be identified.

## Equipment
### I don't want my players to see that mobs have items equipped. How can I turn that off?
If you go into the config.yml, there's an option there under the "options" heading. It is named "display-mob-equipment" and it controls whether or not mobs appear to have items equipped.

## Bug Reports
### I don't want to create ANOTHER account to report bugs. Why do you use GitHub for issues instead of BukkitDev/Spigot?
It enables me to refer to the tickets inside my code and not have to worry about manually linking all over the place.