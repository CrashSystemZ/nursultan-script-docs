# Baritone

`baritone` is `client.baritone()` — the built-in Baritone, the same pathfinder the `#` chat commands run (API 14). Positions are [`Vec`](../game/math.md) floored to the block.

```kotlin
val home = baritone.goals().near(Vec(0.0, 64.0, 0.0), 2)

onEnable { baritone.mine(32, "minecraft:diamond_ore", "minecraft:deepslate_diamond_ore") }

on<ClientTickEvent> {
    if (!inGame || baritone.active()) return@on
    if (home.contains(player.position())) {
        chat.print("Home with diamonds")
        enabled = false
    } else {
        baritone.pathTo(home)
    }
}

on<BaritonePathEvent> {
    if (it.type() == BaritonePathEvent.Type.CALC_FAILED && baritone.active(BaritoneProcess.PATH)) {
        chat.print("No path home")
        enabled = false
    }
}

onDisable { baritone.cancel() }
```

## Pathing

| Method | Type | Description |
|---|---|---|
| `baritone.pathTo(goal)` | `void` | sets the goal and starts pathing, like `#goto` |
| `baritone.pathTo(position)` | `void` | same, the goal is that exact block |
| `baritone.goal(goal)` | `void` | sets the goal without moving, like `#goal`; `PATH` stays active |
| `baritone.goal(position)` | `void` | same, the goal is that exact block |
| `baritone.clearGoal()` | `void` | drops the goal and ends `PATH` |
| `baritone.path()` | `void` | starts pathing to the goal set before, like `#path` |
| `baritone.cancel()` | `boolean` | stops every process; false mid-jump, it stops right after |
| `baritone.goal()` | `Goal?` | goal Baritone heads to, updated on its next tick |
| `baritone.pathing()` | `boolean` | true while walking a path, false while paused |
| `baritone.calculating()` | `boolean` | true while a path is being calculated |
| `baritone.etaTicks()` | `Double?` | estimated ticks left to the goal |
| `baritone.currentPath()` | `BaritonePath?` | path being walked, null without one |

Everything except goals, `resume()` and reading settings runs on the client thread only (throws `ScriptThreadException` elsewhere); `PacketSendEvent` handlers can run inside Baritone's own tick, a call from there can crash it.
Outside a world the reads return null or false, `cancel()` returns true and everything that starts something throws `ScriptStateException`.

### BaritonePath

| Method | Type | Description |
|---|---|---|
| `positions()` | `List<Vec>` | blocks of the path in walking order |
| `index()` | `int` | index of the node you are on |

## Goals

| Method | Type | Description |
|---|---|---|
| `baritone.goals()` | `Goals` | goal factory, usable outside a world |
| `goals.block(position)` | `Goal` | feet on this block |
| `goals.near(position, range)` | `Goal` | within `range` blocks of the position |
| `goals.xz(x, z)` | `Goal` | anywhere in this column |
| `goals.y(y)` | `Goal` | anywhere at this height |
| `goals.getToBlock(position)` | `Goal` | next to the block, close enough to use it |
| `goals.twoBlocks(position)` | `Goal` | feet or head at the position |
| `goals.runAway(distance, from)` | `Goal` | at least `distance` blocks from `from` horizontally |
| `goals.runAway(distance, from, y)` | `Goal` | same, at height `y` |
| `goals.axis()` | `Goal` | nearest axis or diagonal at the `axisHeight` setting |
| `goals.any(goals...)` | `Goal` | any of the goals, whichever is closest (throws `ScriptException` when empty) |
| `goals.inverted(goal)` | `Goal` | never reached, walks away from the goal |

### Goal

| Method | Type | Description |
|---|---|---|
| `goal.contains(position)` | `boolean` | true when standing there reaches the goal |
| `goal.heuristic(position)` | `double` | Baritone's cost estimate from the position |
| `goal.position()` | `Vec?` | block it is centred on, null for goals without one |
| `goal.equals(other)` | `boolean` | true for the same kind with the same numbers |
| `goal.toString()` | `String` | the text Baritone prints |

Only goals from `baritone.goals()` are accepted, an own implementation of `Goal` throws `ScriptException`.

## Processes

| Method | Type | Description |
|---|---|---|
| `baritone.mine(blocks...)` | `void` | mines these block ids without end, like `#mine` |
| `baritone.mine(quantity, blocks...)` | `void` | same until `quantity` drops are in the inventory, 0 is endless |
| `baritone.follow(entity)` | `void` | follows this entity |
| `baritone.follow(entityId)` | `void` | follows the entity with this id |
| `baritone.follow(playerName)` | `void` | follows the player with this name, case ignored |
| `baritone.follow(filter)` | `void` | follows every entity the `Predicate<Entity>` accepts |
| `baritone.pickup(itemIds...)` | `void` | picks up these dropped items, all without arguments |
| `baritone.farm()` | `void` | harvests and replants crops, no range limit |
| `baritone.farm(range)` | `void` | same within `range` blocks of you, 0 is unlimited |
| `baritone.farm(range, center)` | `void` | same around `center` |
| `baritone.explore()` | `void` | explores outward from your column |
| `baritone.explore(x, z)` | `void` | explores outward from this column |
| `baritone.getToBlock(block)` | `void` | goes to the nearest block with this id |
| `baritone.build(file)` | `boolean` | builds a file from `schematics` at your feet; false when unreadable |
| `baritone.build(file, origin)` | `boolean` | same at `origin` |
| `baritone.clearArea(first, second)` | `void` | mines out the box between two corners |
| `baritone.elytra(goal)` | `boolean` | flies to a `block` or `xz` goal; false when unsupported |
| `baritone.elytra(position)` | `boolean` | same, the goal is that block |
| `baritone.active()` | `boolean` | true while any process runs |
| `baritone.active(process)` | `boolean` | true while that process runs, right from its start |
| `baritone.process()` | `String?` | what drove Baritone on its last tick |

Starting a process ends the one running. Block ids take state properties: `minecraft:oak_log[axis=y]`; an unknown block or item throws `ScriptException`.
The follow filter runs for every loaded entity several times a tick and cannot call `baritone`; an error in it, disabling or unloading the script stops the following.

### BaritoneProcess

| Constant | Description |
|---|---|
| `PATH` | `pathTo`, `path` and `goal` |
| `MINE` | `mine` |
| `FOLLOW` | `follow` and `pickup`, active while something matches |
| `FARM` | `farm` |
| `EXPLORE` | `explore` |
| `GET_TO_BLOCK` | `getToBlock` |
| `BUILD` | `build` and `clearArea` |
| `ELYTRA` | `elytra` |

## Pausing

| Method | Type | Description |
|---|---|---|
| `baritone.pause()` | `void` | holds Baritone until `resume()`, like `#pause` |
| `baritone.resume()` | `void` | lifts this script's pause |
| `baritone.paused()` | `boolean` | true once a script's pause took hold, never mid-jump |

Every script holds its own pause and Baritone moves again once none is held; `cancel()` leaves pauses in place, disabling or unloading the script lifts its own.

## Baritone settings

| Method | Type | Description |
|---|---|---|
| `baritone.settings()` | `BaritoneSettings` | settings of the built-in Baritone |
| `settings.names()` | `List<String>` | every setting name, sorted |
| `settings.get(name)` | `String` | value as the text `#set` shows |
| `settings.getBoolean(name)` | `boolean` | boolean value |
| `settings.getInt(name)` | `int` | whole number, or a colour as ARGB |
| `settings.getLong(name)` | `long` | whole number |
| `settings.getDouble(name)` | `double` | any number |
| `settings.getList(name)` | `List<String>` | list elements, blocks and items as ids |
| `settings.set(name, value)` | `void` | takes `String`, `boolean`, `int`, `long`, `double` or `List<String>` |
| `settings.reset(name)` | `void` | restores the default |
| `settings.save()` | `void` | writes changed settings to `baritone/settings.txt` |

Names are the ones `#set` takes, in any case; an unknown name, a wrong type or an unreadable value throws `ScriptException`.
Changes last until the game closes unless saved; the next `#set` in chat saves them all too.

## Commands

| Method | Type | Description |
|---|---|---|
| `baritone.command(line)` | `boolean` | runs a Baritone command with or without the prefix; false when unknown |

Command errors show in chat, as for typed commands.
