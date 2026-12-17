# Interface: WorldPartitionStats

Defined in: [src/engine/scene/partition/stats.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/stats.ts#L14)

A streamed World's counters (`WorldPartition.stats`), updated each frame.

## Properties

### active

```ts
active: number;
```

Defined in: [src/engine/scene/partition/stats.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/stats.ts#L22)

Cells drawn, colliding and running their actors.

***

### assetsIdle

```ts
assetsIdle: number;
```

Defined in: [src/engine/scene/partition/stats.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/stats.ts#L35)

***

### assetsInUse

```ts
assetsInUse: number;
```

Defined in: [src/engine/scene/partition/stats.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/stats.ts#L34)

Assets referenced by loaded cells, and resident ones no cell uses (kept until memory runs short).

***

### bytesResident

```ts
bytesResident: number;
```

Defined in: [src/engine/scene/partition/stats.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/stats.ts#L32)

Bytes of loaded cells and resident assets.

***

### cellsPending

```ts
cellsPending: number;
```

Defined in: [src/engine/scene/partition/stats.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/stats.ts#L24)

Cells the sources want that wait for a free loading slot.

***

### frameMs

```ts
frameMs: number;
```

Defined in: [src/engine/scene/partition/stats.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/stats.ts#L28)

Streaming time of the last frame, milliseconds.

***

### framesOverBudget

```ts
framesOverBudget: number;
```

Defined in: [src/engine/scene/partition/stats.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/stats.ts#L26)

Frames whose streaming work went past the tier's budget.

***

### frozenBodies

```ts
frozenBodies: number;
```

Defined in: [src/engine/scene/partition/stats.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/stats.ts#L39)

Dynamic bodies frozen over cells that aren't active.

***

### hlodDrawn

```ts
hlodDrawn: number;
```

Defined in: [src/engine/scene/partition/stats.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/stats.ts#L42)

***

### hlodLoaded

```ts
hlodLoaded: number;
```

Defined in: [src/engine/scene/partition/stats.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/stats.ts#L41)

HLOD proxies loaded, and drawn (in place of cells that aren't active, §2.1).

***

### loaded

```ts
loaded: number;
```

Defined in: [src/engine/scene/partition/stats.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/stats.ts#L20)

Cells loaded but not active (activating and deactivating ones too).

***

### loadFailures

```ts
loadFailures: number;
```

Defined in: [src/engine/scene/partition/stats.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/stats.ts#L37)

Cell loads that failed.

***

### loading

```ts
loading: number;
```

Defined in: [src/engine/scene/partition/stats.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/stats.ts#L18)

Cells whose bytes and assets are loading.

***

### poolMisses

```ts
poolMisses: number;
```

Defined in: [src/engine/scene/partition/stats.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/stats.ts#L30)

Cell buffers the pool had to allocate (zero once a drive is warm).

***

### recycleMade

```ts
recycleMade: number;
```

Defined in: [src/engine/scene/partition/stats.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/stats.ts#L46)

Opted-in instances made by instantiating their prefab (a pool that ran dry, or the first time).

***

### recyclePooled

```ts
recyclePooled: number;
```

Defined in: [src/engine/scene/partition/stats.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/stats.ts#L50)

Instances parked now, waiting for a cell.

***

### recycleRefused

```ts
recycleRefused: number;
```

Defined in: [src/engine/scene/partition/stats.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/stats.ts#L48)

Parks refused because the prefab's pool was full (the instance was destroyed).

***

### recycleReused

```ts
recycleReused: number;
```

Defined in: [src/engine/scene/partition/stats.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/stats.ts#L44)

Recycled prefab instances (`Streaming.recycle`, T35): taken back for a cell instead of instantiating.

***

### unloaded

```ts
unloaded: number;
```

Defined in: [src/engine/scene/partition/stats.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/stats.ts#L16)

Cells not loaded.
