# Triggers

Triggers are a [Server API](Server-API) entry type that holds other API entries, and only activates them once a condition is met for a player (an advancement is obtained, the player respawns, optionally more added by other mods). Some conditions are repeatable, so their events run again every time the condition is met anew.

Triggers are evaluated per player: each player that meets the condition gets the events, so for example a command runs for that specific player.

See also: [Server API](Server-API), [For Mod Developers](For-Mod-Developers)

---

## Data format

A trigger is a normal API entry with type `apibalego:trigger`:

| Field | Type | Description |
|---|---|---|
| `triggerType` | string (resource ID) | The condition to check, see [built-in trigger types](#built-in-trigger-types). |
| `triggerDetails` | object | Trigger type specific payload. Must be omitted for types that have none. |
| `events` | object[] | API entries to run when the trigger fires. See below. |
| `onlyPlayer` | string | Optional. Only trigger for the player with this name or UUID. |
| `onlyPlayers` | string[] | Optional. Only trigger for players with these names or UUIDs. Merged with `onlyPlayer` if both are set. |

Each item in `events` is a subset of a normal API entry:

| Field | Type | Description |
|---|---|---|
| `type` | string (resource ID) | Type of the API entry, any [Server API](Server-API) type except `apibalego:trigger`. |
| `details` | object | Same as the `details` of that entry type. |

There is no `id` or `active` on events: the id is generated from the trigger's `id`, the event key and (for per-player events) the player and current run, and events are active as long as the trigger is.

**Example:**

```json
{
  "type": "apibalego:trigger",
  "id": "iron-reward",
  "active": true,
  "details": {
    "triggerType": "apibalego:advancement",
    "triggerDetails": {
      "advancement": "minecraft:story/smelt_iron"
    },
    "events": [
      {
        "type": "apibalego:toast",
        "details": {
          "title": "Ironclad",
          "message": "Iron points to the north",
          "item": "minecraft:iron_ingot"
        }
      },
      {
        "type": "apibalego:command",
        "key": "reward",
        "details": {
          "command": "give @s minecraft:compass"
        }
      }
    ]
  }
}
```

Triggers are checked on every poll, when a player joins, and when the trigger's own condition happens (e.g. on respawn). Nested triggers are not supported, and invalid triggers are skipped (and logged) without affecting the others.

---

## Built-in trigger types

### `apibalego:advancement`

Fires once the player has completed the given advancement. Runs once per player.

| Field | Type | Description |
|---|---|---|
| `advancement` | string (resource ID) | ID of the advancement, e.g. `minecraft:story/mine_stone`. |

### `apibalego:respawn`

Fires once per life: on the player's first life, then again every time they respawn after dying.

No `triggerDetails`.

**Example:**

```json
{
  "type": "apibalego:trigger",
  "id": "new-life-kit",
  "details": {
    "triggerType": "apibalego:respawn",
    "events": [
      {
        "type": "apibalego:command",
        "details": {
          "command": "give @s minecraft:bread 8"
        }
      }
    ]
  }
}
```

---

## Per-player and shared events

Events are [Server API](https://github.com/filloax/apibalego/wiki/Server%E2%80%90API) entries, including ones added by a dependant mod like Expeditionary Hardcore. Some explanations for using the builtin ones:

| Built-in type | Scope | Behavior inside a trigger |
|---|---|---|
| `apibalego:toast` | per player | Shown only to the player that triggered it. |
| `apibalego:command` | per player | Runs as the player (`@s`, `@p`, position and rotation are the player's), but with server permissions. Output is not shown in chat. |
| `apibalego:structure` | shared | Applied once, no matter how many players trigger it. |
| `apibalego:datapack` | shared | Applied once, no matter how many players trigger it. |

Per-player events run once per player and per run of the trigger: for repeatable triggers like `apibalego:respawn` they run again on each new life. Commands are still subject to `remoteCommandExecution` in the [config](Config).

Entry types added by other mods are shared unless the mod registered them as per-player, check their documentation.

---

## For mod developers

### Custom trigger types

A trigger type is a key, an optional `triggerDetails` format, and a `TriggerTypeHandler`. The handler returns a "run key" for a player: `null` if not triggered yet, otherwise a string identifying the current run. Per-player events run again whenever the run key changes, so a one-shot trigger returns a constant (the advancement one returns `"done"`), while a repeatable one returns something that changes each time (the respawn one returns the death count).

```kotlin
@Serializable
data class DimensionTriggerDetails(
    @Serializable(with = IdentifierSerializer::class)
    val dimension: Identifier,
)

object DimensionTriggerHandler : TriggerTypeHandler<DimensionTriggerDetails> {
    override fun runKey(player: ServerPlayer, details: DimensionTriggerDetails?): String? {
        details ?: return null
        return if (player.level().dimension().identifier() == details.dimension) "done" else null
    }
}

Apibalego.registerTriggerType(
    id("enter_dimension"),
    DimensionTriggerDetails.serializer(),
    DimensionTriggerHandler,
    DimensionTriggerDetails::class.java,
)
```

Pass `null` as the serializer for trigger types without details (`Nothing::class.java` as the class in Kotlin).

Then, from whatever event can change the condition (mixin, loader event, etc.), check the triggers of that type for the player:

```kotlin
Apibalego.runTrigger(player, id("enter_dimension"))
```

This must be called **after** the state read by `runKey` is updated, otherwise the trigger sees the old state.

Triggers of every type are also checked on each poll and on player join, so the custom call only makes them react faster.

### Per-player entry types

Entry types are shared by default. To make your own type run per player inside triggers, register it with `alwaysShared = false` and override `handleApiUpdatePlayer`:

```kotlin
Apibalego.registerApiHandler(
    id("my_entry"),
    MyEntryData.serializer(),
    object : ApiEntryHandler<MyEntryData> {
        override fun handleApiUpdate(server: MinecraftServer, entries: Collection<ApiEntry<MyEntryData>>) {
            // normal, global entries
        }
        override fun handleApiUpdatePlayer(player: ServerPlayer, entries: Collection<ApiEntry<MyEntryData>>) {
            // entries generated by triggers for this player
        }
    },
    alwaysShared = false,
)
```

`handleApiUpdatePlayer` is called with the entries the player has currently triggered, every time triggers are re-checked, so like normal entries one-shot effects should avoid repeat by checking `entry.id` (stored in the player's data or somewhere else). The id already contains the player and the run key, so a new run gets new ids. By default it calls `handleApiUpdate`.

Java uses the same `registerApiHandler` overloads, with `alwaysShared` as the last argument.
