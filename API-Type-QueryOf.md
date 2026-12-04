# Type Alias: QueryOf\<T1, T2, T3, T4, T5, T6, T7, T8\>

```ts
type QueryOf<T1, T2, T3, T4, T5, T6, T7, T8> = Query<Present<[T1, T2, T3, T4, T5, T6, T7, T8]>>;
```

Defined in: [src/engine/core/systemTypes.ts:79](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L79)

The type of a query over these terms, in order, as `state.query(...)` returns it: for a class system's field,
`private ships!: QueryOf<typeof Transform, typeof Ship>` (ADR 0682).

## Type Parameters

### T1

`T1` *extends* [`QueryTerm`](API-Type-QueryTerm)

### T2

`T2` *extends* [`QueryTerm`](API-Type-QueryTerm) = `never`

### T3

`T3` *extends* [`QueryTerm`](API-Type-QueryTerm) = `never`

### T4

`T4` *extends* [`QueryTerm`](API-Type-QueryTerm) = `never`

### T5

`T5` *extends* [`QueryTerm`](API-Type-QueryTerm) = `never`

### T6

`T6` *extends* [`QueryTerm`](API-Type-QueryTerm) = `never`

### T7

`T7` *extends* [`QueryTerm`](API-Type-QueryTerm) = `never`

### T8

`T8` *extends* [`QueryTerm`](API-Type-QueryTerm) = `never`
