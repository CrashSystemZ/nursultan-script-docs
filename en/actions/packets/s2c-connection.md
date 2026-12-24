# Connection packets

Server-to-client records of the status, login and configuration phases: the server-list answer, the login handshake and the registry and feature sync before play (API 11). They arrive through `PacketReceiveEvent` like play packets and none of them can be sent; the server-list ping fires them on a separate connection — [Packets](../packets.md).

```kotlin
on<PacketReceiveEvent> { e ->
    val packet = e.packet()
    if (packet !is S2CStatusResponsePacket) return@on

    val players = packet.players() ?: return@on
    log.info("${packet.description()}: ${players.online()}/${players.max()}")
}
```

## S2CCodeOfConductPacket

Configuration: the server's code of conduct the player has to accept. (API 11)

| Component | Type | Description |
|---|---|---|
| `codeOfConduct()` | `String` | code of conduct text (API 11) |

## S2CCustomQueryPacket

Login: plugin query; vanilla answers that it did not understand it. (API 11)

| Component | Type | Description |
|---|---|---|
| `transactionId()` | `int` | id the answer has to carry (API 11) |
| `channel()` | `String` | namespaced query channel id (API 11) |
| `data()` | `byte[]` | payload bytes after the channel id, empty when the client discarded them (API 11) |

## S2CFinishConfigurationPacket

Configuration: the server ends the phase and the connection moves to play. No components. (API 11)

## S2CKeyPacket

Login: the server's encryption request. (API 11)

| Component | Type | Description |
|---|---|---|
| `serverId()` | `String` | server id, at most 20 characters (API 11) |
| `publicKey()` | `byte[]` | X.509-encoded RSA public key of the server (API 13) |
| `challenge()` | `byte[]` | random bytes the client sends back encrypted (API 13) |
| `shouldAuthenticate()` | `boolean` | client authenticates with the session service first (API 11) |

## S2CLoginDisconnectPacket

Login: the server refuses the login. (API 11)

| Component | Type | Description |
|---|---|---|
| `reason()` | `Text` | disconnect reason (API 11) |

## S2CLoginFinishedPacket

Login: the login succeeded and the connection moves to configuration. (API 11)

| Component | Type | Description |
|---|---|---|
| `gameProfile()` | `GameProfile` | the player's profile as the server sees it — [Screen and chat packets](s2c-screens.md#gameprofile) (API 11) |
| `sessionId()` | `String` | session uuid string for telemetry (API 11) |

## S2CPongResponsePacket

Status and play: answer to a ping request. (API 11)

| Component | Type | Description |
|---|---|---|
| `time()` | `long` | value from the request, echoed back (API 11) |

## S2CRegistryDataPacket

Configuration: entries of one synchronized registry. (API 11)

| Component | Type | Description |
|---|---|---|
| `registry()` | `String` | namespaced registry id, e.g. `minecraft:dimension_type` (API 11) |
| `entries()` | `List<Entry>` | registry entries in network id order (API 11) |

### S2CRegistryDataPacket.Entry

One registry entry (API 11).

| Component | Type | Description |
|---|---|---|
| `id()` | `String` | namespaced entry id (API 11) |
| `data()` | `String?` | entry as SNBT, null when taken from a known pack (API 11) |

## S2CResetChatPacket

Configuration: the server clears the chat log. No components. (API 11)

## S2CSelectKnownPacks

Configuration: data packs the server can skip sending when the client has them. (API 11)

| Component | Type | Description |
|---|---|---|
| `knownPacks()` | `List<KnownPack>` | packs the server offers (API 11) |

### KnownPack

Shared with `C2SSelectKnownPacks` (API 11).

| Component | Type | Description |
|---|---|---|
| `namespace()` | `String` | pack namespace, `minecraft` for vanilla packs (API 11) |
| `id()` | `String` | pack id (API 11) |
| `version()` | `String` | pack version string (API 11) |

## S2CSetupCompressionPacket

Login: packet compression is switched on. (API 11)

| Component | Type | Description |
|---|---|---|
| `compressionThreshold()` | `int` | packets from this size in bytes are compressed, negative disables (API 11) |

## S2CStatusResponsePacket

Status: the server-list answer. (API 11)

| Component | Type | Description |
|---|---|---|
| `description()` | `Text` | MOTD (API 11) |
| `players()` | `Players?` | player counts and sample, null when hidden (API 11) |
| `version()` | `Version?` | server version, null when not sent (API 11) |
| `favicon()` | `byte[]?` | PNG server icon, null when none (API 11) |
| `enforcesSecureChat()` | `boolean` | server requires signed chat (API 11) |

### S2CStatusResponsePacket.Players

| Component | Type | Description |
|---|---|---|
| `max()` | `int` | player limit (API 11) |
| `online()` | `int` | players online (API 11) |
| `sample()` | `List<NameAndId>` | players shown on hover (API 11) |

### S2CStatusResponsePacket.NameAndId

| Component | Type | Description |
|---|---|---|
| `id()` | `String` | player uuid string (API 11) |
| `name()` | `String` | player name (API 11) |

### S2CStatusResponsePacket.Version

| Component | Type | Description |
|---|---|---|
| `name()` | `String` | version name as shown in the list (API 11) |
| `protocol()` | `int` | protocol version number (API 11) |

## S2CUpdateEnabledFeaturesPacket

Configuration: feature flags enabled on the server. (API 11)

| Component | Type | Description |
|---|---|---|
| `features()` | `List<String>` | namespaced feature flag ids (API 11) |
