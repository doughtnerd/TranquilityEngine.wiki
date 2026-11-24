# Interface: DataComponentDef\<S\>

Defined in: [src/engine/core/data.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L34)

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

Defined in: [src/engine/core/data.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L39)

***

### id

```ts
readonly id: string;
```

Defined in: [src/engine/core/data.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L35)

***

### key

```ts
readonly key: string;
```

Defined in: [src/engine/core/data.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L37)

Property name used for this component in system rows (`game.Scroller` → `scroller`).

***

### schema

```ts
readonly schema: S;
```

Defined in: [src/engine/core/data.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L38)
