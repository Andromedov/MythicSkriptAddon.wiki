Expressions retrieve MythicMobs state for use in Skript.

## ActiveMobs

### Obtaining or Creating an ActiveMob

```applescript
activemob of %entity%
activemob instance %entity%
activemob by uuid %string%
all activemobs
all activemobs in world %string%
spawn mythicmob %string% at location %location% in world %object%
convert %entity% into mythicmob %string% with level %number%
```

The world filter for `all activemobs` is a world-name string. The spawn
expression's final argument must resolve to the target Bukkit world.

```applescript
loop all activemobs in world "world":
    broadcast "%displayname of activemob loop-activemob%"
```

### ActiveMob Data

```applescript
entity of activemob %activemob%
location of activemob %activemob%
world of activemob %activemob%
uuid of activemob %activemob%
displayname of activemob %activemob%
mobtype of activemob %activemob%
health of activemob %activemob%
maxhealth of activemob %activemob%
level of activemob %activemob%
faction of activemob %activemob%
stance of activemob %activemob%
lastaggro of activemob %activemob%
toptarget of activemob %activemob%
owner of activemob %activemob%
owneruuid of activemob %activemob%
playerkills of activemob %activemob%
lastsignal of activemob %activemob%
mlc %string% of activemob %activemob%
```

`mlc` reads a value from the ActiveMob's MythicLineConfig by key.

### Threat Data

```applescript
get threattable of activemob %activemob%
get threatvalue of %entity% from activemob %activemob%
```

## MythicMob Types

```applescript
all mythicmob types
mythicmob with name %string%
entitytype of mythicmob %mythicmob%
```

## Targeters

```applescript
mythicmobs targeter %string%
targetentities of %entity% for targeter %skilltargeter%
targetlocations of %entity% for targeter %skilltargeter%
```

```applescript
set {_targeter} to mythicmobs targeter "@PIR{r=10}"
set {_targets::*} to targetentities of player for targeter {_targeter}
```

## MythicItems

```applescript
create itemstack for mythicitem named %string%
get mythicitem for name %string%
get itemstack for %mythicitem%
create itemstack for %mythicitem% with amount %number%
mythic type of %itemstack%
amount of mythic item %string% in %player%['s inventory]
amount of mythic item %string% of %player%['s inventory]
```

`mythic type` returns the internal MythicMobs item name or nothing for a
non-Mythic item. `amount` counts matching items across the entire inventory.

```applescript
set {_type} to mythic type of player's tool
set {_count} to amount of mythic item "DragonShard" in player's inventory
```

## MythicSpawners

```applescript
mythicspawner of activemob %activemob%
mythicspawner of name %string%
name of mythicspawner %mythicspawner%
location of mythicspawner %mythicspawner%
world of mythicspawner %mythicspawner%
cooldown of mythicspawner %mythicspawner%
remainingcooldown of mythicspawner %mythicspawner%
warmup of mythicspawner %mythicspawner%
remainingwarmup of mythicspawner %mythicspawner%
all mythicspawners
all mythicspawners in world %string%
number of activemobs from mythicspawner %mythicspawner%
number of maxmobs from mythicspawner %mythicspawner%
all activemobs of mythicspawner %mythicspawner%
mobtype of mythicspawner %mythicspawner%
moblevel of mythicspawner %mythicspawner%
```

## Skill Metadata

These expressions are commonly used with a `skilldata` argument supplied to
`skfunction` or a custom targeter:

```applescript
caster of skilldata %skilldata%
cause of skilldata %skilldata%
trigger of skilldata %skilldata%
entitytargets of skilldata %skilldata%
locationtargets of skilldata %skilldata%
origin of skilldata %skilldata%
power of skilldata %skilldata%
```

The words `get`, `of`, and `entity` have optional forms in the registered
syntax. The `skilldata` marker itself is required.

## Drop Metadata

```applescript
dropper of dropdata %dropdata%
caster of dropdata %dropdata%
cause of dropdata %dropdata%
trigger of dropdata %dropdata%
amount of dropdata %dropdata%
generations of dropdata %dropdata%
```

The `dropdata` marker is required. These values are available to custom drop functions. See
[Custom Drops](Custom-Drops).
