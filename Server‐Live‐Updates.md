# Server Live Updates

Server live update events are Socket.IO messages the gamemaster sends to the server in real time, without waiting for the next poll cycle. Requires `liveUpdateService` to be enabled in the [config](Config).

> [!WARNING]
> NeoForge: live updates may be broken depending on version

See also: [Server API](Server-API), [Client API](Client-API), [Client Live Updates](Client-Live-Updates)

---

## Built-in events

| Event name | Payload | Description |
|---|---|---|
| `reload` | (none) | Triggers an immediate HTTP data sync, same as `/gmaster reload`. |
| `toast` | Same as [toast details](Server-API-Entries#apibalego-toast) | Sends a toast to all currently online players |
| `cmd` | `{"command": "..."}` | Runs a command server-side. Requires `remoteCommandExecution` to be enabled. |

---

## For mod developers

Register a handler for a custom live event:

```kotlin
LiveUpdatesEventRegistry.register("my_event", MyData.serializer()) { data, server, sender ->
    // handle the event
    sender.sendSuccess() // or sender.sendFailure("reason")
}
```

For events with no payload:

```kotlin
LiveUpdatesEventRegistry.register("my_event") { server, sender ->
    sender.sendSuccess()
}
```
