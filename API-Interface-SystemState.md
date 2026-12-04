# Interface: SystemState

Defined in: [src/engine/core/systemTypes.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L103)

What a system gets, one per system per World, passed to every hook (ADR 0679).

## Properties

### dt

```ts
readonly dt: number;
```

Defined in: [src/engine/core/systemTypes.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L109)

The group's step: `fixedDeltaTime` in the fixed-step group, unscaled in initialization, `deltaTime` otherwise.

***

### enabled

```ts
enabled: boolean;
```

Defined in: [src/engine/core/systemTypes.ts:118](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L118)

A disabled system skips `onUpdate` (it stays created); a disabled group skips everything inside it.

***

### id

```ts
readonly id: string;
```

Defined in: [src/engine/core/systemTypes.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L105)

The system's id.

***

### time

```ts
readonly time: TimeState;
```

Defined in: [src/engine/core/systemTypes.ts:107](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L107)

***

### world

```ts
readonly world: World;
```

Defined in: [src/engine/core/systemTypes.ts:106](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L106)

## Methods

### query()

```ts
query<T>(...terms): Query<T>;
```

Defined in: [src/engine/core/systemTypes.ts:114](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L114)

A query over these terms, cached: the same terms (in the same order) give the same `Query`. Making queries in
`onCreate` and keeping them allocates nothing per frame.

#### Type Parameters

##### T

`T` *extends* readonly [`QueryTerm`](API-Type-QueryTerm)[]

#### Parameters

##### terms

...`T`

#### Returns

[`Query`](API-Interface-Query)\<`T`\>

***

### single()

```ts
single<S>(def): DataView<S> | null;
```

Defined in: [src/engine/core/systemTypes.ts:116](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L116)

The view of the first node that has `def`, or null: a singleton's state.

#### Type Parameters

##### S

`S` *extends* [`Schema`](API-Type-Schema)

#### Parameters

##### def

[`DataComponentDef`](API-Interface-DataComponentDef)\<`S`\>

#### Returns

[`DataView`](API-Type-DataView)\<`S`\> \| `null`
