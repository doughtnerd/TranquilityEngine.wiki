# Interface: BufferDef\<T\>

Defined in: [src/engine/core/data.ts:168](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L168)

## Type Parameters

### T

`T`

## Properties

### id

```ts
readonly id: string;
```

Defined in: [src/engine/core/data.ts:169](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L169)

## Methods

### push()

```ts
push(record): void;
```

Defined in: [src/engine/core/data.ts:171](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L171)

Append a record for this frame.

#### Parameters

##### record

`T`

#### Returns

`void`

***

### read()

```ts
read(): readonly T[];
```

Defined in: [src/engine/core/data.ts:173](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L173)

Records pushed so far this frame. Cleared at the end of the frame.

#### Returns

readonly `T`[]
