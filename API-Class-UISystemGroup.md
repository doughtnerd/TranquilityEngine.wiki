# Class: UISystemGroup

Defined in: [src/engine/core/systemGroups.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemGroups.ts#L40)

In `PresentationSystemGroup`, after `lateUpdate()` scripts and the network send: UI views take their data, then the UI hosts lay out and sync.

## Extends

- [`SystemGroup`](API-Class-SystemGroup)

## Constructors

### Constructor

```ts
new UISystemGroup(): UISystemGroup;
```

#### Returns

`UISystemGroup`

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
