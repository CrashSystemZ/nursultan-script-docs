# Версии API

`ApiVersion.CURRENT` равен 18. `requireApi(n)` не даёт скрипту загрузиться на клиенте постарше указанного, но от ошибки компиляции он не спасает: имя, которого в старом SDK нет, не скомпилируется вообще.

```kotlin
requireApi(2)

name("Mesh demo")

// gpu появился в API 2; на клиенте v1 этот файл не загрузится
val format = gpu.format(VertexAttribute.floats("pos", 3), VertexAttribute.color("color"))
val mesh = gpu.indexedMesh(format)
```

## Требование версии

| Метод | Тип | Описание |
|---|---|---|
| `ApiVersion.CURRENT` | `int` | версия скриптового API этого клиента, сейчас 18 |
| `ApiVersion.require(minimum)` | `void` | статический (бросает `ScriptApiException`, когда `CURRENT` < `minimum`) |
| `requireApi(minimum)` | `Unit` | форма `ApiVersion.require` из DSL (бросает `ScriptApiException`, когда `CURRENT` < `minimum`) |

У `ApiVersion` приватный конструктор: экземпляра нет, только два статических члена, а к каждой ошибке `Unresolved reference` клиент дописывает `this client provides v18`.
Записи пакетов следуют за версией Minecraft, а не за этим номером — см. [Пакеты](../actions/packets.md).

## Что добавила каждая версия

### API 3

| Добавлено в 3 | Где описано |
|---|---|
| `combat.explosionExposure(target, source)` | [Взаимодействие](../actions/interaction.md) |
| `combat.explosionDamage(target, source, power)` | [Взаимодействие](../actions/interaction.md) |
| `combat.explosionDamageTaken(target, source, power)` | [Взаимодействие](../actions/interaction.md) |
| `combat.damageAfterArmor(target, damage)` | [Взаимодействие](../actions/interaction.md) |
| `living.visibleEffects()` | [Сущности и фильтры](../game/entities.md) |
| `block.collisionBoxes()` | [Мир и блоки](../game/world.md) |
| `block.outlineBoxes()` | [Мир и блоки](../game/world.md) |
| `world.blockCollisionsIn(box)` | [Мир и блоки](../game/world.md) |
| `world.isBlockSpaceFree(box)` | [Мир и блоки](../game/world.md) |
| `RenderItemEvent.translate(x, y, z)` | [Список событий](../events/reference.md) |
| `RenderItemEvent.rotate(degrees, axisX, axisY, axisZ)` | [Список событий](../events/reference.md) |
| `RenderItemEvent.rotateX(degrees)` | [Список событий](../events/reference.md) |
| `RenderItemEvent.rotateY(degrees)` | [Список событий](../events/reference.md) |
| `RenderItemEvent.rotateZ(degrees)` | [Список событий](../events/reference.md) |
| `RenderItemEvent.scale(x, y, z)` | [Список событий](../events/reference.md) |
| `RenderItemEvent.Matrix` | [Список событий](../events/reference.md) |

### API 4

| Добавлено в 4 | Где описано |
|---|---|
| `client.party()` | [Как устроен скрипт](../start/lifecycle.md) |
| `party` | [Сообщения в группе](party.md) |
| `Party` | [Сообщения в группе](party.md) |
| `PartyChannel` | [Сообщения в группе](party.md) |
| `PartyMember` | [Сообщения в группе](party.md) |
| `PartyMessage` | [Сообщения в группе](party.md) |
| `PartyShapedMessage` | [Сообщения в группе](party.md) |
| `PartyMessageKind` | [Сообщения в группе](party.md) |
| `PartyFields` | [Сообщения в группе](party.md) |
| `PartyShape` | [Сообщения в группе](party.md) |
| `PartyShapeBuilder` | [Сообщения в группе](party.md) |
| `PartyField` | [Сообщения в группе](party.md) |
| `PartyFieldType` | [Сообщения в группе](party.md) |
| `PartyWire` | [Сообщения в группе](party.md) |
| `PartyStruct` | [Сообщения в группе](party.md) |
| `PartyShapedWriter` | [Сообщения в группе](party.md) |
| `PartyPayloadWriter` | [Сообщения в группе](party.md) |
| `PartyPayloadReader` | [Сообщения в группе](party.md) |
| `PartyTarget` | [Сообщения в группе](party.md) |
| `PartyTargetKind` | [Сообщения в группе](party.md) |
| `SenderRule` | [Сообщения в группе](party.md) |
| `PartySendResult` | [Сообщения в группе](party.md) |
| 43 хелпера группы в `nursultan.dsl` — `shape`, объявления полей, `send`, `publish`, типизированное чтение полей | [Сообщения в группе](party.md) |
| `nursultan.party.*` в импортах по умолчанию | [Сообщения в группе](party.md) |
| `entity.isItem()` | [Сущности и фильтры](../game/entities.md) |
| `entity.asItemEntity()` | [Сущности и фильтры](../game/entities.md) |
| `ItemEntity` | [Сущности и фильтры](../game/entities.md) |

### API 5

| Добавлено в 5 | Где описано |
|---|---|
| `party.code()` | [Сообщения в группе](party.md) |
| `PartyMember.color()` | [Сообщения в группе](party.md) |
| `PartyMember.position()` | [Сообщения в группе](party.md) |
| `PartyMember.positionAge()` | [Сообщения в группе](party.md) |
| `player.serverSprinting()` | [Свой игрок](../game/player.md) |
| `player.velocity(value)` | [Свой игрок](../game/player.md) |
| `render.pushScissor(x, y, width, height)` | [Рендер 2D](../ui/render-2d.md) |
| `render.popScissor()` | [Рендер 2D](../ui/render-2d.md) |

### API 6

| Добавлено в 6 | Где описано |
|---|---|
| `rotations.quantized(rotation)` | [Повороты](../actions/rotations.md) |
| `BackRotation` | [Повороты](../actions/rotations.md) |
| `BackRotation.step(from, to, tick)` | [Повороты](../actions/rotations.md) |
| `BackRotation.maxTicks()` | [Повороты](../actions/rotations.md) |
| `BackRotations` | [Повороты](../actions/rotations.md) |
| `BackRotations.SNAP` | [Повороты](../actions/rotations.md) |
| `BackRotations.INSTANT` | [Повороты](../actions/rotations.md) |
| `backRotation(maxTicks) { }` | [Повороты](../actions/rotations.md) |
| `rotations.locked()` | [Повороты](../actions/rotations.md) |
| `slots.hold(hotbarSlot)` | [Слоты и броня](../actions/slots.md) |
| `slots.selected()` | [Слоты и броня](../actions/slots.md) |
| `HeldSlot.holding()` | [Слоты и броня](../actions/slots.md) |
| `interaction.useBlock(x, y, z, side, hand, hit)` | [Взаимодействие](../actions/interaction.md) |
| `interaction.placeBlock(x, y, z, side, hand, hit)` | [Взаимодействие](../actions/interaction.md) |
| `combat.explosionExposure(target, source, cover)` | [Взаимодействие](../actions/interaction.md) |
| `combat.explosionDamage(target, source, power, cover)` | [Взаимодействие](../actions/interaction.md) |
| `entity.serverPosition()` | [Сущности и фильтры](../game/entities.md) |
| `entity.interpolating()` | [Сущности и фильтры](../game/entities.md) |
| `world.canPlace(itemId, x, y, z)` | [Мир и блоки](../game/world.md) |
| `world.respawnAnchorWorks(x, y, z)` | [Мир и блоки](../game/world.md) |

### API 7

| Добавлено в 7 | Где описано |
|---|---|
| `entity.yaw(value)` | [Сущности и фильтры](../game/entities.md) |
| `entity.pitch(value)` | [Сущности и фильтры](../game/entities.md) |
| `entity.velocity(value)` | [Сущности и фильтры](../game/entities.md) |
| `entity.fallDistanceBlocks(value)` | [Сущности и фильтры](../game/entities.md) |
| `entity.noClip()` | [Сущности и фильтры](../game/entities.md) |
| `entity.noClip(value)` | [Сущности и фильтры](../game/entities.md) |
| `render.blend()` | [Рендер 2D](../ui/render-2d.md) |
| `render.blend(mode)` | [Рендер 2D](../ui/render-2d.md) |
| `BlendMode.INVERT` | [Своя геометрия](../ui/gpu.md) |
| `RotationOptions.lock()` | [Повороты](../actions/rotations.md) |
| `RotationOptions.lock(value)` | [Повороты](../actions/rotations.md) |
| `RotationOptions(priority, clientSide, strongCorrection, normalizeMouseMovement, backRotation, lock)` | [Повороты](../actions/rotations.md) |
| `interaction.pendingAck()` | [Взаимодействие](../actions/interaction.md) |
| `world.blockPending(x, y, z)` | [Мир и блоки](../game/world.md) |

### API 8

| Добавлено в 8 | Где описано |
|---|---|
| `client.theme()` | [Как устроен скрипт](../start/lifecycle.md) |
| `client.language()` | [Как устроен скрипт](../start/lifecycle.md) |
| `language` | [Как устроен скрипт](../start/lifecycle.md) |
| `theme` | [Рендер 2D](../ui/render-2d.md) |
| `Theme` | [Рендер 2D](../ui/render-2d.md) |

### API 9

| Добавлено в 9 | Где описано |
|---|---|
| `client.sound()` | [Папка assets](assets.md) |
| `sound` | [Папка assets](assets.md) |
| `Sound` | [Папка assets](assets.md) |
| `SoundHandle` | [Папка assets](assets.md) |
| `sound.play(path)` | [Папка assets](assets.md) |
| `sound.play(path, volume, pitch)` | [Папка assets](assets.md) |
| `sound.loop(path)` | [Папка assets](assets.md) |
| `sound.loop(path, volume, pitch)` | [Папка assets](assets.md) |
| `sound.stopAll()` | [Папка assets](assets.md) |

### API 10

| Добавлено в 10 | Где описано |
|---|---|
| `world.hideEntity(entity)` | [Мир и блоки](../game/world.md) |
| `world.showEntity(entity)` | [Мир и блоки](../game/world.md) |
| `world.entityHidden(entity)` | [Мир и блоки](../game/world.md) |
| `world.captureModel(entity)` | [Мир и блоки](../game/world.md) |
| `EntityModel` | [Мир и блоки](../game/world.md) |
| `ModelCuboid` | [Мир и блоки](../game/world.md) |

### API 11

API 11 следует за Minecraft 26.4: членов, у которых пропал ванильный аналог, больше нет, остальные ведут себя как в 26.4.

| Добавлено в 11 | Где описано |
|---|---|
| `world.overworldClockTicks()` | [Мир и блоки](../game/world.md) |
| `world.defaultClockTicks()` | [Мир и блоки](../game/world.md) |
| `living.swingHand()` | [Сущности и фильтры](../game/entities.md) |
| `living.swingAnimation()` | [Сущности и фильтры](../game/entities.md) |
| `living.swingDurationTicks()` | [Сущности и фильтры](../game/entities.md) |
| `shader.uniform(block)` | [Шейдеры](../ui/shaders.md) |
| `shader.sampler(name)` | [Шейдеры](../ui/shaders.md) |
| `shader.set(block, writer)` | [Шейдеры](../ui/shaders.md) |
| `UniformWriter` | [Шейдеры](../ui/shaders.md) |
| `gpu.instanceFormat(attributes...)` | [Своя геометрия](../ui/gpu.md) |
| `VertexAttribute.name()` | [Своя геометрия](../ui/gpu.md) |
| `@file:AllowHttp(urls)` | [HTTP-запросы](http.md) |
| `client.http()` | [HTTP-запросы](http.md) |
| `client.json()` | [HTTP-запросы](http.md) |
| `http` | [HTTP-запросы](http.md) |
| `json` | [HTTP-запросы](http.md) |
| `json { }` | [HTTP-запросы](http.md) |
| `Http` | [HTTP-запросы](http.md) |
| `HttpRequest` | [HTTP-запросы](http.md) |
| `HttpResponse` | [HTTP-запросы](http.md) |
| `Json` | [HTTP-запросы](http.md) |
| `JsonValue` | [HTTP-запросы](http.md) |
| `JsonObject` | [HTTP-запросы](http.md) |
| `JsonArray` | [HTTP-запросы](http.md) |

| Убрано или изменено в 11 | Где описано |
|---|---|
| `world.dayTimeTicks()` убран, бери `world.overworldClockTicks()` | [Мир и блоки](../game/world.md) |
| `block.blocksMovement()` убран, ванила вместо него проверяет теги блоков: `block.hasTag(tagId)` | [Мир и блоки](../game/world.md) |
| `block.pistonBehavior()` отдаёт имена из 26.4 | [Мир и блоки](../game/world.md) |
| `interaction.swing(hand)` заменён на `interaction.swing()` | [Взаимодействие](../actions/interaction.md) |
| `interaction.attack(target)` машет как ванильная атака и отправляет пакет удара | [Взаимодействие](../actions/interaction.md) |
| `inventory.dropHeld(wholeStack)` идёт ванильным путём клавиши выброса | [Инвентарь и предметы](../game/inventory.md) |
| `living.swingTicks()` считает с 0 от начала взмаха | [Сущности и фильтры](../game/entities.md) |
| `living.dead()` также true, когда сущность умерла | [Сущности и фильтры](../game/entities.md) |
| `entity.teamColor()` отдаёт `Integer?`, null вместо -1 | [Сущности и фильтры](../game/entities.md) |
| `team.color()` отдаёт null вместо `reset` у команды без цвета | [Сервер, табло, таблист](../game/server.md) |
| `team.colorRgb()` отдаёт `Integer?`, null вместо -1 | [Сервер, табло, таблист](../game/server.md) |
| `CharEvent.mods()` убран | [Список событий](../events/reference.md) |
| `SwingSpeedEvent` приходит один раз в начале взмаха | [Список событий](../events/reference.md) |
| `KeyMods.SHIFT`, `CONTROL`, `ALT`, `SUPER` — маски 26.4: 3, 192, 768, 3072 | [Клавиши и бинды](../actions/keys.md) |
| `KeyEvent.mods()`, `bind.mods()`, `hotkey.mods()` несут маски модификаторов 26.4 | [Клавиши и бинды](../actions/keys.md) |
| `keys.mouseDown(button)` принимает кнопки 26.4 1..8: 1 левая, 2 средняя, 3 правая | [Клавиши и бинды](../actions/keys.md) |
| `Key.F25` убрана, в 26.4 нет F25 | [Клавиши и бинды](../actions/keys.md) |
| GLSL шейдеров — диалект 26.4: `layout(location)` на каждом in/out, std140-блоки, `gl_VertexIndex`; старые исходники не компилируются | [Шейдеры](../ui/shaders.md) |
| `shader.set(uniform, float)`, `set(uniform, x, y)`, `set(uniform, x, y, z)`, `set(uniform, x, y, z, w)`, `set(uniform, int)`, `set(uniform, boolean)`, `setArray`, `setMat4` убраны, бери блок и `shader.set(block, writer)` | [Шейдеры](../ui/shaders.md) |
| `shader.set(sampler, texture)` и `set(sampler, texture, filter, wrap)` требуют `shader.sampler(name)` и привязывают на любом пути отрисовки | [Шейдеры](../ui/shaders.md) |
| `shader.ready()` становится true через несколько кадров после первой отрисовки, сборка идёт не на рендер-потоке | [Шейдеры](../ui/shaders.md) |
| `shader.error()` несёт сообщение SPIR-V-компилятора или проверки пайплайна | [Шейдеры](../ui/shaders.md) |
| униформы встроенной вершинной стадии — блок `ScriptQuad`, её выходы стоят на location 0..3 | [Шейдеры](../ui/shaders.md) |
| `VertexAttribute(count, type, normalized, instanced)` заменён на `VertexAttribute(name, count, type)`; `normalized()`, `instanced()`, `perInstance()` убраны, бери `gpu.instanceFormat` | [Своя геометрия](../ui/gpu.md) |
| `VertexAttribute.floats(count)`, `ints(count)`, `color()` первым аргументом принимают имя входа шейдера | [Своя геометрия](../ui/gpu.md) |
| `renderType.draw()` записывает в идущее событие рендера и отдаёт `boolean`; `drawInstanced()` убран, `draw()` у `instancedRenderType` рисует инстансы | [Своя геометрия](../ui/gpu.md) |
| `gpu.instancedRenderType(pipeline, mesh, verticesPerInstance)` требует меш с `instanceFormat` и `verticesPerInstance` от 1 | [Своя геометрия](../ui/gpu.md) |
| `DrawMode.LINES` и `LINE_STRIP` — это `DEBUG_LINES` и `DEBUG_LINE_STRIP` из 26.4; `POINTS` требует `gl_PointSize` | [Своя геометрия](../ui/gpu.md) |
| `DepthMode.TEST` и `TEST_AND_WRITE` проверяют глубину reversed-Z, больше или равно | [Своя геометрия](../ui/gpu.md) |
| мешу больше не нужен рендер-поток для первой записи | [Своя геометрия](../ui/gpu.md) |
| ограничены uniform-блоки на шейдер, сэмплеры на шейдер и байты в uniform-блоке | [Песочница и лимиты](../extras/limits.md) |
| `texture.glId()` убран, в 26.4 на Vulkan нет GL id; `ready()` равен true после заливки | [Рендер 2D](../ui/render-2d.md#текстуры) |
| `user.avatarTextureId()` убран; `user.avatar()` равен null, когда аватара нет | [Твой аккаунт](user.md) |
| `Render3DEvent.projectionMatrix()` в reversed-Z: ближняя глубина 1, дальняя 0 | [Список событий](../events/reference.md) |

### API 12

В API 12 убраны `BackRotations.HUMANIZED`, `BackRotation.SMOOTH` и `RotationOptions.smoothBackRotation`; у конструкторов `RotationOptions` этого аргумента больше нет.

| Добавлено в 12 | Где описано |
|---|---|
| `ScreenOpenEvent` | [Список событий](../events/reference.md) |
| `ScreenOpenEvent.dialog()` | [Список событий](../events/reference.md) |
| `ScreenRenderEvent` | [Список событий](../events/reference.md) |
| `screen.dialog()` | [Сервер, табло, таблист](../game/server.md) |
| `screen.widgets()` | [Сервер, табло, таблист](../game/server.md) |
| `screen.left()` | [Сервер, табло, таблист](../game/server.md) |
| `screen.top()` | [Сервер, табло, таблист](../game/server.md) |
| `screen.panelWidth()` | [Сервер, табло, таблист](../game/server.md) |
| `screen.panelHeight()` | [Сервер, табло, таблист](../game/server.md) |
| `Widget` | [Сервер, табло, таблист](../game/server.md) |
| `WidgetKind` | [Сервер, табло, таблист](../game/server.md) |
| `container.revision()` | [Контейнеры](../game/containers.md) |
| `BackRotations.NEURAL` | [Повороты](../actions/rotations.md) |

### API 13

API 13 возвращает классы пакетов к виду Minecraft 26.3.

| Добавлено в 13 | Где описано |
|---|---|
| `S2CBundlePacket.subPackets()`, бандл теперь приходит событием | [Пакеты экранов и чата](../actions/packets/s2c-screens.md) |
| `S2CKeyPacket.publicKey()`, `S2CKeyPacket.challenge()`, пакет теперь приходит событием | [Пакеты соединения](../actions/packets/s2c-connection.md) |
| `C2SKeyPacket.keybytes()`, `C2SKeyPacket.encryptedChallenge()`, пакет теперь приходит событием | [Пакеты, которые можно отправить](../actions/packets/c2s.md) |
| `S2CExplosionPacket.playerKnockbackX()`, `playerKnockbackY()`, `playerKnockbackZ()`, `playSound()` | [Пакеты мира](../actions/packets/s2c-world.md) |
| `CommonPlayerSpawnInfo.seed()`, `CommonPlayerSpawnInfo.isDebug()` | [Пакеты мира](../actions/packets/s2c-world.md) |
| `C2SCustomClickActionPacket` теперь можно отправить | [Пакеты, которые можно отправить](../actions/packets/c2s.md) |

| Убрано или изменено в 13 | Где описано |
|---|---|
| убраны `S2CAddEntityMotionPacket`, `S2CApplyOptionsPacket`, `C2SOptionsAppliedPacket`, `S2CBundleDelimiterPacket` | [Пакеты](../actions/packets.md) |
| убраны `S2CKeyPacket.salt()` и `serverKey()` | [Пакеты соединения](../actions/packets/s2c-connection.md) |
| убраны `C2SKeyPacket.clientKey()` и `signature()` | [Пакеты, которые можно отправить](../actions/packets/c2s.md) |
| убраны `S2CLoginFinishedPacket.options()`, `S2CStatusResponsePacket.contact()` | [Пакеты соединения](../actions/packets/s2c-connection.md) |
| убран `S2CServerTransferPacket.properties()` | [Пакеты экранов и чата](../actions/packets/s2c-screens.md) |
| убран `S2CEntityPositionSyncPacket.headYaw()` | [Пакеты сущностей](../actions/packets/s2c-entities.md) |
| убраны `PositionPath.Stepped.startImmediately()`, `VecDelta.Stepped.startImmediately()` | [Пакеты сущностей](../actions/packets/s2c-entities.md) |
| убран `S2CCommandTreePacket.Node.suggestionProperties()`; `argumentProperties()` теперь JSON-объект | [Пакеты экранов и чата](../actions/packets/s2c-screens.md) |
| частица и звук `S2CExplosionPacket` не бывают null | [Пакеты мира](../actions/packets/s2c-world.md) |
| убран `PlayerAction.CANCEL_USE_ITEM` | [Перечисления пакетов](../actions/packets/enums.md) |

### API 14

| Добавлено в 14 | Где описано |
|---|---|
| `client.baritone()` | [Baritone](../actions/baritone.md) |
| `Baritone`, `BaritonePath`, `BaritoneProcess`, `BaritoneSettings` | [Baritone](../actions/baritone.md) |
| `Goal`, `Goals` | [Baritone](../actions/baritone.md) |
| `BaritonePathEvent` | [Список событий](../events/reference.md) |
| `container.carried()` | [Контейнеры](../game/containers.md) |

### API 15

| Добавлено в 15 | Где описано |
|---|---|
| `CrystalAuraRotationEvent` | [Список событий](../events/reference.md) |

### API 16

| Добавлено в 16 | Где описано |
|---|---|
| `RenderHotbarEvent` | [Список событий](../events/reference.md) |

### API 17

| Добавлено в 17 | Где описано |
|---|---|
| `sound.play` и `sound.loop` декодируют `.mp3` | [Папка assets](assets.md) |

### API 18

| Добавлено в 18 | Где описано |
|---|---|
| `player.voiceState()` | [Сущности и фильтры](../game/entities.md) |
| `VoiceState` | [Сущности и фильтры](../game/entities.md) |
| `HandRenderEvent` | [Список событий](../events/reference.md) |
| `PacketReceiveEvent.hold()` | [Пакеты](../actions/packets.md) |
| `HeldPacket` | [Пакеты](../actions/packets.md) |

Ничего не закрыто пометкой по отдельным членам: всё перечисленное выше есть в клиенте своей версии безусловно, а `requireApi(n)` — единственная проверка.
API 1 — это та часть, у которой пометки нет вообще; члены API 2 помечены `(API 2)` в таблицах той страницы, которая их описывает.

## Что больше ничего не делает

`@NoEffect` помечает элемент, который остался на месте и компилируется, но его значение клиент нигде не читает.

| Метод | Тип | Описание |
|---|---|---|
| `NoEffect.value()` | `String` | предложение о том, почему элемент не читается |

`@Retention(CLASS)` — виден в IDE и в jar SDK, но не через рефлексию.
Цели: тип, метод, поле, параметр, компонент записи.

### Что помечено

| Элемент | Тип | Описание |
|---|---|---|
| `Priority` | `enum` | помечен весь тип, пять констант оставлены ради старых скриптов (ничего не делает: порядок вызова не меняется) |
| `EventOptions.priority()` | `Priority` | компонент записи и его аксессор (устарело) (ничего не делает: значение нигде не читается) |
| `EventOptions.priority(priority)` | `EventOptions` | копия `DEFAULT` с этим значением (устарело) (ничего не делает: значение нигде не читается) |
| `ScriptScope.on<E>(priority, ignoreCancelled) { }` | `Subscription` | аргумент выбрасывается (устарело, убери аргумент) |
| `ScriptScope.on(type, priority, ignoreCancelled) { }` | `Subscription` | аргумент выбрасывается (устарело, убери аргумент) |
| `EntryScope.on<E>(priority, ignoreCancelled) { }` | `Subscription` | аргумент выбрасывается (устарело, убери аргумент) |
| `EntryScope.on(type, priority, ignoreCancelled) { }` | `Subscription` | аргумент выбрасывается (устарело, убери аргумент) |
| `RotationOptions.clientSide()` | `boolean` | компонент записи и его аксессор (устарело) (ничего не делает: поворот всегда уходит на сервер) |
| `RotationOptions.clientSide(value)` | `RotationOptions` | копия с этим значением (устарело) (ничего не делает: поворот всегда уходит на сервер) |
| `RotationOptions.normalizeMouseMovement()` | `boolean` | компонент записи и его аксессор (устарело, используй `rotations.quantized`) (ничего не делает: значение нигде не читается) |
| `RotationOptions.normalizeMouseMovement(value)` | `RotationOptions` | копия с этим значением (устарело, используй `rotations.quantized`) (ничего не делает: значение нигде не читается) |

Все одиннадцать компилируются и хранят то, что ты передал; сохранённое значение никто не читает.
Порядок, который пришёл на смену `Priority`, — на странице [Подписка на события](../events/basics.md#приоритет-ничего-не-делает), два флага поворота — на странице [Повороты](../actions/rotations.md#настройки-поворота).
Каждый из них даёт предупреждение компиляции в консоли скрипта, со строкой, на которой он стоит.

### Устарело, но работает

| Член | Тип | Описание |
|---|---|---|
| `BackRotation.FAST` | `BackRotation` | тот же возврат, что у `BackRotations.SNAP` (устарело, используй `BackRotations.SNAP`) |

Это псевдоним, а не заглушка: при переписывании возврата головы в API 6 он сохранил прежнюю форму, поэтому скрипт, написанный до него, ведёт себя так же.

## Во что обходится повышение

Jar API из SDK называется `nursultan-script-api-v<N>.jar`, поэтому обновление кладёт новый файл и переписывает `build.gradle.kts` на него; IDEA один раз пересинхронизирует проект.
`ApiVersion.CURRENT` входит в ключ кеша компиляции, поэтому повышение обнуляет весь кеш скомпилированных скриптов и заставляет пересобрать их при первом запуске после обновления.
