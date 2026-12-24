# Packets you can send

78 client-to-server records, one per serverbound packet of the Minecraft 26.3 protocol in every phase: handshake, status, login, configuration and play. Each is a Java record you build with its canonical constructor and hand to `packets.send` or `packets.sendSequenced` — see [Packets](../packets.md#sending). 23 of them are observe-only: `send` returns `false` and warns once in the script console. Every handshake, status, login and configuration-only packet is observe-only, since `send` writes to the play connection. A send also fails on a null field, an enum constant with no vanilla twin, an entity outside the loaded world or a slot out of range; the enum types are listed in [Packet enums](enums.md). `byte[]` components are copies of the packet bytes.

```kotlin
name("Instant respawn")
key(Key.R)

onEnable {
    // the death screen's Respawn button, as a packet
    packets.send(C2SClientStatusPacket(ClientStatus.PERFORM_RESPAWN))
}
```

## C2SAcceptCodeOfConductPacket

Configuration phase: the player accepted the server's code of conduct; no components. Observe-only. (API 11)

## C2SAcknowledgeChunksPacket

Chunk-batch rate the client asks for after finishing a batch.

| Component | Type | Description |
|---|---|---|
| `desiredChunksPerTick()` | `float` | requested chunks delivered per tick |

## C2SAcknowledgeReconfigurationPacket

Acknowledges the server's switch to the configuration phase; no components.

## C2SAdvancementTabPacket

Advancement screen tab opened or closed. Observe-only.

| Component | Type | Description |
|---|---|---|
| `action()` | `AdvancementTabAction` | tab opened or screen closed |
| `tabToOpen()` | `String?` | namespaced advancement tab id, null when closing |

## C2SAttackPacket

Left-click attack on an entity. (API 11)

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | attacked entity network id (API 11) |

## C2SBoatPaddleStatePacket

Paddle animation state while riding a boat.

| Component | Type | Description |
|---|---|---|
| `leftPaddling()` | `boolean` | left paddle turning |
| `rightPaddling()` | `boolean` | right paddle turning |

## C2SBookUpdatePacket

Writable-book edit or signing. Observe-only.

| Component | Type | Description |
|---|---|---|
| `slot()` | `int` | hotbar slot holding the book |
| `pages()` | `List<String>` | page texts in order |
| `title()` | `String?` | title given at signing, null while unsigned |

## C2SBundleItemSelectedPacket

Selects the active item inside a bundle.

| Component | Type | Description |
|---|---|---|
| `slotId()` | `int` | screen-handler slot holding the bundle |
| `selectedItemIndex()` | `int` | index inside the bundle contents |

## C2SButtonClickPacket

Button pressed inside a screen handler: enchanting table, trade, loom, stonecutter.

| Component | Type | Description |
|---|---|---|
| `syncId()` | `int` | screen handler sync id |
| `buttonId()` | `int` | button index, meaning depends on the handler |

## C2SChangeGameModePacket

Client asks to change its own game mode.

| Component | Type | Description |
|---|---|---|
| `mode()` | `GameMode` | requested game mode; send fails when unmapped |

## C2SChatCommandSignedPacket

Signed command execution. Observe-only.

| Component | Type | Description |
|---|---|---|
| `command()` | `String` | command text without the leading slash |
| `timestamp()` | `long` | signing time, epoch milliseconds |
| `salt()` | `long` | signing salt |
| `argumentSignatures()` | `List<ArgumentSignature>` | signatures of the signed arguments, at most 8 (API 11) |
| `lastSeenMessages()` | `LastSeenMessagesUpdate` | acknowledgment of received chat messages (API 11) |

### ArgumentSignature

| Component | Type | Description |
|---|---|---|
| `name()` | `String` | argument name, at most 16 chars (API 11) |
| `signature()` | `byte[]` | 256-byte signature of the argument value (API 11) |

### LastSeenMessagesUpdate

Shared with `C2SChatMessagePacket`.

| Component | Type | Description |
|---|---|---|
| `offset()` | `int` | messages newly acknowledged since the last update (API 11) |
| `acknowledged()` | `BitSet` | 20 bits, set for each last-seen message being acknowledged (API 11) |
| `checksum()` | `byte` | checksum of the last-seen list, 0 skips the check (API 11) |

## C2SChatMessagePacket

Plain chat message from the player. Observe-only.

| Component | Type | Description |
|---|---|---|
| `chatMessage()` | `String` | raw message text, at most 256 chars |
| `timestamp()` | `long` | signing time, epoch milliseconds |
| `salt()` | `long` | signing salt |
| `signature()` | `byte[]?` | 256-byte message signature, null when unsigned (API 11) |
| `lastSeenMessages()` | `LastSeenMessagesUpdate` | acknowledgment of received chat messages (API 11) |

## C2SClickSlotPacket

Inventory slot click. Observe-only.

| Component | Type | Description |
|---|---|---|
| `syncId()` | `int` | screen handler sync id |
| `revision()` | `int` | handler revision the click was made against |
| `slot()` | `short` | clicked slot index, -999 outside the window |
| `button()` | `byte` | mouse button or hotbar index, meaning depends on actionType |
| `actionType()` | `SlotActionType` | click semantics |
| `changedSlots()` | `Map<Integer, HashedStack>` | slots the click changed on the client, keyed by slot index, at most 128 (API 11) |
| `carriedItem()` | `HashedStack` | stack on the cursor after the click (API 11) |

### HashedStack

A stack as the client predicts it, with component values replaced by hashes.

| Component | Type | Description |
|---|---|---|
| `item()` | `String` | namespaced item id, `minecraft:air` for `EMPTY` (API 11) |
| `count()` | `int` | stack size, 0 for `EMPTY` (API 11) |
| `addedComponents()` | `Map<String, Integer>` | component id to value hash, for components set on the stack (API 11) |
| `removedComponents()` | `Set<String>` | ids of default components removed from the stack (API 11) |
| `HashedStack.EMPTY` | `HashedStack` | the empty stack (API 11) |

## C2SClientCommandPacket

Player state command: leave bed, sprint, horse jump, ride inventory, elytra.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | network id of the local player in vanilla; send fails when it is not in the loaded world (API 11) |
| `mode()` | `ClientCommand` | requested state change; send fails when unmapped |
| `data()` | `int` | horse jump strength 0..100 for `START_RIDING_JUMP`, 0 otherwise (API 11) |

## C2SClientIntentionPacket

Handshake that opens every connection and names the next phase. Observe-only. (API 11)

| Component | Type | Description |
|---|---|---|
| `protocolVersion()` | `int` | client protocol version number (API 11) |
| `hostName()` | `String` | server address as typed, at most 1024 chars (API 11) |
| `port()` | `int` | server port, 0..65535 (API 11) |
| `intention()` | `ClientIntent` | status ping, login or transfer (API 11) |

## C2SClientOptionsPacket

Full client settings block, sent on join and on every option change.

| Component | Type | Description |
|---|---|---|
| `language()` | `String` | locale code, e.g. `en_us` |
| `viewDistance()` | `int` | render distance in chunks |
| `chatVisibility()` | `ChatVisibility` | chat display preference; send fails when unmapped |
| `chatColorsEnabled()` | `boolean` | colored chat allowed |
| `playerModelParts()` | `int` | skin layer bitmask: cape, jacket, sleeves, pants, hat |
| `mainArm()` | `Arm` | main hand side; send fails when unmapped |
| `filtersText()` | `boolean` | profanity filtering enabled |
| `allowsServerListing()` | `boolean` | may appear in server listings |
| `particleStatus()` | `ParticlesMode` | particle quality; send fails when unmapped |

## C2SClientStatusPacket

Respawn request or statistics request.

| Component | Type | Description |
|---|---|---|
| `mode()` | `ClientStatus` | respawn or request stats; send fails when unmapped |

## C2SClientTickEndPacket

Marks the end of a client tick; no components.

## C2SCloseHandledScreenPacket

Client closed a screen handler.

| Component | Type | Description |
|---|---|---|
| `syncId()` | `int` | sync id of the closed handler |

## C2SCommandExecutionPacket

Unsigned command execution.

| Component | Type | Description |
|---|---|---|
| `command()` | `String` | command text without the leading slash |

## C2SCommonPongPacket

Reply to `S2CCommonPingPacket`.

| Component | Type | Description |
|---|---|---|
| `parameter()` | `int` | value echoed back from the ping |

## C2SCookieResponsePacket

Cookie value returned to the server, in the login, configuration or play phase. Observe-only.

| Component | Type | Description |
|---|---|---|
| `key()` | `String` | namespaced cookie id |
| `payload()` | `byte[]?` | stored cookie bytes, at most 5120, null when the client has none (API 11) |

## C2SCraftRequestPacket

Recipe-book craft request.

| Component | Type | Description |
|---|---|---|
| `syncId()` | `int` | crafting screen handler sync id |
| `recipeId()` | `int` | network recipe index |
| `craftAll()` | `boolean` | craft a full stack instead of one |

## C2SCreativeInventoryActionPacket

Creative-mode slot set. Observe-only.

| Component | Type | Description |
|---|---|---|
| `slot()` | `int` | screen-handler slot index |
| `item()` | `String` | namespaced item id of the placed stack |
| `count()` | `int` | stack size |
| `components()` | `String` | SNBT of the stack's component patch, `!id` keys for removed defaults, `{}` when none (API 11) |

## C2SCustomClickActionPacket

Custom click action from a server dialog, in the configuration or play phase. Sendable since API 13; a send fails on a malformed `id` and on a `payload` that does not parse as SNBT.

| Component | Type | Description |
|---|---|---|
| `id()` | `String` | namespaced action id |
| `payload()` | `String?` | SNBT of the attached NBT, null when there is none (API 11) |

## C2SCustomPayloadPacket

Plugin-channel message, in the configuration or play phase. Observe-only.

| Component | Type | Description |
|---|---|---|
| `channel()` | `String` | namespaced channel id |
| `data()` | `byte[]` | payload bytes as written to the wire after the channel id (API 11) |

## C2SCustomQueryAnswerPacket

Login phase: answer to a server login query. Observe-only. (API 11)

| Component | Type | Description |
|---|---|---|
| `transactionId()` | `int` | id copied from the server query (API 11) |
| `payload()` | `byte[]?` | answer bytes, null when the client did not understand the query (API 11) |

## C2SDebugSubscriptionRequestPacket

Debug-data subscription request. Observe-only.

| Component | Type | Description |
|---|---|---|
| `subscriptions()` | `Set<String>` | namespaced debug subscription ids, at most 32 (API 11) |

## C2SFinishConfigurationPacket

Configuration phase: the client is ready to enter play; no components. Observe-only. (API 11)

## C2SHelloPacket

Login phase: login start. Observe-only. (API 11)

| Component | Type | Description |
|---|---|---|
| `name()` | `String` | player name, at most 16 chars (API 11) |
| `profileId()` | `String` | profile uuid string (API 11) |

## C2SJigsawGeneratingPacket

Generate pressed on a jigsaw block.

| Component | Type | Description |
|---|---|---|
| `x()` | `int` | jigsaw block x |
| `y()` | `int` | jigsaw block y |
| `z()` | `int` | jigsaw block z |
| `maxDepth()` | `int` | generation depth in levels |
| `keepJigsaws()` | `boolean` | leave jigsaw blocks in the result |

## C2SKeepAlivePacket

Keep-alive reply.

| Component | Type | Description |
|---|---|---|
| `id()` | `long` | id copied from the server keep-alive |

## C2SKeyPacket

Login phase: the client's encryption reply. Observe-only. (API 11)

| Component | Type | Description |
|---|---|---|
| `keybytes()` | `byte[]` | shared secret encrypted with the server's public key (API 13) |
| `encryptedChallenge()` | `byte[]` | the server's challenge encrypted with its public key (API 13) |

## C2SLoginAcknowledgedPacket

Login phase: acknowledges login success and switches to configuration; no components. Observe-only. (API 11)

## C2SMessageAcknowledgmentPacket

Acknowledges received chat messages.

| Component | Type | Description |
|---|---|---|
| `offset()` | `int` | number of newly acknowledged messages |

## C2SMoveFullPacket

Movement packet carrying position and rotation.

| Component | Type | Description |
|---|---|---|
| `x()` | `double` | absolute x in blocks |
| `y()` | `double` | absolute y in blocks, feet level |
| `z()` | `double` | absolute z in blocks |
| `yaw()` | `float` | yaw in degrees |
| `pitch()` | `float` | pitch in degrees, -90..90 |
| `onGround()` | `boolean` | standing on ground flag |
| `horizontalCollision()` | `boolean` | collided horizontally this tick |

## C2SMoveLookPacket

Movement packet carrying rotation only.

| Component | Type | Description |
|---|---|---|
| `yaw()` | `float` | yaw in degrees |
| `pitch()` | `float` | pitch in degrees, -90..90 |
| `onGround()` | `boolean` | standing on ground flag |
| `horizontalCollision()` | `boolean` | collided horizontally this tick |

## C2SMoveOnGroundPacket

Movement packet carrying flags only, sent on an idle tick.

| Component | Type | Description |
|---|---|---|
| `onGround()` | `boolean` | standing on ground flag |
| `horizontalCollision()` | `boolean` | collided horizontally this tick |

## C2SMovePositionPacket

Movement packet carrying position only.

| Component | Type | Description |
|---|---|---|
| `x()` | `double` | absolute x in blocks |
| `y()` | `double` | absolute y in blocks, feet level |
| `z()` | `double` | absolute z in blocks |
| `onGround()` | `boolean` | standing on ground flag |
| `horizontalCollision()` | `boolean` | collided horizontally this tick |

## C2SPickItemFromBlockPacket

Middle-click pick block.

| Component | Type | Description |
|---|---|---|
| `x()` | `int` | target block x |
| `y()` | `int` | target block y |
| `z()` | `int` | target block z |
| `includeData()` | `boolean` | copy block-entity data into the picked stack |

## C2SPickItemFromEntityPacket

Middle-click pick entity.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | target entity network id |
| `includeData()` | `boolean` | copy entity data into the picked stack |

## C2SPingRequestPacket

Ping request, in the status or play phase; the server answers with the same value. (API 11)

| Component | Type | Description |
|---|---|---|
| `time()` | `long` | value echoed back by the server, vanilla sends epoch milliseconds (API 11) |

## C2SPlayerActionPacket

Block-break stage, item drop, hand swap or use-release.

| Component | Type | Description |
|---|---|---|
| `action()` | `PlayerAction` | which action; send fails when unmapped |
| `x()` | `int` | target block x |
| `y()` | `int` | target block y |
| `z()` | `int` | target block z |
| `side()` | `Side` | clicked block face; send fails when unmapped |
| `sequence()` | `int` | interaction sequence; used as-is by `send`, replaced by `sendSequenced` |

## C2SPlayerInputPacket

Raw movement key state, one flag per input.

| Component | Type | Description |
|---|---|---|
| `forward()` | `boolean` | forward key held |
| `backward()` | `boolean` | backward key held |
| `left()` | `boolean` | strafe-left key held |
| `right()` | `boolean` | strafe-right key held |
| `jump()` | `boolean` | jump key held |
| `sneak()` | `boolean` | sneak key held |
| `sprint()` | `boolean` | sprint key held |

## C2SPlayerInteractBlockPacket

Right-click on a block.

| Component | Type | Description |
|---|---|---|
| `hand()` | `Hand` | used hand; send fails when null (API 11) |
| `x()` | `int` | clicked block x |
| `y()` | `int` | clicked block y |
| `z()` | `int` | clicked block z |
| `side()` | `Side` | clicked face; send fails when unmapped |
| `hitX()` | `double` | absolute world x of the hit point |
| `hitY()` | `double` | absolute world y of the hit point |
| `hitZ()` | `double` | absolute world z of the hit point |
| `insideBlock()` | `boolean` | ray started inside the block shape |
| `worldBorderHit()` | `boolean` | the ray hit the world border (API 11) |
| `sequence()` | `int` | interaction sequence; used as-is by `send`, replaced by `sendSequenced` |

## C2SPlayerInteractEntityPacket

Right-click on an entity; attacks are `C2SAttackPacket`.

| Component | Type | Description |
|---|---|---|
| `entityId()` | `int` | target entity network id |
| `hand()` | `Hand` | used hand; send fails when null (API 11) |
| `hitX()` | `double` | hit x relative to the entity position (API 11) |
| `hitY()` | `double` | hit y relative to the entity position (API 11) |
| `hitZ()` | `double` | hit z relative to the entity position (API 11) |
| `sneaking()` | `boolean` | player was sneaking |

## C2SPlayerInteractItemPacket

Right-click with the held item, not aimed at a block.

| Component | Type | Description |
|---|---|---|
| `hand()` | `Hand` | used hand; send fails when null (API 11) |
| `sequence()` | `int` | interaction sequence; used as-is by `send`, replaced by `sendSequenced` |
| `yaw()` | `float` | yaw in degrees at use time |
| `pitch()` | `float` | pitch in degrees at use time |

## C2SPlayerLoadedPacket

Client finished loading into the world; no components.

## C2SPlayerSessionPacket

Chat session and public-key announcement. Observe-only.

| Component | Type | Description |
|---|---|---|
| `chatSession()` | `ChatSession` | session uuid, key expiry, RSA key and its Mojang signature — [Screen and chat packets](s2c-screens.md#chatsession) (API 11) |

## C2SPunchPacket

Arm swing sent after an attack; no components. (API 11)

## C2SQueryBlockNbtPacket

Operator block-NBT query, answered by `S2CNbtQueryResponsePacket`.

| Component | Type | Description |
|---|---|---|
| `transactionId()` | `int` | id matched by the response |
| `x()` | `int` | queried block x |
| `y()` | `int` | queried block y |
| `z()` | `int` | queried block z |

## C2SQueryEntityNbtPacket

Operator entity-NBT query, answered by `S2CNbtQueryResponsePacket`.

| Component | Type | Description |
|---|---|---|
| `transactionId()` | `int` | id matched by the response |
| `entityId()` | `int` | queried entity network id |

## C2SRecipeBookDataPacket

Recipe clicked in the recipe book.

| Component | Type | Description |
|---|---|---|
| `recipeId()` | `int` | network recipe index |

## C2SRecipeCategoryOptionsPacket

Per-category recipe-book UI state.

| Component | Type | Description |
|---|---|---|
| `category()` | `RecipeBookCategory` | recipe book tab; send fails when unmapped |
| `guiOpen()` | `boolean` | category panel expanded |
| `filteringCraftable()` | `boolean` | show craftable only |

## C2SRenameItemPacket

Anvil rename field text.

| Component | Type | Description |
|---|---|---|
| `name()` | `String` | new item name |

## C2SRequestCommandCompletionsPacket

Tab-completion request, answered by `S2CCommandSuggestionsPacket`.

| Component | Type | Description |
|---|---|---|
| `completionId()` | `int` | id matched by the response |
| `partialCommand()` | `String` | text typed so far, including the leading slash |

## C2SResourcePackStatusPacket

Resource-pack download and apply status. Observe-only.

| Component | Type | Description |
|---|---|---|
| `id()` | `String` | resource pack uuid string |
| `status()` | `ResourcePackStatus` | accepted, declined, loaded or failed |

## C2SSelectKnownPacks

Configuration phase: data packs the client already has. Observe-only. (API 11)

| Component | Type | Description |
|---|---|---|
| `knownPacks()` | `List<KnownPack>` | packs found on the client, at most 64 (API 11) |

### KnownPack

Shared with `S2CSelectKnownPacks` (API 11).

| Component | Type | Description |
|---|---|---|
| `namespace()` | `String` | pack namespace, `minecraft` for vanilla packs (API 11) |
| `id()` | `String` | pack id (API 11) |
| `version()` | `String` | pack version string (API 11) |

## C2SSelectMerchantTradePacket

Villager trade selection.

| Component | Type | Description |
|---|---|---|
| `tradeId()` | `int` | index into the offer list |

## C2SSelectSlotPacket

Hotbar slot selection.

| Component | Type | Description |
|---|---|---|
| `slot()` | `int` | hotbar index 0..8; send fails outside that range |

## C2SSetGameRulePacket

Game rule edits from the in-world game rules screen. (API 11)

| Component | Type | Description |
|---|---|---|
| `entries()` | `List<Entry>` | changed rules; send fails on a null entry, value or unparseable id (API 11) |

### Entry

| Component | Type | Description |
|---|---|---|
| `gameRule()` | `String` | namespaced game rule id (API 11) |
| `value()` | `String` | new value as text (API 11) |

## C2SSetTestBlockPacket

Test block configuration write.

| Component | Type | Description |
|---|---|---|
| `x()` | `int` | test block x |
| `y()` | `int` | test block y |
| `z()` | `int` | test block z |
| `mode()` | `TestBlockMode` | test block mode; send fails when unmapped |
| `message()` | `String` | message field text |

## C2SSlotChangedStatePacket

Crafter slot enabled or disabled.

| Component | Type | Description |
|---|---|---|
| `slotId()` | `int` | crafter slot index |
| `screenHandlerId()` | `int` | screen handler sync id |
| `newState()` | `boolean` | true enables the slot |

## C2SSpectatorActionPacket

Spectator click on an entity. (API 11)

| Component | Type | Description |
|---|---|---|
| `spectateEntityId()` | `Integer?` | entity to spectate through, null sends a click with no target (API 11) |

## C2SSpectatorTeleportPacket

Spectator teleport to a player by uuid.

| Component | Type | Description |
|---|---|---|
| `uuid()` | `String` | target player uuid string; send fails when null or unparseable |

## C2SStatusRequestPacket

Status phase: server-list status request; no components. Observe-only. (API 11)

## C2STeleportConfirmPacket

Confirms a teleport id from `S2CPlayerPositionLookPacket`.

| Component | Type | Description |
|---|---|---|
| `teleportId()` | `int` | id copied from the server teleport |
| `x()` | `double` | player x after the teleport (API 11) |
| `y()` | `double` | player y after the teleport (API 11) |
| `z()` | `double` | player z after the teleport (API 11) |
| `yaw()` | `float` | player yaw in degrees after the teleport (API 11) |
| `pitch()` | `float` | player pitch in degrees after the teleport (API 11) |

## C2STestInstanceBlockActionPacket

Button pressed on a test instance block, with the block's edited settings. Observe-only.

| Component | Type | Description |
|---|---|---|
| `x()` | `int` | test instance block x |
| `y()` | `int` | test instance block y |
| `z()` | `int` | test instance block z |
| `action()` | `TestInstanceBlockAction` | which button was pressed |
| `test()` | `String?` | namespaced test instance id, null when none is set (API 11) |
| `sizeX()` | `int` | test area size x in blocks (API 11) |
| `sizeY()` | `int` | test area size y in blocks (API 11) |
| `sizeZ()` | `int` | test area size z in blocks (API 11) |
| `rotation()` | `BlockRotation` | test structure rotation (API 11) |
| `ignoreEntities()` | `boolean` | exclude entities from the test structure (API 11) |
| `status()` | `TestInstanceBlockStatus` | test run state (API 11) |
| `errorMessage()` | `Text?` | last error, null when none (API 11) |

## C2SUpdateBeaconPacket

Beacon effect selection.

| Component | Type | Description |
|---|---|---|
| `primary()` | `String?` | namespaced status effect id, null or blank means none |
| `secondary()` | `String?` | namespaced status effect id, null or blank means none |

An unknown or unparseable id is sent as "none" instead of failing the send.

## C2SUpdateCommandBlockMinecartPacket

Command-block minecart edit.

| Component | Type | Description |
|---|---|---|
| `command()` | `String` | command text |
| `trackOutput()` | `boolean` | store the last output |
| `entityId()` | `int` | minecart entity network id |

## C2SUpdateCommandBlockPacket

Command block edit.

| Component | Type | Description |
|---|---|---|
| `x()` | `int` | command block x |
| `y()` | `int` | command block y |
| `z()` | `int` | command block z |
| `command()` | `String` | command text |
| `type()` | `CommandBlockType` | impulse, chain or repeat; send fails when unmapped |
| `trackOutput()` | `boolean` | store the last output |
| `conditional()` | `boolean` | conditional mode |
| `alwaysActive()` | `boolean` | always active instead of needing redstone |

## C2SUpdateDifficultyLockPacket

Difficulty lock toggle; single-player or LAN host only.

| Component | Type | Description |
|---|---|---|
| `difficultyLocked()` | `boolean` | lock the world difficulty |

## C2SUpdateDifficultyPacket

Difficulty change; single-player or LAN host only.

| Component | Type | Description |
|---|---|---|
| `difficulty()` | `Difficulty` | requested difficulty; send fails when unmapped |

## C2SUpdateJigsawPacket

Jigsaw block edit. Observe-only.

| Component | Type | Description |
|---|---|---|
| `x()` | `int` | jigsaw block x |
| `y()` | `int` | jigsaw block y |
| `z()` | `int` | jigsaw block z |
| `name()` | `String` | namespaced jigsaw name |
| `target()` | `String` | namespaced target jigsaw name |
| `pool()` | `String` | namespaced template pool id |
| `finalState()` | `String` | block state string placed after generation |
| `jointType()` | `JigsawJoint` | rollable or aligned joint |
| `selectionPriority()` | `int` | selection order weight |
| `placementPriority()` | `int` | placement order weight |

## C2SUpdatePlayerAbilitiesPacket

Flight toggle.

| Component | Type | Description |
|---|---|---|
| `flying()` | `boolean` | player is flying |

`send` builds a fresh abilities object with only `flying` set; the other ability flags are not carried.

## C2SUpdateSignPacket

Sign text write.

| Component | Type | Description |
|---|---|---|
| `x()` | `int` | sign block x |
| `y()` | `int` | sign block y |
| `z()` | `int` | sign block z |
| `front()` | `boolean` | true edits the front face, false the back |
| `line1()` | `String` | first text line |
| `line2()` | `String` | second text line |
| `line3()` | `String` | third text line |
| `line4()` | `String` | fourth text line |

## C2SUpdateStructureBlockPacket

Structure block edit.

| Component | Type | Description |
|---|---|---|
| `x()` | `int` | structure block x |
| `y()` | `int` | structure block y |
| `z()` | `int` | structure block z |
| `action()` | `StructureBlockAction` | update, save, load or detect; send fails when unmapped |
| `mode()` | `StructureBlockMode` | save, load, corner or data; send fails when unmapped |
| `templateName()` | `String` | structure name field |
| `offsetX()` | `int` | relative offset x in blocks |
| `offsetY()` | `int` | relative offset y in blocks |
| `offsetZ()` | `int` | relative offset z in blocks |
| `sizeX()` | `int` | structure size x in blocks |
| `sizeY()` | `int` | structure size y in blocks |
| `sizeZ()` | `int` | structure size z in blocks |
| `mirror()` | `BlockMirror` | mirror setting; send fails when unmapped |
| `rotation()` | `BlockRotation` | rotation setting; send fails when unmapped |
| `metadata()` | `String` | data-mode metadata string |
| `ignoreEntities()` | `boolean` | exclude entities from save and load |
| `strict()` | `boolean` | strict placement mode |
| `showAir()` | `boolean` | render invisible blocks |
| `showBoundingBox()` | `boolean` | render the bounding box |
| `integrity()` | `float` | load integrity, 0..1 |
| `seed()` | `long` | integrity randomization seed |

## C2SVehicleMovePacket

Position and rotation of the vehicle the player drives.

| Component | Type | Description |
|---|---|---|
| `x()` | `double` | absolute vehicle x in blocks |
| `y()` | `double` | absolute vehicle y in blocks |
| `z()` | `double` | absolute vehicle z in blocks |
| `yaw()` | `float` | vehicle yaw in degrees |
| `pitch()` | `float` | vehicle pitch in degrees |
| `onGround()` | `boolean` | vehicle standing on ground flag |
