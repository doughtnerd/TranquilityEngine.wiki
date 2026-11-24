# Interface: MatchInfo

Defined in: [src/engine/net/lobby/match.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/match.ts#L28)

A match World's view of its match (`Match.current`).

## Properties

### ended

```ts
readonly ended: boolean;
```

Defined in: [src/engine/net/lobby/match.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/match.ts#L38)

True once `end` was called (or the match ended on its own).

***

### id

```ts
readonly id: number;
```

Defined in: [src/engine/net/lobby/match.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/match.ts#L30)

The match's id (its World is named `Match <id>`).

***

### players

```ts
readonly players: readonly MatchPlayer[];
```

Defined in: [src/engine/net/lobby/match.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/match.ts#L36)

One per slot, by slot: the room's members, and bots in empty slots when the lobby fills them.

***

### roomId

```ts
readonly roomId: number;
```

Defined in: [src/engine/net/lobby/match.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/match.ts#L32)

The room it was started from.

***

### settings

```ts
readonly settings: Readonly<Record<string, string>>;
```

Defined in: [src/engine/net/lobby/match.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/match.ts#L34)

The room's settings when it started.

## Methods

### end()

```ts
end(results?): void;
```

Defined in: [src/engine/net/lobby/match.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/match.ts#L40)

Close the match: its players go back to their room, which gets `results` (e.g. `{ winner: "Anne" }`).

#### Parameters

##### results?

`Readonly`\<`Record`\<`string`, `string`\>\>

#### Returns

`void`
