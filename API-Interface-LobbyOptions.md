# Interface: LobbyOptions

Defined in: [src/engine/net/lobby/protocol.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L22)

The lobby service's options: a server World's `"lobby"` config, or `Lobby.host(world, options)`.

## Properties

### clientTemplate?

```ts
clientTemplate?: string;
```

Defined in: [src/engine/net/lobby/protocol.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L26)

The client template players make their match client World from (sent to clients).

***

### fillWithBots?

```ts
fillWithBots?: boolean;
```

Defined in: [src/engine/net/lobby/protocol.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L32)

Empty slots up to `maxPlayers` are bots in the match. Default false.

***

### joinTimeout?

```ts
joinTimeout?: number;
```

Defined in: [src/engine/net/lobby/protocol.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L43)

Seconds a match waits for its first player to connect before it ends. Default 30.

***

### matchTemplate

```ts
matchTemplate: string;
```

Defined in: [src/engine/net/lobby/protocol.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L24)

The server template (ADR 0062) each match World is made from. Required.

***

### maxPlayers?

```ts
maxPlayers?: number;
```

Defined in: [src/engine/net/lobby/protocol.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L28)

Room size. Default 8.

***

### minPlayers?

```ts
minPlayers?: number;
```

Defined in: [src/engine/net/lobby/protocol.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L30)

Members needed to start. Default 1.

***

### quickMatchWait?

```ts
quickMatchWait?: number;
```

Defined in: [src/engine/net/lobby/protocol.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L41)

Seconds a quick-match room waits for more players before it starts on its own. Default 10.

***

### settings?

```ts
settings?: Readonly<Record<string, 
  | readonly string[]
  | {
  choices: readonly string[];
  default?: string;
}>>;
```

Defined in: [src/engine/net/lobby/protocol.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L39)

Room settings and their allowed values, e.g. `{ "arena": ["bay", "open", "maze"] }`: the first
value is the default. Or `{ "arena": { "choices": [...], "default": "open" } }`.

***

### startCountdown?

```ts
startCountdown?: number;
```

Defined in: [src/engine/net/lobby/protocol.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L34)

Seconds between everyone being ready and the match starting. Default 3.
