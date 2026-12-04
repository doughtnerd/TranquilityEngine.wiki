# Type Alias: RefTarget

```ts
type RefTarget = abstract new (...args) => object;
```

Defined in: [src/engine/core/layout/types.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L63)

What a reference field points at (ADR 0683): `GameObject` (the node itself) or a component class (that component on
the node). Typed loosely: this module knows no engine classes.

## Parameters

### args

...`never`[]

## Returns

`object`
