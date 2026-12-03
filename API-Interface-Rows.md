# Interface: Rows

Defined in: [src/engine/core/rows.ts:11](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/rows.ts#L11)

A system query's rows. Iterate it row by row, or read `column()`s at `indices` for speed.

## Extends

- `Iterable`\<[`Row`](API-Interface-Row)\>

## Properties

### count

```ts
readonly count: number;
```

Defined in: [src/engine/core/rows.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/rows.ts#L18)

How many rows matched.

***

### indices

```ts
readonly indices: Int32Array;
```

Defined in: [src/engine/core/rows.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/rows.ts#L16)

The rows matched when the run started, as indices into this run's columns (each is the node's
slot in the World). Valid during this run only: a slot is reused after its node is destroyed.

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

### column()

```ts
column<S>(def): Columns<S>;
```

Defined in: [src/engine/core/rows.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/rows.ts#L27)

A data component's leaves, as the typed arrays storing them, indexed by `indices` (ADR 0680):
numbers and booleans by path (`columns["hull.hp"]`), list lengths at `"<list>.$length"` with
`capacity` element slots per row, strings as `{ bytes, stride }`. Writes change the components
but not their change versions: call `columns.markChanged(index)` when views and caches should
see them. `def` must be one of the query's terms. Valid during this run: adding the component
to more nodes, or creating nodes, can replace the arrays, so fetch it again after.

#### Type Parameters

##### S

`S` *extends* [`Schema`](API-Type-Schema)

#### Parameters

##### def

[`DataComponentDef`](API-Interface-DataComponentDef)\<`S`\>

#### Returns

[`Columns`](API-Type-Columns)\<`S`\>

***

### node()

```ts
node(index): GameObject;
```

Defined in: [src/engine/core/rows.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/rows.ts#L29)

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

Defined in: [src/engine/core/rows.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/rows.ts#L31)

The node's Transform at an index (the query must include Transform, or the node have one).

#### Parameters

##### index

`number`

#### Returns

[`Transform`](API-Class-Transform)
