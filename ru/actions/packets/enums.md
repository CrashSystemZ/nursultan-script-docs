# Перечисления пакетов

46 перечислений, 234 константы — типы полей записей пакетов из раздела [Пакеты](../packets.md). Сопоставление идёт по имени константы в обе стороны: ванильная константа без пары здесь декодируется в `null`, а константа без ванильной пары срывает отправку.

```kotlin
on<PacketSendEvent> { e ->
    val packet = e.packet()
    if (packet !is C2SPlayerActionPacket) return@on
    if (packet.action() == PlayerAction.CHANGE_DESTROY_DIRECTION) {
        log.info("копаемая грань сменилась на ${packet.side()}")
    }
}
```

Внутри поля `List<...>` несопоставленная константа выбрасывается из списка, а не превращается в `null`.

## AdvancementTabAction

Поле `C2SAdvancementTabPacket`, ваниль `ServerboundSeenAdvancementsPacket.Action`. Только на приём — у этого пакета нет билдера отправки.

| Константа | Описание |
|---|---|
| `OPENED_TAB` | открыта вкладка достижений |
| `CLOSED_SCREEN` | экран достижений закрыт |

## AdvancementType

Поле `S2CAdvancementUpdatePacket.Display`, ваниль `net.minecraft.advancements.AdvancementType`. (API 11)

| Константа | Описание |
|---|---|
| `TASK` | обычная рамка, зелёный заголовок (API 11) |
| `CHALLENGE` | рамка с шипами, фиолетовый заголовок (API 11) |
| `GOAL` | скруглённая рамка, зелёный заголовок (API 11) |

## AttributeModifierOperation

Поле `S2CEntityAttributesPacket.Modifier`, ваниль `AttributeModifier.Operation`. (API 11)

| Константа | Описание |
|---|---|
| `ADD_VALUE` | прибавляет величину к базе (API 11) |
| `ADD_MULTIPLIED_BASE` | прибавляет величину × базу после всех `ADD_VALUE` (API 11) |
| `ADD_MULTIPLIED_TOTAL` | умножает итог на 1 + величину, применяется последним (API 11) |

## BlockMirror

Поле `C2SUpdateStructureBlockPacket`, ваниль `net.minecraft.world.level.block.Mirror`.

| Константа | Описание |
|---|---|
| `NONE` | без отражения |
| `LEFT_RIGHT` | отражение по оси лево-право |
| `FRONT_BACK` | отражение по оси перёд-зад |

## BlockRotation

Поле `C2SUpdateStructureBlockPacket` и `C2STestInstanceBlockActionPacket` (API 11), ваниль `net.minecraft.world.level.block.Rotation`.

| Константа | Описание |
|---|---|
| `NONE` | 0 градусов |
| `CLOCKWISE_90` | 90 градусов по часовой |
| `CLOCKWISE_180` | 180 градусов |
| `COUNTERCLOCKWISE_90` | 90 градусов против часовой, 270 по часовой |

## BossBarAction

Поле `S2CBossBarPacket`, ваниль `ClientboundBossEventPacket.OperationType`.

| Константа | Описание |
|---|---|
| `ADD` | создана новая полоса босса |
| `REMOVE` | полоса босса убрана |
| `UPDATE_PROGRESS` | изменилась заполненность, 0..1 |
| `UPDATE_NAME` | изменился текст заголовка |
| `UPDATE_STYLE` | изменились цвет полосы и деление на насечки |
| `UPDATE_PROPERTIES` | изменились флаги затемнения неба, музыки дракона и тумана |

## BossBarColor

Поле `S2CBossBarPacket`, ваниль `BossEvent.BossBarColor`. (API 11)

| Константа | Описание |
|---|---|
| `PINK` | розовая полоса (API 11) |
| `BLUE` | синяя полоса (API 11) |
| `RED` | красная полоса (API 11) |
| `GREEN` | зелёная полоса (API 11) |
| `YELLOW` | жёлтая полоса (API 11) |
| `PURPLE` | фиолетовая полоса (API 11) |
| `WHITE` | белая полоса (API 11) |

## BossBarOverlay

Поле `S2CBossBarPacket`, ваниль `BossEvent.BossBarOverlay`. (API 11)

| Константа | Описание |
|---|---|
| `PROGRESS` | сплошная полоса (API 11) |
| `NOTCHED_6` | 6 делений (API 11) |
| `NOTCHED_10` | 10 делений (API 11) |
| `NOTCHED_12` | 12 делений (API 11) |
| `NOTCHED_20` | 20 делений (API 11) |

## ChatSuggestionAction

Поле `S2CChatSuggestionsPacket`, ваниль `ClientboundCustomChatCompletionsPacket.Action`.

| Константа | Описание |
|---|---|
| `ADD` | добавить записи к текущему списку |
| `REMOVE` | убрать записи из списка |
| `SET` | заменить весь список записями |

## ChatVisibility

Поле `C2SClientOptionsPacket`, ваниль `net.minecraft.world.entity.player.ChatVisiblity`.

| Константа | Описание |
|---|---|
| `FULL` | показывать весь чат |
| `SYSTEM` | только системные сообщения и вывод команд |
| `HIDDEN` | чат скрыт |

## ClientCommand

Поле `C2SClientCommandPacket`, ваниль `ServerboundPlayerCommandPacket.Action`.

| Константа | Описание |
|---|---|
| `STOP_SLEEPING` | встать с кровати |
| `START_SPRINTING` | начать спринт |
| `STOP_SPRINTING` | закончить спринт |
| `START_RIDING_JUMP` | начать зарядку прыжка лошади |
| `STOP_RIDING_JUMP` | отпустить прыжок лошади |
| `OPEN_INVENTORY` | открыть инвентарь ездового животного |
| `START_FALL_FLYING` | начать полёт на элитрах |

Билдер отправки ищет `entityId` пакета в загруженном мире, поэтому без этой сущности отправка не проходит (API 11).

## ClientIntent

Поле `C2SClientIntentionPacket`, ваниль `net.minecraft.network.protocol.handshake.ClientIntent`. Только на приём — у этого пакета нет билдера отправки. (API 11)

| Константа | Описание |
|---|---|
| `STATUS` | пинг статуса для списка серверов, id в сети 1 (API 11) |
| `LOGIN` | вход в игру, id в сети 2 (API 11) |
| `TRANSFER` | вход после переноса с другого сервера, id в сети 3 (API 11) |

## ClientStatus

Поле `C2SClientStatusPacket`, ваниль `ServerboundClientCommandPacket.Action`.

| Константа | Описание |
|---|---|
| `PERFORM_RESPAWN` | возродиться после смерти |
| `REQUEST_STATS` | запросить данные экрана статистики |
| `REQUEST_GAMERULE_VALUES` | запросить текущие значения игровых правил для экрана правил (API 11) |

## CommandBlockType

Поле `C2SUpdateCommandBlockPacket`, ваниль `CommandBlockEntity.Mode`.

| Константа | Описание |
|---|---|
| `SEQUENCE` | цепочечный командный блок |
| `AUTO` | повторяющийся командный блок |
| `REDSTONE` | импульсный командный блок |

## DebugSampleType

Поле `S2CDebugSamplePacket`, ваниль `net.minecraft.util.debugchart.RemoteDebugSampleType`.

| Константа | Описание |
|---|---|
| `TICK_TIME` | тайминги тика сервера, наносекунды, в списке чисел пакета |

## Difficulty

Поле `C2SUpdateDifficultyPacket` и `S2CDifficultyPacket`, ваниль `net.minecraft.world.Difficulty`.

| Константа | Описание |
|---|---|
| `PEACEFUL` | id 0, без враждебных мобов |
| `EASY` | id 1 |
| `NORMAL` | id 2 |
| `HARD` | id 3 |

## EntityAnchor

Поле `S2CLookAtPacket`, ваниль `EntityAnchorArgument.Anchor`.

| Константа | Описание |
|---|---|
| `FEET` | точка у ног сущности, смещение по y 0 |
| `EYES` | точка на высоте глаз сущности |

## EquipmentSlot

Поле `S2CEntityEquipmentUpdatePacket.Equipment`, ваниль `net.minecraft.world.entity.EquipmentSlot`. (API 11)

| Константа | Описание |
|---|---|
| `MAINHAND` | основная рука (API 11) |
| `OFFHAND` | вторая рука (API 11) |
| `FEET` | слот ботинок (API 11) |
| `LEGS` | слот поножей (API 11) |
| `CHEST` | слот нагрудника (API 11) |
| `HEAD` | слот шлема (API 11) |
| `BODY` | слот тела, броня животных (API 11) |
| `SADDLE` | слот седла (API 11) |

## FilterMaskType

Поле `FilterMask` в `S2CChatMessagePacket`, ваниль `FilterMask.Type`. (API 11)

| Константа | Описание |
|---|---|
| `PASS_THROUGH` | ничего не отфильтровано (API 11) |
| `FULLY_FILTERED` | сообщение скрыто целиком (API 11) |
| `PARTIALLY_FILTERED` | скрыты символы из `mask()` (API 11) |

## HeightmapType

Ключ `S2CChunkDataPacket.ChunkData.heightmaps()`, ваниль `Heightmap.Types`. (API 11)

| Константа | Описание |
|---|---|
| `WORLD_SURFACE_WG` | самый высокий не-воздух, только при генерации (API 11) |
| `WORLD_SURFACE` | самый высокий не-воздух (API 11) |
| `OCEAN_FLOOR_WG` | самый высокий твёрдый блок, мешающий движению, только при генерации (API 11) |
| `OCEAN_FLOOR` | самый высокий твёрдый блок, мешающий движению, только на сервере (API 11) |
| `MOTION_BLOCKING` | самый высокий блок или жидкость, мешающие движению (API 11) |
| `MOTION_BLOCKING_NO_LEAVES` | как `MOTION_BLOCKING`, но без листвы (API 11) |

Ванильный сервер шлёт только `WORLD_SURFACE`, `MOTION_BLOCKING` и `MOTION_BLOCKING_NO_LEAVES`.

## JigsawJoint

Поле `C2SUpdateJigsawPacket`, ваниль `JigsawBlockEntity.JointType`. Только на приём — у этого пакета нет билдера отправки.

| Константа | Описание |
|---|---|
| `ROLLABLE` | присоединённая часть может вращаться вокруг оси стыка |
| `ALIGNED` | присоединённая часть держит фиксированную ориентацию |

## KnownLinkType

Встроенная подпись `S2CServerLinksPacket.Entry`, ваниль `ServerLinks.KnownLinkType`. (API 11)

| Константа | Описание |
|---|---|
| `BUG_REPORT` | сообщить об ошибке (API 11) |
| `COMMUNITY_GUIDELINES` | правила сообщества (API 11) |
| `SUPPORT` | поддержка (API 11) |
| `STATUS` | статус сервера (API 11) |
| `FEEDBACK` | отзывы (API 11) |
| `COMMUNITY` | сообщество (API 11) |
| `WEBSITE` | сайт (API 11) |
| `FORUMS` | форумы (API 11) |
| `NEWS` | новости (API 11) |
| `ANNOUNCEMENTS` | объявления (API 11) |

## ParticleRandomizationType

Поле `S2CParticlePacket`, ваниль `ClientboundLevelParticlesPacket.RandomizationType`. (API 11)

| Константа | Описание |
|---|---|
| `DEFAULT` | гауссовы смещения и гауссовы скорости (API 11) |
| `ALTERNATIVE` | равномерные смещения, максимальная скорость как есть (API 11) |
| `ALTERNATIVE_WITH_SPEED` | равномерные смещения, скорость умножена на равномерное 0..1 (API 11) |

## ParticlesMode

Поле `C2SClientOptionsPacket`, ваниль `net.minecraft.server.level.ParticleStatus`.

| Константа | Описание |
|---|---|
| `ALL` | все частицы |
| `DECREASED` | уменьшенное количество частиц |
| `MINIMAL` | минимум частиц |

## PlayerAction

Поле `C2SPlayerActionPacket`, ваниль `ServerboundPlayerActionPacket.Action`.

| Константа | Описание |
|---|---|
| `START_DESTROY_BLOCK` | начать ломать блок в позиции пакета |
| `CHANGE_DESTROY_DIRECTION` | сменилась копаемая грань, `side` — новая грань (API 11) |
| `ABORT_DESTROY_BLOCK` | отменить начатую ломку |
| `STOP_DESTROY_BLOCK` | завершить ломку блока |
| `DROP_ALL_ITEMS` | выбросить весь held-стак |
| `DROP_ITEM` | выбросить один предмет из held-стака |
| `RELEASE_USE_ITEM` | отпустить заряжаемый или удерживаемый предмет |
| `SWAP_ITEM_WITH_OFFHAND` | поменять местами основную и вторую руку |
| `STAB` | удар булавой или копьём, добавлено в 1.21.11 |

## PlayerListAction

`S2CPlayerListPacket` несёт `List<PlayerListAction>`, ваниль `ClientboundPlayerInfoUpdatePacket.Action`.

| Константа | Описание |
|---|---|
| `ADD_PLAYER` | новая запись профиля, имя и свойства скина |
| `INITIALIZE_CHAT` | данные чат-сессии и публичного ключа |
| `UPDATE_GAME_MODE` | сменился режим игры |
| `UPDATE_LISTED` | показан или скрыт в таблисте |
| `UPDATE_LATENCY` | сменился пинг в мс |
| `UPDATE_DISPLAY_NAME` | сменилось отображаемое имя в таблисте |
| `UPDATE_LIST_ORDER` | сменился явный порядок сортировки |
| `UPDATE_HAT` | сменилась видимость слоя шляпы |

## PositionFlag

`S2CEntityPositionPacket` и `S2CPlayerPositionLookPacket` (API 11) несут `List<PositionFlag>`, ваниль `net.minecraft.world.entity.Relative`.

| Константа | Описание |
|---|---|
| `X` | x относительно текущего x |
| `Y` | y относительный |
| `Z` | z относительный |
| `Y_ROT` | yaw относительный, градусы |
| `X_ROT` | pitch относительный, градусы |
| `DELTA_X` | x-скорость относительная |
| `DELTA_Y` | y-скорость относительная |
| `DELTA_Z` | z-скорость относительная |
| `ROTATE_DELTA` | текущая скорость поворачивается на дельту поворота |

## RecipeBookCategory

Поле `C2SRecipeCategoryOptionsPacket`, ваниль `net.minecraft.world.inventory.RecipeBookType`.

| Константа | Описание |
|---|---|
| `CRAFTING` | книга верстака и инвентаря |
| `FURNACE` | книга печи |
| `BLAST_FURNACE` | книга плавильной печи |
| `SMOKER` | книга коптильни |

## ResourcePackStatus

Поле `C2SResourcePackStatusPacket`, ваниль `ServerboundResourcePackPacket.Action`. Только на приём — у этого пакета нет билдера отправки.

| Константа | Описание |
|---|---|
| `SUCCESSFULLY_LOADED` | пак применён |
| `DECLINED` | пользователь отказался от пака |
| `FAILED_DOWNLOAD` | загрузка не удалась |
| `ACCEPTED` | пользователь согласился, загрузка начинается |
| `DOWNLOADED` | загрузка закончена, пак ещё не применён |
| `INVALID_URL` | ссылку на пак не удалось разобрать |
| `FAILED_RELOAD` | перезагрузка ресурсов после применения не удалась |
| `DISCARDED` | пак отброшен без применения |

## ScoreboardRenderType

Поле `S2CScoreboardObjectiveUpdatePacket`, ваниль `ObjectiveCriteria.RenderType`.

| Константа | Описание |
|---|---|
| `INTEGER` | счёт рисуется числом |
| `HEARTS` | счёт рисуется сердцами |

## ScoreboardSlot

Поле `S2CScoreboardDisplayPacket`, ваниль `net.minecraft.world.scores.DisplaySlot`.

| Константа | Описание |
|---|---|
| `LIST` | таблист |
| `SIDEBAR` | общая боковая панель |
| `BELOW_NAME` | под ником игрока |
| `TEAM_BLACK` | панель только для чёрной команды |
| `TEAM_DARK_BLUE` | панель для тёмно-синей команды |
| `TEAM_DARK_GREEN` | панель для тёмно-зелёной команды |
| `TEAM_DARK_AQUA` | панель для тёмно-бирюзовой команды |
| `TEAM_DARK_RED` | панель для тёмно-красной команды |
| `TEAM_DARK_PURPLE` | панель для тёмно-фиолетовой команды |
| `TEAM_GOLD` | панель для золотой команды |
| `TEAM_GRAY` | панель для серой команды |
| `TEAM_DARK_GRAY` | панель для тёмно-серой команды |
| `TEAM_BLUE` | панель для синей команды |
| `TEAM_GREEN` | панель для зелёной команды |
| `TEAM_AQUA` | панель для бирюзовой команды |
| `TEAM_RED` | панель для красной команды |
| `TEAM_LIGHT_PURPLE` | панель для светло-фиолетовой команды |
| `TEAM_YELLOW` | панель для жёлтой команды |
| `TEAM_WHITE` | панель для белой команды |

## SlotActionType

Поле `C2SClickSlotPacket`, ваниль `net.minecraft.world.inventory.ContainerInput`. Только на приём — у этого пакета нет билдера отправки.

| Константа | Описание |
|---|---|
| `PICKUP` | обычный клик ЛКМ или ПКМ: взять или положить |
| `QUICK_MOVE` | перенос по шифт-клику |
| `SWAP` | обмен с хотбаром или второй рукой; `button` — индекс хотбара, 40 = вторая рука |
| `CLONE` | креативное клонирование средней кнопкой |
| `THROW` | клавиша выброса; `button` 0 = один предмет, 1 = весь стак |
| `QUICK_CRAFT` | перетаскивание с раскладкой по слотам |
| `PICKUP_ALL` | сбор одинаковых предметов двойным кликом |

## SoundCategory

Поле `S2CPlaySoundPacket`, `S2CPlaySoundFromEntityPacket` и `S2CStopSoundPacket`, ваниль `net.minecraft.sounds.SoundSource`.

| Константа | Описание |
|---|---|
| `MASTER` | общий канал |
| `MUSIC` | фоновая музыка |
| `RECORDS` | проигрыватель и нотные блоки |
| `WEATHER` | дождь и гром |
| `BLOCKS` | звуки блоков |
| `HOSTILE` | звуки враждебных мобов |
| `NEUTRAL` | звуки дружелюбных мобов |
| `PLAYERS` | звуки игроков |
| `AMBIENT` | окружение |
| `VOICE` | голос и речь |
| `UI` | звуки интерфейса |

## StructureBlockAction

Поле `C2SUpdateStructureBlockPacket`, ваниль `StructureBlockEntity.UpdateType`.

| Константа | Описание |
|---|---|
| `UPDATE_DATA` | записать настройки, ничего не делая |
| `SAVE_AREA` | сохранить выделенную область в шаблон |
| `LOAD_AREA` | поставить шаблон в мир |
| `SCAN_AREA` | определить границы структуры по угловым блокам |

## StructureBlockMode

Поле `C2SUpdateStructureBlockPacket`, ваниль `net.minecraft.world.level.block.state.properties.StructureMode`.

| Константа | Описание |
|---|---|
| `SAVE` | режим сохранения |
| `LOAD` | режим загрузки |
| `CORNER` | режим углового маркера |
| `DATA` | режим маркера данных |

## SwingAnimationType

Поле `S2CSwingAnimationPacket`, ваниль `net.minecraft.world.item.SwingAnimationType`. (API 11)

| Константа | Описание |
|---|---|
| `NONE` | без взмаха (API 11) |
| `WHACK` | обычный взмах рукой (API 11) |
| `STAB` | выпад вперёд, напр. копьём (API 11) |

## TeamCollisionRule

Поле `S2CTeamPacket`, null когда пакет не несёт данных команды, ваниль `Team.CollisionRule`.

| Константа | Описание |
|---|---|
| `ALWAYS` | всегда сталкивается |
| `NEVER` | никогда не сталкивается |
| `PUSH_OTHER_TEAMS` | сталкивается только с игроками других команд |
| `PUSH_OWN_TEAM` | сталкивается только со своей командой |

## TeamColor

Цвет команды в `S2CTeamPacket`, ваниль `net.minecraft.world.scores.TeamColor`. (API 11)

| Константа | Описание |
|---|---|
| `BLACK` | цвет, код `0` (API 11) |
| `DARK_BLUE` | цвет, код `1` (API 11) |
| `DARK_GREEN` | цвет, код `2` (API 11) |
| `DARK_AQUA` | цвет, код `3` (API 11) |
| `DARK_RED` | цвет, код `4` (API 11) |
| `DARK_PURPLE` | цвет, код `5` (API 11) |
| `GOLD` | цвет, код `6` (API 11) |
| `GRAY` | цвет, код `7` (API 11) |
| `DARK_GRAY` | цвет, код `8` (API 11) |
| `BLUE` | цвет, код `9` (API 11) |
| `GREEN` | цвет, код `a` (API 11) |
| `AQUA` | цвет, код `b` (API 11) |
| `RED` | цвет, код `c` (API 11) |
| `LIGHT_PURPLE` | цвет, код `d` (API 11) |
| `YELLOW` | цвет, код `e` (API 11) |
| `WHITE` | цвет, код `f` (API 11) |

## TeamOperation

Что `S2CTeamPacket` делает с самой командой, ваниль `ClientboundSetPlayerTeamPacket.Action`.

| Константа | Описание |
|---|---|
| `ADD` | команда создана или её данные обновлены |
| `REMOVE` | команда удалена |

## TeamPlayerListOperation

Что `S2CTeamPacket` делает со списком участников; та же ванильная `ClientboundSetPlayerTeamPacket.Action` на отдельном поле.

| Константа | Описание |
|---|---|
| `ADD` | перечисленные игроки вошли в команду |
| `REMOVE` | перечисленные игроки вышли из команды |

## TeamVisibilityRule

Поле `S2CTeamPacket`, null когда пакет не несёт данных команды, ваниль `Team.Visibility`.

| Константа | Описание |
|---|---|
| `ALWAYS` | ники видны всегда |
| `NEVER` | ники не видны никогда |
| `HIDE_FOR_OTHER_TEAMS` | скрыты от игроков вне команды |
| `HIDE_FOR_OWN_TEAM` | скрыты от своей же команды |

## TestBlockMode

Поле `C2SSetTestBlockPacket`, ваниль `net.minecraft.world.level.block.state.properties.TestBlockMode`.

| Константа | Описание |
|---|---|
| `START` | запускает прогон теста |
| `LOG` | пишет своё сообщение при подаче сигнала |
| `FAIL` | проваливает тест при подаче сигнала |
| `ACCEPT` | отмечает тест пройденным при подаче сигнала |

## TestInstanceBlockAction

Поле `C2STestInstanceBlockActionPacket`, ваниль `ServerboundTestInstanceBlockActionPacket.Action`. Только на приём — у этого пакета нет билдера отправки.

| Константа | Описание |
|---|---|
| `INIT` | создать область тестовой структуры |
| `QUERY` | запросить у сервера текущее состояние блока |
| `SET` | записать изменённые настройки |
| `RESET` | сбросить тестовый экземпляр |
| `SAVE` | сохранить тестовую структуру |
| `EXPORT` | выгрузить структуру в файл |
| `RUN` | запустить тест |

## TestInstanceBlockStatus

Поле `C2STestInstanceBlockActionPacket`, ваниль `TestInstanceBlockEntity.Status`. Только на приём — у этого пакета нет билдера отправки. (API 11)

| Константа | Описание |
|---|---|
| `CLEARED` | в области нет прогона теста (API 11) |
| `RUNNING` | тест выполняется (API 11) |
| `FINISHED` | прогон теста завершён (API 11) |

## TrackedWaypointType

Поле `S2CWaypointPacket`, ваниль `TrackedWaypoint.Type`. (API 11)

| Константа | Описание |
|---|---|
| `EMPTY` | без позиции, приходит при снятии отслеживания (API 11) |
| `VEC3I` | позиция блока в `x()`, `y()`, `z()` (API 11) |
| `CHUNK` | позиция чанка в `chunkX()`, `chunkZ()` (API 11) |
| `AZIMUTH` | только горизонтальный угол, в `angle()` (API 11) |

## WaypointOperation

Что `S2CWaypointPacket` делает с отслеживаемой точкой на локаторной полосе, ваниль `ClientboundTrackedWaypointPacket.Operation`.

| Константа | Описание |
|---|---|
| `TRACK` | начать отслеживать точку |
| `UNTRACK` | перестать отслеживать точку |
| `UPDATE` | обновить уже отслеживаемую точку |
