# Effects

Effects modify ActiveMobs, MythicSpawners, loot, and MythicItems. Syntax shown
inside square brackets is optional.

## ActiveMob State

```applescript
set display of [activemob] %activemob% to %string%
set lastaggro of activemob %activemob% to %entity%
set %entity% to new target of activemob %activemob%
set faction of activemob %activemob% to %string%
set stance of activemob %activemob% to %string%
set level of activemob %activemob% to %number%
set kills of activemob %activemob% to %number%
set owner of activemob %activemob% to %entity%
set owner of activemob %activemob% to %string% by uuid
set health of activemob %activemob% to %number%
set maxhealth of activemob %activemob% to %number%
set damage of activemob %activemob% to %number%
set knockbackresist of activemob %activemob% to %number%
set armor of activemob %activemob% to %number%
set speed of activemob %activemob% to %number%
set attackspeed of activemob %activemob% to %number%
set followrange of activemob %activemob% to %number%
send signal %string% to activemob %activemob% with trigger %entity%
remove activemob %activemob%
remove mythic from activemob %activemob%
```

`remove activemob` removes the entity. `remove mythic from activemob` keeps the
Bukkit entity but removes its MythicMob state.

## Threat Table

```applescript
dropcombat for activemob %activemob%
clear threattable of activemob %activemob%
remove threat of %entity% from activemob %activemob%
inc threat of %entity% by %number% from activemob %activemob%
dec threat of %entity% by %number% from activemob %activemob%
```

## Triggering and Casting Skills

```applescript
trigger %string% for activemob %activemob%
trigger %string% for activemob %activemob% with triggerentity %entity%
```

The trigger string must be a valid MythicMobs trigger name, for example
`"ONINTERACT"` or `"ONDAMAGED"`. Unknown trigger names are ignored.

Cast a named MythicMobs skill from an ActiveMob:

```applescript
make activemob %activemob% cast skill %string% with trigger %entity% at target %entity%
make activemob %activemob% cast skill %string% with trigger %entity% at location %location%
```

Cast a skill from a regular Bukkit entity:

```applescript
make player %entity% cast skill %string% with trigger %entity% at entity %entity% with delay %number% and repeat %number%
make player %entity% cast skill %string% with trigger %entity% at location %location% with delay %number% and repeat %number%
make player %entity% cast skill %string% with trigger %entity% at self with delay %number% and repeat %number%
```

Despite the word `player` in the syntax, the caster expression accepts an
`entity`. Delay and repeat are passed to the addon's scheduled skill execution.

## MythicSpawner

```applescript
activate mythicspawner %mythicspawner%
deactivate mythicspawner %mythicspawner%
set cooldown of mythicspawner %mythicspawner% to %number%
set remainingcooldown of mythicspawner %mythicspawner% to %number%
set warmup of mythicspawner %mythicspawner% to %number%
set remainingwarmup of mythicspawner %mythicspawner% to %number%
set mobtype of mythicspawner %mythicspawner% to %string%
set moblevel of mythicspawner %mythicspawner% to %number%
make mythicspawner %mythicspawner% spawn
attach activemob %activemob% to mythicspawner %mythicspawner%
```

## LootBag and Mob Drops

```applescript
set physical loot for lootbag %lootbag% to %itemstack/itemstacks%
set other loot for lootbag %lootbag% to %string/strings%
remove mobitem %mobitem% from mobdrop %mobdrop%
clear mobdrop %mobdrop%
set material of mobitem %mobitem% to %string%
add item %itemstack% to mobdrop %mobdrop%
set amount for dropdata %dropdata% to %number%
```

```applescript
on mythicmob lootdrop:
    set physical loot for event-lootbag to diamond
    set other loot for event-lootbag to "exp 500"
```

## MythicItems

Unknown MythicItem names produce a console warning.

```applescript
give mythic item %string% [with amount %number%] to %players%
drop mythic item %string% [with amount %number%] at %locations%
take [amount %number%] mythic item %string% from %players%
```

Amounts default to `1`. Giving drops inventory leftovers at the player's feet.
Taking removes items slot by slot; if there are not enough, all available
matching items are removed.

```applescript
if player has mythic item "DragonShard" with amount 5:
    take amount 5 mythic item "DragonShard" from player
    give mythic item "DragonSword" to player
```

## Legacy Condition Event

Inside `on mythicmobs skriptconditionevent`, use:

```applescript
set condition meet to %boolean%
```

See [Events](Events#legacy-skript-condition-event).
