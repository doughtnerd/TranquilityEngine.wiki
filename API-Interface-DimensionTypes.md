# Interface: DimensionTypes

Defined in: [src/plugins/physics/runtime/backend.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L109)

The types that differ between 2D and 3D, so one interface describes both backends.

## Extended by

- [`Dim2`](API-Interface-Dim2)
- [`Dim3`](API-Interface-Dim3)

## Properties

### ang

```ts
ang: number | PhysicsVec3;
```

Defined in: [src/plugins/physics/runtime/backend.ts:113](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L113)

Angular velocity and torque: radians per second around z (2D), or around each axis (3D).

***

### jointKind

```ts
jointKind: string;
```

Defined in: [src/plugins/physics/runtime/backend.ts:116](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L116)

***

### queryShape

```ts
queryShape: 
  | QueryShape2D
  | QueryShape3D;
```

Defined in: [src/plugins/physics/runtime/backend.ts:115](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L115)

***

### rot

```ts
rot: number | PhysicsQuat;
```

Defined in: [src/plugins/physics/runtime/backend.ts:111](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L111)

***

### shape

```ts
shape: 
  | ShapeDesc2D
  | ShapeDesc3D;
```

Defined in: [src/plugins/physics/runtime/backend.ts:114](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L114)

***

### vec

```ts
vec: PhysicsVec2 | PhysicsVec3;
```

Defined in: [src/plugins/physics/runtime/backend.ts:110](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L110)
