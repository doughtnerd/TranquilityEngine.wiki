# Interface: LobbyConnectOptions

Defined in: [src/engine/net/lobby/client.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L36)

Options for `Lobby.connect`.

## Properties

### link?

```ts
readonly link?: Readonly<Record<string, unknown>>;
```

Defined in: [src/engine/net/lobby/client.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L40)

Other link options for the lobby connection (timeouts, loopback conditions).

***

### transport?

```ts
readonly transport?: string;
```

Defined in: [src/engine/net/lobby/client.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L38)

The transport: by default `"websocket"` for a `ws://` or `wss://` address, else `"loopback"`.
