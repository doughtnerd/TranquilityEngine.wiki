# Interface: FixedStringType\<K\>

Defined in: [src/engine/core/layout/types.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L46)

A string field: `bytes` per row of UTF-8 behind a length prefix.

## Type Parameters

### K

`K` *extends* `StringKind` = `StringKind`

## Properties

### bytes

```ts
readonly bytes: number;
```

Defined in: [src/engine/core/layout/types.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L49)

Bytes per row, length prefix included.

***

### kind

```ts
readonly kind: K;
```

Defined in: [src/engine/core/layout/types.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L47)
