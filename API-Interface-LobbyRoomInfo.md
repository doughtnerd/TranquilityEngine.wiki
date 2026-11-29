# Interface: LobbyRoomInfo

Defined in: [src/engine/net/lobby/protocol.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L28)

A public room, as `Lobby.rooms` lists it.

## Properties

### code

```ts
readonly code: string;
```

Defined in: [src/engine/net/lobby/protocol.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L29)

***

### maxPlayers

```ts
readonly maxPlayers: number;
```

Defined in: [src/engine/net/lobby/protocol.ts:33](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L33)

***

### members

```ts
readonly members: number;
```

Defined in: [src/engine/net/lobby/protocol.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L32)

How many members it has.

***

### name

```ts
readonly name: string;
```

Defined in: [src/engine/net/lobby/protocol.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L30)

***

### settings

```ts
readonly settings: Readonly<Record<string, string>>;
```

Defined in: [src/engine/net/lobby/protocol.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L35)

***

### state

```ts
readonly state: LobbyRoomState;
```

Defined in: [src/engine/net/lobby/protocol.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L34)
