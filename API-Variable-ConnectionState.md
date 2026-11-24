# Variable: ConnectionState

```ts
const ConnectionState: object;
```

Defined in: [src/engine/net/connection.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/connection.ts#L32)

Values of `Connection`'s `state` field.

## Type Declaration

### closing

```ts
readonly closing: 2 = 2;
```

Closed this frame; the node is destroyed at the end of the frame.

### connecting

```ts
readonly connecting: 0 = 0;
```

Client only: waiting for the transport to open and the server to accept the handshake.

### open

```ts
readonly open: 1 = 1;
```

Handshake accepted: messages flow both ways.
