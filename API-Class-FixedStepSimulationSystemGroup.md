# Class: FixedStepSimulationSystemGroup

Defined in: [src/engine/core/systemGroups.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemGroups.ts#L24)

Root: runs its children once per fixed step accumulated this frame, with `dt` = `fixedDeltaTime` (was `fixedUpdate`).

## Extends

- [`SystemGroup`](API-Class-SystemGroup)

## Constructors

### Constructor

```ts
new FixedStepSimulationSystemGroup(): FixedStepSimulationSystemGroup;
```

#### Returns

`FixedStepSimulationSystemGroup`

#### Inherited from

[`SystemGroup`](API-Class-SystemGroup).[`constructor`](API-Class-SystemGroup#constructor)

## Methods

### onCreate()?

```ts
onCreate?(state): void;
```

Defined in: [src/engine/core/systemTypes.ts:139](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L139)

#### Parameters

##### state

[`SystemState`](API-Interface-SystemState)

#### Returns

`void`

#### Inherited from

[`SystemGroup`](API-Class-SystemGroup).[`onCreate`](API-Class-SystemGroup#oncreate)

***

### onDestroy()?

```ts
onDestroy?(state): void;
```

Defined in: [src/engine/core/systemTypes.ts:143](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L143)

#### Parameters

##### state

[`SystemState`](API-Interface-SystemState)

#### Returns

`void`

#### Inherited from

[`SystemGroup`](API-Class-SystemGroup).[`onDestroy`](API-Class-SystemGroup#ondestroy)

***

### onUpdate()

```ts
onUpdate(state, runChildren): void;
```

Defined in: [src/engine/core/systemGroups.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemGroups.ts#L25)

#### Parameters

##### state

[`SystemState`](API-Interface-SystemState)

##### runChildren

[`RunChildren`](API-Type-RunChildren)

#### Returns

`void`

#### Overrides

[`SystemGroup`](API-Class-SystemGroup).[`onUpdate`](API-Class-SystemGroup#onupdate)
