# Screen and chat packets

Server-to-client records about screen handlers, inventories, trades, the recipe book, chat, titles, the tab list, the scoreboard and connection housekeeping. All 65 except the two bundle records arrive through `PacketReceiveEvent` and none of them can be sent; text in them is a `Text` component, an item is a namespaced id plus a count, and an enum component is `null` when the vanilla constant has no same-named twin — [Packets](../packets.md).

```kotlin
on<PacketReceiveEvent> { e ->
    val packet = e.packet()
    if (packet !is S2CScreenHandlerSlotUpdatePacket) return@on
    if (packet.item() == "minecraft:air") return@on

    log.info("slot ${packet.slot()}: ${packet.item()} x${packet.count()}")
}
```

## S2CAdvancementUpdatePacket

Advancement list sync: added advancements, removed ids and criterion progress.

| Component | Type | Description |
|---|---|---|
| `clearCurrent()` | `boolean` | replace the whole advancement set instead of merging |
| `added()` | `List<Advancement>` | advancements added or replaced (API 11) |
| `toRemove()` | `List<String>` | namespaced ids of the removed advancements |
| `progress()` | `Map<String, Map<String, Long>>` | advancement id to criterion to obtain time (API 11) |
| `showToast()` | `boolean` | show the toast for newly earned advancements |

In `progress()` the time is epoch milliseconds, null for a criterion not obtained yet.

### S2CAdvancementUpdatePacket.Advancement

One entry of `added()` (API 11).

| Component | Type | Description |
|---|---|---|
| `id()` | `String` | namespaced advancement id (API 11) |
| `parent()` | `String?` | namespaced parent id, null for a root (API 11) |
| `display()` | `Display?` | tab display data, null for a hidden-from-tabs advancement (API 11) |
| `requirements()` | `List<List<String>>` | criterion names, AND of OR groups (API 11) |
| `sendsTelemetryEvent()` | `boolean` | earning it sends a telemetry event (API 11) |
| `x()` | `float` | tab layout column (API 11) |
| `y()` | `float` | tab layout row (API 11) |

### S2CAdvancementUpdatePacket.Display

The `display()` of an advancement (API 11).

| Component | Type | Description |
|---|---|---|
| `title()` | `Text` | title (API 11) |
| `description()` | `Text` | description (API 11) |
| `iconItem()` | `String` | namespaced icon item id (API 11) |
| `iconCount()` | `int` | icon stack size (API 11) |
| `iconComponents()` | `String` | SNBT of the icon's component patch, `!id` keys for removed defaults, `{}` when none (API 11) |
| `type()` | `AdvancementType?` | frame: task, challenge or goal — [Packet enums](enums.md) (API 11) |
| `background()` | `String?` | namespaced tab background texture id, roots only (API 11) |
| `showToast()` | `boolean` | earning it shows a toast (API 11) |
| `hidden()` | `boolean` | hidden until earned (API 11) |

## S2CBossBarPacket

Boss bar added, removed or updated; each action fills only its own components, the rest are null.

| Component | Type | Description |
|---|---|---|
| `uuid()` | `String` | boss bar uuid string |
| `action()` | `BossBarAction?` | which field group this packet changes |
| `name()` | `Text?` | title, on `ADD` and `UPDATE_NAME` (API 11) |
| `progress()` | `Float?` | fill 0..1, on `ADD` and `UPDATE_PROGRESS` (API 11) |
| `color()` | `BossBarColor?` | bar colour, on `ADD` and `UPDATE_STYLE` (API 11) |
| `overlay()` | `BossBarOverlay?` | notch style, on `ADD` and `UPDATE_STYLE` (API 11) |
| `darkenScreen()` | `Boolean?` | darkens the sky, on `ADD` and `UPDATE_PROPERTIES` (API 11) |
| `playMusic()` | `Boolean?` | plays boss music, on `ADD` and `UPDATE_PROPERTIES` (API 11) |
| `createWorldFog()` | `Boolean?` | adds world fog, on `ADD` and `UPDATE_PROPERTIES` (API 11) |

## S2CBundlePacket

Packet bundle; fires once before its contained packets, which then fire their own events. Cancelling it drops the whole bundle.

| Component | Type | Description |
|---|---|---|
| `subPackets()` | `List<S2CPacket>` | contained packets in order, ones without a script class left out (API 13) |

## S2CChatMessagePacket

Signed player chat.

| Component | Type | Description |
|---|---|---|
| `globalIndex()` | `int` | server-wide message index |
| `sender()` | `String` | sender uuid string |
| `index()` | `int` | per-sender message index |
| `signature()` | `byte[]?` | 256-byte message signature, null when unsigned (API 11) |
| `content()` | `String` | signed body text (API 11) |
| `timeStamp()` | `long` | send time, epoch milliseconds (API 11) |
| `salt()` | `long` | signature salt (API 11) |
| `lastSeen()` | `List<PackedMessageSignature>` | last-seen messages the signature covers (API 11) |
| `unsignedContent()` | `Text?` | server-modified display text, null when the signed body is shown (API 11) |
| `filterMask()` | `FilterMask` | which parts of `content()` are filtered (API 11) |
| `chatType()` | `BoundChatType` | chat type and decoration names (API 11) |

## S2CChatSuggestionsPacket

Server-driven chat completion list.

| Component | Type | Description |
|---|---|---|
| `action()` | `ChatSuggestionAction?` | add, remove or replace the list |
| `entries()` | `List<String>` | suggestion strings |

## S2CClearDialogPacket

Closes the open server dialog. No components.

## S2CClearTitlePacket

Clears the title and the subtitle.

| Component | Type | Description |
|---|---|---|
| `reset()` | `boolean` | also reset the fade-in, stay and fade-out timings |

## S2CCloseScreenPacket

The server closes a screen handler.

| Component | Type | Description |
|---|---|---|
| `syncId()` | `int` | screen handler sync id, 0 is the player inventory |

## S2CCommandSuggestionsPacket

Tab-completion reply.

| Component | Type | Description |
|---|---|---|
| `id()` | `int` | completion id matching the request |
| `start()` | `int` | start index of the replaced range in the input |
| `length()` | `int` | length of the replaced range |
| `suggestions()` | `List<Entry>` | completions in display order (API 11) |

### S2CCommandSuggestionsPacket.Entry

One completion (API 11).

| Component | Type | Description |
|---|---|---|
| `text()` | `String` | completion text (API 11) |
| `tooltip()` | `Text?` | tooltip, null when none (API 11) |

## S2CCommandTreePacket

Brigadier command tree as the flat node list of the wire.

| Component | Type | Description |
|---|---|---|
| `rootIndex()` | `int` | index of the root node in `nodes()` (API 11) |
| `nodes()` | `List<Node>` | every node, referenced by index (API 11) |

### S2CCommandTreePacket.Node

One node (API 11).

| Component | Type | Description |
|---|---|---|
| `flags()` | `int` | vanilla node flag byte, see below (API 11) |
| `redirect()` | `int` | redirect target index, 0 without the redirect flag (API 11) |
| `children()` | `List<Integer>` | child node indices (API 11) |
| `name()` | `String?` | literal text or argument name, null for the root (API 11) |
| `argumentType()` | `String?` | namespaced argument type id, arguments only (API 11) |
| `argumentProperties()` | `String?` | argument properties as a JSON object, arguments only (API 11) |
| `suggestionType()` | `String?` | namespaced custom suggestion type id, e.g. `minecraft:ask_server` (API 11) |

`flags() & 3` is the node type: 0 root, 1 literal, 2 argument. Bit 4 executable, 8 has a redirect, 16 custom suggestions, 32 restricted.

## S2CCommonPingPacket

Server ping; the client answers with `C2SCommonPongPacket`.

| Component | Type | Description |
|---|---|---|
| `parameter()` | `int` | value to echo back |

## S2CCookieRequestPacket

The server asks for a stored cookie.

| Component | Type | Description |
|---|---|---|
| `key()` | `String` | namespaced cookie id |

## S2CCooldownUpdatePacket

Item-use cooldown set or cleared.

| Component | Type | Description |
|---|---|---|
| `cooldownGroup()` | `String` | namespaced cooldown group id |
| `cooldown()` | `int` | cooldown length in ticks, 0 clears it |

## S2CCraftFailedResponsePacket

A recipe-book craft request was rejected.

| Component | Type | Description |
|---|---|---|
| `syncId()` | `int` | screen handler sync id of the rejected request |
| `recipeDisplay()` | `String` | ghost recipe to show, SNBT with `type` (API 11) |

## S2CCustomPayloadPacket

Plugin-channel message, in the configuration or play phase.

| Component | Type | Description |
|---|---|---|
| `channel()` | `String` | namespaced channel id |
| `data()` | `byte[]` | payload bytes after the channel id, empty when the client discarded them (API 11) |

## S2CCustomReportDetailsPacket

Key/value details the server wants attached to crash reports.

| Component | Type | Description |
|---|---|---|
| `details()` | `Map<String, String>` | immutable copy of the detail entries |

## S2CDebugSamplePacket

Debug profiler sample push.

| Component | Type | Description |
|---|---|---|
| `sample()` | `List<Long>` | raw sample values, meaning depends on `debugSampleType()` |
| `debugSampleType()` | `DebugSampleType?` | which profiler produced the sample |

## S2CDisconnectPacket

The server disconnects the client.

| Component | Type | Description |
|---|---|---|
| `reason()` | `Text` | disconnect reason (API 11) |

## S2CEnterReconfigurationPacket

The connection moves to the configuration phase. No components.

## S2CEventDebugPacket

Debug event push.

| Component | Type | Description |
|---|---|---|
| `subscription()` | `String` | namespaced debug subscription id (API 11) |
| `value()` | `byte[]` | event value in the subscription's wire encoding (API 11) |

## S2CGameMessagePacket

System message; player chat arrives as `S2CChatMessagePacket` instead.

| Component | Type | Description |
|---|---|---|
| `content()` | `Text` | message (API 11) |
| `overlay()` | `boolean` | draw on the action bar instead of the chat log |

## S2CInventoryPacket

Full contents resend for one screen handler.

| Component | Type | Description |
|---|---|---|
| `syncId()` | `int` | screen handler sync id, 0 is the player inventory |
| `revision()` | `int` | handler state revision |
| `contents()` | `List<Stack>` | slot contents in slot order |
| `cursorItem()` | `String` | namespaced item id on the cursor, `minecraft:air` when empty |
| `cursorCount()` | `int` | cursor stack size |
| `cursorComponents()` | `String` | SNBT of the cursor stack's component patch, `!id` keys for removed defaults, `{}` when none (API 11) |

### S2CInventoryPacket.Stack

One entry of `contents()`.

| Component | Type | Description |
|---|---|---|
| `item()` | `String` | namespaced item id, `minecraft:air` when empty |
| `count()` | `int` | stack size |
| `components()` | `String` | SNBT of the stack's component patch, `!id` keys for removed defaults, `{}` when none (API 11) |

## S2CKeepAlivePacket

Keep-alive; the client echoes the id back in `C2SKeepAlivePacket`.

| Component | Type | Description |
|---|---|---|
| `id()` | `long` | keep-alive id to echo back |

## S2CLowDiskSpaceWarningPacket

The server is low on disk space; the client shows a warning toast. No components. (API 11)

## S2CNbtQueryResponsePacket

Reply to `C2SQueryBlockNbtPacket` or `C2SQueryEntityNbtPacket`.

| Component | Type | Description |
|---|---|---|
| `transactionId()` | `int` | id matching the request |
| `nbt()` | `String` | SNBT text of the result, empty when the query returned nothing |

## S2COpenMountScreenPacket

Opens the horse or mount inventory screen.

| Component | Type | Description |
|---|---|---|
| `syncId()` | `int` | screen handler sync id |
| `slotColumnCount()` | `int` | number of chest slot columns |
| `mountId()` | `int` | mount entity network id |

## S2COpenScreenPacket

Opens a container screen.

| Component | Type | Description |
|---|---|---|
| `syncId()` | `int` | screen handler sync id |
| `screenHandler()` | `String` | namespaced screen handler type id |
| `name()` | `Text` | window title (API 11) |

## S2COpenWrittenBookPacket

Opens the written-book reader for the held book.

| Component | Type | Description |
|---|---|---|
| `hand()` | `Hand?` | hand holding the book — [Inventory and items](../../game/inventory.md) |

## S2COverlayMessagePacket

Action bar text.

| Component | Type | Description |
|---|---|---|
| `text()` | `Text` | action bar message (API 11) |

## S2CPlayerListHeaderPacket

Tab-list header and footer.

| Component | Type | Description |
|---|---|---|
| `header()` | `Text` | header (API 11) |
| `footer()` | `Text` | footer (API 11) |

## S2CPlayerListPacket

Tab-list update.

| Component | Type | Description |
|---|---|---|
| `actions()` | `List<PlayerListAction>` | field groups this packet carries, unmapped constants dropped |
| `entries()` | `List<Entry>` | one entry per updated player (API 11) |

### S2CPlayerListPacket.Entry

One player (API 11). Only the fields of `actions()` come from the server; the rest hold vanilla defaults.

| Component | Type | Description |
|---|---|---|
| `profileId()` | `String` | player uuid string (API 11) |
| `profile()` | `GameProfile?` | name and skin properties, `ADD_PLAYER` only (API 11) |
| `listed()` | `boolean` | shown in the tab list, `UPDATE_LISTED` (API 11) |
| `latency()` | `int` | ping in ms, `UPDATE_LATENCY` (API 11) |
| `gameMode()` | `GameMode?` | game mode, `UPDATE_GAME_MODE` (API 11) |
| `displayName()` | `Text?` | tab name override, `UPDATE_DISPLAY_NAME` (API 11) |
| `showHat()` | `boolean` | hat skin layer shown, `UPDATE_HAT` (API 11) |
| `listOrder()` | `int` | tab sort priority, `UPDATE_LIST_ORDER` (API 11) |
| `chatSession()` | `ChatSession?` | chat signing session, `INITIALIZE_CHAT` (API 11) |

### ChatSession

A player's chat signing session, also in `C2SPlayerSessionPacket` (API 11).

| Component | Type | Description |
|---|---|---|
| `sessionId()` | `String` | session uuid string (API 11) |
| `expiresAt()` | `long` | key expiry, epoch milliseconds (API 11) |
| `publicKey()` | `byte[]` | X.509-encoded public key (API 11) |
| `keySignature()` | `byte[]` | Mojang signature of the key (API 11) |

## S2CPlayerRemovePacket

Players removed from the tab list.

| Component | Type | Description |
|---|---|---|
| `profileIds()` | `List<String>` | removed player uuid strings |

## S2CPostEffectsPacket

Post-processing effects applied to the player's view. (API 11)

| Component | Type | Description |
|---|---|---|
| `postEffects()` | `List<String>` | namespaced post effect ids, empty clears them (API 11) |

## S2CProfilelessChatMessagePacket

Chat message with no player profile behind it: console output, command output.

| Component | Type | Description |
|---|---|---|
| `message()` | `Text` | message (API 11) |
| `chatType()` | `BoundChatType` | chat type and decoration names (API 11) |

## S2CRecipeBookAddPacket

Recipe-book entries added.

| Component | Type | Description |
|---|---|---|
| `entries()` | `List<Entry>` | added recipes (API 11) |
| `replace()` | `boolean` | replace the whole known-recipe set instead of merging |

### S2CRecipeBookAddPacket.Entry

One recipe (API 11).

| Component | Type | Description |
|---|---|---|
| `id()` | `int` | network recipe index, as in `S2CRecipeBookRemovePacket` (API 11) |
| `display()` | `String` | how the book draws the recipe, SNBT with `type` (API 11) |
| `group()` | `Integer?` | display group, null when ungrouped (API 11) |
| `category()` | `String` | namespaced recipe book category id (API 11) |
| `craftingRequirements()` | `List<List<String>>?` | per ingredient the accepted item ids, null when none (API 11) |
| `notification()` | `boolean` | show the new-recipe toast (API 11) |
| `highlight()` | `boolean` | highlight it as new in the book (API 11) |

## S2CRecipeBookRemovePacket

Recipe-book entries removed.

| Component | Type | Description |
|---|---|---|
| `recipes()` | `List<Integer>` | removed network recipe indices |

## S2CRecipeBookSettingsPacket

Per-book recipe-book UI settings.

| Component | Type | Description |
|---|---|---|
| `craftingOpen()` | `boolean` | crafting book open (API 11) |
| `craftingFiltering()` | `boolean` | crafting book shows craftable only (API 11) |
| `furnaceOpen()` | `boolean` | furnace book open (API 11) |
| `furnaceFiltering()` | `boolean` | furnace book shows craftable only (API 11) |
| `blastFurnaceOpen()` | `boolean` | blast furnace book open (API 11) |
| `blastFurnaceFiltering()` | `boolean` | blast furnace book shows craftable only (API 11) |
| `smokerOpen()` | `boolean` | smoker book open (API 11) |
| `smokerFiltering()` | `boolean` | smoker book shows craftable only (API 11) |

## S2CRemoveMessagePacket

The server deletes a chat message it sent.

| Component | Type | Description |
|---|---|---|
| `messageSignature()` | `PackedMessageSignature` | signature of the message to delete (API 11) |

## S2CResourcePackRemovePacket

Removes a server resource pack.

| Component | Type | Description |
|---|---|---|
| `id()` | `String?` | pack uuid string, null removes every server pack |

## S2CResourcePackSendPacket

The server offers a resource pack.

| Component | Type | Description |
|---|---|---|
| `id()` | `String` | pack uuid string |
| `url()` | `String` | download URL |
| `hash()` | `String` | SHA-1 hex digest of the pack, empty when not provided |
| `required()` | `boolean` | declining disconnects the client |
| `prompt()` | `Text?` | prompt shown in the dialog (API 11) |

## S2CScoreboardDisplayPacket

Assigns an objective to a display slot.

| Component | Type | Description |
|---|---|---|
| `slot()` | `ScoreboardSlot?` | sidebar, tab list or below-name slot |
| `name()` | `String?` | objective name, null clears the slot |

## S2CScoreboardObjectiveUpdatePacket

Objective created, removed or updated.

| Component | Type | Description |
|---|---|---|
| `name()` | `String` | internal objective name |
| `displayName()` | `Text` | display title (API 11) |
| `type()` | `ScoreboardRenderType?` | number or hearts rendering |
| `numberFormat()` | `NumberFormat?` | score number format, null when default or on remove (API 11) |
| `mode()` | `int` | 0 add, 1 remove, 2 update |

## S2CScoreboardScoreResetPacket

Removes score entries.

| Component | Type | Description |
|---|---|---|
| `scoreHolderName()` | `String` | score holder, a player name or a selector result |
| `objectiveName()` | `String?` | objective to clear, null clears the holder everywhere |

## S2CScoreboardScoreUpdatePacket

Score value set.

| Component | Type | Description |
|---|---|---|
| `scoreHolderName()` | `String` | score holder name |
| `objectiveName()` | `String` | objective name |
| `score()` | `int` | new score value |
| `display()` | `Text?` | override for the displayed line (API 11) |
| `numberFormat()` | `NumberFormat?` | number format of this score, null for the objective's (API 11) |

## S2CScreenHandlerPropertyUpdatePacket

One screen handler property: furnace progress, enchantment levels, beacon effect.

| Component | Type | Description |
|---|---|---|
| `syncId()` | `int` | screen handler sync id |
| `propertyId()` | `int` | handler-specific property index |
| `value()` | `int` | new property value |

## S2CScreenHandlerSlotUpdatePacket

One slot's contents changed.

| Component | Type | Description |
|---|---|---|
| `syncId()` | `int` | screen handler sync id, -1 targets the cursor stack |
| `revision()` | `int` | handler state revision |
| `slot()` | `int` | slot index |
| `item()` | `String` | namespaced item id, `minecraft:air` when empty |
| `count()` | `int` | stack size |
| `components()` | `String` | SNBT of the stack's component patch, `!id` keys for removed defaults, `{}` when none (API 11) |

## S2CSelectAdvancementTabPacket

The server switches the open advancement tab.

| Component | Type | Description |
|---|---|---|
| `tabId()` | `String?` | namespaced advancement tab id, null deselects |

## S2CServerLinksPacket

Server-provided links for the pause menu.

| Component | Type | Description |
|---|---|---|
| `links()` | `List<Entry>` | links in display order (API 11) |

### S2CServerLinksPacket.Entry

One link (API 11). Exactly one of `knownType()` and `customName()` is set.

| Component | Type | Description |
|---|---|---|
| `knownType()` | `KnownLinkType?` | built-in label — [Packet enums](enums.md) (API 11) |
| `customName()` | `Text?` | custom label (API 11) |
| `link()` | `String` | link URL as sent, not validated (API 11) |

## S2CServerMetadataPacket

In-play server metadata.

| Component | Type | Description |
|---|---|---|
| `description()` | `Text` | MOTD (API 11) |
| `iconBytes()` | `byte[]?` | PNG server icon, null when none (API 11) |

## S2CServerTransferPacket

The server tells the client to connect elsewhere.

| Component | Type | Description |
|---|---|---|
| `host()` | `String` | target hostname or address |
| `port()` | `int` | target port |

## S2CSetCursorItemPacket

Sets the stack held on the mouse cursor.

| Component | Type | Description |
|---|---|---|
| `item()` | `String` | namespaced item id, `minecraft:air` when empty |
| `count()` | `int` | stack size |
| `components()` | `String` | SNBT of the stack's component patch, `!id` keys for removed defaults, `{}` when none (API 11) |

## S2CSetPlayerInventoryPacket

Sets one player-inventory slot outside any open handler.

| Component | Type | Description |
|---|---|---|
| `slot()` | `int` | player inventory slot index |
| `item()` | `String` | namespaced item id, `minecraft:air` when empty |
| `count()` | `int` | stack size |
| `components()` | `String` | SNBT of the stack's component patch, `!id` keys for removed defaults, `{}` when none (API 11) |

## S2CSetTradeOffersPacket

Villager or wandering-trader offer list.

| Component | Type | Description |
|---|---|---|
| `syncId()` | `int` | merchant screen handler sync id |
| `levelProgress()` | `int` | merchant level, 1..5 |
| `experience()` | `int` | merchant experience points |
| `leveled()` | `boolean` | merchant can level up, false for a wandering trader |
| `refreshable()` | `boolean` | offers restock over time |
| `offers()` | `List<Offer>` | trades in display order |

### S2CSetTradeOffersPacket.Offer

One trade.

| Component | Type | Description |
|---|---|---|
| `buyItem()` | `String` | namespaced first input id (API 11) |
| `buyCount()` | `int` | first input base count, before price adjustment (API 11) |
| `buyComponents()` | `String` | SNBT of the components the first input must match exactly, `{}` when any (API 11) |
| `secondBuyItem()` | `String?` | namespaced second input id, null on one-input trades |
| `secondBuyCount()` | `int` | second input stack size, 0 when absent |
| `secondBuyComponents()` | `String?` | SNBT of the components the second input must match exactly, null when absent (API 11) |
| `sellItem()` | `String` | namespaced output item id |
| `sellCount()` | `int` | output stack size |
| `sellComponents()` | `String` | SNBT of the output stack's component patch, `!id` keys for removed defaults, `{}` when none (API 11) |
| `uses()` | `int` | times this trade has been used |
| `maxUses()` | `int` | uses before the trade locks |
| `disabled()` | `boolean` | trade is currently locked out |
| `xp()` | `int` | merchant experience the trade gives (API 11) |
| `specialPrice()` | `int` | price adjustment added to the first input (API 11) |
| `priceMultiplier()` | `float` | demand price multiplier (API 11) |
| `demand()` | `int` | demand counter that raises the price (API 11) |

## S2CShowDialogPacket

Opens a server dialog.

| Component | Type | Description |
|---|---|---|
| `dialog()` | `String` | SNBT: a quoted dialog id, or the inline dialog with `type` (API 11) |

## S2CSignEditorOpenPacket

Opens the sign text editor.

| Component | Type | Description |
|---|---|---|
| `x()` | `int` | sign block x |
| `y()` | `int` | sign block y |
| `z()` | `int` | sign block z |
| `front()` | `boolean` | true edits the front face, false the back |

## S2CStatisticsPacket

Statistics screen data.

| Component | Type | Description |
|---|---|---|
| `stats()` | `List<Stat>` | statistic entries |

### S2CStatisticsPacket.Stat

One statistic.

| Component | Type | Description |
|---|---|---|
| `stat()` | `String` | stat type and value joined, e.g. `minecraft:mined:minecraft:stone` |
| `value()` | `int` | raw counter, time stats in ticks, distance stats in cm |

## S2CStoreCookiePacket

The server stores a cookie on the client.

| Component | Type | Description |
|---|---|---|
| `key()` | `String` | namespaced cookie id |
| `payload()` | `byte[]` | cookie bytes, at most 5120 (API 11) |

## S2CSubtitlePacket

Title subtitle line.

| Component | Type | Description |
|---|---|---|
| `text()` | `Text` | subtitle (API 11) |

## S2CSynchronizeRecipesPacket

Recipe data the client needs.

| Component | Type | Description |
|---|---|---|
| `itemSets()` | `Map<String, List<String>>` | property set id to accepted item ids, e.g. `minecraft:furnace_input` (API 11) |
| `stonecutterRecipes()` | `List<StonecutterEntry>` | stonecutter recipes in selection order (API 11) |

### S2CSynchronizeRecipesPacket.StonecutterEntry

One stonecutter recipe (API 11).

| Component | Type | Description |
|---|---|---|
| `input()` | `List<String>` | accepted input item ids (API 11) |
| `optionDisplay()` | `String` | how the option button draws the result, SNBT with `type` (API 11) |

## S2CSynchronizeTagsPacket

Registry tag sync.

| Component | Type | Description |
|---|---|---|
| `tags()` | `Map<String, Map<String, List<Integer>>>` | registry id to tag id to entry network ids (API 11) |

## S2CTeamPacket

Scoreboard team created, updated or removed, or members added to it and removed from it.

| Component | Type | Description |
|---|---|---|
| `teamName()` | `String` | internal team name |
| `playerNames()` | `List<String>` | affected member names, empty on a pure team update |
| `teamOperation()` | `TeamOperation?` | what happens to the team itself |
| `playerListOperation()` | `TeamPlayerListOperation?` | what happens to the member list |
| `displayName()` | `Text?` | team display name (API 11) |
| `prefix()` | `Text?` | name prefix (API 11) |
| `suffix()` | `Text?` | name suffix (API 11) |
| `friendlyFlags()` | `Integer?` | bitmask, 1 friendly fire, 2 see invisible teammates |
| `color()` | `TeamColor?` | team colour, null when the team has none (API 11) |
| `nameTagVisibilityRule()` | `TeamVisibilityRule?` | when nametags render |
| `collisionRule()` | `TeamCollisionRule?` | when entities collide |

The seven detail components from `displayName()` down are null unless the packet carries team data, that is on create and update.

## S2CTitleFadePacket

Title animation timings.

| Component | Type | Description |
|---|---|---|
| `fadeInTicks()` | `int` | fade-in duration in ticks |
| `stayTicks()` | `int` | hold duration in ticks |
| `fadeOutTicks()` | `int` | fade-out duration in ticks |

## S2CTitlePacket

Title main line.

| Component | Type | Description |
|---|---|---|
| `text()` | `Text` | title (API 11) |

## S2CUpdateSelectedSlotPacket

The server forces the hotbar selection.

| Component | Type | Description |
|---|---|---|
| `slot()` | `int` | hotbar index 0..8 |

## GameProfile

A player profile (API 11).

| Component | Type | Description |
|---|---|---|
| `id()` | `String` | player uuid string (API 11) |
| `name()` | `String` | player name (API 11) |
| `properties()` | `List<Property>` | profile properties, e.g. `textures` (API 11) |

### GameProfile.Property

| Component | Type | Description |
|---|---|---|
| `name()` | `String` | property name (API 11) |
| `value()` | `String` | property value, base64 for `textures` (API 11) |
| `signature()` | `String?` | Mojang signature, null when unsigned (API 11) |

## PackedMessageSignature

A chat signature as sent: a cache index or the full bytes (API 11).

| Component | Type | Description |
|---|---|---|
| `id()` | `int` | index into the client signature cache, -1 for a full signature (API 11) |
| `fullSignature()` | `byte[]?` | 256 signature bytes when `id()` is -1, otherwise null (API 11) |

## BoundChatType

A chat type with its decoration arguments (API 11).

| Component | Type | Description |
|---|---|---|
| `chatType()` | `String` | namespaced chat type id, e.g. `minecraft:chat`, `[unregistered]` when inline (API 11) |
| `inlineChatType()` | `String?` | inline chat type as SNBT, null when registered (API 11) |
| `name()` | `Text` | sender name (API 11) |
| `targetName()` | `Text?` | target name, e.g. for `/msg` (API 11) |

## FilterMask

Which characters of a chat message the server filtered (API 11).

| Component | Type | Description |
|---|---|---|
| `type()` | `FilterMaskType` | pass-through, fully or partially filtered — [Packet enums](enums.md) (API 11) |
| `mask()` | `BitSet` | filtered character indices, empty unless partially filtered (API 11) |

## NumberFormat

How a score number renders (API 11).

| Component | Type | Description |
|---|---|---|
| `type()` | `String` | `minecraft:blank`, `minecraft:styled` or `minecraft:fixed` (API 11) |
| `fixedValue()` | `Text?` | text shown instead of the number, `fixed` only (API 11) |
| `style()` | `String?` | text style as SNBT, `styled` only (API 11) |
