# Interface: ISystem

Defined in: [src/engine/core/systemTypes.ts:106](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L106)

A system (ADR 0678, 0679): `onUpdate` every time its group runs; `onCreate` once per World before its first update
there; `onDestroy` once when it leaves that World.

## Methods

### onCreate()?

```ts
onCreate?(state): void;
```

Defined in: [src/engine/core/systemTypes.ts:107](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L107)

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

Defined in: [src/engine/core/systemTypes.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L109)

#### Parameters

##### state

[`SystemState`](API-Interface-SystemState)

#### Returns

`void`

***

### onUpdate()

```ts
onUpdate(state): void;
```

Defined in: [src/engine/core/systemTypes.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L108)

#### Parameters

##### state

[`SystemState`](API-Interface-SystemState)

#### Returns

`void`
