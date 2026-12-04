# Type Alias: Row\<T\>

```ts
type Row<T> = string extends DefsOf<T>["key"] ? LooseRow & ViewsOf<T> & (number extends T["length"] ? unknown : TransformOf<T>) : object & TransformOf<T> & ViewsOf<T>;
```

Defined in: [src/engine/core/systemTypes.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L27)

One row of a query over `T` (ADR 0682): each data component's view under its key (`Ship` → `row.ship`), `node`, and
`transform` when `T` has Transform. A component whose key isn't known as a literal type (an action set) is read as
`unknown`, under any key. Properties are reused between rows: don't keep references to the row itself.

## Type Parameters

### T

`T` *extends* readonly [`QueryTerm`](API-Type-QueryTerm)[] = readonly [`QueryTerm`](API-Type-QueryTerm)[]
