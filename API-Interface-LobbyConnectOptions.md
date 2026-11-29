# Interface: LobbyConnectOptions

Defined in: [src/engine/net/lobby/client.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L37)

Options for `Lobby.connect`.

## Properties

### link?

```ts
readonly link?: Readonly<Record<string, unknown>>;
```

Defined in: [src/engine/net/lobby/client.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L41)

Other link options for the lobby connection (timeouts, loopback conditions).

***

### transport?

```ts
readonly transport?: string;
```

Defined in: [src/engine/net/lobby/client.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L39)

The transport: by default `"websocket"` for a `ws://` or `wss://` address, else `"loopback"`.
