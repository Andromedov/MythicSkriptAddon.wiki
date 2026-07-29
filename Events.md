# Events

## MythicMob Spawn

```applescript
on mythicmob spawnevent:
```

Event values:

* `event-activemob` — spawned ActiveMob
* `event-entity` — spawned Bukkit entity

```applescript
on mythicmob spawnevent:
    broadcast "%displayname of activemob event-activemob% spawned."
```

## MythicMob Death

```applescript
on mythicmob deathevent:
```

Event values and event-only expressions:

* `event-activemob` — dying ActiveMob
* `event-entity` — dying Bukkit entity
* `event-location` — death location
* `event-killer` — killer, or nothing when there is no killer
* `event-mobdrop` — mutable collection of item drops

```applescript
on mythicmob deathevent:
    if event-killer is set:
        send "You killed a MythicMob!" to event-killer
    clear mobdrop event-mobdrop
```

## MythicSpawner Spawn

```applescript
on mythicspawner spawnevent:
```

Event values:

* `event-mythicspawner`
* `event-activemob`

## MythicMob Loot Drop

Both event forms are accepted:

```applescript
on mythicmob lootdrop:
on mythicmob lootdrop event:
```

Event values and event-only expressions:

* `event-activemob` — mob producing the loot
* `event-lootbag` — mutable LootBag
* `event-killer` — killer, or nothing when unavailable

```applescript
on mythicmob lootdrop:
    set physical loot for event-lootbag to diamond
    set other loot for event-lootbag to "exp 1000"
```

## Legacy Skript Skill Event

```applescript
on mythicmobs skriptskillevent:
```

This event is fired only by the legacy `skriptskill` mechanic. The direct
`skfunction` mechanic does **not** fire it.

```yaml
LegacySkill:
  Skills:
  - skriptskill{skill=my_event_skill;args="some value"} @target
```

Accepted mechanic fields:

* skill name: `skriptskill`, `skill`, or `s`
* argument string: `args` or `a`

Available values and expressions:

* `event-entity` — caster entity
* `event-location` — location target, when used
* `skill-trigger` — trigger entity
* `skill-name`
* `skill-args`
* `skill-targettype` — `ENTITY`, `LOCATION`, or `NONE`
* `skill-target` — entity target, when used

Prefer [Custom Mechanics](Custom-Mechanics) for new configurations.

## Legacy Skript Condition Event

```applescript
on mythicmobs skriptconditionevent:
```

This event is fired by the legacy `skriptcondition`, `skriptspawncondition`,
and `skripttargetcondition` integrations. It is separate from function-backed
`skfunction` conditions.

Available expressions:

* `condition-activemob` — only meaningful when the caster is an entity
* `condition-entity` — caster entity
* `condition-location` — caster location
* `condition-name`
* `condition-args`
* `condition-meet` — current result
* `condition-targetentity`
* `condition-targetlocation`

Set the result with the dedicated effect—`condition-meet` itself is read-only:

```applescript
on mythicmobs skriptconditionevent:
    if condition-name is "is_player":
        if condition-targetentity is a player:
            set condition meet to true
        else:
            set condition meet to false
```

For new configurations, prefer function-backed
[Custom Conditions](Custom-Conditions).
