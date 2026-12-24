# Packet enums

46 enums, 234 constants, used as field types on the packet records in [Packets](../packets.md). Conversion is by constant name in both directions: a vanilla constant with no twin here decodes to `null`, and a constant with no vanilla twin makes the send fail.

```kotlin
on<PacketSendEvent> { e ->
    val packet = e.packet()
    if (packet !is C2SPlayerActionPacket) return@on
    if (packet.action() == PlayerAction.CHANGE_DESTROY_DIRECTION) {
        log.info("mining face changed to ${packet.side()}")
    }
}
```

Inside a `List<...>` field an unmapped constant is dropped from the list instead of becoming `null`.

## AdvancementTabAction

Field of `C2SAdvancementTabPacket`, vanilla `ServerboundSeenAdvancementsPacket.Action`. Decode only — that packet has no send builder.

| Constant | Description |
|---|---|
| `OPENED_TAB` | an advancement tab was opened |
| `CLOSED_SCREEN` | the advancements screen was closed |

## AdvancementType

Field of `S2CAdvancementUpdatePacket.Display`, vanilla `net.minecraft.advancements.AdvancementType`. (API 11)

| Constant | Description |
|---|---|
| `TASK` | plain frame, green title (API 11) |
| `CHALLENGE` | spiked frame, purple title (API 11) |
| `GOAL` | rounded frame, green title (API 11) |

## AttributeModifierOperation

Field of `S2CEntityAttributesPacket.Modifier`, vanilla `AttributeModifier.Operation`. (API 11)

| Constant | Description |
|---|---|
| `ADD_VALUE` | adds the amount to the base (API 11) |
| `ADD_MULTIPLIED_BASE` | adds amount × base after all `ADD_VALUE` (API 11) |
| `ADD_MULTIPLIED_TOTAL` | multiplies the total by 1 + amount, applied last (API 11) |

## BlockMirror

Field of `C2SUpdateStructureBlockPacket`, vanilla `net.minecraft.world.level.block.Mirror`.

| Constant | Description |
|---|---|
| `NONE` | no mirroring |
| `LEFT_RIGHT` | mirrored across the left-right axis |
| `FRONT_BACK` | mirrored across the front-back axis |

## BlockRotation

Field of `C2SUpdateStructureBlockPacket` and `C2STestInstanceBlockActionPacket` (API 11), vanilla `net.minecraft.world.level.block.Rotation`.

| Constant | Description |
|---|---|
| `NONE` | 0 degrees |
| `CLOCKWISE_90` | 90 degrees clockwise |
| `CLOCKWISE_180` | 180 degrees |
| `COUNTERCLOCKWISE_90` | 90 degrees counter-clockwise, 270 clockwise |

## BossBarAction

Field of `S2CBossBarPacket`, vanilla `ClientboundBossEventPacket.OperationType`.

| Constant | Description |
|---|---|
| `ADD` | new boss bar created |
| `REMOVE` | boss bar removed |
| `UPDATE_PROGRESS` | fill fraction changed, 0..1 |
| `UPDATE_NAME` | title text changed |
| `UPDATE_STYLE` | bar colour and notch division changed |
| `UPDATE_PROPERTIES` | darken-sky, dragon-music and fog flags changed |

## BossBarColor

Field of `S2CBossBarPacket`, vanilla `BossEvent.BossBarColor`. (API 11)

| Constant | Description |
|---|---|
| `PINK` | pink bar (API 11) |
| `BLUE` | blue bar (API 11) |
| `RED` | red bar (API 11) |
| `GREEN` | green bar (API 11) |
| `YELLOW` | yellow bar (API 11) |
| `PURPLE` | purple bar (API 11) |
| `WHITE` | white bar (API 11) |

## BossBarOverlay

Field of `S2CBossBarPacket`, vanilla `BossEvent.BossBarOverlay`. (API 11)

| Constant | Description |
|---|---|
| `PROGRESS` | solid bar (API 11) |
| `NOTCHED_6` | 6 segments (API 11) |
| `NOTCHED_10` | 10 segments (API 11) |
| `NOTCHED_12` | 12 segments (API 11) |
| `NOTCHED_20` | 20 segments (API 11) |

## ChatSuggestionAction

Field of `S2CChatSuggestionsPacket`, vanilla `ClientboundCustomChatCompletionsPacket.Action`.

| Constant | Description |
|---|---|
| `ADD` | append the entries to the current list |
| `REMOVE` | remove the entries from the list |
| `SET` | replace the whole list with the entries |

## ChatVisibility

Field of `C2SClientOptionsPacket`, vanilla `net.minecraft.world.entity.player.ChatVisiblity`.

| Constant | Description |
|---|---|
| `FULL` | all chat shown |
| `SYSTEM` | only system and command output shown |
| `HIDDEN` | chat hidden |

## ClientCommand

Field of `C2SClientCommandPacket`, vanilla `ServerboundPlayerCommandPacket.Action`.

| Constant | Description |
|---|---|
| `STOP_SLEEPING` | leave the bed |
| `START_SPRINTING` | begin sprinting |
| `STOP_SPRINTING` | end sprinting |
| `START_RIDING_JUMP` | begin charging a horse jump |
| `STOP_RIDING_JUMP` | release the horse jump |
| `OPEN_INVENTORY` | open the ridden entity's inventory |
| `START_FALL_FLYING` | start elytra flight |

The send builder looks the packet's `entityId` up in the loaded world, so the send fails when that entity is not there (API 11).

## ClientIntent

Field of `C2SClientIntentionPacket`, vanilla `net.minecraft.network.protocol.handshake.ClientIntent`. Decode only — that packet has no send builder. (API 11)

| Constant | Description |
|---|---|
| `STATUS` | server-list status ping, wire id 1 (API 11) |
| `LOGIN` | login to play, wire id 2 (API 11) |
| `TRANSFER` | login after a server transfer, wire id 3 (API 11) |

## ClientStatus

Field of `C2SClientStatusPacket`, vanilla `ServerboundClientCommandPacket.Action`.

| Constant | Description |
|---|---|
| `PERFORM_RESPAWN` | respawn after death |
| `REQUEST_STATS` | request statistics screen data |
| `REQUEST_GAMERULE_VALUES` | request current game rule values for the game rules screen (API 11) |

## CommandBlockType

Field of `C2SUpdateCommandBlockPacket`, vanilla `CommandBlockEntity.Mode`.

| Constant | Description |
|---|---|
| `SEQUENCE` | chain command block |
| `AUTO` | repeating command block |
| `REDSTONE` | impulse command block |

## DebugSampleType

Field of `S2CDebugSamplePacket`, vanilla `net.minecraft.util.debugchart.RemoteDebugSampleType`.

| Constant | Description |
|---|---|
| `TICK_TIME` | server tick timings, nanoseconds, in the packet's number list |

## Difficulty

Field of `C2SUpdateDifficultyPacket` and `S2CDifficultyPacket`, vanilla `net.minecraft.world.Difficulty`.

| Constant | Description |
|---|---|
| `PEACEFUL` | id 0, no hostile mobs |
| `EASY` | id 1 |
| `NORMAL` | id 2 |
| `HARD` | id 3 |

## EntityAnchor

Field of `S2CLookAtPacket`, vanilla `EntityAnchorArgument.Anchor`.

| Constant | Description |
|---|---|
| `FEET` | anchor at the entity's feet, y offset 0 |
| `EYES` | anchor at the entity's eye height |

## EquipmentSlot

Field of `S2CEntityEquipmentUpdatePacket.Equipment`, vanilla `net.minecraft.world.entity.EquipmentSlot`. (API 11)

| Constant | Description |
|---|---|
| `MAINHAND` | main hand (API 11) |
| `OFFHAND` | off hand (API 11) |
| `FEET` | boots slot (API 11) |
| `LEGS` | leggings slot (API 11) |
| `CHEST` | chestplate slot (API 11) |
| `HEAD` | helmet slot (API 11) |
| `BODY` | body slot, animal armour (API 11) |
| `SADDLE` | saddle slot (API 11) |

## FilterMaskType

Field of `FilterMask` in `S2CChatMessagePacket`, vanilla `FilterMask.Type`. (API 11)

| Constant | Description |
|---|---|
| `PASS_THROUGH` | nothing filtered (API 11) |
| `FULLY_FILTERED` | the whole message is hidden (API 11) |
| `PARTIALLY_FILTERED` | the characters in `mask()` are hidden (API 11) |

## HeightmapType

Key of `S2CChunkDataPacket.ChunkData.heightmaps()`, vanilla `Heightmap.Types`. (API 11)

| Constant | Description |
|---|---|
| `WORLD_SURFACE_WG` | highest non-air block, world generation only (API 11) |
| `WORLD_SURFACE` | highest non-air block (API 11) |
| `OCEAN_FLOOR_WG` | highest motion-blocking solid, world generation only (API 11) |
| `OCEAN_FLOOR` | highest motion-blocking solid, server only (API 11) |
| `MOTION_BLOCKING` | highest motion-blocking block or fluid (API 11) |
| `MOTION_BLOCKING_NO_LEAVES` | as `MOTION_BLOCKING`, leaves ignored (API 11) |

Vanilla servers send only `WORLD_SURFACE`, `MOTION_BLOCKING` and `MOTION_BLOCKING_NO_LEAVES`.

## JigsawJoint

Field of `C2SUpdateJigsawPacket`, vanilla `JigsawBlockEntity.JointType`. Decode only — that packet has no send builder.

| Constant | Description |
|---|---|
| `ROLLABLE` | attached piece may rotate about the connection axis |
| `ALIGNED` | attached piece keeps a fixed orientation |

## KnownLinkType

Built-in label of a `S2CServerLinksPacket.Entry`, vanilla `ServerLinks.KnownLinkType`. (API 11)

| Constant | Description |
|---|---|
| `BUG_REPORT` | report a bug (API 11) |
| `COMMUNITY_GUIDELINES` | community guidelines (API 11) |
| `SUPPORT` | support (API 11) |
| `STATUS` | server status (API 11) |
| `FEEDBACK` | feedback (API 11) |
| `COMMUNITY` | community (API 11) |
| `WEBSITE` | website (API 11) |
| `FORUMS` | forums (API 11) |
| `NEWS` | news (API 11) |
| `ANNOUNCEMENTS` | announcements (API 11) |

## ParticleRandomizationType

Field of `S2CParticlePacket`, vanilla `ClientboundLevelParticlesPacket.RandomizationType`. (API 11)

| Constant | Description |
|---|---|
| `DEFAULT` | gaussian offsets and gaussian speeds (API 11) |
| `ALTERNATIVE` | uniform offsets, max speed as is (API 11) |
| `ALTERNATIVE_WITH_SPEED` | uniform offsets, max speed scaled by uniform 0..1 (API 11) |

## ParticlesMode

Field of `C2SClientOptionsPacket`, vanilla `net.minecraft.server.level.ParticleStatus`.

| Constant | Description |
|---|---|
| `ALL` | all particles |
| `DECREASED` | reduced particles |
| `MINIMAL` | minimal particles |

## PlayerAction

Field of `C2SPlayerActionPacket`, vanilla `ServerboundPlayerActionPacket.Action`.

| Constant | Description |
|---|---|
| `START_DESTROY_BLOCK` | begin breaking the block at the packet position |
| `CHANGE_DESTROY_DIRECTION` | the face being mined changed, `side` is the new face (API 11) |
| `ABORT_DESTROY_BLOCK` | cancel the in-progress break |
| `STOP_DESTROY_BLOCK` | finish breaking the block |
| `DROP_ALL_ITEMS` | drop the whole held stack |
| `DROP_ITEM` | drop one item from the held stack |
| `RELEASE_USE_ITEM` | release a charged or held-use item |
| `SWAP_ITEM_WITH_OFFHAND` | swap main hand and off hand |
| `STAB` | mace and spear stab, added in 1.21.11 |

## PlayerListAction

`S2CPlayerListPacket` carries a `List<PlayerListAction>`, vanilla `ClientboundPlayerInfoUpdatePacket.Action`.

| Constant | Description |
|---|---|
| `ADD_PLAYER` | new profile entry, name and skin properties |
| `INITIALIZE_CHAT` | chat session and public key data |
| `UPDATE_GAME_MODE` | game mode changed |
| `UPDATE_LISTED` | shown or hidden in the tab list |
| `UPDATE_LATENCY` | ping in ms changed |
| `UPDATE_DISPLAY_NAME` | tab-list display name changed |
| `UPDATE_LIST_ORDER` | explicit sort order changed |
| `UPDATE_HAT` | hat layer visibility changed |

## PositionFlag

`S2CEntityPositionPacket` and `S2CPlayerPositionLookPacket` (API 11) carry a `List<PositionFlag>`, vanilla `net.minecraft.world.entity.Relative`.

| Constant | Description |
|---|---|
| `X` | x is relative to the current x |
| `Y` | y is relative |
| `Z` | z is relative |
| `Y_ROT` | yaw is relative, degrees |
| `X_ROT` | pitch is relative, degrees |
| `DELTA_X` | x velocity is relative |
| `DELTA_Y` | y velocity is relative |
| `DELTA_Z` | z velocity is relative |
| `ROTATE_DELTA` | existing velocity is rotated by the rotation delta |

## RecipeBookCategory

Field of `C2SRecipeCategoryOptionsPacket`, vanilla `net.minecraft.world.inventory.RecipeBookType`.

| Constant | Description |
|---|---|
| `CRAFTING` | crafting table and inventory book |
| `FURNACE` | furnace book |
| `BLAST_FURNACE` | blast furnace book |
| `SMOKER` | smoker book |

## ResourcePackStatus

Field of `C2SResourcePackStatusPacket`, vanilla `ServerboundResourcePackPacket.Action`. Decode only — that packet has no send builder.

| Constant | Description |
|---|---|
| `SUCCESSFULLY_LOADED` | pack applied |
| `DECLINED` | user refused the pack |
| `FAILED_DOWNLOAD` | download failed |
| `ACCEPTED` | user accepted, download starting |
| `DOWNLOADED` | download finished, not yet applied |
| `INVALID_URL` | pack url could not be parsed |
| `FAILED_RELOAD` | resource reload failed after applying |
| `DISCARDED` | pack dropped without being applied |

## ScoreboardRenderType

Field of `S2CScoreboardObjectiveUpdatePacket`, vanilla `ObjectiveCriteria.RenderType`.

| Constant | Description |
|---|---|
| `INTEGER` | score drawn as a number |
| `HEARTS` | score drawn as hearts |

## ScoreboardSlot

Field of `S2CScoreboardDisplayPacket`, vanilla `net.minecraft.world.scores.DisplaySlot`.

| Constant | Description |
|---|---|
| `LIST` | tab list |
| `SIDEBAR` | generic sidebar |
| `BELOW_NAME` | under the player's nametag |
| `TEAM_BLACK` | sidebar shown only to the black team |
| `TEAM_DARK_BLUE` | sidebar for the dark blue team |
| `TEAM_DARK_GREEN` | sidebar for the dark green team |
| `TEAM_DARK_AQUA` | sidebar for the dark aqua team |
| `TEAM_DARK_RED` | sidebar for the dark red team |
| `TEAM_DARK_PURPLE` | sidebar for the dark purple team |
| `TEAM_GOLD` | sidebar for the gold team |
| `TEAM_GRAY` | sidebar for the gray team |
| `TEAM_DARK_GRAY` | sidebar for the dark gray team |
| `TEAM_BLUE` | sidebar for the blue team |
| `TEAM_GREEN` | sidebar for the green team |
| `TEAM_AQUA` | sidebar for the aqua team |
| `TEAM_RED` | sidebar for the red team |
| `TEAM_LIGHT_PURPLE` | sidebar for the light purple team |
| `TEAM_YELLOW` | sidebar for the yellow team |
| `TEAM_WHITE` | sidebar for the white team |

## SlotActionType

Field of `C2SClickSlotPacket`, vanilla `net.minecraft.world.inventory.ContainerInput`. Decode only — that packet has no send builder.

| Constant | Description |
|---|---|
| `PICKUP` | normal left or right click pickup and place |
| `QUICK_MOVE` | shift-click transfer |
| `SWAP` | hotbar or offhand swap; `button` is the hotbar index, 40 = offhand |
| `CLONE` | creative middle-click clone |
| `THROW` | drop key; `button` 0 = one item, 1 = whole stack |
| `QUICK_CRAFT` | drag-distribute across slots |
| `PICKUP_ALL` | double-click collect of matching items |

## SoundCategory

Field of `S2CPlaySoundPacket`, `S2CPlaySoundFromEntityPacket` and `S2CStopSoundPacket`, vanilla `net.minecraft.sounds.SoundSource`.

| Constant | Description |
|---|---|
| `MASTER` | master channel |
| `MUSIC` | background music |
| `RECORDS` | jukebox and note blocks |
| `WEATHER` | rain and thunder |
| `BLOCKS` | block sounds |
| `HOSTILE` | hostile mob sounds |
| `NEUTRAL` | friendly mob sounds |
| `PLAYERS` | player sounds |
| `AMBIENT` | ambient and environment |
| `VOICE` | voice and speech |
| `UI` | interface sounds |

## StructureBlockAction

Field of `C2SUpdateStructureBlockPacket`, vanilla `StructureBlockEntity.UpdateType`.

| Constant | Description |
|---|---|
| `UPDATE_DATA` | write the settings without acting |
| `SAVE_AREA` | save the selected region to the template |
| `LOAD_AREA` | place the template into the world |
| `SCAN_AREA` | detect structure bounds from the corner blocks |

## StructureBlockMode

Field of `C2SUpdateStructureBlockPacket`, vanilla `net.minecraft.world.level.block.state.properties.StructureMode`.

| Constant | Description |
|---|---|
| `SAVE` | save mode |
| `LOAD` | load mode |
| `CORNER` | corner marker mode |
| `DATA` | data marker mode |

## SwingAnimationType

Field of `S2CSwingAnimationPacket`, vanilla `net.minecraft.world.item.SwingAnimationType`. (API 11)

| Constant | Description |
|---|---|
| `NONE` | no swing (API 11) |
| `WHACK` | the usual arm swing (API 11) |
| `STAB` | forward thrust, e.g. a spear (API 11) |

## TeamCollisionRule

Field of `S2CTeamPacket`, null when the packet carries no team info, vanilla `Team.CollisionRule`.

| Constant | Description |
|---|---|
| `ALWAYS` | always collides |
| `NEVER` | never collides |
| `PUSH_OTHER_TEAMS` | collides only with members of other teams |
| `PUSH_OWN_TEAM` | collides only with own team members |

## TeamColor

Team colour in `S2CTeamPacket`, vanilla `net.minecraft.world.scores.TeamColor`. (API 11)

| Constant | Description |
|---|---|
| `BLACK` | colour, code `0` (API 11) |
| `DARK_BLUE` | colour, code `1` (API 11) |
| `DARK_GREEN` | colour, code `2` (API 11) |
| `DARK_AQUA` | colour, code `3` (API 11) |
| `DARK_RED` | colour, code `4` (API 11) |
| `DARK_PURPLE` | colour, code `5` (API 11) |
| `GOLD` | colour, code `6` (API 11) |
| `GRAY` | colour, code `7` (API 11) |
| `DARK_GRAY` | colour, code `8` (API 11) |
| `BLUE` | colour, code `9` (API 11) |
| `GREEN` | colour, code `a` (API 11) |
| `AQUA` | colour, code `b` (API 11) |
| `RED` | colour, code `c` (API 11) |
| `LIGHT_PURPLE` | colour, code `d` (API 11) |
| `YELLOW` | colour, code `e` (API 11) |
| `WHITE` | colour, code `f` (API 11) |

## TeamOperation

What `S2CTeamPacket` does to the team itself, vanilla `ClientboundSetPlayerTeamPacket.Action`.

| Constant | Description |
|---|---|
| `ADD` | team created or its info updated |
| `REMOVE` | team deleted |

## TeamPlayerListOperation

What `S2CTeamPacket` does to the team's member list; the same vanilla `ClientboundSetPlayerTeamPacket.Action` on a separate field.

| Constant | Description |
|---|---|
| `ADD` | the listed players joined the team |
| `REMOVE` | the listed players left the team |

## TeamVisibilityRule

Field of `S2CTeamPacket`, null when the packet carries no team info, vanilla `Team.Visibility`.

| Constant | Description |
|---|---|
| `ALWAYS` | nametags always visible |
| `NEVER` | nametags never visible |
| `HIDE_FOR_OTHER_TEAMS` | hidden from players not on the team |
| `HIDE_FOR_OWN_TEAM` | hidden from the team's own members |

## TestBlockMode

Field of `C2SSetTestBlockPacket`, vanilla `net.minecraft.world.level.block.state.properties.TestBlockMode`.

| Constant | Description |
|---|---|
| `START` | starts the test run |
| `LOG` | logs its message when powered |
| `FAIL` | fails the test when powered |
| `ACCEPT` | marks the test passed when powered |

## TestInstanceBlockAction

Field of `C2STestInstanceBlockActionPacket`, vanilla `ServerboundTestInstanceBlockActionPacket.Action`. Decode only — that packet has no send builder.

| Constant | Description |
|---|---|
| `INIT` | create the test structure area |
| `QUERY` | ask the server for the block's current state |
| `SET` | write the edited settings |
| `RESET` | reset the test instance |
| `SAVE` | save the test structure |
| `EXPORT` | export the structure to a file |
| `RUN` | run the test |

## TestInstanceBlockStatus

Field of `C2STestInstanceBlockActionPacket`, vanilla `TestInstanceBlockEntity.Status`. Decode only — that packet has no send builder. (API 11)

| Constant | Description |
|---|---|
| `CLEARED` | no test run in the area (API 11) |
| `RUNNING` | test is running (API 11) |
| `FINISHED` | test run has finished (API 11) |

## TrackedWaypointType

Field of `S2CWaypointPacket`, vanilla `TrackedWaypoint.Type`. (API 11)

| Constant | Description |
|---|---|
| `EMPTY` | no position, sent on untrack (API 11) |
| `VEC3I` | block position in `x()`, `y()`, `z()` (API 11) |
| `CHUNK` | chunk position in `chunkX()`, `chunkZ()` (API 11) |
| `AZIMUTH` | horizontal angle only, in `angle()` (API 11) |

## WaypointOperation

What `S2CWaypointPacket` does to a tracked waypoint on the locator bar, vanilla `ClientboundTrackedWaypointPacket.Operation`.

| Constant | Description |
|---|---|
| `TRACK` | start tracking a waypoint |
| `UNTRACK` | stop tracking a waypoint |
| `UPDATE` | update an already tracked waypoint |
