# Class: Match

Defined in: [src/engine/net/lobby/match.ts:146](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/match.ts#L146)

Match Worlds (ADR 0068). `Match.current` is the current World's match, or null in a World a
lobby didn't create for a match.

```ts
const match = Match.current;
for (const p of match?.players ?? []) if (p.bot) p.name = `Captain ${p.slot + 1}`;
match?.end({ winner: "Anne" });
```

## Accessors

### current

#### Get Signature

```ts
get static current(): MatchInfo | null;
```

Defined in: [src/engine/net/lobby/match.ts:150](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/match.ts#L150)

The current World's match, or null if it isn't a match World.

##### Returns

[`MatchInfo`](API-Interface-MatchInfo) \| `null`
