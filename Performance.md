# Performance

## Chunk memory

After a chunk has been sent to a player, AmberPM releases it from server memory if:

- it is not in or next to a ticking chunk of that player, and
- it contains no entities, and
- nothing else is keeping it loaded.

The client still shows it. This matters most when the view distance is much larger than the ticking radius. The approach comes from [Altay PR #14](https://github.com/altayofficial/Altay/pull/14) by remminiscent.

**For plugin authors:** a chunk that a player can see may not be loaded on the server. Load it before reading or changing it.

## Settings

`server.properties`:

```properties
view-distance=12
```

`pocketmine.yml`:

```yaml
chunk-ticking:
  # Chunks around each player that tick
  tick-radius: 3
```
