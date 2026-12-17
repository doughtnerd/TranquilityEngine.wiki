# Class: WorldPartition

Defined in: [src/engine/scene/partition/WorldPartition.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/WorldPartition.ts#L49)

World partition in the current World.

## Constructors

### Constructor

```ts
new WorldPartition(): WorldPartition;
```

#### Returns

`WorldPartition`

## Accessors

### enabled

#### Get Signature

```ts
get static enabled(): boolean;
```

Defined in: [src/engine/scene/partition/WorldPartition.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/WorldPartition.ts#L51)

Whether the current World streams a partition now.

##### Returns

`boolean`

***

### stats

#### Get Signature

```ts
get static stats(): Readonly<WorldPartitionStats>;
```

Defined in: [src/engine/scene/partition/WorldPartition.ts:124](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/WorldPartition.ts#L124)

The current World's streaming counters, updated each frame (zeros where it doesn't stream).

##### Returns

`Readonly`\<[`WorldPartitionStats`](API-Interface-WorldPartitionStats)\>

## Methods

### isActive()

```ts
static isActive(position): boolean;
```

Defined in: [src/engine/scene/partition/WorldPartition.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/WorldPartition.ts#L56)

Whether the cells covering `position` are active (true where the World doesn't stream, or no cell has content).

#### Parameters

##### position

[`PartitionPoint`](API-Interface-PartitionPoint)

#### Returns

`boolean`

***

### layer()

```ts
static layer(name): LayerState;
```

Defined in: [src/engine/scene/partition/WorldPartition.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/WorldPartition.ts#L100)

A content layer's state: what `setLayer` set, else "active".

#### Parameters

##### name

`string`

#### Returns

[`LayerState`](API-Type-LayerState)

***

### onCellActivated()

```ts
static onCellActivated(listener): () => void;
```

Defined in: [src/engine/scene/partition/WorldPartition.ts:107](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/WorldPartition.ts#L107)

Called with each cell as it becomes active (its actors made, colliders in, rows shown). Returns the unsubscribe.

#### Parameters

##### listener

[`PartitionCellListener`](API-Type-PartitionCellListener)

#### Returns

() => `void`

***

### onCellDeactivating()

```ts
static onCellDeactivating(listener): () => void;
```

Defined in: [src/engine/scene/partition/WorldPartition.ts:117](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/WorldPartition.ts#L117)

Called with each cell as it starts deactivating, before its actors are destroyed: an actor writes there what it
wants kept (a cell forgets its actors' changes). Returns the unsubscribe.

#### Parameters

##### listener

[`PartitionCellListener`](API-Type-PartitionCellListener)

#### Returns

() => `void`

***

### prepare()

```ts
static prepare(target, options?): Promise<void>;
```

Defined in: [src/engine/scene/partition/WorldPartition.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/WorldPartition.ts#L71)

Load and activate the cells around a point or a box (a teleport target, a spawn), first among everything that
streams. Resolves once they are active, at once where the World doesn't stream. With `hold`, a playing World holds
until then (ADR 0615) and plays again after: no frame runs with the player over a missing floor.

#### Parameters

##### target

  \| [`PartitionPoint`](API-Interface-PartitionPoint)
  \| [`PartitionBounds`](API-Interface-PartitionBounds)

##### options?

[`PartitionPrepareOptions`](API-Interface-PartitionPrepareOptions) = `{}`

#### Returns

`Promise`\<`void`\>

***

### setLayer()

```ts
static setLayer(name, state): void;
```

Defined in: [src/engine/scene/partition/WorldPartition.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/WorldPartition.ts#L91)

Turn a content layer on or off (ADR 0786 §1.1): `active` loads and activates its content near sources, `loaded`
keeps it loaded but inactive, `unloaded` drops it. Set before the partition starts (in a script's `awake`), it
applies when it does. The default layer ("") is always active.

#### Parameters

##### name

`string`

##### state

[`LayerState`](API-Type-LayerState)

#### Returns

`void`

***

### stateAt()

```ts
static stateAt(position): CellState;
```

Defined in: [src/engine/scene/partition/WorldPartition.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/partition/WorldPartition.ts#L61)

The least advanced state of the cells covering `position`, at any level: "active" where nothing streams.

#### Parameters

##### position

[`PartitionPoint`](API-Interface-PartitionPoint)

#### Returns

[`CellState`](API-Type-CellState)
