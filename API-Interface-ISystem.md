# Interface: ISystem

Defined in: [src/engine/core/systemTypes.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L58)

A system (ADR 0678, 0679): `onUpdate` every time its group runs; `onCreate` once per World before its first update
there; `onDestroy` once when it leaves that World.

## Methods

### onCreate()?

```ts
onCreate?(state): void;
```

Defined in: [src/engine/core/systemTypes.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L59)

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

Defined in: [src/engine/core/systemTypes.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L61)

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

Defined in: [src/engine/core/systemTypes.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L60)

#### Parameters

##### state

[`SystemState`](API-Interface-SystemState)

#### Returns

`void`
