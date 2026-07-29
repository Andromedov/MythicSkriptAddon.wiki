# Conditions

This page lists the conditions registered directly as Skript syntax. For
MythicMobs conditions backed by global Skript functions, see
[Custom Conditions](Custom-Conditions).

## ActiveMob Conditions

### `%entity% is an activemob`

Aliases: `%entity% instanceof activemob` and `%entity% is activemob`.

```applescript
if attacker is an activemob:
    set {_mob} to activemob of attacker
```

### `activemob %activemob% isdead`

Checks whether the ActiveMob is dead.

### `activemob %activemob% has threattable`

Checks whether the ActiveMob has an active threat table.

### `activemob %activemob% has mythicspawner`

Checks whether the ActiveMob is associated with a MythicSpawner.

### `activemob %activemob% has immunitytable`

Checks whether the ActiveMob has an immunity table.

### `mythicspawner %mythicspawner% contains activemob %activemob%`

Checks whether the ActiveMob belongs to the supplied spawner.

## MythicItem Conditions

The space between `mythic` and `item` is optional for compatibility with the
legacy `mythicitem` spelling.

### `%itemstack% is [a] mythic item`

Supports `isn't` and `is not`.

```applescript
if player's tool is a mythic item:
    send "You are holding a MythicItem!"
```

### `%itemstack% is [a] mythic item %string%`

Checks the item's exact internal MythicMobs item name. Supports `isn't` and
`is not`.

```applescript
if player's tool is a mythic item "DragonSword":
    send "You are holding the Dragon Sword!"
```

### `%player% has mythic item %string% [with amount %number%]`

The amount defaults to `1`. Supports `doesn't have` and `does not have`.

```applescript
if player has mythic item "DragonShard" with amount 5:
    send "You have enough shards!"
```
