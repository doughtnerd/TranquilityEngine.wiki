# Interface: LobbyRoomInfo

Defined in: [src/engine/net/lobby/protocol.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L67)

A public room, as `Lobby.rooms` lists it.

## Properties

### code

```ts
readonly code: string;
```

Defined in: [src/engine/net/lobby/protocol.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L68)

***

### maxPlayers

```ts
readonly maxPlayers: number;
```

Defined in: [src/engine/net/lobby/protocol.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L72)

***

### members

```ts
readonly members: number;
```

Defined in: [src/engine/net/lobby/protocol.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L71)

How many members it has.

***

### name

```ts
readonly name: string;
```

Defined in: [src/engine/net/lobby/protocol.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L69)

***

### settings

```ts
readonly settings: Readonly<Record<string, string>>;
```

Defined in: [src/engine/net/lobby/protocol.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L74)

***

### state

```ts
readonly state: LobbyRoomState;
```

Defined in: [src/engine/net/lobby/protocol.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/protocol.ts#L73)
