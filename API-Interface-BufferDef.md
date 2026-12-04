# Interface: BufferDef\<T\>

Defined in: [src/engine/core/data.ts:185](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L185)

## Type Parameters

### T

`T`

## Properties

### id

```ts
readonly id: string;
```

Defined in: [src/engine/core/data.ts:186](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L186)

## Methods

### push()

```ts
push(record): void;
```

Defined in: [src/engine/core/data.ts:188](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L188)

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

Defined in: [src/engine/core/data.ts:190](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L190)

Records pushed so far this frame. Cleared at the end of the frame.

#### Returns

readonly `T`[]
