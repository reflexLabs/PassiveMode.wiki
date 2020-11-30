## Players Database [Jump down to clean document](https://github.com/reflexLabs/PassiveMode/wiki/Database#clean-database-document)
| Value | Description |
| ------------- | ------------- |
| `UUID` | **Player's Unique ID** |
| `name` | **Player's nickname** |
| `balance` | **Player's passive time balance (seconds)** |
| `status` | **Player's passive mode status** |
| `perks` | **Player's passive perks section, [more info about it here](https://github.com/reflexLabs/PassiveMode/wiki/Perks)** |

## Clean Database Document

```
database:
  69d883bf-5a0d-4609-9b4f-13afaef4456b:
    name: _ReflexShow_
    balance: 3600
    status: false
    perks:
    - TakingDamageByPlayer
    - ExecuteChatMessage
```