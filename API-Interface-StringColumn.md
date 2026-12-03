# Interface: StringColumn

Defined in: [src/engine/core/layout/types.ts:217](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L217)

A string leaf's column: its bytes, `stride` bytes per row (`width` per string; more in a list).

## Properties

### bytes

```ts
readonly bytes: Uint8Array;
```

Defined in: [src/engine/core/layout/types.ts:218](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L218)

***

### stride

```ts
readonly stride: number;
```

Defined in: [src/engine/core/layout/types.ts:220](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L220)

Bytes per row.

***

### width

```ts
readonly width: number;
```

Defined in: [src/engine/core/layout/types.ts:222](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L222)

Bytes per string (length prefix included); `stride` is a multiple of it inside lists.

## Methods

### equals()

```ts
equals(
   index, 
   literal, 
   element?
): boolean;
```

Defined in: [src/engine/core/layout/types.ts:224](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L224)

Whether row `index`'s string (element `element` in a list) is `literal`, compared as bytes without decoding.

#### Parameters

##### index

`number`

##### literal

`string`

##### element?

`number`

#### Returns

`boolean`
