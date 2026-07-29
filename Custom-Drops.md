# Custom Drops

Use a global Skript function as a MythicMobs drop entry. Both `skfunction` and
`skriptfunction` are accepted drop names.

## Function Contract

The function receives exactly two parameters in this order:

1. `dropdata` — the current MythicMobs DropMetadata;
2. `number` — the amount/value requested by MythicMobs.

Return an `itemstack` to register an item drop. Return `text` to register a
reward-message drop. Returning nothing produces no item/message.

## Item Drop

```applescript
function scripted_item(data: dropdata, amount: number) :: itemstack:
    set {_item} to diamond named "Scripted Diamond"
    set item amount of {_item} to {_amount}
    return {_item}
```

Use it in a MythicMobs drop table:

```yaml
ScriptedDrops:
  Drops:
  - skfunction{name=scripted_item} 2 1
```

## Reward Message Drop

```applescript
function scripted_message(data: dropdata, amount: number) :: text:
    return "Custom reward value: %{_amount}%"
```

```yaml
MessageDrops:
  Drops:
  - skriptfunction{n=scripted_message} 1 1
```

See [Expressions](Expressions#drop-metadata) for the values available from
`dropdata`.
