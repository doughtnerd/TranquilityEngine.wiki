# Interface: PartitionCell

Defined in: [src/engine/scene/partition/runtime.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/runtime.ts#L41)

A cell as the public API reports it (`WorldPartition.onCellActivated`). One object per cell, made once.

## Properties

### bounds

```ts
readonly bounds: object;
```

Defined in: [src/engine/scene/partition/runtime.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/runtime.ts#L45)

Its content's bounds, world space.

#### max

```ts
readonly max: object;
```

##### max.x

```ts
readonly x: number;
```

##### max.y

```ts
readonly y: number;
```

##### max.z

```ts
readonly z: number;
```

#### min

```ts
readonly min: object;
```

##### min.x

```ts
readonly x: number;
```

##### min.y

```ts
readonly y: number;
```

##### min.z

```ts
readonly z: number;
```

***

### key

```ts
readonly key: string;
```

Defined in: [src/engine/scene/partition/runtime.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/runtime.ts#L43)

`"L,x,z"` (`"L,x,y,z"` when the partition isn't 2D).
