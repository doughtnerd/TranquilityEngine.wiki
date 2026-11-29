# Interface: LobbyOptions

Defined in: [src/engine/core/lobbyOptions.ts:8](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/lobbyOptions.ts#L8)

The lobby service's options: a server World's `"lobby"` config, or `Lobby.host(world, options)`.

## Properties

### clientTemplate?

```ts
clientTemplate?: string;
```

Defined in: [src/engine/core/lobbyOptions.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/lobbyOptions.ts#L12)

The client template players make their match client World from (sent to clients).

***

### fillWithBots?

```ts
fillWithBots?: boolean;
```

Defined in: [src/engine/core/lobbyOptions.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/lobbyOptions.ts#L18)

Empty slots up to `maxPlayers` are bots in the match. Default false.

***

### joinTimeout?

```ts
joinTimeout?: number;
```

Defined in: [src/engine/core/lobbyOptions.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/lobbyOptions.ts#L29)

Seconds a match waits for its first player to connect before it ends. Default 30.

***

### matchTemplate

```ts
matchTemplate: string;
```

Defined in: [src/engine/core/lobbyOptions.ts:10](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/lobbyOptions.ts#L10)

The server template (ADR 0062) each match World is made from. Required.

***

### maxPlayers?

```ts
maxPlayers?: number;
```

Defined in: [src/engine/core/lobbyOptions.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/lobbyOptions.ts#L14)

Room size. Default 8.

***

### minPlayers?

```ts
minPlayers?: number;
```

Defined in: [src/engine/core/lobbyOptions.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/lobbyOptions.ts#L16)

Members needed to start. Default 1.

***

### quickMatchWait?

```ts
quickMatchWait?: number;
```

Defined in: [src/engine/core/lobbyOptions.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/lobbyOptions.ts#L27)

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

Defined in: [src/engine/core/lobbyOptions.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/lobbyOptions.ts#L25)

Room settings and their allowed values, e.g. `{ "arena": ["bay", "open", "maze"] }`: the first
value is the default. Or `{ "arena": { "choices": [...], "default": "open" } }`.

***

### startCountdown?

```ts
startCountdown?: number;
```

Defined in: [src/engine/core/lobbyOptions.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/lobbyOptions.ts#L20)

Seconds between everyone being ready and the match starting. Default 3.
