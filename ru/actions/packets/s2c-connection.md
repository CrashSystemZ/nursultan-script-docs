# Пакеты соединения

Записи от сервера в фазах статуса, входа и конфигурации: ответ для списка серверов, рукопожатие при входе и синхронизация реестров и фич до начала игры (API 11). Приходят в `PacketReceiveEvent` так же, как игровые, и не отправляются; пинг из списка серверов шлёт их по отдельному соединению — [Пакеты](../packets.md).

```kotlin
on<PacketReceiveEvent> { e ->
    val packet = e.packet()
    if (packet !is S2CStatusResponsePacket) return@on

    val players = packet.players() ?: return@on
    log.info("${packet.description()}: ${players.online()}/${players.max()}")
}
```

## S2CCodeOfConductPacket

Конфигурация: правила поведения сервера, которые игрок должен принять. (API 11)

| Поле | Тип | Описание |
|---|---|---|
| `codeOfConduct()` | `String` | текст правил (API 11) |

## S2CCustomQueryPacket

Вход: запрос плагина; ванильный клиент отвечает, что не понял его. (API 11)

| Поле | Тип | Описание |
|---|---|---|
| `transactionId()` | `int` | id, который должен быть в ответе (API 11) |
| `channel()` | `String` | id канала запроса (API 11) |
| `data()` | `byte[]` | байты нагрузки после id канала, пусто, если клиент их отбросил (API 11) |

## S2CFinishConfigurationPacket

Конфигурация: сервер завершает фазу, соединение переходит в игру. Полей нет. (API 11)

## S2CKeyPacket

Вход: сервер запрашивает шифрование. (API 11)

| Поле | Тип | Описание |
|---|---|---|
| `serverId()` | `String` | id сервера, не длиннее 20 символов (API 11) |
| `publicKey()` | `byte[]` | публичный ключ RSA сервера в X.509 (API 13) |
| `challenge()` | `byte[]` | случайные байты, которые клиент вернёт зашифрованными (API 13) |
| `shouldAuthenticate()` | `boolean` | клиент сначала проходит проверку в сессионном сервисе (API 11) |

## S2CLoginDisconnectPacket

Вход: сервер отказывает во входе. (API 11)

| Поле | Тип | Описание |
|---|---|---|
| `reason()` | `Text` | причина отключения (API 11) |

## S2CLoginFinishedPacket

Вход: вход удался, соединение переходит в конфигурацию. (API 11)

| Поле | Тип | Описание |
|---|---|---|
| `gameProfile()` | `GameProfile` | профиль игрока глазами сервера — [Пакеты экранов и чата](s2c-screens.md#gameprofile) (API 11) |
| `sessionId()` | `String` | uuid сессии строкой для телеметрии (API 11) |

## S2CPongResponsePacket

Статус и игра: ответ на пинг-запрос. (API 11)

| Поле | Тип | Описание |
|---|---|---|
| `time()` | `long` | значение из запроса, возвращённое обратно (API 11) |

## S2CRegistryDataPacket

Конфигурация: записи одного синхронизируемого реестра. (API 11)

| Поле | Тип | Описание |
|---|---|---|
| `registry()` | `String` | id реестра, напр. `minecraft:dimension_type` (API 11) |
| `entries()` | `List<Entry>` | записи реестра в порядке сетевых id (API 11) |

### S2CRegistryDataPacket.Entry

Одна запись реестра (API 11).

| Поле | Тип | Описание |
|---|---|---|
| `id()` | `String` | id записи (API 11) |
| `data()` | `String?` | запись в SNBT, null когда берётся из известного пака (API 11) |

## S2CResetChatPacket

Конфигурация: сервер очищает чат. Полей нет. (API 11)

## S2CSelectKnownPacks

Конфигурация: датапаки, которые сервер может не пересылать, если они есть у клиента. (API 11)

| Поле | Тип | Описание |
|---|---|---|
| `knownPacks()` | `List<KnownPack>` | паки, которые предлагает сервер (API 11) |

### KnownPack

Общая с `C2SSelectKnownPacks` (API 11).

| Поле | Тип | Описание |
|---|---|---|
| `namespace()` | `String` | неймспейс пака, у ванильных — `minecraft` (API 11) |
| `id()` | `String` | id пака (API 11) |
| `version()` | `String` | строка версии пака (API 11) |

## S2CSetupCompressionPacket

Вход: включается сжатие пакетов. (API 11)

| Поле | Тип | Описание |
|---|---|---|
| `compressionThreshold()` | `int` | пакеты от этого размера в байтах сжимаются, отрицательное выключает (API 11) |

## S2CStatusResponsePacket

Статус: ответ для списка серверов. (API 11)

| Поле | Тип | Описание |
|---|---|---|
| `description()` | `Text` | MOTD (API 11) |
| `players()` | `Players?` | число игроков и выборка, null когда скрыто (API 11) |
| `version()` | `Version?` | версия сервера, null когда не прислана (API 11) |
| `favicon()` | `byte[]?` | иконка сервера в PNG, null когда её нет (API 11) |
| `enforcesSecureChat()` | `boolean` | сервер требует подписанный чат (API 11) |

### S2CStatusResponsePacket.Players

| Поле | Тип | Описание |
|---|---|---|
| `max()` | `int` | лимит игроков (API 11) |
| `online()` | `int` | игроков онлайн (API 11) |
| `sample()` | `List<NameAndId>` | игроки из подсказки при наведении (API 11) |

### S2CStatusResponsePacket.NameAndId

| Поле | Тип | Описание |
|---|---|---|
| `id()` | `String` | uuid игрока строкой (API 11) |
| `name()` | `String` | ник игрока (API 11) |

### S2CStatusResponsePacket.Version

| Поле | Тип | Описание |
|---|---|---|
| `name()` | `String` | название версии, как в списке (API 11) |
| `protocol()` | `int` | номер версии протокола (API 11) |

## S2CUpdateEnabledFeaturesPacket

Конфигурация: флаги фич, включённые на сервере. (API 11)

| Поле | Тип | Описание |
|---|---|---|
| `features()` | `List<String>` | id флагов фич (API 11) |
