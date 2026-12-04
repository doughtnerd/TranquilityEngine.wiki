# Interface: ActionSetDef\<Spec\>

Defined in: [src/engine/input/actions.ts:177](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L177)

## Extends

- [`DataComponentDef`](API-Interface-DataComponentDef)\<`FieldsOf`\<`Spec`\> & [`Schema`](API-Type-Schema)\>

## Type Parameters

### Spec

`Spec` *extends* `ActionSpec` = `ActionSpec`

## Properties

### actions

```ts
readonly actions: readonly ActionInfo[];
```

Defined in: [src/engine/input/actions.ts:178](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L178)

***

### fields

```ts
readonly fields: readonly string[];
```

Defined in: [src/engine/core/data.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L66)

Top-level field names.

#### Inherited from

[`DataComponentDef`](API-Interface-DataComponentDef).[`fields`](API-Interface-DataComponentDef#fields)

***

### id

```ts
readonly id: string;
```

Defined in: [src/engine/core/data.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L58)

#### Inherited from

[`DataComponentDef`](API-Interface-DataComponentDef).[`id`](API-Interface-DataComponentDef#id)

***

### key

```ts
readonly key: string;
```

Defined in: [src/engine/core/data.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L63)

Property name used for this component in system rows (`game.Scroller` → `scroller`), kept as a literal type so a
query's rows are typed from its terms (ADR 0682).

#### Inherited from

[`DataComponentDef`](API-Interface-DataComponentDef).[`key`](API-Interface-DataComponentDef#key)

***

### options

```ts
readonly options: ActionSetOptions;
```

Defined in: [src/engine/input/actions.ts:179](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L179)

***

### rowBytes

```ts
readonly rowBytes: number;
```

Defined in: [src/engine/core/data.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L68)

Bytes per row (ADR 0680), from the schema.

#### Inherited from

[`DataComponentDef`](API-Interface-DataComponentDef).[`rowBytes`](API-Interface-DataComponentDef#rowbytes)

***

### schema

```ts
readonly schema: { [K in string as Spec[K]["kind"] extends "vec2" | "vec3" ? never : K]: ScalarType<"f32"> } & { [K in string as Spec[K]["kind"] extends "vec2" | "vec3" ? `${K}$x` | `${K}$y` : never]: ScalarType<"f32"> } & { [K in string as Spec[K]["kind"] extends "vec3" ? `${K}$z` : never]: ScalarType<"f32"> } & { [K in string as `${K}$phase`]: ScalarType<"i32"> } & { [K in string as `${K}$time`]: ScalarType<"f32"> } & Schema;
```

Defined in: [src/engine/core/data.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L64)

#### Inherited from

[`DataComponentDef`](API-Interface-DataComponentDef).[`schema`](API-Interface-DataComponentDef#schema)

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

#### Inherited from

[`DataComponentDef`](API-Interface-DataComponentDef).[`equals`](API-Interface-DataComponentDef#equals)
