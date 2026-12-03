# Function: defineSystem()

```ts
function defineSystem(def): SystemDef;
```

Defined in: [src/engine/core/systemDecorators.ts:152](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemDecorators.ts#L152)

Register a system in the catalog (ADR 0032, 0679). It runs in the Worlds whose tags its `worlds` filter matches (by
default, the default World) and in any World it's added to by name.

If its `after`/`before` close an ordering loop, the loop is logged once and broken at the most recently added
constraint on it, so the game keeps running (ADR 0397).

## Parameters

### def

[`SystemDef`](API-Interface-SystemDef)

## Returns

[`SystemDef`](API-Interface-SystemDef)
