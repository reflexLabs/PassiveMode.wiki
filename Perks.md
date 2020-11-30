### Perks System
```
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
        material: BARRIER
        materialID: 0
```