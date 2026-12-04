# Variable: Connection

```ts
const Connection: DataComponentDef<{
  id: ScalarType<"i32">;
  lastAckedTick: ScalarType<"i32">;
  rtt: ScalarType<"f32">;
  state: ScalarType<"u8">;
}, "connection">;
```

Defined in: [src/engine/net/connection.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/connection.ts#L29)

The `net.Connection` data component. Fields:
- `id`: the connection's id, assigned by the server when it accepts the handshake (1, 2, …;
  unique per server World). The client's node has the same id as the server's node for it, so
  ids can name owners across Worlds (`Replicated.ownerId`). 0 on a client until accepted.
- `state`: a `ConnectionState` value.
- `rtt`: smoothed round-trip time in milliseconds. On a server, the client's measurement, as it
  last reported it.
- `lastAckedTick`: the newest tick the other end has acknowledged (set by replication, T11; 0
  until then).
