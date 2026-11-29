# Interface: LobbyRoom

Defined in: [src/engine/net/lobby/protocol.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L47)

The room the player is in, as `Lobby.room` shows it.

## Properties

### code

```ts
readonly code: string;
```

Defined in: [src/engine/net/lobby/protocol.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L50)

The 5-letter join code.

***

### countdown

```ts
readonly countdown: number;
```

Defined in: [src/engine/net/lobby/protocol.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L61)

Whole seconds left before the match starts, while `state` is `"countdown"`; else 0.

***

### hostSlot

```ts
readonly hostSlot: number;
```

Defined in: [src/engine/net/lobby/protocol.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L56)

The host's slot.

***

### id

```ts
readonly id: number;
```

Defined in: [src/engine/net/lobby/protocol.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L48)

***

### maxPlayers

```ts
readonly maxPlayers: number;
```

Defined in: [src/engine/net/lobby/protocol.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L57)

***

### members

```ts
readonly members: readonly LobbyMember[];
```

Defined in: [src/engine/net/lobby/protocol.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L64)

Members by slot.

***

### minPlayers

```ts
readonly minPlayers: number;
```

Defined in: [src/engine/net/lobby/protocol.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L58)

***

### name

```ts
readonly name: string;
```

Defined in: [src/engine/net/lobby/protocol.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L51)

***

### public

```ts
readonly public: boolean;
```

Defined in: [src/engine/net/lobby/protocol.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L52)

***

### quick

```ts
readonly quick: boolean;
```

Defined in: [src/engine/net/lobby/protocol.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L54)

Made by quick match: it starts on its own after `quickMatchWait`, until a member readies up or the host changes a setting.

***

### results

```ts
readonly results: Readonly<Record<string, string>> | null;
```

Defined in: [src/engine/net/lobby/protocol.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L66)

What the last match in this room passed to `Match.current.end(results)`, or null.

***

### settings

```ts
readonly settings: Readonly<Record<string, string>>;
```

Defined in: [src/engine/net/lobby/protocol.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L62)

***

### state

```ts
readonly state: LobbyRoomState;
```

Defined in: [src/engine/net/lobby/protocol.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L59)
