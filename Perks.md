PassiveMode allows your players to enjoy of few kinds of perks which will be applied to them while being in passive mode,

Prevent taking damage from falling, lava, cactus, fire, projectiles, and players, or whatever you will specify from [this damage causes page](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html)

Also, prevent or allow to talk in chat, or use any command / specific commands.

If you have more ideas for perks, share your thoughts with us! 👍 

# Perks
| perkID | Description |
| ------------- | ------------- |
| `TakingDamage` | **Will prevent the list you specified in perk's attribute list in `config.yml`** |
| `TakingDamageByPlayer` | **Will prevent any player damage cause** |
| `ExecuteChatMessage` | **Will allow the player to talk in chat while being passive** |
| `ExecuteAnyCommand` | **Will allow the player execute any command in chat while being passive (This perk bypass the `disallowedCommands` list in `config.yml`** |

```
perks:
    enabled: true
    title: '&5&lPerks'
    slots: 9
    fillEmptySlots: true
    fillMaterial: BLACK_STAINED_GLASS_PANE
    fillMaterialID: 0
    exitTitle: '&c&lExit'
    exitSlot: 8
    exitMaterial: Iron_Door
    exitMaterialID: 0
    doesHavePerk: '&a&lAvailable'
    doesHavePerkMaterial: Sunflower
    doesHavePerkMaterialID: 0
    doesntHavePerk: '&c&lUnavailable'
    doesntHavePerkMaterial: Barrier
    doesntHavePerkMaterialID: 0
    perks:
      TakingDamage:
        name: '&6&lTaking Damage By Any Cause'
        description:
        - '&7Will prevent those'
        - '&7following damage causes:'
        - ' '
        - '{attributes}'
        byDefault: false
        buyable: false
        price: 0.0
        actionID: 1
        permission: none
        attribute:
        - ENTITY_ATTACK
        - ENTITY_EXPLOSION
        - CONTACT
        - FALL
        - FIRE_TICK
        - LAVA
        - PROJECTILE
        - POISON
      TakingDamageByPlayer:
        name: '&c&lTaking Damage By Any Player'
        description:
        - '&7Will prevent any'
        - '&7player damage cause.'
        byDefault: true
        buyable: false
        price: 0.0
        actionID: 2
        permission: none
      ExecuteChatMessage:
        name: '&3&lExecute Chat Messages'
        description:
        - '&7Will allow you to'
        - '&7use in passive mode chat.'
        byDefault: true
        buyable: false
        price: 0.0
        actionID: 3
        permission: none
      ExecuteAnyCommand:
        name: '&e&lExecute Any Command'
        description:
        - '&7Will allow you to execute'
        - '&7any command in passive mode.'
        byDefault: false
        buyable: false
        price: 0.0
        actionID: 4
        permission: none

```