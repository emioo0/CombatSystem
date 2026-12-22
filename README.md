# CombatSystem

Combat tagging for Paper PvP servers. Players who attack or get attacked are tagged for a while, and logging out during that time costs them their life.

## Features

- Combat timer shown in the action bar
- The timer grows with the damage taken: 30 seconds base, 100 seconds after 3 hearts, 150 seconds after 6 hearts (all configurable)
- Logging out in combat kills the player and announces it in chat
- Arrows and other projectiles count as attacks as well
- Custom PvP death messages instead of the vanilla ones
- Limit for ender pearls during combat (16 by default)
- Tridents can be disabled during combat
- PvP can be switched off for the whole server with one command
- All messages are configurable, with a cooldown so players are not spammed

## Commands

| Command | Description | Permission |
|---|---|---|
| `/combat help` | Show the help | `combatsystem.use` (everyone) |
| `/combat pvpon` | Enable PvP on the server | `combatsystem.admin` |
| `/combat pvpoff` | Disable PvP on the server | `combatsystem.admin` |
| `/combat reload` | Reload the configuration | `combatsystem.admin` |

## Configuration

```yaml
combat-duration:
  base: 30
  threshold1:
    damage: 6.0
    seconds: 100
  threshold2:
    damage: 12.0
    seconds: 150
  max: 150
```

Damage is counted in half hearts, so `6.0` means three hearts.

## Requirements

- Paper 1.21.4 or newer
- Java 21

## Building

```
mvn clean package
```

The plugin jar is created in `target/`.

---

Made by [NERLIX Studio](https://nerlix-studio.de)
