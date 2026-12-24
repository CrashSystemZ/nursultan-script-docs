# Пакеты экранов и чата

Записи от сервера про обработчики экранов, инвентари, сделки, книгу рецептов, чат, титры, таблист, табло и служебные сообщения соединения. Все 65, кроме двух записей бандла, приходят в `PacketReceiveEvent` и не отправляются: текст в них — компонент `Text`, предмет — id и количество, а поле-перечисление равно `null`, когда у ванильной константы нет одноимённой пары — [Пакеты](../packets.md).

```kotlin
on<PacketReceiveEvent> { e ->
    val packet = e.packet()
    if (packet !is S2CScreenHandlerSlotUpdatePacket) return@on
    if (packet.item() == "minecraft:air") return@on

    log.info("slot ${packet.slot()}: ${packet.item()} x${packet.count()}")
}
```

## S2CAdvancementUpdatePacket

Синхронизация списка достижений: добавленные, удалённые id и прогресс критериев.

| Поле | Тип | Описание |
|---|---|---|
| `clearCurrent()` | `boolean` | заменить весь набор достижений, а не дополнить |
| `added()` | `List<Advancement>` | добавленные или заменённые достижения (API 11) |
| `toRemove()` | `List<String>` | id удаляемых достижений |
| `progress()` | `Map<String, Map<String, Long>>` | id достижения → критерий → время получения (API 11) |
| `showToast()` | `boolean` | показать всплывашку о новых достижениях |

Время в `progress()` — миллисекунды эпохи, null у ещё не полученного критерия.

### S2CAdvancementUpdatePacket.Advancement

Одна запись из `added()` (API 11).

| Поле | Тип | Описание |
|---|---|---|
| `id()` | `String` | id достижения (API 11) |
| `parent()` | `String?` | id родителя, null у корня (API 11) |
| `display()` | `Display?` | данные для вкладки, null когда во вкладках не показано (API 11) |
| `requirements()` | `List<List<String>>` | имена критериев: И из групп ИЛИ (API 11) |
| `sendsTelemetryEvent()` | `boolean` | получение шлёт событие телеметрии (API 11) |
| `x()` | `float` | колонка в раскладке вкладки (API 11) |
| `y()` | `float` | строка в раскладке вкладки (API 11) |

### S2CAdvancementUpdatePacket.Display

`display()` достижения (API 11).

| Поле | Тип | Описание |
|---|---|---|
| `title()` | `Text` | заголовок (API 11) |
| `description()` | `Text` | описание (API 11) |
| `iconItem()` | `String` | id предмета-иконки (API 11) |
| `iconCount()` | `int` | размер стака иконки (API 11) |
| `iconComponents()` | `String` | SNBT патча компонентов иконки, снятые стандартные — ключи `!id`, без изменений — `{}` (API 11) |
| `type()` | `AdvancementType?` | рамка: задача, испытание или цель — [Перечисления пакетов](enums.md) (API 11) |
| `background()` | `String?` | id текстуры фона вкладки, только у корней (API 11) |
| `showToast()` | `boolean` | получение показывает всплывашку (API 11) |
| `hidden()` | `boolean` | скрыто, пока не получено (API 11) |

## S2CBossBarPacket

Боссбар создан, удалён или обновлён; каждое действие заполняет только свои поля, остальные null.

| Поле | Тип | Описание |
|---|---|---|
| `uuid()` | `String` | uuid боссбара строкой |
| `action()` | `BossBarAction?` | какую группу полей меняет пакет |
| `name()` | `Text?` | заголовок, при `ADD` и `UPDATE_NAME` (API 11) |
| `progress()` | `Float?` | заполнение 0..1, при `ADD` и `UPDATE_PROGRESS` (API 11) |
| `color()` | `BossBarColor?` | цвет полосы, при `ADD` и `UPDATE_STYLE` (API 11) |
| `overlay()` | `BossBarOverlay?` | деления полосы, при `ADD` и `UPDATE_STYLE` (API 11) |
| `darkenScreen()` | `Boolean?` | затемняет небо, при `ADD` и `UPDATE_PROPERTIES` (API 11) |
| `playMusic()` | `Boolean?` | играет музыка босса, при `ADD` и `UPDATE_PROPERTIES` (API 11) |
| `createWorldFog()` | `Boolean?` | добавляет туман, при `ADD` и `UPDATE_PROPERTIES` (API 11) |

## S2CBundlePacket

Бандл пакетов; приходит один раз перед вложенными пакетами, после него каждый приходит своим событием. Отмена бандла отбрасывает его целиком.

| Поле | Тип | Описание |
|---|---|---|
| `subPackets()` | `List<S2CPacket>` | вложенные пакеты по порядку, без тех, у кого нет скриптового класса (API 13) |

## S2CChatMessagePacket

Подписанное сообщение игрока.

| Поле | Тип | Описание |
|---|---|---|
| `globalIndex()` | `int` | сквозной номер сообщения на сервере |
| `sender()` | `String` | uuid отправителя строкой |
| `index()` | `int` | номер сообщения у этого отправителя |
| `signature()` | `byte[]?` | подпись сообщения 256 байт, null без подписи (API 11) |
| `content()` | `String` | подписанный текст (API 11) |
| `timeStamp()` | `long` | время отправки, миллисекунды эпохи (API 11) |
| `salt()` | `long` | соль подписи (API 11) |
| `lastSeen()` | `List<PackedMessageSignature>` | последние увиденные сообщения, которые покрывает подпись (API 11) |
| `unsignedContent()` | `Text?` | изменённый сервером текст, null когда показан подписанный (API 11) |
| `filterMask()` | `FilterMask` | какие части `content()` отфильтрованы (API 11) |
| `chatType()` | `BoundChatType` | тип чата и имена для оформления (API 11) |

## S2CChatSuggestionsPacket

Список автодополнений чата от сервера.

| Поле | Тип | Описание |
|---|---|---|
| `action()` | `ChatSuggestionAction?` | добавить, убрать или заменить список |
| `entries()` | `List<String>` | строки подсказок |

## S2CClearDialogPacket

Закрывает открытый серверный диалог. Полей нет.

## S2CClearTitlePacket

Убирает титр и подзаголовок.

| Поле | Тип | Описание |
|---|---|---|
| `reset()` | `boolean` | заодно сбросить тайминги появления, показа и ухода |

## S2CCloseScreenPacket

Сервер закрывает обработчик экрана.

| Поле | Тип | Описание |
|---|---|---|
| `syncId()` | `int` | sync id обработчика, 0 — инвентарь игрока |

## S2CCommandSuggestionsPacket

Ответ на запрос автодополнения.

| Поле | Тип | Описание |
|---|---|---|
| `id()` | `int` | id дополнения, совпадает с запросом |
| `start()` | `int` | начало заменяемого диапазона во вводе |
| `length()` | `int` | длина заменяемого диапазона |
| `suggestions()` | `List<Entry>` | дополнения в порядке показа (API 11) |

### S2CCommandSuggestionsPacket.Entry

Одно дополнение (API 11).

| Поле | Тип | Описание |
|---|---|---|
| `text()` | `String` | текст дополнения (API 11) |
| `tooltip()` | `Text?` | подсказка, null когда её нет (API 11) |

## S2CCommandTreePacket

Дерево команд brigadier плоским списком узлов, как на проводе.

| Поле | Тип | Описание |
|---|---|---|
| `rootIndex()` | `int` | индекс корня в `nodes()` (API 11) |
| `nodes()` | `List<Node>` | все узлы, ссылки идут по индексу (API 11) |

### S2CCommandTreePacket.Node

Один узел (API 11).

| Поле | Тип | Описание |
|---|---|---|
| `flags()` | `int` | ванильный байт флагов узла, см. ниже (API 11) |
| `redirect()` | `int` | индекс цели перенаправления, 0 без флага перенаправления (API 11) |
| `children()` | `List<Integer>` | индексы дочерних узлов (API 11) |
| `name()` | `String?` | текст литерала или имя аргумента, null у корня (API 11) |
| `argumentType()` | `String?` | id типа аргумента, только у аргументов (API 11) |
| `argumentProperties()` | `String?` | свойства аргумента JSON-объектом, только у аргументов (API 11) |
| `suggestionType()` | `String?` | id своих подсказок, напр. `minecraft:ask_server` (API 11) |

`flags() & 3` — тип узла: 0 корень, 1 литерал, 2 аргумент. Бит 4 — исполняемый, 8 — есть перенаправление, 16 — свои подсказки, 32 — ограниченный.

## S2CCommonPingPacket

Пинг сервера; клиент отвечает `C2SCommonPongPacket`.

| Поле | Тип | Описание |
|---|---|---|
| `parameter()` | `int` | значение, которое надо вернуть |

## S2CCookieRequestPacket

Сервер запрашивает сохранённую куку.

| Поле | Тип | Описание |
|---|---|---|
| `key()` | `String` | id куки |

## S2CCooldownUpdatePacket

Откат использования предмета выставлен или снят.

| Поле | Тип | Описание |
|---|---|---|
| `cooldownGroup()` | `String` | id группы отката |
| `cooldown()` | `int` | длительность отката в тиках, 0 снимает его |

## S2CCraftFailedResponsePacket

Крафт из книги рецептов отклонён.

| Поле | Тип | Описание |
|---|---|---|
| `syncId()` | `int` | sync id обработчика отклонённого запроса |
| `recipeDisplay()` | `String` | призрачный рецепт для показа, SNBT с `type` (API 11) |

## S2CCustomPayloadPacket

Сообщение по плагин-каналу, в фазе configuration или play.

| Поле | Тип | Описание |
|---|---|---|
| `channel()` | `String` | id канала |
| `data()` | `byte[]` | байты нагрузки после id канала, пусто, если клиент их отбросил (API 11) |

## S2CCustomReportDetailsPacket

Пары ключ/значение, которые сервер просит приложить к краш-репортам.

| Поле | Тип | Описание |
|---|---|---|
| `details()` | `Map<String, String>` | неизменяемая копия записей |

## S2CDebugSamplePacket

Отправка отладочной выборки профайлера.

| Поле | Тип | Описание |
|---|---|---|
| `sample()` | `List<Long>` | сырые значения, смысл зависит от `debugSampleType()` |
| `debugSampleType()` | `DebugSampleType?` | какой профайлер дал выборку |

## S2CDisconnectPacket

Сервер отключает клиента.

| Поле | Тип | Описание |
|---|---|---|
| `reason()` | `Text` | причина отключения (API 11) |

## S2CEnterReconfigurationPacket

Соединение переходит в фазу конфигурации. Полей нет.

## S2CEventDebugPacket

Отладочное событие.

| Поле | Тип | Описание |
|---|---|---|
| `subscription()` | `String` | id отладочной подписки (API 11) |
| `value()` | `byte[]` | значение события в сетевой кодировке подписки (API 11) |

## S2CGameMessagePacket

Системное сообщение; чат игроков приходит как `S2CChatMessagePacket`.

| Поле | Тип | Описание |
|---|---|---|
| `content()` | `Text` | сообщение (API 11) |
| `overlay()` | `boolean` | рисовать над хотбаром, а не в чате |

## S2CInventoryPacket

Полная пересылка содержимого одного обработчика экрана.

| Поле | Тип | Описание |
|---|---|---|
| `syncId()` | `int` | sync id обработчика, 0 — инвентарь игрока |
| `revision()` | `int` | ревизия состояния обработчика |
| `contents()` | `List<Stack>` | содержимое слотов в порядке слотов |
| `cursorItem()` | `String` | id предмета на курсоре, `minecraft:air` для пустого |
| `cursorCount()` | `int` | размер стака на курсоре |
| `cursorComponents()` | `String` | SNBT патча компонентов стака на курсоре, снятые стандартные — ключи `!id`, без изменений — `{}` (API 11) |

### S2CInventoryPacket.Stack

Одна запись из `contents()`.

| Поле | Тип | Описание |
|---|---|---|
| `item()` | `String` | id предмета, `minecraft:air` для пустого |
| `count()` | `int` | размер стака |
| `components()` | `String` | SNBT патча компонентов стака, снятые стандартные — ключи `!id`, без изменений — `{}` (API 11) |

## S2CKeepAlivePacket

Keep-alive; клиент возвращает id в `C2SKeepAlivePacket`.

| Поле | Тип | Описание |
|---|---|---|
| `id()` | `long` | id, который надо вернуть |

## S2CLowDiskSpaceWarningPacket

На сервере кончается место на диске; клиент показывает всплывашку-предупреждение. Полей нет. (API 11)

## S2CNbtQueryResponsePacket

Ответ на `C2SQueryBlockNbtPacket` или `C2SQueryEntityNbtPacket`.

| Поле | Тип | Описание |
|---|---|---|
| `transactionId()` | `int` | id, совпадающий с запросом |
| `nbt()` | `String` | результат в виде SNBT, пустая строка когда ничего не вернулось |

## S2COpenMountScreenPacket

Открывает инвентарь лошади или другого ездового.

| Поле | Тип | Описание |
|---|---|---|
| `syncId()` | `int` | sync id обработчика экрана |
| `slotColumnCount()` | `int` | число колонок слотов сундука |
| `mountId()` | `int` | сетевой id ездового |

## S2COpenScreenPacket

Открывает экран контейнера.

| Поле | Тип | Описание |
|---|---|---|
| `syncId()` | `int` | sync id обработчика экрана |
| `screenHandler()` | `String` | id типа обработчика экрана |
| `name()` | `Text` | заголовок окна (API 11) |

## S2COpenWrittenBookPacket

Открывает читалку подписанной книги в руке.

| Поле | Тип | Описание |
|---|---|---|
| `hand()` | `Hand?` | рука с книгой — [Инвентарь и предметы](../../game/inventory.md) |

## S2COverlayMessagePacket

Текст над хотбаром.

| Поле | Тип | Описание |
|---|---|---|
| `text()` | `Text` | сообщение над хотбаром (API 11) |

## S2CPlayerListHeaderPacket

Шапка и подвал таблиста.

| Поле | Тип | Описание |
|---|---|---|
| `header()` | `Text` | шапка (API 11) |
| `footer()` | `Text` | подвал (API 11) |

## S2CPlayerListPacket

Обновление таблиста.

| Поле | Тип | Описание |
|---|---|---|
| `actions()` | `List<PlayerListAction>` | группы полей в пакете, несопоставленные константы выброшены |
| `entries()` | `List<Entry>` | по записи на каждого обновлённого игрока (API 11) |

### S2CPlayerListPacket.Entry

Один игрок (API 11). С сервера приходят только поля из `actions()`, в остальных ванильные значения по умолчанию.

| Поле | Тип | Описание |
|---|---|---|
| `profileId()` | `String` | uuid игрока строкой (API 11) |
| `profile()` | `GameProfile?` | ник и свойства скина, только при `ADD_PLAYER` (API 11) |
| `listed()` | `boolean` | виден в таблисте, `UPDATE_LISTED` (API 11) |
| `latency()` | `int` | пинг в мс, `UPDATE_LATENCY` (API 11) |
| `gameMode()` | `GameMode?` | режим игры, `UPDATE_GAME_MODE` (API 11) |
| `displayName()` | `Text?` | подмена имени в таблисте, `UPDATE_DISPLAY_NAME` (API 11) |
| `showHat()` | `boolean` | слой шляпы на скине виден, `UPDATE_HAT` (API 11) |
| `listOrder()` | `int` | приоритет сортировки в таблисте, `UPDATE_LIST_ORDER` (API 11) |
| `chatSession()` | `ChatSession?` | сессия подписи чата, `INITIALIZE_CHAT` (API 11) |

### ChatSession

Сессия подписи чата игрока, она же в `C2SPlayerSessionPacket` (API 11).

| Поле | Тип | Описание |
|---|---|---|
| `sessionId()` | `String` | uuid сессии строкой (API 11) |
| `expiresAt()` | `long` | когда истекает ключ, миллисекунды эпохи (API 11) |
| `publicKey()` | `byte[]` | публичный ключ в X.509 (API 11) |
| `keySignature()` | `byte[]` | подпись ключа от Mojang (API 11) |

## S2CPlayerRemovePacket

Игроки убраны из таблиста.

| Поле | Тип | Описание |
|---|---|---|
| `profileIds()` | `List<String>` | uuid убранных игроков строками |

## S2CPostEffectsPacket

Эффекты постобработки на виде игрока. (API 11)

| Поле | Тип | Описание |
|---|---|---|
| `postEffects()` | `List<String>` | id эффектов постобработки, пустой список снимает их (API 11) |

## S2CProfilelessChatMessagePacket

Сообщение без профиля игрока за ним: консоль, вывод команды.

| Поле | Тип | Описание |
|---|---|---|
| `message()` | `Text` | сообщение (API 11) |
| `chatType()` | `BoundChatType` | тип чата и имена для оформления (API 11) |

## S2CRecipeBookAddPacket

В книгу рецептов добавлены записи.

| Поле | Тип | Описание |
|---|---|---|
| `entries()` | `List<Entry>` | добавленные рецепты (API 11) |
| `replace()` | `boolean` | заменить весь набор известных рецептов, а не дополнить |

### S2CRecipeBookAddPacket.Entry

Один рецепт (API 11).

| Поле | Тип | Описание |
|---|---|---|
| `id()` | `int` | сетевой индекс рецепта, как в `S2CRecipeBookRemovePacket` (API 11) |
| `display()` | `String` | как книга рисует рецепт, SNBT с `type` (API 11) |
| `group()` | `Integer?` | группа отображения, null без группы (API 11) |
| `category()` | `String` | id категории книги рецептов (API 11) |
| `craftingRequirements()` | `List<List<String>>?` | по каждому ингредиенту подходящие id предметов, null когда нет (API 11) |
| `notification()` | `boolean` | показать всплывашку о новом рецепте (API 11) |
| `highlight()` | `boolean` | подсветить как новый в книге (API 11) |

## S2CRecipeBookRemovePacket

Из книги рецептов убраны записи.

| Поле | Тип | Описание |
|---|---|---|
| `recipes()` | `List<Integer>` | сетевые индексы убранных рецептов |

## S2CRecipeBookSettingsPacket

Настройки книг рецептов по видам.

| Поле | Тип | Описание |
|---|---|---|
| `craftingOpen()` | `boolean` | книга верстака открыта (API 11) |
| `craftingFiltering()` | `boolean` | книга верстака показывает только доступное (API 11) |
| `furnaceOpen()` | `boolean` | книга печки открыта (API 11) |
| `furnaceFiltering()` | `boolean` | книга печки показывает только доступное (API 11) |
| `blastFurnaceOpen()` | `boolean` | книга плавильни открыта (API 11) |
| `blastFurnaceFiltering()` | `boolean` | книга плавильни показывает только доступное (API 11) |
| `smokerOpen()` | `boolean` | книга коптильни открыта (API 11) |
| `smokerFiltering()` | `boolean` | книга коптильни показывает только доступное (API 11) |

## S2CRemoveMessagePacket

Сервер удаляет своё же сообщение в чате.

| Поле | Тип | Описание |
|---|---|---|
| `messageSignature()` | `PackedMessageSignature` | подпись удаляемого сообщения (API 11) |

## S2CResourcePackRemovePacket

Убирает серверный ресурспак.

| Поле | Тип | Описание |
|---|---|---|
| `id()` | `String?` | uuid пака строкой, null убирает все серверные паки |

## S2CResourcePackSendPacket

Сервер предлагает ресурспак.

| Поле | Тип | Описание |
|---|---|---|
| `id()` | `String` | uuid пака строкой |
| `url()` | `String` | ссылка для скачивания |
| `hash()` | `String` | SHA-1 пака в hex, пустая строка когда не передан |
| `required()` | `boolean` | отказ отключает клиента |
| `prompt()` | `Text?` | текст в окне запроса (API 11) |

## S2CScoreboardDisplayPacket

Назначает цель на слот отображения.

| Поле | Тип | Описание |
|---|---|---|
| `slot()` | `ScoreboardSlot?` | слот сбоку, в таблисте или под ником |
| `name()` | `String?` | имя цели, null очищает слот |

## S2CScoreboardObjectiveUpdatePacket

Цель создана, удалена или обновлена.

| Поле | Тип | Описание |
|---|---|---|
| `name()` | `String` | внутреннее имя цели |
| `displayName()` | `Text` | заголовок (API 11) |
| `type()` | `ScoreboardRenderType?` | отрисовка числом или сердцами |
| `numberFormat()` | `NumberFormat?` | формат числа очков, null по умолчанию и при удалении (API 11) |
| `mode()` | `int` | 0 добавить, 1 удалить, 2 обновить |

## S2CScoreboardScoreResetPacket

Удаляет записи очков.

| Поле | Тип | Описание |
|---|---|---|
| `scoreHolderName()` | `String` | владелец очков, ник или результат селектора |
| `objectiveName()` | `String?` | какую цель чистить, null чистит владельца везде |

## S2CScoreboardScoreUpdatePacket

Значение очков выставлено.

| Поле | Тип | Описание |
|---|---|---|
| `scoreHolderName()` | `String` | имя владельца очков |
| `objectiveName()` | `String` | имя цели |
| `score()` | `int` | новое значение очков |
| `display()` | `Text?` | подмена отображаемой строки (API 11) |
| `numberFormat()` | `NumberFormat?` | формат числа этих очков, null — формат цели (API 11) |

## S2CScreenHandlerPropertyUpdatePacket

Одно свойство обработчика экрана: прогресс печки, уровни зачарования, эффект маяка.

| Поле | Тип | Описание |
|---|---|---|
| `syncId()` | `int` | sync id обработчика экрана |
| `propertyId()` | `int` | индекс свойства, свой у каждого обработчика |
| `value()` | `int` | новое значение свойства |

## S2CScreenHandlerSlotUpdatePacket

Содержимое одного слота изменилось.

| Поле | Тип | Описание |
|---|---|---|
| `syncId()` | `int` | sync id обработчика, -1 указывает на стак курсора |
| `revision()` | `int` | ревизия состояния обработчика |
| `slot()` | `int` | индекс слота |
| `item()` | `String` | id предмета, `minecraft:air` для пустого |
| `count()` | `int` | размер стака |
| `components()` | `String` | SNBT патча компонентов стака, снятые стандартные — ключи `!id`, без изменений — `{}` (API 11) |

## S2CSelectAdvancementTabPacket

Сервер переключает открытую вкладку достижений.

| Поле | Тип | Описание |
|---|---|---|
| `tabId()` | `String?` | id вкладки достижений, null снимает выбор |

## S2CServerLinksPacket

Ссылки от сервера для меню паузы.

| Поле | Тип | Описание |
|---|---|---|
| `links()` | `List<Entry>` | ссылки в порядке показа (API 11) |

### S2CServerLinksPacket.Entry

Одна ссылка (API 11). Задано ровно одно из `knownType()` и `customName()`.

| Поле | Тип | Описание |
|---|---|---|
| `knownType()` | `KnownLinkType?` | встроенная подпись — [Перечисления пакетов](enums.md) (API 11) |
| `customName()` | `Text?` | своя подпись (API 11) |
| `link()` | `String` | адрес ссылки как прислан, без проверки (API 11) |

## S2CServerMetadataPacket

Метаданные сервера уже в игре.

| Поле | Тип | Описание |
|---|---|---|
| `description()` | `Text` | MOTD (API 11) |
| `iconBytes()` | `byte[]?` | иконка сервера в PNG, null когда её нет (API 11) |

## S2CServerTransferPacket

Сервер велит клиенту подключиться в другое место.

| Поле | Тип | Описание |
|---|---|---|
| `host()` | `String` | хост или адрес назначения |
| `port()` | `int` | порт назначения |

## S2CSetCursorItemPacket

Задаёт стак на курсоре мыши.

| Поле | Тип | Описание |
|---|---|---|
| `item()` | `String` | id предмета, `minecraft:air` для пустого |
| `count()` | `int` | размер стака |
| `components()` | `String` | SNBT патча компонентов стака, снятые стандартные — ключи `!id`, без изменений — `{}` (API 11) |

## S2CSetPlayerInventoryPacket

Задаёт один слот инвентаря игрока вне открытого обработчика.

| Поле | Тип | Описание |
|---|---|---|
| `slot()` | `int` | индекс слота инвентаря игрока |
| `item()` | `String` | id предмета, `minecraft:air` для пустого |
| `count()` | `int` | размер стака |
| `components()` | `String` | SNBT патча компонентов стака, снятые стандартные — ключи `!id`, без изменений — `{}` (API 11) |

## S2CSetTradeOffersPacket

Список сделок жителя или странствующего торговца.

| Поле | Тип | Описание |
|---|---|---|
| `syncId()` | `int` | sync id обработчика экрана торговли |
| `levelProgress()` | `int` | уровень торговца, 1..5 |
| `experience()` | `int` | опыт торговца |
| `leveled()` | `boolean` | торговец умеет расти в уровне, у странника false |
| `refreshable()` | `boolean` | сделки со временем восстанавливаются |
| `offers()` | `List<Offer>` | сделки в порядке отображения |

### S2CSetTradeOffersPacket.Offer

Одна сделка.

| Поле | Тип | Описание |
|---|---|---|
| `buyItem()` | `String` | id первого входного предмета (API 11) |
| `buyCount()` | `int` | базовое число первого входа, без учёта скидок (API 11) |
| `buyComponents()` | `String` | SNBT компонентов, которые у первого входа должны совпасть точно, `{}` — любые (API 11) |
| `secondBuyItem()` | `String?` | id второго входного предмета, null когда вход один |
| `secondBuyCount()` | `int` | размер второго входного стака, 0 когда его нет |
| `secondBuyComponents()` | `String?` | SNBT компонентов, которые у второго входа должны совпасть точно, null когда его нет (API 11) |
| `sellItem()` | `String` | id выходного предмета |
| `sellCount()` | `int` | размер выходного стака |
| `sellComponents()` | `String` | SNBT патча компонентов выходного стака, снятые стандартные — ключи `!id`, без изменений — `{}` (API 11) |
| `uses()` | `int` | сколько раз сделкой уже пользовались |
| `maxUses()` | `int` | сколько раз до блокировки сделки |
| `disabled()` | `boolean` | сделка сейчас заблокирована |
| `xp()` | `int` | опыт торговцу за сделку (API 11) |
| `specialPrice()` | `int` | поправка цены к первому входу (API 11) |
| `priceMultiplier()` | `float` | множитель цены от спроса (API 11) |
| `demand()` | `int` | счётчик спроса, поднимающий цену (API 11) |

## S2CShowDialogPacket

Открывает серверный диалог.

| Поле | Тип | Описание |
|---|---|---|
| `dialog()` | `String` | SNBT: id диалога в кавычках или сам диалог с `type` (API 11) |

## S2CSignEditorOpenPacket

Открывает редактор текста таблички.

| Поле | Тип | Описание |
|---|---|---|
| `x()` | `int` | x блока таблички |
| `y()` | `int` | y блока таблички |
| `z()` | `int` | z блока таблички |
| `front()` | `boolean` | true — редактируется лицевая сторона, false — задняя |

## S2CStatisticsPacket

Данные экрана статистики.

| Поле | Тип | Описание |
|---|---|---|
| `stats()` | `List<Stat>` | записи статистики |

### S2CStatisticsPacket.Stat

Одна статистика.

| Поле | Тип | Описание |
|---|---|---|
| `stat()` | `String` | тип и значение статистики вместе, напр. `minecraft:mined:minecraft:stone` |
| `value()` | `int` | сырой счётчик, время в тиках, расстояние в см |

## S2CStoreCookiePacket

Сервер сохраняет куку на клиенте.

| Поле | Тип | Описание |
|---|---|---|
| `key()` | `String` | id куки |
| `payload()` | `byte[]` | байты куки, не больше 5120 (API 11) |

## S2CSubtitlePacket

Строка подзаголовка титра.

| Поле | Тип | Описание |
|---|---|---|
| `text()` | `Text` | подзаголовок (API 11) |

## S2CSynchronizeRecipesPacket

Данные рецептов, нужные клиенту.

| Поле | Тип | Описание |
|---|---|---|
| `itemSets()` | `Map<String, List<String>>` | id набора свойств → подходящие id предметов, напр. `minecraft:furnace_input` (API 11) |
| `stonecutterRecipes()` | `List<StonecutterEntry>` | рецепты камнереза в порядке выбора (API 11) |

### S2CSynchronizeRecipesPacket.StonecutterEntry

Один рецепт камнереза (API 11).

| Поле | Тип | Описание |
|---|---|---|
| `input()` | `List<String>` | подходящие id входного предмета (API 11) |
| `optionDisplay()` | `String` | как кнопка варианта рисует результат, SNBT с `type` (API 11) |

## S2CSynchronizeTagsPacket

Синхронизация тегов реестров.

| Поле | Тип | Описание |
|---|---|---|
| `tags()` | `Map<String, Map<String, List<Integer>>>` | id реестра → id тега → сетевые id записей (API 11) |

## S2CTeamPacket

Команда табло создана, обновлена или удалена, либо в неё добавили и из неё убрали участников.

| Поле | Тип | Описание |
|---|---|---|
| `teamName()` | `String` | внутреннее имя команды |
| `playerNames()` | `List<String>` | затронутые участники, пусто при чистом обновлении команды |
| `teamOperation()` | `TeamOperation?` | что происходит с самой командой |
| `playerListOperation()` | `TeamPlayerListOperation?` | что происходит со списком участников |
| `displayName()` | `Text?` | отображаемое имя команды (API 11) |
| `prefix()` | `Text?` | префикс ника (API 11) |
| `suffix()` | `Text?` | суффикс ника (API 11) |
| `friendlyFlags()` | `Integer?` | битовая маска, 1 — урон своим, 2 — видеть невидимых своих |
| `color()` | `TeamColor?` | цвет команды, null когда цвета нет (API 11) |
| `nameTagVisibilityRule()` | `TeamVisibilityRule?` | когда видны ники |
| `collisionRule()` | `TeamCollisionRule?` | когда сущности сталкиваются |

Семь полей начиная с `displayName()` равны null, если пакет не несёт данных команды, то есть везде кроме создания и обновления.

## S2CTitleFadePacket

Тайминги анимации титра.

| Поле | Тип | Описание |
|---|---|---|
| `fadeInTicks()` | `int` | появление в тиках |
| `stayTicks()` | `int` | показ в тиках |
| `fadeOutTicks()` | `int` | уход в тиках |

## S2CTitlePacket

Основная строка титра.

| Поле | Тип | Описание |
|---|---|---|
| `text()` | `Text` | титр (API 11) |

## S2CUpdateSelectedSlotPacket

Сервер принудительно меняет выбранный слот хотбара.

| Поле | Тип | Описание |
|---|---|---|
| `slot()` | `int` | индекс хотбара 0..8 |

## GameProfile

Профиль игрока (API 11).

| Поле | Тип | Описание |
|---|---|---|
| `id()` | `String` | uuid игрока строкой (API 11) |
| `name()` | `String` | ник игрока (API 11) |
| `properties()` | `List<Property>` | свойства профиля, напр. `textures` (API 11) |

### GameProfile.Property

| Поле | Тип | Описание |
|---|---|---|
| `name()` | `String` | имя свойства (API 11) |
| `value()` | `String` | значение свойства, у `textures` в base64 (API 11) |
| `signature()` | `String?` | подпись Mojang, null без подписи (API 11) |

## PackedMessageSignature

Подпись чата как на проводе: индекс в кэше или полные байты (API 11).

| Поле | Тип | Описание |
|---|---|---|
| `id()` | `int` | индекс в кэше подписей клиента, -1 у полной подписи (API 11) |
| `fullSignature()` | `byte[]?` | 256 байт подписи при `id()` = -1, иначе null (API 11) |

## BoundChatType

Тип чата с аргументами оформления (API 11).

| Поле | Тип | Описание |
|---|---|---|
| `chatType()` | `String` | id типа чата, напр. `minecraft:chat`, `[unregistered]` у встроенного (API 11) |
| `inlineChatType()` | `String?` | встроенный тип чата в SNBT, null у зарегистрированного (API 11) |
| `name()` | `Text` | имя отправителя (API 11) |
| `targetName()` | `Text?` | имя получателя, напр. для `/msg` (API 11) |

## FilterMask

Какие символы сообщения сервер отфильтровал (API 11).

| Поле | Тип | Описание |
|---|---|---|
| `type()` | `FilterMaskType` | без фильтра, целиком или частично — [Перечисления пакетов](enums.md) (API 11) |
| `mask()` | `BitSet` | индексы отфильтрованных символов, пусто кроме частичного фильтра (API 11) |

## NumberFormat

Как рисуется число очков (API 11).

| Поле | Тип | Описание |
|---|---|---|
| `type()` | `String` | `minecraft:blank`, `minecraft:styled` или `minecraft:fixed` (API 11) |
| `fixedValue()` | `Text?` | текст вместо числа, только у `fixed` (API 11) |
| `style()` | `String?` | стиль текста в SNBT, только у `styled` (API 11) |
