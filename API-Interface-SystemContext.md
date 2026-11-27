# Interface: SystemContext

Defined in: [src/engine/core/systems.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systems.ts#L28)

## Properties

### dt

```ts
readonly dt: number;
```

Defined in: [src/engine/core/systems.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systems.ts#L32)

`fixedDeltaTime` in the fixedUpdate phase, `deltaTime` otherwise.

***

### time

```ts
readonly time: TimeState;
```

Defined in: [src/engine/core/systems.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systems.ts#L30)

***

### world

```ts
readonly world: World;
```

Defined in: [src/engine/core/systems.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systems.ts#L29)

## Methods

### single()

```ts
single<V>(def): V | null;
```

Defined in: [src/engine/core/systems.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systems.ts#L34)

The view of the first node that has `def`, or null. Handy for singleton state.

#### Type Parameters

##### V

`V` = `Record`\<`string`, `number`\>

#### Parameters

##### def

[`DataComponentDef`](API-Interface-DataComponentDef)

#### Returns

`V` \| `null`
