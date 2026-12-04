# Interface: DataComponentDef\<S, K\>

Defined in: [src/engine/core/data.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L61)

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

Defined in: [src/engine/core/data.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L70)

Top-level field names.

***

### id

```ts
readonly id: string;
```

Defined in: [src/engine/core/data.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L62)

***

### key

```ts
readonly key: K;
```

Defined in: [src/engine/core/data.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L67)

Property name used for this component in system rows (`game.Scroller` → `scroller`), kept as a literal type so a
query's rows are typed from its terms (ADR 0682).

***

### rowBytes

```ts
readonly rowBytes: number;
```

Defined in: [src/engine/core/data.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L72)

Bytes per row (ADR 0680), from the schema.

***

### schema

```ts
readonly schema: S;
```

Defined in: [src/engine/core/data.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L68)

## Methods

### equals()

```ts
equals(
   view, 
   field, 
   literal
): boolean;
```

Defined in: [src/engine/core/data.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L77)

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
