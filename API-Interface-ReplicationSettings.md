# Interface: ReplicationSettings

Defined in: [src/engine/core/worlds.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L60)

A server World's snapshot settings (ADR 0033 §3, ADR 0101).

## Properties

### maxSnapshotBytes?

```ts
maxSnapshotBytes?: number;
```

Defined in: [src/engine/core/worlds.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L71)

The most bytes one snapshot may carry (default 65536, at least 256). Ghosts that don't fit go
in a later snapshot, most important and longest unsent first.

***

### sendRate?

```ts
sendRate?: number;
```

Defined in: [src/engine/core/worlds.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L66)

Snapshots per second to each connection, at most the tick rate (a snapshot goes every
`round(tickRate / sendRate)` ticks). Default: the tick rate. Lower it to save bandwidth;
clients interpolate across the gaps (raise their `interpolationMs` to match).
