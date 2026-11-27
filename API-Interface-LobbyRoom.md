# Interface: LobbyRoom

Defined in: [src/engine/net/lobby/protocol.ts:86](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L86)

The room the player is in, as `Lobby.room` shows it.

## Properties

### code

```ts
readonly code: string;
```

Defined in: [src/engine/net/lobby/protocol.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L89)

The 5-letter join code.

***

### countdown

```ts
readonly countdown: number;
```

Defined in: [src/engine/net/lobby/protocol.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L100)

Whole seconds left before the match starts, while `state` is `"countdown"`; else 0.

***

### hostSlot

```ts
readonly hostSlot: number;
```

Defined in: [src/engine/net/lobby/protocol.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L95)

The host's slot.

***

### id

```ts
readonly id: number;
```

Defined in: [src/engine/net/lobby/protocol.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L87)

***

### maxPlayers

```ts
readonly maxPlayers: number;
```

Defined in: [src/engine/net/lobby/protocol.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L96)

***

### members

```ts
readonly members: readonly LobbyMember[];
```

Defined in: [src/engine/net/lobby/protocol.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L103)

Members by slot.

***

### minPlayers

```ts
readonly minPlayers: number;
```

Defined in: [src/engine/net/lobby/protocol.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L97)

***

### name

```ts
readonly name: string;
```

Defined in: [src/engine/net/lobby/protocol.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L90)

***

### public

```ts
readonly public: boolean;
```

Defined in: [src/engine/net/lobby/protocol.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L91)

***

### quick

```ts
readonly quick: boolean;
```

Defined in: [src/engine/net/lobby/protocol.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L93)

Made by quick match: it starts on its own after `quickMatchWait`, until a member readies up or the host changes a setting.

***

### results

```ts
readonly results: Readonly<Record<string, string>> | null;
```

Defined in: [src/engine/net/lobby/protocol.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L105)

What the last match in this room passed to `Match.current.end(results)`, or null.

***

### settings

```ts
readonly settings: Readonly<Record<string, string>>;
```

Defined in: [src/engine/net/lobby/protocol.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L101)

***

### state

```ts
readonly state: LobbyRoomState;
```

Defined in: [src/engine/net/lobby/protocol.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L98)
