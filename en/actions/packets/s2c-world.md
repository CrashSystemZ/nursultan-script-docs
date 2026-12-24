# World packets

Server-to-client records about blocks, chunks, light, the world border, time, weather, sounds, particles and explosions. Every one arrives through `PacketReceiveEvent.packet()`; positions are in blocks, chunk coordinates are blocks/16, rotations are degrees and ticks run 20 per second — threads, cancelling and what a decode drops are on [Packets](../packets.md).

```kotlin
on<PacketReceiveEvent> { e ->
    val packet = e.packet()
    if (packet !is S2CBlockUpdatePacket) return@on

    // a block somewhere turned into air
    if (packet.block() == "minecraft:air") log("${packet.x()} ${packet.y()} ${packet.z()}")
}
```

## S2CAddTransientBlockPacket

Client-only block shown for a short time, never placed in the world (API 11).

| Component | Type | Description |
|---|---|---|
| `x()` | `int` | block x (API 11) |
| `y()` | `int` | block y (API 11) |
| `z()` | `int` | block z (API 11) |
| `block()` | `String` | namespaced id of the shown block (API 11) |
| `state()` | `String` | full block state, e.g. `minecraft:oak_stairs[facing=north]` (API 11) |

## S2CBlockBreakingProgressPacket

Break-progress overlay for a block another entity is mining.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | network id of the mining entity |
| `x()` | `int` | block x |
| `y()` | `int` | block y |
| `z()` | `int` | block z |
| `progress()` | `int` | break stage 0..9, anything outside clears the overlay |

## S2CBlockEntityUpdatePacket

Block entity data for one position.

| Component | Type | Description |
|---|---|---|
| `x()` | `int` | block x |
| `y()` | `int` | block y |
| `z()` | `int` | block z |
| `type()` | `String` | namespaced block entity type id |
| `nbt()` | `String` | SNBT payload, `""` when the packet carried none |

## S2CBlockEventPacket

Block action — note block ping, chest lid, piston push, bell ring.

| Component | Type | Description |
|---|---|---|
| `x()` | `int` | block x |
| `y()` | `int` | block y |
| `z()` | `int` | block z |
| `type()` | `int` | block-specific action id |
| `data()` | `int` | block-specific action parameter |
| `block()` | `String` | namespaced id of the block acted on |

## S2CBlockUpdatePacket

Single block change.

| Component | Type | Description |
|---|---|---|
| `x()` | `int` | block x |
| `y()` | `int` | block y |
| `z()` | `int` | block z |
| `block()` | `String` | namespaced id of the new block |
| `state()` | `String` | full block state, e.g. `minecraft:oak_stairs[facing=north]` (API 11) |

## S2CBlockValueDebugPacket

Debug block-value push.

| Component | Type | Description |
|---|---|---|
| `x()` | `int` | block x |
| `y()` | `int` | block y |
| `z()` | `int` | block z |
| `subscription()` | `String` | namespaced debug subscription id (API 11) |
| `value()` | `byte[]?` | value in the subscription's wire encoding, null removes it (API 11) |

## S2CChunkBiomeDataPacket

Biome-only resend for loaded chunks.

| Component | Type | Description |
|---|---|---|
| `chunkBiomeData()` | `List<ChunkBiomeData>` | one entry per resent chunk (API 11) |

### S2CChunkBiomeDataPacket.ChunkBiomeData

Biomes of one chunk (API 11).

| Component | Type | Description |
|---|---|---|
| `chunkX()` | `int` | chunk x, blocks/16 (API 11) |
| `chunkZ()` | `int` | chunk z, blocks/16 (API 11) |
| `buffer()` | `byte[]` | raw biome palettes of every section, bottom up (API 11) |

## S2CChunkDataPacket

Full chunk send with its light.

| Component | Type | Description |
|---|---|---|
| `chunkX()` | `int` | chunk x, blocks/16 |
| `chunkZ()` | `int` | chunk z, blocks/16 |
| `chunkData()` | `ChunkData` | heightmaps, sections and block entities (API 11) |
| `lightData()` | `LightUpdateData` | light of the chunk — [LightUpdateData](#lightupdatedata) (API 11) |

### S2CChunkDataPacket.ChunkData

Chunk contents (API 11).

| Component | Type | Description |
|---|---|---|
| `heightmaps()` | `Map<HeightmapType, long[]>` | packed heightmaps sent to the client — [Packet enums](enums.md) (API 11) |
| `buffer()` | `byte[]` | raw serialized sections, bottom up (API 11) |
| `blockEntities()` | `List<BlockEntityInfo>` | block entities in the chunk (API 11) |

### S2CChunkDataPacket.BlockEntityInfo

One block entity of a chunk send (API 11).

| Component | Type | Description |
|---|---|---|
| `x()` | `int` | absolute block x (API 11) |
| `y()` | `int` | absolute block y (API 11) |
| `z()` | `int` | absolute block z (API 11) |
| `type()` | `String` | namespaced block entity type id (API 11) |
| `nbt()` | `String` | SNBT payload, `""` when the packet carried none (API 11) |

## S2CChunkDeltaUpdatePacket

Several block changes inside one 16x16x16 chunk section.

| Component | Type | Description |
|---|---|---|
| `sectionX()` | `int` | section x, blocks/16 (API 11) |
| `sectionY()` | `int` | section y, blocks/16 (API 11) |
| `sectionZ()` | `int` | section z, blocks/16 (API 11) |
| `blocks()` | `List<BlockChange>` | changed blocks, positions already absolute |

### S2CChunkDeltaUpdatePacket.BlockChange

One block change inside a chunk-delta update.

| Component | Type | Description |
|---|---|---|
| `x()` | `int` | absolute block x |
| `y()` | `int` | absolute block y |
| `z()` | `int` | absolute block z |
| `block()` | `String` | namespaced id of the new block |
| `state()` | `String` | full block state, e.g. `minecraft:oak_stairs[facing=north]` (API 11) |
| `air()` | `boolean` | the new state is air |

## S2CChunkLoadDistancePacket

Server-side view distance change.

| Component | Type | Description |
|---|---|---|
| `distance()` | `int` | view distance in chunks |

## S2CChunkRenderDistanceCenterPacket

New center chunk for chunk loading.

| Component | Type | Description |
|---|---|---|
| `chunkX()` | `int` | center chunk x |
| `chunkZ()` | `int` | center chunk z |

## S2CChunkSentPacket

End of a chunk batch; answered with `C2SAcknowledgeChunksPacket`.

| Component | Type | Description |
|---|---|---|
| `batchSize()` | `int` | number of chunks in the finished batch |

## S2CChunkValueDebugPacket

Debug chunk-value push.

| Component | Type | Description |
|---|---|---|
| `chunkX()` | `int` | chunk x |
| `chunkZ()` | `int` | chunk z |
| `subscription()` | `String` | namespaced debug subscription id (API 11) |
| `value()` | `byte[]?` | value in the subscription's wire encoding, null removes it (API 11) |

## S2CDifficultyPacket

World difficulty sync.

| Component | Type | Description |
|---|---|---|
| `difficulty()` | `Difficulty?` | current difficulty, null when the constant is unmapped |
| `difficultyLocked()` | `boolean` | difficulty is locked |

## S2CExplosionPacket

Explosion effect and the player's knockback.

| Component | Type | Description |
|---|---|---|
| `x()` | `double` | explosion center x in blocks |
| `y()` | `double` | explosion center y in blocks |
| `z()` | `double` | explosion center z in blocks |
| `radius()` | `float` | explosion radius in blocks |
| `blockCount()` | `int` | number of blocks destroyed |
| `playerKnockbackX()` | `Double?` | x pushed onto the player's velocity, blocks per tick, null without knockback (API 13) |
| `playerKnockbackY()` | `Double?` | y pushed onto the player's velocity, blocks per tick, null without knockback (API 13) |
| `playerKnockbackZ()` | `Double?` | z pushed onto the player's velocity, blocks per tick, null without knockback (API 13) |
| `explosionParticle()` | `String` | namespaced particle type at the center (API 11) |
| `explosionParticleOptions()` | `String` | the center particle as SNBT, `type` included (API 11) |
| `explosionSound()` | `String` | namespaced sound event id (API 11) |
| `explosionSoundRange()` | `Float?` | fixed hearing range in blocks, null scales with volume (API 11) |
| `blockParticles()` | `List<ExplosionParticleInfo>` | weighted pool for the destroyed-block particles (API 11) |
| `playSound()` | `boolean` | the client plays the explosion sound (API 13) |

### S2CExplosionPacket.ExplosionParticleInfo

One weighted entry of the block-particle pool (API 11).

| Component | Type | Description |
|---|---|---|
| `particle()` | `String` | namespaced particle type (API 11) |
| `particleOptions()` | `String` | the particle as SNBT, `type` included (API 11) |
| `scaling()` | `float` | spread scale, 1.0 is nominal (API 11) |
| `speed()` | `float` | speed multiplier, 1.0 is nominal (API 11) |
| `weight()` | `int` | pick weight inside the pool (API 11) |

## S2CGameJoinPacket

Initial join info for the play phase.

| Component | Type | Description |
|---|---|---|
| `playerEntityId()` | `int` | the local player's entity network id |
| `hardcore()` | `boolean` | hardcore world |
| `dimensionIds()` | `List<String>` | namespaced ids of every dimension on the server |
| `maxPlayers()` | `int` | advertised player slot count |
| `viewDistance()` | `int` | server view distance in chunks |
| `simulationDistance()` | `int` | server simulation distance in chunks |
| `reducedDebugInfo()` | `boolean` | the F3 screen is reduced |
| `showDeathScreen()` | `boolean` | show the death screen instead of respawning at once |
| `doLimitedCrafting()` | `boolean` | crafting needs a recipe-book unlock |
| `spawnInfo()` | `CommonPlayerSpawnInfo` | dimension and game mode — [CommonPlayerSpawnInfo](#commonplayerspawninfo) (API 11) |
| `onlineMode()` | `boolean` | server authenticates players with Mojang (API 11) |
| `enforcesSecureChat()` | `boolean` | server requires signed chat |

## S2CGameRuleValuesPacket

Game rule values for the in-world game rules screen (API 11).

| Component | Type | Description |
|---|---|---|
| `values()` | `Map<String, String>` | namespaced game rule id to its value as text (API 11) |

## S2CGameStateChangePacket

Game-state change: weather, game mode, win screen, demo, respawn rules.

| Component | Type | Description |
|---|---|---|
| `event()` | `int` | vanilla event id 0..13 (API 11) |
| `value()` | `float` | event-specific: game mode id, rain level 0..1, demo screen id |

Event ids: 0 no respawn block, 1 start raining, 2 stop raining, 3 change game mode, 4 win game, 5 demo event, 6 arrow hit sound, 7 rain level, 8 thunder level, 9 puffer fish sting, 10 elder guardian effect, 11 immediate respawn, 12 limited crafting, 13 level chunks load start.

## S2CGameTestHighlightPosPacket

Game-test debug position highlight.

| Component | Type | Description |
|---|---|---|
| `absoluteX()` | `int` | world-space x |
| `absoluteY()` | `int` | world-space y |
| `absoluteZ()` | `int` | world-space z |
| `relativeX()` | `int` | x relative to the test structure origin |
| `relativeY()` | `int` | y relative to the test structure origin |
| `relativeZ()` | `int` | z relative to the test structure origin |

## S2CLightUpdatePacket

Light update for one chunk column.

| Component | Type | Description |
|---|---|---|
| `chunkX()` | `int` | chunk x |
| `chunkZ()` | `int` | chunk z |
| `lightData()` | `LightUpdateData` | changed light sections — [LightUpdateData](#lightupdatedata) (API 11) |

## S2CMapUpdatePacket

Filled-map update.

| Component | Type | Description |
|---|---|---|
| `mapId()` | `int` | numeric map id |
| `scale()` | `byte` | zoom level 0..4, 0 is one block per pixel |
| `locked()` | `boolean` | locked in a cartography table |
| `decorations()` | `List<MapDecoration>?` | full icon list, null keeps the current icons (API 11) |
| `colorPatch()` | `MapPatch?` | changed pixel rectangle, null when no pixels changed (API 11) |

### S2CMapUpdatePacket.MapDecoration

One map icon (API 11).

| Component | Type | Description |
|---|---|---|
| `type()` | `String` | namespaced map decoration type id (API 11) |
| `x()` | `byte` | icon x, -128..127 across the map (API 11) |
| `y()` | `byte` | icon y, -128..127 across the map (API 11) |
| `rot()` | `byte` | rotation 0..15 in 22.5 degree steps (API 11) |
| `name()` | `Text?` | label, null when unnamed (API 11) |

### S2CMapUpdatePacket.MapPatch

Rectangle of map pixels (API 11).

| Component | Type | Description |
|---|---|---|
| `startX()` | `int` | left pixel column, 0..127 (API 11) |
| `startY()` | `int` | top pixel row, 0..127 (API 11) |
| `width()` | `int` | rectangle width in pixels (API 11) |
| `height()` | `int` | rectangle height in pixels (API 11) |
| `mapColors()` | `byte[]` | map colour ids, row by row, width × height (API 11) |

## S2CParticlePacket

Particle spawn request.

| Component | Type | Description |
|---|---|---|
| `particle()` | `String` | namespaced particle type id (API 11) |
| `particleOptions()` | `String` | the particle as SNBT, `type` included (API 11) |
| `forceSpawn()` | `boolean` | ignores the client's particle distance limit |
| `important()` | `boolean` | spawns even on the lowest particle setting |
| `x()` | `double` | spawn center x in blocks |
| `y()` | `double` | spawn center y in blocks |
| `z()` | `double` | spawn center z in blocks |
| `offsetX()` | `float` | spread on x in blocks |
| `offsetY()` | `float` | spread on y in blocks |
| `offsetZ()` | `float` | spread on z in blocks |
| `maxSpeedX()` | `float` | speed bound on x in blocks per tick (API 11) |
| `maxSpeedY()` | `float` | speed bound on y in blocks per tick (API 11) |
| `maxSpeedZ()` | `float` | speed bound on z in blocks per tick (API 11) |
| `count()` | `int` | particle count; 0 spawns one with velocity offset × max speed |
| `randomizationType()` | `ParticleRandomizationType?` | how spread and speed are rolled — [Packet enums](enums.md) (API 11) |

`DEFAULT` rolls gaussian offsets and gaussian speeds; the alternative types roll uniform offsets 0..offset and use the max speed as is, `ALTERNATIVE_WITH_SPEED` scaling it by a uniform 0..1.

## S2CPlaySoundFromEntityPacket

Sound anchored to an entity.

| Component | Type | Description |
|---|---|---|
| `sound()` | `String` | namespaced sound event id |
| `soundRange()` | `Float?` | fixed hearing range in blocks, null scales with volume (API 11) |
| `category()` | `SoundCategory?` | mixer channel, null when the constant is unmapped |
| `entityId()` | `int` | source entity network id |
| `volume()` | `float` | volume multiplier, 1.0 is nominal |
| `pitch()` | `float` | pitch multiplier, 1.0 is nominal |
| `seed()` | `long` | random seed picking the sound variant |

## S2CPlaySoundPacket

Positional sound.

| Component | Type | Description |
|---|---|---|
| `sound()` | `String` | namespaced sound event id |
| `soundRange()` | `Float?` | fixed hearing range in blocks, null scales with volume (API 11) |
| `category()` | `SoundCategory?` | mixer channel, null when the constant is unmapped |
| `x()` | `double` | sound x in blocks, wire value is 1/8-block fixed point |
| `y()` | `double` | sound y in blocks |
| `z()` | `double` | sound z in blocks |
| `volume()` | `float` | volume multiplier, 1.0 is nominal |
| `pitch()` | `float` | pitch multiplier, 1.0 is nominal |
| `seed()` | `long` | random seed picking the sound variant |

## S2CSimulationDistancePacket

Server simulation distance change.

| Component | Type | Description |
|---|---|---|
| `simulationDistance()` | `int` | simulation distance in chunks |

## S2CStartChunkSendPacket

Start of a chunk batch; no components.

## S2CStopSoundPacket

Stops playing sounds.

| Component | Type | Description |
|---|---|---|
| `soundId()` | `String?` | namespaced sound event id, null stops the whole category |
| `category()` | `SoundCategory?` | mixer channel, null means every category |

## S2CTestInstanceBlockStatusPacket

Test instance block status report.

| Component | Type | Description |
|---|---|---|
| `status()` | `Text` | status message (API 11) |
| `sizeX()` | `Integer?` | test area size x in blocks, null when the packet carries no size |
| `sizeY()` | `Integer?` | test area size y in blocks, null when the packet carries no size |
| `sizeZ()` | `Integer?` | test area size z in blocks, null when the packet carries no size |

## S2CTickStepPacket

How many ticks to step while the world is frozen.

| Component | Type | Description |
|---|---|---|
| `tickSteps()` | `int` | remaining ticks to step |

## S2CUnloadChunkPacket

Chunk removed from the client world.

| Component | Type | Description |
|---|---|---|
| `chunkX()` | `int` | chunk x |
| `chunkZ()` | `int` | chunk z |

## S2CUpdateTickRatePacket

Server tick rate and freeze state.

| Component | Type | Description |
|---|---|---|
| `tickRate()` | `float` | ticks per second, vanilla default 20 |
| `isFrozen()` | `boolean` | world ticking is frozen |

## S2CWaypointPacket

Locator-bar waypoint change.

| Component | Type | Description |
|---|---|---|
| `operation()` | `WaypointOperation?` | track, update or untrack, null when unmapped |
| `uuid()` | `String?` | waypoint uuid, null when it has a name id (API 11) |
| `name()` | `String?` | waypoint name id, null when it has a uuid (API 11) |
| `iconStyle()` | `String` | namespaced waypoint style asset id (API 11) |
| `iconColor()` | `Integer?` | icon colour as RGB, null uses the default (API 11) |
| `type()` | `TrackedWaypointType` | which position fields are set — [Packet enums](enums.md) (API 11) |
| `x()` | `Integer?` | block x, set for `VEC3I` (API 11) |
| `y()` | `Integer?` | block y, set for `VEC3I` (API 11) |
| `z()` | `Integer?` | block z, set for `VEC3I` (API 11) |
| `chunkX()` | `Integer?` | chunk x, set for `CHUNK` (API 11) |
| `chunkZ()` | `Integer?` | chunk z, set for `CHUNK` (API 11) |
| `angle()` | `Float?` | azimuth in radians, set for `AZIMUTH` (API 11) |

## S2CWorldBorderCenterChangedPacket

World border center moved.

| Component | Type | Description |
|---|---|---|
| `centerX()` | `double` | border center x in blocks |
| `centerZ()` | `double` | border center z in blocks |

## S2CWorldBorderInitializePacket

Full world border state, sent on join.

| Component | Type | Description |
|---|---|---|
| `centerX()` | `double` | border center x in blocks |
| `centerZ()` | `double` | border center z in blocks |
| `size()` | `double` | current border diameter in blocks |
| `sizeLerpTarget()` | `double` | target border diameter in blocks |
| `sizeLerpTime()` | `long` | interpolation duration in ticks |
| `maxRadius()` | `int` | absolute world border limit in blocks |
| `warningBlocks()` | `int` | warning overlay distance in blocks |
| `warningTime()` | `int` | warning overlay lead time in ticks |

## S2CWorldBorderInterpolateSizePacket

World border starts resizing over time.

| Component | Type | Description |
|---|---|---|
| `size()` | `double` | current diameter in blocks |
| `sizeLerpTarget()` | `double` | target diameter in blocks |
| `sizeLerpTime()` | `long` | interpolation duration in ticks |

## S2CWorldBorderSizeChangedPacket

World border resized instantly.

| Component | Type | Description |
|---|---|---|
| `sizeLerpTarget()` | `double` | new diameter in blocks |

## S2CWorldBorderWarningBlocksChangedPacket

World border warning distance changed.

| Component | Type | Description |
|---|---|---|
| `warningBlocks()` | `int` | warning overlay distance in blocks |

## S2CWorldBorderWarningTimeChangedPacket

World border warning lead time changed.

| Component | Type | Description |
|---|---|---|
| `warningTime()` | `int` | warning overlay lead time in ticks |

## S2CWorldEventPacket

World event — block break sound and particles, door, portal, dispenser.

| Component | Type | Description |
|---|---|---|
| `eventId()` | `int` | vanilla WorldEvents id |
| `x()` | `int` | event block x |
| `y()` | `int` | event block y |
| `z()` | `int` | event block z |
| `data()` | `int` | event-specific parameter, often a packed block state id |
| `global()` | `boolean` | audible across the dimension regardless of distance |

## S2CWorldTimeUpdatePacket

World time sync: game time plus the world clocks that changed.

| Component | Type | Description |
|---|---|---|
| `time()` | `long` | total world age in ticks |
| `clockUpdates()` | `Map<String, ClockNetworkState>` | namespaced world clock id to its state, e.g. `minecraft:overworld` (API 11) |

### S2CWorldTimeUpdatePacket.ClockNetworkState

State of one world clock (API 11).

| Component | Type | Description |
|---|---|---|
| `totalTicks()` | `long` | clock time in ticks (API 11) |
| `partialTick()` | `float` | fraction of the current tick, 0..1 (API 11) |
| `rate()` | `float` | clock ticks per game tick, 0 is paused (API 11) |

## CommonPlayerSpawnInfo

Dimension and game mode sent on join and respawn; field of `S2CGameJoinPacket` and `S2CPlayerRespawnPacket` (API 11).

| Component | Type | Description |
|---|---|---|
| `dimensionType()` | `String` | namespaced dimension type id (API 11) |
| `dimension()` | `String` | namespaced dimension id (API 11) |
| `seed()` | `long` | hashed world seed (API 13) |
| `gameMode()` | `GameMode?` | current game mode, null when the constant is unmapped (API 11) |
| `previousGameMode()` | `GameMode?` | game mode before the last change, null when none (API 11) |
| `isDebug()` | `boolean` | debug world (API 13) |
| `isFlat()` | `boolean` | superflat world (API 11) |
| `lastDeathLocation()` | `GlobalPos?` | where the player last died, null when never (API 11) |
| `portalCooldown()` | `int` | remaining portal cooldown in ticks (API 11) |
| `seaLevel()` | `int` | sea level y of the dimension (API 11) |

## GlobalPos

Block position in a named dimension (API 11).

| Component | Type | Description |
|---|---|---|
| `dimension()` | `String` | namespaced dimension id (API 11) |
| `x()` | `int` | block x (API 11) |
| `y()` | `int` | block y (API 11) |
| `z()` | `int` | block z (API 11) |

## LightUpdateData

Light sections of one chunk column; field of `S2CChunkDataPacket` and `S2CLightUpdatePacket` (API 11).

| Component | Type | Description |
|---|---|---|
| `skyYMask()` | `BitSet` | light sections with sky light data sent (API 11) |
| `blockYMask()` | `BitSet` | light sections with block light data sent (API 11) |
| `emptySkyYMask()` | `BitSet` | light sections whose sky light is all zero (API 11) |
| `emptyBlockYMask()` | `BitSet` | light sections whose block light is all zero (API 11) |
| `skyUpdates()` | `List<byte[]>` | 2048-byte nibble arrays, one per `skyYMask` bit (API 11) |
| `blockUpdates()` | `List<byte[]>` | 2048-byte nibble arrays, one per `blockYMask` bit (API 11) |

Bit 0 of every mask is the light section just below the world's lowest block section.
