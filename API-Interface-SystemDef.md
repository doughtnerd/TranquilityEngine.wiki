# Interface: SystemDef

Defined in: [src/engine/core/systemDecorators.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemDecorators.ts#L101)

A system written as one definition (ADR 0017, 0678, 0679): the shorthand for a simple system. `onUpdate` gets the
rows of `query` (if any) and the `SystemState`; `onCreate` and `onDestroy` are optional.

## Properties

### after?

```ts
readonly after?: readonly SystemRef[];
```

Defined in: [src/engine/core/systemDecorators.ts:107](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemDecorators.ts#L107)

Siblings (in the same group) it runs after.

***

### before?

```ts
readonly before?: readonly SystemRef[];
```

Defined in: [src/engine/core/systemDecorators.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemDecorators.ts#L109)

Siblings (in the same group) it runs before.

***

### group?

```ts
readonly group?: SystemRef;
```

Defined in: [src/engine/core/systemDecorators.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemDecorators.ts#L105)

The group it updates in. Default `SimulationSystemGroup`.

***

### name

```ts
readonly name: string;
```

Defined in: [src/engine/core/systemDecorators.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemDecorators.ts#L103)

Unique id, e.g. `game.ScrollSystem`. Other systems can order against it.

***

### query?

```ts
readonly query?: readonly QueryTerm[];
```

Defined in: [src/engine/core/systemDecorators.ts:111](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemDecorators.ts#L111)

The rows `onUpdate` gets: nodes active in the hierarchy with every term. More queries: `state.query(...)`.

***

### worlds?

```ts
readonly worlds?: readonly WorldTag[];
```

Defined in: [src/engine/core/systemDecorators.ts:116](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemDecorators.ts#L116)

Tags of the Worlds this system is meant for (ADR 0032): it runs in Worlds with any of them (`"*"`: every World).
Default `["default", "local"]`. Adding it to a World by name works regardless.

## Methods

### onCreate()?

```ts
onCreate?(state): void;
```

Defined in: [src/engine/core/systemDecorators.ts:118](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemDecorators.ts#L118)

Once per World, before its first update there (ADR 0678).

#### Parameters

##### state

[`SystemState`](API-Interface-SystemState)

#### Returns

`void`

***

### onDestroy()?

```ts
onDestroy?(state): void;
```

Defined in: [src/engine/core/systemDecorators.ts:122](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemDecorators.ts#L122)

Once per World it was created in, when it stops running there (ADR 0678).

#### Parameters

##### state

[`SystemState`](API-Interface-SystemState)

#### Returns

`void`

***

### onUpdate()

```ts
onUpdate(rows, state): void;
```

Defined in: [src/engine/core/systemDecorators.ts:120](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemDecorators.ts#L120)

Every time its group runs. `rows` iterates row by row, and gives typed-array columns for hot loops (`rows.column`, ADR 0064).

#### Parameters

##### rows

[`Rows`](API-Interface-Rows)

##### state

[`SystemState`](API-Interface-SystemState)

#### Returns

`void`
