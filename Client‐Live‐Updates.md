# Client Live Updates

Client live update events are Socket.IO messages the gamemaster sends directly to the client in real time. Requires `liveUpdateService` to be enabled in the [config](Config).

> [!WARNING]
> NeoForge: live updates may be broken depending on version

See also: [Server API Entries](Server-API-Entries), [Client API Entries](Client-API-Entries), [Server Live Updates](Server-Live-Updates)

---

## Built-in events

| Event name | Payload | Description |
|---|---|---|
| `client_reload` | (none) | Triggers an immediate client data sync. |
| `client_toast` | Same as [toast details](Server-API-Entries#apibalego-toast) | Shows a toast on the client |

---

## For mod developers

Register a handler for a custom client live event:

```kotlin
ClientLiveUpdatesEventRegistry.register("my_event", MyData.serializer()) { data, client, sender ->
    // handle the event
    sender.sendSuccess()
}
```

For events with no payload:

```kotlin
ClientLiveUpdatesEventRegistry.register("my_event") { client, sender ->
    sender.sendSuccess()
}
```
