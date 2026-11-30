# Interface: SystemContext

Defined in: [src/engine/core/systems.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systems.ts#L29)

## Properties

### dt

```ts
readonly dt: number;
```

Defined in: [src/engine/core/systems.ts:33](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systems.ts#L33)

`fixedDeltaTime` in the fixedUpdate phase, `deltaTime` otherwise.

***

### time

```ts
readonly time: TimeState;
```

Defined in: [src/engine/core/systems.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systems.ts#L31)

***

### world

```ts
readonly world: World;
```

Defined in: [src/engine/core/systems.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systems.ts#L30)

## Methods

### single()

```ts
single<V>(def): V | null;
```

Defined in: [src/engine/core/systems.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systems.ts#L35)

The view of the first node that has `def`, or null. Handy for singleton state.

#### Type Parameters

##### V

`V` = `Record`\<`string`, `number`\>

#### Parameters

##### def

[`DataComponentDef`](API-Interface-DataComponentDef)

#### Returns

`V` \| `null`
