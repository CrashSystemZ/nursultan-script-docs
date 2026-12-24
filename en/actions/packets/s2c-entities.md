# Entity packets

Server-to-client records about entities and the local player: spawning, movement, rotation, velocity, damage, effects, equipment, attributes and tracked data. Positions are world blocks, velocities blocks per tick, rotations degrees and durations ticks; threading, cancelling and what the decode drops are on [Packets](../packets.md).

```kotlin
on<PacketReceiveEvent> { e ->
    val packet = e.packet()
    if (packet !is S2CEntityVelocityPacket) return@on
    if (packet.entityId() != player.id()) return@on

    log.info("knockback ${packet.velX()} ${packet.velZ()}")
}
```

## S2CDamageTiltPacket

Hurt-direction camera tilt.

| Component | Type | Description |
|---|---|---|
| `id()` | `int` | damaged entity network id |
| `yaw()` | `float` | direction the damage came from, degrees |

## S2CDeathMessagePacket

Death screen message.

| Component | Type | Description |
|---|---|---|
| `playerId()` | `int` | dead player entity network id |
| `message()` | `Text` | death message (API 11) |

## S2CEndCombatPacket

Combat tracker leaves combat.

| Component | Type | Description |
|---|---|---|
| `duration()` | `int` | combat length in ticks (API 11) |

## S2CEnterCombatPacket

Combat tracker enters combat. No components.

## S2CEntitiesDestroyPacket

Entities removed from the client world.

| Component | Type | Description |
|---|---|---|
| `entityIds()` | `List<Integer>` | network ids of the removed entities |

## S2CEntityAnimationPacket

Entity animation trigger. Arm swings come as `S2CSwingAnimationPacket`.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | animating entity network id |
| `animationId()` | `int` | 0 wake up, 1 critical-hit particles, 2 enchanted-hit particles (API 11) |

## S2CEntityAttachPacket

Leash attached or detached.

| Component | Type | Description |
|---|---|---|
| `attachedEntityId()` | `int` | leashed entity network id |
| `holdingEntityId()` | `int` | holder entity network id, 0 detaches (API 11) |

## S2CEntityAttributesPacket

Attribute base values and modifiers for one entity.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | entity network id |
| `attributes()` | `List<Attribute>` | attribute entries |

### S2CEntityAttributesPacket.Attribute

| Component | Type | Description |
|---|---|---|
| `attribute()` | `String` | attribute id with namespace, e.g. `minecraft:movement_speed` |
| `base()` | `double` | base value before modifiers |
| `modifiers()` | `List<Modifier>` | modifiers applied to this attribute |

### S2CEntityAttributesPacket.Modifier

| Component | Type | Description |
|---|---|---|
| `id()` | `String` | modifier id with namespace |
| `value()` | `double` | modifier amount |
| `operation()` | `AttributeModifierOperation?` | how the amount applies — [Packet enums](enums.md) (API 11) |

## S2CEntityDamagePacket

Damage taken by an entity. The amount is not on the wire.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | damaged entity network id |
| `sourceType()` | `String` | damage type id with namespace (API 11) |
| `sourceCauseId()` | `int` | attacker entity network id, -1 when none (API 11) |
| `sourceDirectId()` | `int` | direct source network id, projectile included, -1 when none (API 11) |
| `sourceX()` | `Double?` | damage source world x, null for most sources |
| `sourceY()` | `Double?` | damage source world y, null for most sources |
| `sourceZ()` | `Double?` | damage source world z, null for most sources |

## S2CEntityEquipmentUpdatePacket

Equipment slot contents for one entity.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | entity network id |
| `equipment()` | `List<Equipment>` | changed equipment slots |

### S2CEntityEquipmentUpdatePacket.Equipment

| Component | Type | Description |
|---|---|---|
| `slot()` | `EquipmentSlot?` | equipment slot — [Packet enums](enums.md) (API 11) |
| `item()` | `String` | item id with namespace, `minecraft:air` when empty |
| `count()` | `int` | stack size |
| `components()` | `String` | SNBT of the stack's component patch, `!id` keys for removed defaults, `{}` when none (API 11) |

## S2CEntityMoveRelativePacket

Relative entity move without rotation.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | entity network id |
| `delta()` | `VecDelta` | position change, linear or stepped — [VecDelta](#vecdelta) (API 11) |
| `onGround()` | `boolean` | entity on ground flag |

## S2CEntityPassengersSetPacket

Passenger list of a vehicle entity.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | vehicle entity network id |
| `passengerIds()` | `List<Integer>` | passenger network ids, empty dismounts everyone |

## S2CEntityPositionPacket

Absolute entity teleport with velocity and rotation.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | entity network id |
| `x()` | `double` | x in blocks |
| `y()` | `double` | y in blocks |
| `z()` | `double` | z in blocks |
| `velX()` | `double` | x velocity in blocks per tick |
| `velY()` | `double` | y velocity in blocks per tick |
| `velZ()` | `double` | z velocity in blocks per tick |
| `yaw()` | `float` | yaw in degrees |
| `pitch()` | `float` | pitch in degrees |
| `relatives()` | `List<PositionFlag>` | fields that are deltas on the current values — [Packet enums](enums.md) |
| `onGround()` | `boolean` | entity on ground flag |

## S2CEntityPositionSyncPacket

Periodic absolute position resync for one entity.

| Component | Type | Description |
|---|---|---|
| `id()` | `int` | entity network id |
| `position()` | `PositionPath` | target position, linear or stepped — [PositionPath](#positionpath) (API 11) |
| `yaw()` | `float` | yaw in degrees |
| `pitch()` | `float` | pitch in degrees |
| `onGround()` | `boolean` | entity on ground flag |

## S2CEntityRotateAndMoveRelativePacket

Relative entity move plus rotation.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | entity network id |
| `delta()` | `VecDelta` | position change, linear or stepped — [VecDelta](#vecdelta) (API 11) |
| `yaw()` | `float` | yaw in degrees, quantised to 360/256 steps on the wire |
| `pitch()` | `float` | pitch in degrees, quantised to 360/256 steps on the wire |
| `onGround()` | `boolean` | entity on ground flag |

## S2CEntityRotatePacket

Entity rotation only.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | entity network id (API 11) |
| `yaw()` | `float` | yaw in degrees, quantised to 360/256 steps on the wire |
| `pitch()` | `float` | pitch in degrees, quantised to 360/256 steps on the wire |
| `onGround()` | `boolean` | entity on ground flag |

## S2CEntitySetHeadYawPacket

Entity head yaw.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | entity network id (API 11) |
| `headYaw()` | `float` | head yaw in degrees, quantised to 360/256 steps on the wire |

## S2CEntitySpawnPacket

Entity added to the client world.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | entity network id |
| `uuid()` | `String` | entity uuid string |
| `entityType()` | `String` | entity type id with namespace |
| `x()` | `double` | spawn x in blocks |
| `y()` | `double` | spawn y in blocks |
| `z()` | `double` | spawn z in blocks |
| `velX()` | `double` | x velocity in blocks per tick |
| `velY()` | `double` | y velocity in blocks per tick |
| `velZ()` | `double` | z velocity in blocks per tick |
| `pitch()` | `float` | pitch in degrees |
| `yaw()` | `float` | yaw in degrees |
| `headYaw()` | `float` | head yaw in degrees |
| `entityData()` | `int` | type-specific spawn data: owner id, block state id, orientation |

## S2CEntityStatusEffectPacket

Status effect applied to or refreshed on an entity.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | affected entity network id |
| `effect()` | `String` | effect id with namespace |
| `amplifier()` | `int` | 0-based level, 0 is level I |
| `duration()` | `int` | remaining duration in ticks, -1 is infinite |
| `ambient()` | `boolean` | comes from a beacon or conduit |
| `showParticles()` | `boolean` | effect particles render |
| `showIcon()` | `boolean` | HUD icon shows |
| `keepFading()` | `boolean` | blend animation keeps running |

## S2CEntityStatusPacket

Entity event code: crit particles, death, taming, totem pop.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | entity network id (API 11) |
| `status()` | `byte` | vanilla entity status code |

## S2CEntityTrackerUpdatePacket

Tracked data update for one entity.

| Component | Type | Description |
|---|---|---|
| `id()` | `int` | entity network id |
| `values()` | `List<TrackedValue>` | changed entries, empty when the packet carries none |

### S2CEntityTrackerUpdatePacket.TrackedValue

| Component | Type | Description |
|---|---|---|
| `id()` | `int` | data tracker entry index |
| `serializer()` | `int` | vanilla data serializer network id (API 11) |
| `value()` | `byte[]` | value as the serializer writes it to the wire (API 11) |

## S2CEntityValueDebugPacket

Debug entity-value push.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | entity network id |
| `subscription()` | `String` | debug subscription id with namespace (API 11) |
| `value()` | `byte[]?` | value in the subscription's wire encoding, null removes it (API 11) |

## S2CEntityVelocityPacket

Entity velocity set: knockback, fluid push.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | entity network id |
| `velX()` | `double` | x velocity in blocks per tick |
| `velY()` | `double` | y velocity in blocks per tick |
| `velZ()` | `double` | z velocity in blocks per tick |

## S2CExperienceBarUpdatePacket

Experience bar, level and total points.

| Component | Type | Description |
|---|---|---|
| `barProgress()` | `float` | bar fill, 0..1 |
| `experienceLevel()` | `int` | current level (API 11) |
| `experience()` | `int` | total experience points (API 11) |

## S2CHealthUpdatePacket

Local player health, food and saturation.

| Component | Type | Description |
|---|---|---|
| `health()` | `float` | health points, 20 is full for an unmodified player |
| `food()` | `int` | food level, 0..20 |
| `saturation()` | `float` | saturation, 0..20 |

## S2CItemPickupAnimationPacket

Item flying towards the entity that collected it.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | picked-up item entity network id |
| `collectorEntityId()` | `int` | collecting entity network id |
| `stackAmount()` | `int` | number of items collected |

## S2CLookAtPacket

Server forces the player to face a point or an entity.

| Component | Type | Description |
|---|---|---|
| `selfAnchor()` | `EntityAnchor?` | FEET or EYES anchor on the player, null when unmapped — [Packet enums](enums.md) |
| `x()` | `double` | target x in blocks (API 11) |
| `y()` | `double` | target y in blocks (API 11) |
| `z()` | `double` | target z in blocks (API 11) |
| `entityId()` | `Integer?` | target entity network id, null when aiming at a point (API 11) |
| `targetAnchor()` | `EntityAnchor?` | anchor on the target entity, null when aiming at a point (API 11) |

## S2CMoveMinecartAlongTrackPacket

Minecart rail movement.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | minecart entity network id |
| `lerpSteps()` | `List<MinecartStep>` | interpolation steps along the rails (API 11) |

### S2CMoveMinecartAlongTrackPacket.MinecartStep

| Component | Type | Description |
|---|---|---|
| `x()` | `double` | step x in blocks (API 11) |
| `y()` | `double` | step y in blocks (API 11) |
| `z()` | `double` | step z in blocks (API 11) |
| `velX()` | `double` | x velocity in blocks per tick (API 11) |
| `velY()` | `double` | y velocity in blocks per tick (API 11) |
| `velZ()` | `double` | z velocity in blocks per tick (API 11) |
| `yaw()` | `float` | yaw in degrees, quantised to 360/256 steps on the wire (API 11) |
| `pitch()` | `float` | pitch in degrees, quantised to 360/256 steps on the wire (API 11) |
| `weight()` | `float` | relative share of the interpolation time (API 11) |

## S2CPlayerAbilitiesPacket

Local player ability flags and speeds.

| Component | Type | Description |
|---|---|---|
| `invulnerable()` | `boolean` | damage immunity |
| `flying()` | `boolean` | currently flying |
| `allowFlying()` | `boolean` | flight permitted |
| `creativeMode()` | `boolean` | creative instant break |
| `flySpeed()` | `float` | flight speed factor, vanilla default 0.05 |
| `walkSpeed()` | `float` | walk speed factor, vanilla default 0.1 |

## S2CPlayerActionResponsePacket

Acknowledges a sequenced interaction so the client drops its prediction.

| Component | Type | Description |
|---|---|---|
| `sequence()` | `int` | acknowledged interaction sequence number |

## S2CPlayerPositionLookPacket

Server teleport of the local player, answered with `C2STeleportConfirmPacket`.

| Component | Type | Description |
|---|---|---|
| `teleportId()` | `int` | id to echo back in the confirm packet |
| `x()` | `double` | target x in blocks |
| `y()` | `double` | target y in blocks, feet level |
| `z()` | `double` | target z in blocks |
| `velX()` | `double` | x velocity in blocks per tick (API 11) |
| `velY()` | `double` | y velocity in blocks per tick (API 11) |
| `velZ()` | `double` | z velocity in blocks per tick (API 11) |
| `yaw()` | `float` | target yaw in degrees |
| `pitch()` | `float` | target pitch in degrees |
| `relatives()` | `List<PositionFlag>` | fields that are deltas on the current values — [Packet enums](enums.md) (API 11) |

## S2CPlayerRespawnPacket

Local player respawn or dimension change.

| Component | Type | Description |
|---|---|---|
| `spawnInfo()` | `CommonPlayerSpawnInfo` | dimension, game modes, death location — [CommonPlayerSpawnInfo](s2c-world.md#commonplayerspawninfo) (API 11) |
| `flag()` | `byte` | bit 1 keeps attribute modifiers, bit 2 keeps tracked data |

## S2CPlayerRotationPacket

Server sets the local player rotation.

| Component | Type | Description |
|---|---|---|
| `yaw()` | `float` | yaw in degrees |
| `relativeYaw()` | `boolean` | yaw is a delta on the current yaw |
| `pitch()` | `float` | pitch in degrees |
| `relativePitch()` | `boolean` | pitch is a delta on the current pitch |

## S2CPlayerSpawnPositionPacket

World spawn or respawn anchor point.

| Component | Type | Description |
|---|---|---|
| `dimension()` | `String` | dimension id with namespace |
| `x()` | `int` | spawn block x |
| `y()` | `int` | spawn block y |
| `z()` | `int` | spawn block z |
| `yaw()` | `float` | spawn yaw in degrees |
| `pitch()` | `float` | spawn pitch in degrees |

## S2CProjectilePowerPacket

Acceleration power of a fireball-type projectile.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | projectile entity network id |
| `accelerationPower()` | `double` | acceleration factor applied per tick |

## S2CRemoveEntityStatusEffectPacket

Status effect cleared from an entity.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | affected entity network id |
| `effect()` | `String` | removed effect id with namespace (API 11) |

## S2CSetCameraEntityPacket

Render camera switched to another entity.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | entity network id to view from |

## S2CSwingAnimationPacket

Arm swing of a living entity. (API 11)

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | swinging entity network id (API 11) |
| `hand()` | `Hand?` | swinging hand — [Inventory and items](../../game/inventory.md) (API 11) |
| `animationType()` | `SwingAnimationType?` | NONE, WHACK or STAB — [Packet enums](enums.md) (API 11) |
| `animationDuration()` | `int` | swing length in ticks (API 11) |

## S2CVehicleMovePacket

Server moves the vehicle the player rides. The packet carries no entity id.

| Component | Type | Description |
|---|---|---|
| `x()` | `double` | vehicle x in blocks |
| `y()` | `double` | vehicle y in blocks |
| `z()` | `double` | vehicle z in blocks |
| `yaw()` | `float` | vehicle yaw in degrees |
| `pitch()` | `float` | vehicle pitch in degrees |

## PositionPath

Target position of `S2CEntityPositionSyncPacket`, either `Linear` or `Stepped`; a sealed interface. (API 11)

| Method | Type | Description |
|---|---|---|
| `endX()` | `double` | final x in blocks (API 11) |
| `endY()` | `double` | final y in blocks (API 11) |
| `endZ()` | `double` | final z in blocks (API 11) |

### PositionPath.Linear

| Component | Type | Description |
|---|---|---|
| `endX()` | `double` | target x in blocks (API 11) |
| `endY()` | `double` | target y in blocks (API 11) |
| `endZ()` | `double` | target z in blocks (API 11) |

### PositionPath.Stepped

| Component | Type | Description |
|---|---|---|
| `endX()` | `double` | x of the last step in blocks (API 11) |
| `endY()` | `double` | y of the last step in blocks (API 11) |
| `endZ()` | `double` | z of the last step in blocks (API 11) |
| `steps()` | `List<PositionStep>` | steps in order — [PositionStep](#positionstep) (API 11) |

## PositionStep

One step of a stepped position path. (API 11)

| Component | Type | Description |
|---|---|---|
| `x()` | `double` | step x in blocks (API 11) |
| `y()` | `double` | step y in blocks (API 11) |
| `z()` | `double` | step z in blocks (API 11) |
| `tickOffset()` | `int` | tick offset of this step in the path (API 11) |

## VecDelta

Position change of the relative move packets, either `Linear` or `Stepped`; a sealed interface. Deltas are in 1/4096 block units on the entity's last known position. (API 11)

### VecDelta.Linear

| Component | Type | Description |
|---|---|---|
| `deltaX()` | `short` | x delta in 1/4096 block units, 0 keeps x (API 11) |
| `deltaY()` | `short` | y delta in 1/4096 block units, 0 keeps y (API 11) |
| `deltaZ()` | `short` | z delta in 1/4096 block units, 0 keeps z (API 11) |

### VecDelta.Stepped

| Component | Type | Description |
|---|---|---|
| `steps()` | `List<DeltaStep>` | steps in order, each relative to the previous one (API 11) |

### VecDelta.DeltaStep

| Component | Type | Description |
|---|---|---|
| `deltaX()` | `short` | x delta in 1/4096 block units (API 11) |
| `deltaY()` | `short` | y delta in 1/4096 block units (API 11) |
| `deltaZ()` | `short` | z delta in 1/4096 block units (API 11) |
| `ticks()` | `int` | tick offset of this step (API 11) |
