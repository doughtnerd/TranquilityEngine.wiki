# Interface: MatchPlayer

Defined in: [src/engine/net/lobby/match.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/match.ts#L16)

One player slot of a match.

## Properties

### bot

```ts
readonly bot: boolean;
```

Defined in: [src/engine/net/lobby/match.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/match.ts#L22)

True for a slot the lobby filled with a bot (`fillWithBots`).

***

### connectionId

```ts
readonly connectionId: number;
```

Defined in: [src/engine/net/lobby/match.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/match.ts#L24)

The id of this player's connection (`Connection.id`) once it's open; 0 before, after it closes, and for bots.

***

### name

```ts
name: string;
```

Defined in: [src/engine/net/lobby/match.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/match.ts#L20)

The member's name; for a bot, whatever the game names it (empty until then).

***

### slot

```ts
readonly slot: number;
```

Defined in: [src/engine/net/lobby/match.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/match.ts#L18)

The player's slot in the room (0-based).
