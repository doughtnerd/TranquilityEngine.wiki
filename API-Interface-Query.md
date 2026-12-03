# Interface: Query

Defined in: [src/engine/core/systemTypes.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L29)

A query over `Transform` and data components (ADR 0679), made with `state.query(...)` and reused across frames.
Iterating it matches the nodes now (active in the hierarchy, with every term, accepted by the run's row filter).
The row object and iterator are reused: don't keep the row, and don't iterate one query inside a loop over itself.

## Extends

- `Iterable`\<[`Row`](API-Interface-Row)\>

## Properties

### terms

```ts
readonly terms: readonly QueryTerm[];
```

Defined in: [src/engine/core/systemTypes.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L30)

## Methods

### \[iterator\]()

```ts
[iterator](): Iterator<Row, any, any>;
```

Defined in: [node\_modules/typescript/lib/lib.es2015.iterable.d.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/node_modules/typescript/lib/lib.es2015.iterable.d.ts#L49)

#### Returns

`Iterator`\<[`Row`](API-Interface-Row), `any`, `any`\>

#### Inherited from

`Iterable.[iterator]`

***

### rows()

```ts
rows(): Rows;
```

Defined in: [src/engine/core/systemTypes.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L32)

The rows matching now, with typed-array columns (`column(def)`, ADR 0064). Reused: valid until the next call.

#### Returns

[`Rows`](API-Interface-Rows)
