# Interface: ISystem

Defined in: [src/engine/core/systemTypes.ts:125](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L125)

A system (ADR 0678, 0679): `onUpdate` every time its group runs; `onCreate` once per World before its first update
there; `onDestroy` once when it leaves that World.

## Methods

### onCreate()?

```ts
onCreate?(state): void;
```

Defined in: [src/engine/core/systemTypes.ts:126](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L126)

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

Defined in: [src/engine/core/systemTypes.ts:128](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L128)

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

Defined in: [src/engine/core/systemTypes.ts:127](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L127)

#### Parameters

##### state

[`SystemState`](API-Interface-SystemState)

#### Returns

`void`
