# Interface: BufferDef\<T\>

Defined in: [src/engine/core/data.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L181)

## Type Parameters

### T

`T`

## Properties

### id

```ts
readonly id: string;
```

Defined in: [src/engine/core/data.ts:182](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L182)

## Methods

### push()

```ts
push(record): void;
```

Defined in: [src/engine/core/data.ts:184](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L184)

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

Defined in: [src/engine/core/data.ts:186](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L186)

Records pushed so far this frame. Cleared at the end of the frame.

#### Returns

readonly `T`[]
