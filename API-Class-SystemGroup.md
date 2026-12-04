# Class: SystemGroup

Defined in: [src/engine/core/systemTypes.ts:138](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L138)

A group of systems and groups (ADR 0679), Unity's `ComponentSystemGroup`. `onUpdate` runs the children once; a group
may override it to run them conditionally, several times, or with a row filter.

## Extended by

- [`InitializationSystemGroup`](API-Class-InitializationSystemGroup)
- [`FixedStepSimulationSystemGroup`](API-Class-FixedStepSimulationSystemGroup)
- [`SimulationSystemGroup`](API-Class-SimulationSystemGroup)
- [`PresentationSystemGroup`](API-Class-PresentationSystemGroup)
- [`InputSystemGroup`](API-Class-InputSystemGroup)
- [`UISystemGroup`](API-Class-UISystemGroup)
- [`PredictedSimulationSystemGroup`](API-Class-PredictedSimulationSystemGroup)

## Constructors

### Constructor

```ts
new SystemGroup(): SystemGroup;
```

#### Returns

`SystemGroup`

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

***

### onUpdate()

```ts
onUpdate(_state, runChildren): void;
```

Defined in: [src/engine/core/systemTypes.ts:140](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L140)

#### Parameters

##### \_state

[`SystemState`](API-Interface-SystemState)

##### runChildren

[`RunChildren`](API-Type-RunChildren)

#### Returns

`void`
