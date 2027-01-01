# API versions

`ApiVersion.CURRENT` is 18. `requireApi(n)` fails the script at load when the running client is older; it cannot rescue a compile error, because a name that does not exist on the older SDK never compiles in the first place.

```kotlin
requireApi(2)

name("Mesh demo")

// gpu arrived in API 2; on a v1 client this file refuses to load
val format = gpu.format(VertexAttribute.floats("pos", 3), VertexAttribute.color("color"))
val mesh = gpu.indexedMesh(format)
```

## Requiring a version

| Method | Type | Description |
|---|---|---|
| `ApiVersion.CURRENT` | `int` | script API version of this client, currently 18 |
| `ApiVersion.require(minimum)` | `void` | static (throws `ScriptApiException` when `CURRENT` < `minimum`) |
| `requireApi(minimum)` | `Unit` | the DSL form of `ApiVersion.require` (throws `ScriptApiException` when `CURRENT` < `minimum`) |

`ApiVersion` has a private constructor: no instance, only the two static members, and the client appends `this client provides v18` to every `Unresolved reference` compile error.
Packet records follow the Minecraft version, not this number — see [Packets](../actions/packets.md).

## What each version added

### API 3

| Added in 3 | Documented on |
|---|---|
| `combat.explosionExposure(target, source)` | [Interaction](../actions/interaction.md) |
| `combat.explosionDamage(target, source, power)` | [Interaction](../actions/interaction.md) |
| `combat.explosionDamageTaken(target, source, power)` | [Interaction](../actions/interaction.md) |
| `combat.damageAfterArmor(target, damage)` | [Interaction](../actions/interaction.md) |
| `living.visibleEffects()` | [Entities and filters](../game/entities.md) |
| `block.collisionBoxes()` | [World and blocks](../game/world.md) |
| `block.outlineBoxes()` | [World and blocks](../game/world.md) |
| `world.blockCollisionsIn(box)` | [World and blocks](../game/world.md) |
| `world.isBlockSpaceFree(box)` | [World and blocks](../game/world.md) |
| `RenderItemEvent.translate(x, y, z)` | [Event list](../events/reference.md) |
| `RenderItemEvent.rotate(degrees, axisX, axisY, axisZ)` | [Event list](../events/reference.md) |
| `RenderItemEvent.rotateX(degrees)` | [Event list](../events/reference.md) |
| `RenderItemEvent.rotateY(degrees)` | [Event list](../events/reference.md) |
| `RenderItemEvent.rotateZ(degrees)` | [Event list](../events/reference.md) |
| `RenderItemEvent.scale(x, y, z)` | [Event list](../events/reference.md) |
| `RenderItemEvent.Matrix` | [Event list](../events/reference.md) |

### API 4

| Added in 4 | Documented on |
|---|---|
| `client.party()` | [How a script works](../start/lifecycle.md) |
| `party` | [Party messages](party.md) |
| `Party` | [Party messages](party.md) |
| `PartyChannel` | [Party messages](party.md) |
| `PartyMember` | [Party messages](party.md) |
| `PartyMessage` | [Party messages](party.md) |
| `PartyShapedMessage` | [Party messages](party.md) |
| `PartyMessageKind` | [Party messages](party.md) |
| `PartyFields` | [Party messages](party.md) |
| `PartyShape` | [Party messages](party.md) |
| `PartyShapeBuilder` | [Party messages](party.md) |
| `PartyField` | [Party messages](party.md) |
| `PartyFieldType` | [Party messages](party.md) |
| `PartyWire` | [Party messages](party.md) |
| `PartyStruct` | [Party messages](party.md) |
| `PartyShapedWriter` | [Party messages](party.md) |
| `PartyPayloadWriter` | [Party messages](party.md) |
| `PartyPayloadReader` | [Party messages](party.md) |
| `PartyTarget` | [Party messages](party.md) |
| `PartyTargetKind` | [Party messages](party.md) |
| `SenderRule` | [Party messages](party.md) |
| `PartySendResult` | [Party messages](party.md) |
| 43 `nursultan.dsl` party helpers — `shape`, the field builders, `send`, `publish`, the typed field readers | [Party messages](party.md) |
| `nursultan.party.*` as a default import | [Party messages](party.md) |
| `entity.isItem()` | [Entities and filters](../game/entities.md) |
| `entity.asItemEntity()` | [Entities and filters](../game/entities.md) |
| `ItemEntity` | [Entities and filters](../game/entities.md) |

### API 5

| Added in 5 | Documented on |
|---|---|
| `party.code()` | [Party messages](party.md) |
| `PartyMember.color()` | [Party messages](party.md) |
| `PartyMember.position()` | [Party messages](party.md) |
| `PartyMember.positionAge()` | [Party messages](party.md) |
| `player.serverSprinting()` | [Your player](../game/player.md) |
| `player.velocity(value)` | [Your player](../game/player.md) |
| `render.pushScissor(x, y, width, height)` | [2D render](../ui/render-2d.md) |
| `render.popScissor()` | [2D render](../ui/render-2d.md) |

### API 6

| Added in 6 | Documented on |
|---|---|
| `rotations.quantized(rotation)` | [Rotations](../actions/rotations.md) |
| `BackRotation` | [Rotations](../actions/rotations.md) |
| `BackRotation.step(from, to, tick)` | [Rotations](../actions/rotations.md) |
| `BackRotation.maxTicks()` | [Rotations](../actions/rotations.md) |
| `BackRotations` | [Rotations](../actions/rotations.md) |
| `BackRotations.SNAP` | [Rotations](../actions/rotations.md) |
| `BackRotations.INSTANT` | [Rotations](../actions/rotations.md) |
| `backRotation(maxTicks) { }` | [Rotations](../actions/rotations.md) |
| `rotations.locked()` | [Rotations](../actions/rotations.md) |
| `slots.hold(hotbarSlot)` | [Slots and armor](../actions/slots.md) |
| `slots.selected()` | [Slots and armor](../actions/slots.md) |
| `HeldSlot.holding()` | [Slots and armor](../actions/slots.md) |
| `interaction.useBlock(x, y, z, side, hand, hit)` | [Interaction](../actions/interaction.md) |
| `interaction.placeBlock(x, y, z, side, hand, hit)` | [Interaction](../actions/interaction.md) |
| `combat.explosionExposure(target, source, cover)` | [Interaction](../actions/interaction.md) |
| `combat.explosionDamage(target, source, power, cover)` | [Interaction](../actions/interaction.md) |
| `entity.serverPosition()` | [Entities and filters](../game/entities.md) |
| `entity.interpolating()` | [Entities and filters](../game/entities.md) |
| `world.canPlace(itemId, x, y, z)` | [World and blocks](../game/world.md) |
| `world.respawnAnchorWorks(x, y, z)` | [World and blocks](../game/world.md) |

### API 7

| Added in 7 | Documented on |
|---|---|
| `entity.yaw(value)` | [Entities and filters](../game/entities.md) |
| `entity.pitch(value)` | [Entities and filters](../game/entities.md) |
| `entity.velocity(value)` | [Entities and filters](../game/entities.md) |
| `entity.fallDistanceBlocks(value)` | [Entities and filters](../game/entities.md) |
| `entity.noClip()` | [Entities and filters](../game/entities.md) |
| `entity.noClip(value)` | [Entities and filters](../game/entities.md) |
| `render.blend()` | [2D render](../ui/render-2d.md) |
| `render.blend(mode)` | [2D render](../ui/render-2d.md) |
| `BlendMode.INVERT` | [Your own geometry](../ui/gpu.md) |
| `RotationOptions.lock()` | [Rotations](../actions/rotations.md) |
| `RotationOptions.lock(value)` | [Rotations](../actions/rotations.md) |
| `RotationOptions(priority, clientSide, strongCorrection, normalizeMouseMovement, backRotation, lock)` | [Rotations](../actions/rotations.md) |
| `interaction.pendingAck()` | [Interaction](../actions/interaction.md) |
| `world.blockPending(x, y, z)` | [World and blocks](../game/world.md) |

### API 8

| Added in 8 | Documented on |
|---|---|
| `client.theme()` | [How a script works](../start/lifecycle.md) |
| `client.language()` | [How a script works](../start/lifecycle.md) |
| `language` | [How a script works](../start/lifecycle.md) |
| `theme` | [2D render](../ui/render-2d.md) |
| `Theme` | [2D render](../ui/render-2d.md) |

### API 9

| Added in 9 | Documented on |
|---|---|
| `client.sound()` | [The assets folder](assets.md) |
| `sound` | [The assets folder](assets.md) |
| `Sound` | [The assets folder](assets.md) |
| `SoundHandle` | [The assets folder](assets.md) |
| `sound.play(path)` | [The assets folder](assets.md) |
| `sound.play(path, volume, pitch)` | [The assets folder](assets.md) |
| `sound.loop(path)` | [The assets folder](assets.md) |
| `sound.loop(path, volume, pitch)` | [The assets folder](assets.md) |
| `sound.stopAll()` | [The assets folder](assets.md) |

### API 10

| Added in 10 | Documented on |
|---|---|
| `world.hideEntity(entity)` | [World and blocks](../game/world.md) |
| `world.showEntity(entity)` | [World and blocks](../game/world.md) |
| `world.entityHidden(entity)` | [World and blocks](../game/world.md) |
| `world.captureModel(entity)` | [World and blocks](../game/world.md) |
| `EntityModel` | [World and blocks](../game/world.md) |
| `ModelCuboid` | [World and blocks](../game/world.md) |

### API 11

API 11 follows Minecraft 26.4: members whose vanilla counterpart was removed are gone, the rest behave as 26.4 does.

| Added in 11 | Documented on |
|---|---|
| `world.overworldClockTicks()` | [World and blocks](../game/world.md) |
| `world.defaultClockTicks()` | [World and blocks](../game/world.md) |
| `living.swingHand()` | [Entities and filters](../game/entities.md) |
| `living.swingAnimation()` | [Entities and filters](../game/entities.md) |
| `living.swingDurationTicks()` | [Entities and filters](../game/entities.md) |
| `shader.uniform(block)` | [Shaders](../ui/shaders.md) |
| `shader.sampler(name)` | [Shaders](../ui/shaders.md) |
| `shader.set(block, writer)` | [Shaders](../ui/shaders.md) |
| `UniformWriter` | [Shaders](../ui/shaders.md) |
| `gpu.instanceFormat(attributes...)` | [Your own geometry](../ui/gpu.md) |
| `VertexAttribute.name()` | [Your own geometry](../ui/gpu.md) |
| `@file:AllowHttp(urls)` | [HTTP requests](http.md) |
| `client.http()` | [HTTP requests](http.md) |
| `client.json()` | [HTTP requests](http.md) |
| `http` | [HTTP requests](http.md) |
| `json` | [HTTP requests](http.md) |
| `json { }` | [HTTP requests](http.md) |
| `Http` | [HTTP requests](http.md) |
| `HttpRequest` | [HTTP requests](http.md) |
| `HttpResponse` | [HTTP requests](http.md) |
| `Json` | [HTTP requests](http.md) |
| `JsonValue` | [HTTP requests](http.md) |
| `JsonObject` | [HTTP requests](http.md) |
| `JsonArray` | [HTTP requests](http.md) |

| Removed or changed in 11 | Documented on |
|---|---|
| `world.dayTimeTicks()` removed, use `world.overworldClockTicks()` | [World and blocks](../game/world.md) |
| `block.blocksMovement()` removed, vanilla uses block tags instead: `block.hasTag(tagId)` | [World and blocks](../game/world.md) |
| `block.pistonBehavior()` returns the 26.4 names | [World and blocks](../game/world.md) |
| `interaction.swing(hand)` replaced by `interaction.swing()` | [Interaction](../actions/interaction.md) |
| `interaction.attack(target)` swings like a vanilla attack and sends the punch packet | [Interaction](../actions/interaction.md) |
| `inventory.dropHeld(wholeStack)` goes through the vanilla drop key path | [Inventory and items](../game/inventory.md) |
| `living.swingTicks()` counts from 0 at swing start | [Entities and filters](../game/entities.md) |
| `living.dead()` is also true once the entity has died | [Entities and filters](../game/entities.md) |
| `entity.teamColor()` returns `Integer?`, null instead of -1 | [Entities and filters](../game/entities.md) |
| `team.color()` returns null instead of `reset` for a team without colour | [Server, scoreboard, tab list](../game/server.md) |
| `team.colorRgb()` returns `Integer?`, null instead of -1 | [Server, scoreboard, tab list](../game/server.md) |
| `CharEvent.mods()` removed | [Event list](../events/reference.md) |
| `SwingSpeedEvent` fires once per swing start | [Event list](../events/reference.md) |
| `KeyMods.SHIFT`, `CONTROL`, `ALT`, `SUPER` are the 26.4 masks 3, 192, 768, 3072 | [Keys and binds](../actions/keys.md) |
| `KeyEvent.mods()`, `bind.mods()`, `hotkey.mods()` carry 26.4 modifier masks | [Keys and binds](../actions/keys.md) |
| `keys.mouseDown(button)` takes 26.4 buttons 1..8: 1 left, 2 middle, 3 right | [Keys and binds](../actions/keys.md) |
| `Key.F25` removed, 26.4 has no F25 | [Keys and binds](../actions/keys.md) |
| shader GLSL is the 26.4 dialect: `layout(location)` on every in/out, std140 blocks, `gl_VertexIndex`; older sources fail to compile | [Shaders](../ui/shaders.md) |
| `shader.set(uniform, float)`, `set(uniform, x, y)`, `set(uniform, x, y, z)`, `set(uniform, x, y, z, w)`, `set(uniform, int)`, `set(uniform, boolean)`, `setArray`, `setMat4` removed, use a block and `shader.set(block, writer)` | [Shaders](../ui/shaders.md) |
| `shader.set(sampler, texture)` and `set(sampler, texture, filter, wrap)` need `shader.sampler(name)` and bind on every draw path | [Shaders](../ui/shaders.md) |
| `shader.ready()` turns true a few frames after the first draw, the compile runs off the render thread | [Shaders](../ui/shaders.md) |
| `shader.error()` carries the SPIR-V compiler's or the pipeline check's message | [Shaders](../ui/shaders.md) |
| the built-in vertex stage's uniforms are the `ScriptQuad` block, its outputs sit at locations 0..3 | [Shaders](../ui/shaders.md) |
| `VertexAttribute(count, type, normalized, instanced)` replaced by `VertexAttribute(name, count, type)`; `normalized()`, `instanced()`, `perInstance()` removed, use `gpu.instanceFormat` | [Your own geometry](../ui/gpu.md) |
| `VertexAttribute.floats(count)`, `ints(count)`, `color()` take the shader input name first | [Your own geometry](../ui/gpu.md) |
| `renderType.draw()` records into the running render event and returns `boolean`; `drawInstanced()` removed, `draw()` of an `instancedRenderType` draws instances | [Your own geometry](../ui/gpu.md) |
| `gpu.instancedRenderType(pipeline, mesh, verticesPerInstance)` needs an `instanceFormat` mesh and `verticesPerInstance` of 1 or more | [Your own geometry](../ui/gpu.md) |
| `DrawMode.LINES` and `LINE_STRIP` are 26.4 `DEBUG_LINES` and `DEBUG_LINE_STRIP`; `POINTS` needs `gl_PointSize` | [Your own geometry](../ui/gpu.md) |
| `DepthMode.TEST` and `TEST_AND_WRITE` test reversed-Z depth, greater or equal | [Your own geometry](../ui/gpu.md) |
| a mesh no longer needs the render thread for its first write | [Your own geometry](../ui/gpu.md) |
| uniform blocks per shader, samplers per shader and bytes per uniform block are limited | [Sandbox and limits](../extras/limits.md) |
| `texture.glId()` removed, 26.4 has no GL ids on Vulkan; `ready()` is true once uploaded | [2D render](../ui/render-2d.md#textures) |
| `user.avatarTextureId()` removed; `user.avatar()` is null when there is no avatar | [Your account](user.md) |
| `Render3DEvent.projectionMatrix()` is reversed-Z: near depth 1, far 0 | [Event list](../events/reference.md) |

### API 12

API 12 drops `BackRotations.HUMANIZED`, `BackRotation.SMOOTH` and `RotationOptions.smoothBackRotation`; the `RotationOptions` constructors lose that argument.

| Added in 12 | Documented on |
|---|---|
| `ScreenOpenEvent` | [Event list](../events/reference.md) |
| `ScreenOpenEvent.dialog()` | [Event list](../events/reference.md) |
| `ScreenRenderEvent` | [Event list](../events/reference.md) |
| `screen.dialog()` | [Server, scoreboard, tab list](../game/server.md) |
| `screen.widgets()` | [Server, scoreboard, tab list](../game/server.md) |
| `screen.left()` | [Server, scoreboard, tab list](../game/server.md) |
| `screen.top()` | [Server, scoreboard, tab list](../game/server.md) |
| `screen.panelWidth()` | [Server, scoreboard, tab list](../game/server.md) |
| `screen.panelHeight()` | [Server, scoreboard, tab list](../game/server.md) |
| `Widget` | [Server, scoreboard, tab list](../game/server.md) |
| `WidgetKind` | [Server, scoreboard, tab list](../game/server.md) |
| `container.revision()` | [Containers](../game/containers.md) |
| `BackRotations.NEURAL` | [Rotations](../actions/rotations.md) |

### API 13

API 13 brings the packet classes back in line with Minecraft 26.3.

| Added in 13 | Documented on |
|---|---|
| `S2CBundlePacket.subPackets()`, the bundle now fires | [Screen and chat packets](../actions/packets/s2c-screens.md) |
| `S2CKeyPacket.publicKey()`, `S2CKeyPacket.challenge()`, the packet now fires | [Connection packets](../actions/packets/s2c-connection.md) |
| `C2SKeyPacket.keybytes()`, `C2SKeyPacket.encryptedChallenge()`, the packet now fires | [Packets you can send](../actions/packets/c2s.md) |
| `S2CExplosionPacket.playerKnockbackX()`, `playerKnockbackY()`, `playerKnockbackZ()`, `playSound()` | [World packets](../actions/packets/s2c-world.md) |
| `CommonPlayerSpawnInfo.seed()`, `CommonPlayerSpawnInfo.isDebug()` | [World packets](../actions/packets/s2c-world.md) |
| `C2SCustomClickActionPacket` is now sendable | [Packets you can send](../actions/packets/c2s.md) |

| Removed or changed in 13 | Documented on |
|---|---|
| `S2CAddEntityMotionPacket`, `S2CApplyOptionsPacket`, `C2SOptionsAppliedPacket`, `S2CBundleDelimiterPacket` removed | [Packets](../actions/packets.md) |
| `S2CKeyPacket.salt()` and `serverKey()` removed | [Connection packets](../actions/packets/s2c-connection.md) |
| `C2SKeyPacket.clientKey()` and `signature()` removed | [Packets you can send](../actions/packets/c2s.md) |
| `S2CLoginFinishedPacket.options()`, `S2CStatusResponsePacket.contact()` removed | [Connection packets](../actions/packets/s2c-connection.md) |
| `S2CServerTransferPacket.properties()` removed | [Screen and chat packets](../actions/packets/s2c-screens.md) |
| `S2CEntityPositionSyncPacket.headYaw()` removed | [Entity packets](../actions/packets/s2c-entities.md) |
| `PositionPath.Stepped.startImmediately()`, `VecDelta.Stepped.startImmediately()` removed | [Entity packets](../actions/packets/s2c-entities.md) |
| `S2CCommandTreePacket.Node.suggestionProperties()` removed; `argumentProperties()` is a JSON object | [Screen and chat packets](../actions/packets/s2c-screens.md) |
| `S2CExplosionPacket` particle and sound are never null | [World packets](../actions/packets/s2c-world.md) |
| `PlayerAction.CANCEL_USE_ITEM` removed | [Packet enums](../actions/packets/enums.md) |

### API 14

| Added in 14 | Documented on |
|---|---|
| `client.baritone()` | [Baritone](../actions/baritone.md) |
| `Baritone`, `BaritonePath`, `BaritoneProcess`, `BaritoneSettings` | [Baritone](../actions/baritone.md) |
| `Goal`, `Goals` | [Baritone](../actions/baritone.md) |
| `BaritonePathEvent` | [Event list](../events/reference.md) |
| `container.carried()` | [Containers](../game/containers.md) |

### API 15

| Added in 15 | Documented on |
|---|---|
| `CrystalAuraRotationEvent` | [Event list](../events/reference.md) |

### API 16

| Added in 16 | Documented on |
|---|---|
| `RenderHotbarEvent` | [Event list](../events/reference.md) |

### API 17

| Added in 17 | Documented on |
|---|---|
| `sound.play` and `sound.loop` decode `.mp3` | [The assets folder](assets.md) |

### API 18

| Added in 18 | Documented on |
|---|---|
| `player.voiceState()` | [Entities and filters](../game/entities.md) |
| `VoiceState` | [Entities and filters](../game/entities.md) |
| `HandRenderEvent` | [Event list](../events/reference.md) |
| `PacketReceiveEvent.hold()` | [Packets](../actions/packets.md) |
| `HeldPacket` | [Packets](../actions/packets.md) |

Nothing is gated per member: every addition above is present unconditionally in a client of that version, and `requireApi(n)` is the only check that exists.
API 1 is the surface that carries no marker at all; API 2 members are marked `(API 2)` in the tables of the page that documents them.

## Things that no longer do anything

`@NoEffect` marks an element that still exists and still compiles but whose value the client never reads.

| Method | Type | Description |
|---|---|---|
| `NoEffect.value()` | `String` | sentence saying why the element is never read |

`@Retention(CLASS)` — visible in the IDE and in the SDK jar, never through reflection.
Targets: type, method, field, parameter, record component.

### What is marked

| Member | Type | Description |
|---|---|---|
| `Priority` | `enum` | whole type marked, five constants kept so old scripts compile (no effect on dispatch order) |
| `EventOptions.priority()` | `Priority` | record component and its accessor (deprecated) (no effect: the value is never read) |
| `EventOptions.priority(priority)` | `EventOptions` | copy of `DEFAULT` carrying the value (deprecated) (no effect: the value is never read) |
| `ScriptScope.on<E>(priority, ignoreCancelled) { }` | `Subscription` | discards the argument (deprecated, drop the argument) |
| `ScriptScope.on(type, priority, ignoreCancelled) { }` | `Subscription` | discards the argument (deprecated, drop the argument) |
| `EntryScope.on<E>(priority, ignoreCancelled) { }` | `Subscription` | discards the argument (deprecated, drop the argument) |
| `EntryScope.on(type, priority, ignoreCancelled) { }` | `Subscription` | discards the argument (deprecated, drop the argument) |
| `RotationOptions.clientSide()` | `boolean` | record component and its accessor (deprecated) (no effect: the rotation always reaches the server) |
| `RotationOptions.clientSide(value)` | `RotationOptions` | copy carrying the value (deprecated) (no effect: the rotation always reaches the server) |
| `RotationOptions.normalizeMouseMovement()` | `boolean` | record component and its accessor (deprecated, use `rotations.quantized`) (no effect: the value is never read) |
| `RotationOptions.normalizeMouseMovement(value)` | `RotationOptions` | copy carrying the value (deprecated, use `rotations.quantized`) (no effect: the value is never read) |

All eleven still compile and still store what you give them; nothing reads the stored value.
The order that replaced `Priority` is on [Subscribing](../events/basics.md#priority-does-nothing), the two rotation flags on [Rotations](../actions/rotations.md#options).
Every one of them raises a compile warning in the script console, with the line it sits on.

### Deprecated but still working

| Member | Type | Description |
|---|---|---|
| `BackRotation.FAST` | `BackRotation` | the return `BackRotations.SNAP` gives (deprecated, use `BackRotations.SNAP`) |

It is an alias, not a stub: it kept its old shape of return when API 6 rewrote it, so a script written before it behaves the same.

## What a bump costs

The SDK api jar is named `nursultan-script-api-v<N>.jar`, so an update drops in a new file and rewrites `build.gradle.kts` to point at it; IDEA re-syncs the project once.
`ApiVersion.CURRENT` is part of the compile-cache key, so a bump invalidates every cached compiled script and forces a full recompile on the first launch after the update.
