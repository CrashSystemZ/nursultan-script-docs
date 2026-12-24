# Baritone

`baritone` — это `client.baritone()`, встроенный Baritone, тот же поиск пути, что стоит за `#`-командами в чате (API 14). Позиции — [`Vec`](../game/math.md), округлённые вниз до блока.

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

## Путь

| Метод | Тип | Описание |
|---|---|---|
| `baritone.pathTo(goal)` | `void` | ставит цель и начинает идти, как `#goto` |
| `baritone.pathTo(position)` | `void` | то же, цель — ровно этот блок |
| `baritone.goal(goal)` | `void` | ставит цель без движения, как `#goal`; `PATH` остаётся активным |
| `baritone.goal(position)` | `void` | то же, цель — ровно этот блок |
| `baritone.clearGoal()` | `void` | убирает цель и завершает `PATH` |
| `baritone.path()` | `void` | идёт к поставленной ранее цели, как `#path` |
| `baritone.cancel()` | `boolean` | останавливает все процессы; false посреди прыжка, остановится сразу после |
| `baritone.goal()` | `Goal?` | цель, к которой идёт Baritone, обновляется на его следующем тике |
| `baritone.pathing()` | `boolean` | true, пока идёт по пути, false на паузе |
| `baritone.calculating()` | `boolean` | true, пока путь считается |
| `baritone.etaTicks()` | `Double?` | примерно сколько тиков осталось до цели |
| `baritone.currentPath()` | `BaritonePath?` | текущий путь, null без него |

Всё, кроме целей, `resume()` и чтения настроек, работает только в клиентском потоке (иначе бросает `ScriptThreadException`); обработчик `PacketSendEvent` может выполняться внутри тика самого Baritone, вызов оттуда способен его уронить.
Вне мира чтение возвращает null или false, `cancel()` возвращает true, а всё, что что-то запускает, бросает `ScriptStateException`.

### BaritonePath

| Метод | Тип | Описание |
|---|---|---|
| `positions()` | `List<Vec>` | блоки пути по порядку ходьбы |
| `index()` | `int` | индекс узла, на котором ты сейчас |

## Цели

| Метод | Тип | Описание |
|---|---|---|
| `baritone.goals()` | `Goals` | фабрика целей, работает и вне мира |
| `goals.block(position)` | `Goal` | ноги на этом блоке |
| `goals.near(position, range)` | `Goal` | не дальше `range` блоков от позиции |
| `goals.xz(x, z)` | `Goal` | где угодно в этой колонке |
| `goals.y(y)` | `Goal` | где угодно на этой высоте |
| `goals.getToBlock(position)` | `Goal` | рядом с блоком, чтобы дотянуться до него |
| `goals.twoBlocks(position)` | `Goal` | ноги или голова в позиции |
| `goals.runAway(distance, from)` | `Goal` | не ближе `distance` блоков от `from` по горизонтали |
| `goals.runAway(distance, from, y)` | `Goal` | то же, на высоте `y` |
| `goals.axis()` | `Goal` | ближайшая ось или диагональ на высоте из `axisHeight` |
| `goals.any(goals...)` | `Goal` | любая из целей, какая ближе (бросает `ScriptException`, если пусто) |
| `goals.inverted(goal)` | `Goal` | недостижима, уводит прочь от цели |

### Goal

| Метод | Тип | Описание |
|---|---|---|
| `goal.contains(position)` | `boolean` | true, если стоя там ты достиг цели |
| `goal.heuristic(position)` | `double` | оценка стоимости пути от позиции |
| `goal.position()` | `Vec?` | блок в центре цели, null у целей без него |
| `goal.equals(other)` | `boolean` | true у цели того же вида с теми же числами |
| `goal.toString()` | `String` | текст, который печатает Baritone |

Принимаются только цели из `baritone.goals()`, своя реализация `Goal` бросает `ScriptException`.

## Процессы

| Метод | Тип | Описание |
|---|---|---|
| `baritone.mine(blocks...)` | `void` | копает эти id блоков без конца, как `#mine` |
| `baritone.mine(quantity, blocks...)` | `void` | то же, пока в инвентаре не будет `quantity` дропа, 0 — без конца |
| `baritone.follow(entity)` | `void` | идёт за этой сущностью |
| `baritone.follow(entityId)` | `void` | идёт за сущностью с этим id |
| `baritone.follow(playerName)` | `void` | идёт за игроком с этим ником, регистр не важен |
| `baritone.follow(filter)` | `void` | идёт за всеми, кого пропускает `Predicate<Entity>` |
| `baritone.pickup(itemIds...)` | `void` | подбирает эти предметы, без аргументов — все |
| `baritone.farm()` | `void` | собирает и пересаживает урожай без ограничения радиуса |
| `baritone.farm(range)` | `void` | то же в `range` блоках от тебя, 0 — без ограничения |
| `baritone.farm(range, center)` | `void` | то же вокруг `center` |
| `baritone.explore()` | `void` | исследует мир от твоей колонки |
| `baritone.explore(x, z)` | `void` | исследует мир от этой колонки |
| `baritone.getToBlock(block)` | `void` | идёт к ближайшему блоку с этим id |
| `baritone.build(file)` | `boolean` | строит файл из `schematics` у твоих ног; false, если не прочитать |
| `baritone.build(file, origin)` | `boolean` | то же от `origin` |
| `baritone.clearArea(first, second)` | `void` | выкапывает коробку между двумя углами |
| `baritone.elytra(goal)` | `boolean` | летит к цели `block` или `xz`; false, если не поддерживается |
| `baritone.elytra(position)` | `boolean` | то же, цель — этот блок |
| `baritone.active()` | `boolean` | true, пока работает любой процесс |
| `baritone.active(process)` | `boolean` | true, пока работает этот процесс, сразу с запуска |
| `baritone.process()` | `String?` | что управляло Baritone на прошлом тике |

Запуск процесса завершает текущий. Id блока принимает свойства состояния: `minecraft:oak_log[axis=y]`; неизвестный блок или предмет бросает `ScriptException`.
Фильтр `follow` вызывается для каждой загруженной сущности несколько раз за тик и не может обращаться к `baritone`; ошибка в нём, выключение или выгрузка скрипта прекращают следование.

### BaritoneProcess

| Константа | Описание |
|---|---|
| `PATH` | `pathTo`, `path` и `goal` |
| `MINE` | `mine` |
| `FOLLOW` | `follow` и `pickup`, активен, пока есть подходящие сущности |
| `FARM` | `farm` |
| `EXPLORE` | `explore` |
| `GET_TO_BLOCK` | `getToBlock` |
| `BUILD` | `build` и `clearArea` |
| `ELYTRA` | `elytra` |

## Пауза

| Метод | Тип | Описание |
|---|---|---|
| `baritone.pause()` | `void` | держит Baritone до `resume()`, как `#pause` |
| `baritone.resume()` | `void` | снимает паузу этого скрипта |
| `baritone.paused()` | `boolean` | true, когда пауза скрипта вступила в силу, не посреди прыжка |

У каждого скрипта своя пауза, Baritone идёт дальше, когда их не осталось; `cancel()` паузы не трогает, выключение или выгрузка скрипта снимает его собственную.

## Настройки Baritone

| Метод | Тип | Описание |
|---|---|---|
| `baritone.settings()` | `BaritoneSettings` | настройки встроенного Baritone |
| `settings.names()` | `List<String>` | имена всех настроек по алфавиту |
| `settings.get(name)` | `String` | значение текстом, как показывает `#set` |
| `settings.getBoolean(name)` | `boolean` | логическое значение |
| `settings.getInt(name)` | `int` | целое число или цвет в ARGB |
| `settings.getLong(name)` | `long` | целое число |
| `settings.getDouble(name)` | `double` | любое число |
| `settings.getList(name)` | `List<String>` | элементы списка, блоки и предметы — id |
| `settings.set(name, value)` | `void` | принимает `String`, `boolean`, `int`, `long`, `double` или `List<String>` |
| `settings.reset(name)` | `void` | возвращает значение по умолчанию |
| `settings.save()` | `void` | пишет изменённые настройки в `baritone/settings.txt` |

Имена те же, что у `#set`, в любом регистре; неизвестное имя, чужой тип или нечитаемое значение бросают `ScriptException`.
Изменения живут до закрытия игры, если их не сохранить; следующий `#set` в чате тоже сохранит их все.

## Команды

| Метод | Тип | Описание |
|---|---|---|
| `baritone.command(line)` | `boolean` | выполняет команду Baritone с префиксом или без; false, если её нет |

Ошибки команд видны в чате, как у набранных вручную.
