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

Defined in: [src/engine/core/data.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L39)

#### Inherited from

[`DataComponentDef`](API-Interface-DataComponentDef).[`fields`](API-Interface-DataComponentDef#fields)

***

### id

```ts
readonly id: string;
```

Defined in: [src/engine/core/data.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L35)

#### Inherited from

[`DataComponentDef`](API-Interface-DataComponentDef).[`id`](API-Interface-DataComponentDef#id)

***

### key

```ts
readonly key: string;
```

Defined in: [src/engine/core/data.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L37)

Property name used for this component in system rows (`game.Scroller` → `scroller`).

#### Inherited from

[`DataComponentDef`](API-Interface-DataComponentDef).[`key`](API-Interface-DataComponentDef#key)

***

### options

```ts
readonly options: ActionSetOptions;
```

Defined in: [src/engine/input/actions.ts:179](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L179)

***

### schema

```ts
readonly schema: { [K in string as Spec[K]["kind"] extends "vec2" | "vec3" ? never : K]: ScalarType<"f32"> } & { [K in string as Spec[K]["kind"] extends "vec2" | "vec3" ? `${K}$x` | `${K}$y` : never]: ScalarType<"f32"> } & { [K in string as Spec[K]["kind"] extends "vec3" ? `${K}$z` : never]: ScalarType<"f32"> } & { [K in string as `${K}$phase`]: ScalarType<"i32"> } & { [K in string as `${K}$time`]: ScalarType<"f32"> } & Schema;
```

Defined in: [src/engine/core/data.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L38)

#### Inherited from

[`DataComponentDef`](API-Interface-DataComponentDef).[`schema`](API-Interface-DataComponentDef#schema)
