# PrimitiveShapes API

Draw shapes and text that the client renders itself, without entities or particle tasks.

Needs a **1.21.90+** client. Older clients simply don't see them.

## Quick start

```php
use pocketmine\color\Color;
use pocketmine\math\Vector3;
use pocketmine\world\shape\shapes\BoxShape;

$world = $player->getWorld();
$pos = $player->getPosition()->asVector3();

$handle = $world->addShape($pos, new BoxShape($pos, new Vector3(2, 2, 2), color: new Color(255, 100, 0)));
$handle->update(new BoxShape($pos, new Vector3(3, 3, 3), color: new Color(0, 255, 0)));
$handle->remove();
```

World shapes are sent again automatically to players who load their chunk later.

## Where to add a shape

| Call | Who sees it |
|---|---|
| `$world->addShape($pos, $shape, ?$players)` | Players viewing `$pos`, or the given players |
| `$world->addTemporaryShape($pos, $shape, $durationTicks, ?$players)` | Same, removed after the duration |
| `$world->addShapeGroup([[$pos, $shape], ...], ?$players)` | Several shapes managed together |
| `$player->addShape($shape)` | Only that player |
| `$entity->attachShape($shape, ?$offset)` | Follows the entity |

All except `addShapeGroup()` return a `ShapeHandle` with `update()`, `remove()` and `isRemoved()`. A `ShapeGroup` has `update($index, $shape)`, `get($index)`, `count()` and `remove()`.

Remove attached shapes with `$entity->detachShapes()`, and a player's private shapes with `$player->removeShape($handle)` or `$player->clearShapes()`.

## Shapes

All classes are in `pocketmine\world\shape\shapes`.

| Class | Constructor arguments, before the common ones |
|---|---|
| `LineShape` | `$start, $end, ?$color` |
| `BoxShape` | `$origin, $bound, ?$scale, ?$color` |
| `SphereShape` | `$center, $segments, ?$scale, ?$color` |
| `CircleShape` | `$center, $segments, ?$scale, ?$color` |
| `ArrowShape` | `$tail, $head, ?$scale, ?$color, ?$arrowHeadLength, ?$arrowHeadRadius, ?$segments` |
| `CylinderShape` | `$base, Vector2 $radiusX, Vector2 $radiusZ, $height, $segments, ?$color` |
| `ConeShape` | `$base, Vector2 $radii, $height, $segments, ?$color` |
| `PyramidShape` | `$base, $width, $height, ?$depth, ?$color` |
| `EllipsoidShape` | `$center, Vector3 $radii, $segmentsPerAxis, ?$color` |
| `TextShape` | `$position, $text, $useRotation, ?$backgroundColor, $depthTest, $showBackface, $showTextBackface, ?$color` |

Common optional arguments for every shape: `?int $dimensionId`, `?int $attachedEntityId`, `?Vector3 $rotation`.

For `TextShape`, `depthTest: false` makes the text visible through walls.

## Event

`pocketmine\event\world\WorldShapeEvent` fires when a shape is added to a world. Cancel it to block the shape, or change its shape and recipients.
