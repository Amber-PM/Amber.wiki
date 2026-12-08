# ClientInputLocks API

Lock parts of a player's input on the client, without cancelling movement events or teleporting them back.

```php
use pocketmine\player\InputLockFlags;

$player->lockInputs(InputLockFlags::MOVEMENT, InputLockFlags::JUMP);
$player->unlockInputs(InputLockFlags::MOVEMENT); // jump stays locked
$player->clearInputLocks();
```

Locks are enforced by the client. Do not use them as anti-cheat.

## Flags

`pocketmine\player\InputLockFlags` is an `int` enum: `MOVEMENT`, `ROTATION`, `JUMP`, `SNEAK`, `MOUNT`, `DISMOUNT`, `HOTBAR`, `ATTACK`. `InputLockFlags::all()` returns the mask of all of them.

## Player methods

| Method | Description |
|---|---|
| `lockInputs(InputLockFlags ...$flags)` | Add locks |
| `unlockInputs(InputLockFlags ...$flags)` | Remove locks |
| `clearInputLocks()` | Remove all locks |
| `hasInputLock(InputLockFlags $flag) : bool` | Check one lock |
| `getInputLocks() : int` | Current bitmask |

## Event

`PlayerInputLockEvent` fires when `lockInputs()` or `unlockInputs()` would change the locks. It can be cancelled, and `setFlags()` replaces the resulting mask. `clearInputLocks()` does not fire it.

```php
use pocketmine\event\Listener;
use pocketmine\event\player\PlayerInputLockEvent;
use pocketmine\player\InputLockFlags;

class LockListener implements Listener{

    public function onInputLock(PlayerInputLockEvent $event) : void{
        // never lock the camera
        $event->setFlags($event->getFlags() & ~InputLockFlags::ROTATION->value);
    }
}
```
