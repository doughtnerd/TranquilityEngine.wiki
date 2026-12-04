# Class: InitializationSystemGroup

Defined in: [src/engine/core/systemGroups.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemGroups.ts#L21)

Root: the input snapshot and other systems that run before behaviours' `start()` (was the `input` phase).

## Extends

- [`SystemGroup`](API-Class-SystemGroup)

## Constructors

### Constructor

```ts
new InitializationSystemGroup(): InitializationSystemGroup;
```

#### Returns

`InitializationSystemGroup`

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

#### Inherited from

[`SystemGroup`](API-Class-SystemGroup).[`onUpdate`](API-Class-SystemGroup#onupdate)
