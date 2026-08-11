# Built-in Permission Commands

PocketmineMV integrates permission debugging utilities directly into the core engine without requiring external plugins like DevTools.

## Commands Reference

### /checkperm
Checks whether a player or command sender holds a specific permission node.

- Usage: `/checkperm <player> <permission>`
- Permission: `pocketmine.command.checkperm` (Default: OP)

Example:
```text
/checkperm Steve pocketmine.command.gamemode
Player Steve HAS permission pocketmine.command.gamemode
```

### /listperms
Lists all registered permissions or all permission nodes currently assigned to a player.

- Usage: `/listperms [target]`
- Permission: `pocketmine.command.listperms` (Default: OP)
- Aliases: `/listpermissions`

Example:
```text
/listperms Steve
Showing 12 permissions for Steve:
- pocketmine.command.gamemode (true)
- pocketmine.command.teleport (true)
```

## Multi-Language Translations

All permission command responses include built-in translation keys for English (`en_US`) and Spanish (`es_ES`):

- `pocketmine.command.checkperm.description`
- `pocketmine.command.listperms.description`
- `pocketmine.command.checkperm.success`
- `pocketmine.command.checkperm.fail`

Language files automatically select the server's configured language from `pocketmine.yml`.
