Use a global Skript function to return entity or location targets to
MythicMobs.

## MythicMobs Syntax

```yaml
TargeterSkill:
  Skills:
  - setblock{material=STONE} @skfunction{name=my_custom_targeter}
```

`name` and `n` are accepted aliases. The function must already be loaded when
MythicMobs loads the targeter.

## Function Contract

The function must:

1. declare exactly one `skilldata` parameter;
2. return `entities` or `locations`.

The return type determines whether the addon registers an entity selector or a
location selector. Invalid return values are ignored, and an empty or unset
return produces no targets.

## Entity Targeter

```applescript
function diamond_holders(data: skilldata) :: entities:
    set {_center} to location of caster of skilldata {_data}
    loop entities in radius 15 around {_center}:
        if loop-entity is a player:
            if loop-player's tool is diamond:
                add loop-player to {_targets::*}
    return {_targets::*}
```

```yaml
- message{m="You were selected"} @skfunction{name=diamond_holders}
```

## Location Targeter

```applescript
function line_path(data: skilldata) :: locations:
    set {_source} to block at location of caster of skilldata {_data}
    set {_trigger} to block at location of trigger of skilldata {_data}
    loop blocks between {_source} and {_trigger}:
        add location of loop-block to {_path::*}
    return {_path::*}
```

```yaml
- setblock{material=STONE} @skfunction{n=line_path}
```

The function is invoked once for the targeter evaluation and receives the
current MythicMobs `skilldata`.
