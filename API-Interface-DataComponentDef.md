# Interface: DataComponentDef\<S\>

Defined in: [src/engine/core/data.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L51)

## Extended by

- [`ActionSetDef`](API-Interface-ActionSetDef)

## Type Parameters

### S

`S` *extends* [`Schema`](API-Type-Schema) = [`Schema`](API-Type-Schema)

## Properties

### fields

```ts
readonly fields: readonly string[];
```

Defined in: [src/engine/core/data.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L57)

Top-level field names.

***

### id

```ts
readonly id: string;
```

Defined in: [src/engine/core/data.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L52)

***

### key

```ts
readonly key: string;
```

Defined in: [src/engine/core/data.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L54)

Property name used for this component in system rows (`game.Scroller` → `scroller`).

***

### rowBytes

```ts
readonly rowBytes: number;
```

Defined in: [src/engine/core/data.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L59)

Bytes per row (ADR 0680), from the schema.

***

### schema

```ts
readonly schema: S;
```

Defined in: [src/engine/core/data.ts:55](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L55)

## Methods

### equals()

```ts
equals(
   view, 
   field, 
   literal
): boolean;
```

Defined in: [src/engine/core/data.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L64)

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
