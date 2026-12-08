# Vibrant Visuals

Control whether clients may use Vibrant Visuals (deferred lighting). **It is disabled by default.**

## Server-wide

`pocketmine.yml`:

```yaml
settings:
  default-disable-vibrant-visuals: true   # false to allow it
```

## Per player

Change it in `PlayerResourcePackOfferEvent`, while the player is joining:

```php
use pocketmine\event\Listener;
use pocketmine\event\player\PlayerResourcePackOfferEvent;

class VisualsListener implements Listener{

    public function onOffer(PlayerResourcePackOfferEvent $event) : void{
        if($event->getPlayerInfo()->getUsername() === "Builder"){
            $event->setForceDisableVibrantVisuals(false);
        }
    }
}
```

| Method | Effect |
|---|---|
| `isVibrantVisualsDisabled()` | Whether it will be disabled for this player |
| `setForceDisableVibrantVisuals(bool)` | Override the server default |
