# Interface: DataComponentDef\<S, K\>

Defined in: [src/engine/core/data.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L57)

## Extended by

- [`ActionSetDef`](API-Interface-ActionSetDef)

## Type Parameters

### S

`S` *extends* [`Schema`](API-Type-Schema) = [`Schema`](API-Type-Schema)

### K

`K` *extends* `string` = `string`

## Properties

### fields

```ts
readonly fields: readonly string[];
```

Defined in: [src/engine/core/data.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L66)

Top-level field names.

***

### id

```ts
readonly id: string;
```

Defined in: [src/engine/core/data.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L58)

***

### key

```ts
readonly key: K;
```

Defined in: [src/engine/core/data.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L63)

Property name used for this component in system rows (`game.Scroller` → `scroller`), kept as a literal type so a
query's rows are typed from its terms (ADR 0682).

***

### rowBytes

```ts
readonly rowBytes: number;
```

Defined in: [src/engine/core/data.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L68)

Bytes per row (ADR 0680), from the schema.

***

### schema

```ts
readonly schema: S;
```

Defined in: [src/engine/core/data.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L64)

## Methods

### equals()

```ts
equals(
   view, 
   field, 
   literal
): boolean;
```

Defined in: [src/engine/core/data.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L73)

Whether string field `field` of `view` (a row's view, or a nested object's or list element's) is `literal`,
compared as UTF-8 bytes without decoding (the literal's encoding is cached).

#### Parameters

##### view

`object`

##### field

`string`

##### literal

`string`

#### Returns

`boolean`
