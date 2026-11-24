# Interface: BufferDef\<T\>

Defined in: [src/engine/core/data.ts:190](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L190)

## Type Parameters

### T

`T`

## Properties

### id

```ts
readonly id: string;
```

Defined in: [src/engine/core/data.ts:191](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L191)

## Methods

### push()

```ts
push(record): void;
```

Defined in: [src/engine/core/data.ts:193](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L193)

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

Defined in: [src/engine/core/data.ts:195](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L195)

Records pushed so far this frame. Cleared at the end of the frame.

#### Returns

readonly `T`[]
