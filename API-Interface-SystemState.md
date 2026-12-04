# Interface: SystemState

Defined in: [src/engine/core/systemTypes.ts:84](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L84)

What a system gets, one per system per World, passed to every hook (ADR 0679).

## Properties

### dt

```ts
readonly dt: number;
```

Defined in: [src/engine/core/systemTypes.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L90)

The group's step: `fixedDeltaTime` in the fixed-step group, unscaled in initialization, `deltaTime` otherwise.

***

### enabled

```ts
enabled: boolean;
```

Defined in: [src/engine/core/systemTypes.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L99)

A disabled system skips `onUpdate` (it stays created); a disabled group skips everything inside it.

***

### id

```ts
readonly id: string;
```

Defined in: [src/engine/core/systemTypes.ts:86](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L86)

The system's id.

***

### time

```ts
readonly time: TimeState;
```

Defined in: [src/engine/core/systemTypes.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L88)

***

### world

```ts
readonly world: World;
```

Defined in: [src/engine/core/systemTypes.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L87)

## Methods

### query()

```ts
query<T>(...terms): Query<T>;
```

Defined in: [src/engine/core/systemTypes.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L95)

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

Defined in: [src/engine/core/systemTypes.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L97)

The view of the first node that has `def`, or null: a singleton's state.

#### Type Parameters

##### S

`S` *extends* [`Schema`](API-Type-Schema)

#### Parameters

##### def

[`DataComponentDef`](API-Interface-DataComponentDef)\<`S`\>

#### Returns

[`DataView`](API-Type-DataView)\<`S`\> \| `null`
