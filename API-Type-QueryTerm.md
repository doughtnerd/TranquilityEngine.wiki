# Type Alias: QueryTerm

```ts
type QueryTerm = 
  | typeof Transform
  | DataComponentDef
  | AnyTerm
  | NoneTerm;
```

Defined in: [src/engine/core/systemTypes.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L23)

A query term: the Transform facade, a data component (required), or `any(…)` / `none(…)` of data components.
