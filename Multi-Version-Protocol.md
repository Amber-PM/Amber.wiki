# Multi-Version Protocol

Clients on different Bedrock versions play on the same server at the same time. No proxy or plugin is needed.

## Supported versions

| Client | Protocol IDs |
|---|---|
| 1.20.x | 589, 594, 618, 622, 630, 649, 662, 671 |
| 1.21.0 to 1.21.50 | 685, 686, 712, 729, 748, 766 |
| 1.21.60 to 1.21.130 | 776, 786, 800, 818, 819, 827, 844, 859, 860, 898 |
| 26.0 to 26.30 | 924, 944, 975, 1001 |
| 26.40 to 26.70 | 2168, 2169, 2192, 2193, 2225, 2259 |

Clients on 26.50 and newer connect over NetherNet: see [[NetherNet Setup]].

## Limiting versions

In `pocketmine.yml`:

```yaml
network:
  # Reject these protocol IDs
  disabled-protocols: [589, 594]
  # If not empty, accept only these
  allowed-protocols: []
```

The `/protocols` command lists every protocol, whether it is accepted, and how many players are using it.

## In plugins

Some features only exist on newer clients. Check the player's protocol before relying on them:

```php
use pocketmine\network\mcpe\protocol\ProtocolInfo;

if($player->getNetworkSession()->getProtocolId() >= ProtocolInfo::PROTOCOL_1_21_90){
    // newer client
}
```

If you send packets yourself, remember that each player may need a different encoding or runtime IDs.
