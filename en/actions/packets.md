# Packets

A packet event hands you one Minecraft protocol packet decoded into a Java record. Packet events fire on the network thread, not the client thread, and the record is a flat snapshot: only what its accessors expose survived the decode.

```kotlin
on<PacketReceiveEvent> { e ->
    val packet = e.packet()
    if (packet !is S2CGameMessagePacket || packet.overlay()) return@on
    if (!packet.content().string().contains("duel")) return@on

    onClientThread { chat.sendToServer("/next") }
}
```

## Two threads

| Method | Type | Description |
|---|---|---|
| `onClientThread(action)` | `Unit` | queues the action on the client thread, skipped when the script is off by then — [Timers and tasks](../extras/tasks.md#getting-onto-the-client-thread) |
| `client.onClientThread()` | `boolean` | true when the caller already runs on the client thread — [Timers and tasks](../extras/tasks.md#getting-onto-the-client-thread) |

Reading the record's accessors off the client thread is safe.
`interaction`, `raycast`, `rotations.apply`, inventory and container writes, `world.blockEntitiesIn` and `world.removeEntity` throw [`ScriptThreadException`](../extras/limits.md#exceptions) off it; `packets.send` returns `false`.

## Receiving

| Method | Type | Description |
|---|---|---|
| `PacketReceiveEvent.packet()` | `S2CPacket` | decoded clientbound packet, never null in a handler — [Event list](../events/reference.md) |
| `PacketSendEvent.packet()` | `C2SPacket` | decoded serverbound packet, never null in a handler — [Event list](../events/reference.md) |

Only packets the client has a decoder for reach a handler; anything else fires nothing, and a decode failure is logged once per packet class.
A bundle fires first as `S2CBundlePacket`, then each sub-packet fires separately (API 13).

### Packet, S2CPacket, C2SPacket

| Method | Type | Description |
|---|---|---|
| `Packet` | `interface` | root marker of every packet record, declares no members |
| `S2CPacket` | `interface` | server-to-client marker, extends `Packet` |
| `C2SPacket` | `interface` | client-to-server marker, extends `Packet`; the type `send` takes |

`nursultan.packet.*`, `nursultan.packet.c2s.*` and `nursultan.packet.s2c.*` are default imports, so record and enum names need no `import` line.

## Cancelling

| Method | Type | Description |
|---|---|---|
| `PacketReceiveEvent.cancel()` | `void` | Minecraft never handles that packet |
| `PacketSendEvent.cancel()` | `void` | the packet never leaves the client |

Cancelling a received sub-packet inside a bundle removes it from the bundle; cancelling the `S2CBundlePacket` drops the whole bundle (API 13).
Both events ignore `EventOptions` — `priority` and `ignoreCancelled` alike.

## Holding

| Method | Type | Description |
|---|---|---|
| `PacketReceiveEvent.hold()` | `HeldPacket?` | puts the packet off until `release()`, null when it cannot (API 18) |
| `held.packet()` | `S2CPacket` | the held packet (API 18) |
| `held.release()` | `void` | hands the packet to the game, from any thread; a repeated call does nothing (API 18) |

Packets are applied in the order of the `release()` calls, and packets that are not held pass the held ones. The handler that held a packet does not get it again, nor the packets inside a held `S2CBundlePacket`; other scripts see the packet after `release()`.
`S2CGameJoinPacket`, `S2CPlayerRespawnPacket`, `S2CEnterReconfigurationPacket`, `S2CDisconnectPacket` and everything outside the play phase cannot be held. Before a world change and when the script is switched off everything held is applied, after a disconnect it is dropped.

## Sending

| Method | Type | Description |
|---|---|---|
| `packets.send(packet)` | `boolean` | sends the record as a vanilla packet; false off the client thread, without a player or network handler, on a null or observe-only record, or when a field could not be converted (main thread only) |
| `packets.sendSequenced(packet)` | `boolean` | sends through the interaction manager, which fills in the server sequence number; same false conditions plus a missing world or interaction manager (main thread only) |

`packets` is `game.packets()`; a refused send warns once per packet class in the script console. `send` reuses the record's own `sequence` field, `sendSequenced` replaces it.
A packet sent from a script goes out through the same connection call, so it fires `PacketSendEvent` again.

## Fidelity

| Minecraft type | In the record | Note |
|---|---|---|
| `ItemStack`, `ItemStackTemplate` | `String` + `int` + `String` | registry id, count and the component patch as SNBT, `!id` keys for removed defaults (API 11) |
| `ItemCost` | `String` + `int` + `String` | registry id, count and the exact-match component predicate as SNBT (API 11) |
| `Component` | `Text` | the whole component with style, events and children — [Styled text](../ui/text.md) (API 11) |
| `Identifier` | `String` | `namespace:path` |
| `UUID` | `String` | `toString()` |
| `NbtCompound` | `String` | SNBT text, `""` when the packet carried none |
| `Instant` | `long` | epoch milliseconds (API 11) |
| `PublicKey` | `byte[]` | X.509 encoding (API 11) |
| `BlockState` | `String` + `String` | block id and the state string `id[property=value,...]` (API 11) |
| `Holder`, registry entry | `String` | namespaced registry id, `[unregistered]` for an inline value (API 11) |
| `Holder<ChatType>` | `String` + `String?` | chat type id and, for an inline type, its SNBT from `ChatType.DIRECT_CODEC` (API 11) |
| `ParticleOptions` | `String` + `String` | particle type id and the whole particle as SNBT, `type` included (API 11) |
| `RecipeDisplay`, `SlotDisplay`, `Holder<Dialog>`, `Style`, command argument, custom suggestion | `String` | SNBT written by the type's vanilla codec with the connection's registries (API 11) |
| `Holder<SoundEvent>` | `String` + `Float?` | sound event id and its fixed hearing range, null when none (API 11) |
| debug subscription value, tracked entity data, custom payload | `byte[]` | bytes as vanilla writes them to the wire, the type has no other codec (API 11) |
| `byte[]`, `BitSet` | `byte[]`, `java.util.BitSet` | copied as they are (API 11) |
| enum constant | script enum | matched by constant name — [Packet enums](packets/enums.md) |

A vanilla constant with no script twin decodes to `null` and logs one warning; a script constant with no vanilla twin makes the whole send fail.

## The reference

| Page | Contents |
|---|---|
| [Packets you can send](packets/c2s.md) | 78 client-to-server records, every phase; 56 sendable, 22 observe-only |
| [Entity packets](packets/s2c-entities.md) | spawning, movement, rotation, velocity, damage, effects, equipment, attributes, tracked data |
| [World packets](packets/s2c-world.md) | blocks, chunks, light, world border, time, weather, sounds, particles, explosions |
| [Screen and chat packets](packets/s2c-screens.md) | screen handlers, inventories, trades, recipe book, chat, titles, tab list, scoreboard |
| [Connection packets](packets/s2c-connection.md) | status, login and configuration phases (API 11) |
| [Packet enums](packets/enums.md) | 46 enums, 234 constants used as record field types |

Packet records mirror the Minecraft protocol of the client they ship with (26.3) — the only part of the API tied to the game version; a Minecraft update can rename or reshape a record.
The client rewrites `.sdk/` on every launch, so the packets jar follows the client you develop against.
