# Welcome to MythicSkriptAddon Wiki!

MythicSkriptAddon bridges **MythicMobs** and **Skript**, allowing server
administrators to build MythicMobs integrations without writing a separate
Java plugin.

> This Wiki documents MythicSkriptAddon **1.3.0**.

## Features

* **Call Skript functions from skills:** Use `skfunction` to invoke a global
  Skript function with skill metadata, targets, and named configuration values.
* **Create custom conditions and targeters:** Let Skript decide whether a
  condition passes or return entity/location targets to MythicMobs.
* **Create custom drops:** Return an ItemStack or reward message from a Skript
  function used in a MythicMobs drop table.
* **Read global Skript variables:** Use `<skript.variable_name>` inside fields
  that support MythicMobs placeholders.
* **Control ActiveMobs and MythicSpawners:** Read and modify mob, threat,
  spawner, skill, and loot state through Skript syntax.
* **Work with MythicItems:** Identify, count, give, take, and drop custom items.

## Requirements

* **Server:** Paper or a compatible fork, versions **1.21.4 – 26.2**
* **MythicMobs:** **5.12.0** or newer
* **Skript:** **2.16.0** or newer
* **Java:** **21** or newer

## Quick Start

Load the Skript function before loading or reloading the MythicMobs skill that
references it.

**MythicMobs `Skills.yml`:**

```yaml
MySkriptSkill:
  Skills:
  - skfunction{name=my_custom_logic;message="Hello from MythicMobs"} @target
```

**Skript file:**

```applescript
function my_custom_logic(data: skilldata, target: entity, message: text):
    broadcast "%{_message}%"
    if {_target} is set:
        ignite {_target} for 5 seconds
```

See **[Custom Mechanics](Custom-Mechanics)** for supported argument types,
target behavior, placeholders, and error handling.

## Documentation

Use the sidebar to browse the complete syntax reference. Start with
**[Classes & Types](Classes)**, then continue to **[Effects](Effects)** and
**[Expressions](Expressions)**.
