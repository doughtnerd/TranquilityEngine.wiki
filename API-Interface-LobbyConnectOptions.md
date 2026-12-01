# Interface: LobbyConnectOptions

Defined in: [src/engine/net/lobby/client.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L44)

Options for `Lobby.connect`.

## Properties

### link?

```ts
readonly link?: Readonly<Record<string, unknown>>;
```

Defined in: [src/engine/net/lobby/client.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L48)

Other link options for the lobby connection (timeouts, loopback conditions).

***

### transport?

```ts
readonly transport?: string;
```

Defined in: [src/engine/net/lobby/client.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L46)

The transport: by default `"websocket"` for a `ws://` or `wss://` address, else `"loopback"`.
