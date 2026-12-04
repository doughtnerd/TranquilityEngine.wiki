# Interface: RefType\<C\>

Defined in: [src/engine/core/layout/types.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L66)

A reference field: a node, or a component on one, stored as the node's slot and generation (two `u32`s).

## Type Parameters

### C

`C` *extends* [`RefTarget`](API-Type-RefTarget) = [`RefTarget`](API-Type-RefTarget)

## Properties

### kind

```ts
readonly kind: "ref";
```

Defined in: [src/engine/core/layout/types.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L67)

***

### target

```ts
readonly target: C;
```

Defined in: [src/engine/core/layout/types.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L68)
