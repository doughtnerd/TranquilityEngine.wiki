# Interface: BufferDef\<T\>

Defined in: [src/engine/core/data.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L200)

## Type Parameters

### T

`T`

## Properties

### id

```ts
readonly id: string;
```

Defined in: [src/engine/core/data.ts:201](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L201)

## Methods

### push()

```ts
push(record): void;
```

Defined in: [src/engine/core/data.ts:203](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L203)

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

Defined in: [src/engine/core/data.ts:205](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L205)

Records pushed so far this frame. Cleared at the end of the frame.

#### Returns

readonly `T`[]
