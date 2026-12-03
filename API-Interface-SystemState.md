# Interface: SystemState

Defined in: [src/engine/core/systemTypes.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L36)

What a system gets, one per system per World, passed to every hook (ADR 0679).

## Properties

### dt

```ts
readonly dt: number;
```

Defined in: [src/engine/core/systemTypes.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L42)

The group's step: `fixedDeltaTime` in the fixed-step group, unscaled in initialization, `deltaTime` otherwise.

***

### enabled

```ts
enabled: boolean;
```

Defined in: [src/engine/core/systemTypes.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L51)

A disabled system skips `onUpdate` (it stays created); a disabled group skips everything inside it.

***

### id

```ts
readonly id: string;
```

Defined in: [src/engine/core/systemTypes.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L38)

The system's id.

***

### time

```ts
readonly time: TimeState;
```

Defined in: [src/engine/core/systemTypes.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L40)

***

### world

```ts
readonly world: World;
```

Defined in: [src/engine/core/systemTypes.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L39)

## Methods

### query()

```ts
query(...terms): Query;
```

Defined in: [src/engine/core/systemTypes.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L47)

A query over these terms, cached: the same terms (in the same order) give the same `Query`. Making queries in
`onCreate` and keeping them allocates nothing per frame.

#### Parameters

##### terms

...[`QueryTerm`](API-Type-QueryTerm)[]

#### Returns

[`Query`](API-Interface-Query)

***

### single()

```ts
single<V>(def): V | null;
```

Defined in: [src/engine/core/systemTypes.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L49)

The view of the first node that has `def`, or null: a singleton's state.

#### Type Parameters

##### V

`V` = `Record`\<`string`, `number`\>

#### Parameters

##### def

[`DataComponentDef`](API-Interface-DataComponentDef)

#### Returns

`V` \| `null`
