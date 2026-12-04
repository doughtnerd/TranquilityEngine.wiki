# Interface: Query\<T\>

Defined in: [src/engine/core/systemTypes.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L66)

A query over `Transform` and data components (ADR 0679, 0682; `any(…)` and `none(…)`, ADR 0684), made with `state.query(...)` (or a `defineSystem`'s
`query`) and reused across frames. Its nodes (active in the hierarchy, with every term, accepted by the run's row
filter) are matched once per run of the system, the first time it's read: iterate it row by row (rows typed from its
terms), or read `column()`s at `indices` for hot loops (ADR 0064). The row object and iterator are reused: don't keep
the row, and don't iterate one query inside a loop over itself.

## Extends

- `Iterable`\<[`Row`](API-Type-Row)\<`T`\>\>

## Type Parameters

### T

`T` *extends* readonly [`QueryTerm`](API-Type-QueryTerm)[] = readonly [`QueryTerm`](API-Type-QueryTerm)[]

## Properties

### count

```ts
readonly count: number;
```

Defined in: [src/engine/core/systemTypes.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L74)

How many nodes matched.

***

### indices

```ts
readonly indices: Int32Array;
```

Defined in: [src/engine/core/systemTypes.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L72)

The matched nodes, as indices into the columns (each is the node's slot in the World). Valid during this run only:
a slot is reused after its node is destroyed.

***

### terms

```ts
readonly terms: T;
```

Defined in: [src/engine/core/systemTypes.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L67)

## Methods

### \[iterator\]()

```ts
[iterator](): Iterator<Row<T>, any, any>;
```

Defined in: [node\_modules/typescript/lib/lib.es2015.iterable.d.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/node_modules/typescript/lib/lib.es2015.iterable.d.ts#L49)

#### Returns

`Iterator`\<[`Row`](API-Type-Row)\<`T`\>, `any`, `any`\>

#### Inherited from

`Iterable.[iterator]`

***

### column()

```ts
column<D>(def): Columns<D["schema"]>;
```

Defined in: [src/engine/core/systemTypes.ts:84](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L84)

A data component's leaves, as the typed arrays storing them, indexed by `indices` (ADR 0680): numbers and booleans
by path (`columns["hull.hp"]`), list lengths at `"<list>.$length"` with `capacity` element slots per row, strings
as `{ bytes, stride }`. Writes change the components but not their change versions: call
`columns.markChanged(index)` when views and caches should see them. `def` must be one of the query's terms, or in
one of its `any(…)` terms (then `columns.has(index)` says whether that row has it, ADR 0684). Valid
during this run: adding the component to more nodes, or creating nodes, can replace the arrays, so fetch it again
after.

#### Type Parameters

##### D

`D` *extends* 
  \| [`DataComponentDef`](API-Interface-DataComponentDef)\<[`Schema`](API-Type-Schema), `string`\>
  \| [`DataComponentDef`](API-Interface-DataComponentDef)\<[`Schema`](API-Type-Schema), `string`\>

#### Parameters

##### def

`D`

#### Returns

[`Columns`](API-Type-Columns)\<`D`\[`"schema"`\]\>

***

### node()

```ts
node(index): GameObject;
```

Defined in: [src/engine/core/systemTypes.ts:86](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L86)

The node at an index.

#### Parameters

##### index

`number`

#### Returns

[`GameObject`](API-Class-GameObject)

***

### transform()

```ts
transform(index): Transform;
```

Defined in: [src/engine/core/systemTypes.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L88)

The node's Transform at an index (the query must include Transform, or the node have one).

#### Parameters

##### index

`number`

#### Returns

[`Transform`](API-Class-Transform)
