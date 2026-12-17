# Interface: PartitionPrepareOptions

Defined in: [src/engine/scene/partition/WorldPartition.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/WorldPartition.ts#L39)

`WorldPartition.prepare`'s options.

## Properties

### hold?

```ts
readonly hold?: boolean;
```

Defined in: [src/engine/scene/partition/WorldPartition.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/WorldPartition.ts#L43)

Hold the World (no stepping, scripts or physics; it keeps drawing and streaming) until the cells are active, with no streaming budget.

***

### radius?

```ts
readonly radius?: number;
```

Defined in: [src/engine/scene/partition/WorldPartition.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/WorldPartition.ts#L41)

Metres around the point (or around a box's centre, past its half-diagonal) to activate; default the partition's `activateRange`.
