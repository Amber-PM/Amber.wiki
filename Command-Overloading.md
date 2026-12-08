# Command Overloading

Extend `OverloadedCommand` and give one closure per signature. AmberPM parses the arguments, calls the matching closure and sends the signatures to the client for autocompletion.

## Example

```php
use pocketmine\command\CommandSender;
use pocketmine\command\OverloadedCommand;
use pocketmine\command\overload\ItemArgumentParser;
use pocketmine\command\overload\attribute\IntRange;
use pocketmine\item\Item;
use pocketmine\player\Player;

class KitCommand extends OverloadedCommand{

    public function __construct(){
        parent::__construct("kit", "Give items");
        $this->setPermission("myplugin.kit");

        // /kit <target> <item> [amount]
        $this->addOverload(
            function(CommandSender $sender, Player $target, Item $item, #[IntRange(1, 64)] int $amount = 1) : void{
                $target->getInventory()->addItem($item->setCount($amount));
            },
            explicitParsers: ["item" => new ItemArgumentParser()]
        );
    }
}
```

Register it like any command: `$this->getServer()->getCommandMap()->register("myplugin", new KitCommand());`. As with every PocketMine-MP command, it must have a permission, declared in `plugin.yml`.

## Rules

- The first closure parameter is the sender. Typing it as `Player` hides that overload from the console.
- Every other parameter needs a type.
- Optional parameters go last. Give them a default value.
- `addOverload($handler, permission: "...")` adds a permission to one overload.

## Argument types

Inferred from the type:

| Type | Input |
|---|---|
| `int`, `float` | Number |
| `string` | One word, or a quoted string |
| `bool` | True or false |
| `Player` | Online player |
| `Vector3` | Three coordinates, `~` allowed |

Refined with attributes from `pocketmine\command\overload\attribute`:

| Attribute | Effect |
|---|---|
| `#[IntRange(min, max)]`, `#[FloatRange(min, max)]` | Bounds |
| `#[EnumValues("a", "b")]` | Fixed list |
| `#[DynamicEnum(Provider::class)]` | List from a `DynamicEnumProvider` |

Passed with `explicitParsers`, keyed by parameter name:

| Parser | Effect |
|---|---|
| `ItemArgumentParser` | `Item`, with item autocompletion. Required for `Item` parameters |
| `PlayerOrSelfArgumentParser` | A player, which may be the sender |
| `GreedyStringArgumentParser` | The rest of the line. Last parameter only |

## Subcommands

Use a one-value enum so that only the right overload matches:

```php
use pocketmine\command\overload\attribute\EnumValues;

// /arena join <name>
$this->addOverload(function(Player $sender, #[EnumValues("join")] string $action, string $name) : void{
    // ...
});

// /arena leave
$this->addOverload(function(Player $sender, #[EnumValues("leave")] string $action) : void{
    // ...
});
```

Command names are case-insensitive: `/KIT` and `/kit` are the same.
