# Interface: DimensionTypes

Defined in: [src/plugins/physics/runtime/backend.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L97)

The types that differ between 2D and 3D, so one interface describes both backends.

## Extended by

- [`Dim2`](API-Interface-Dim2)
- [`Dim3`](API-Interface-Dim3)

## Properties

### ang

```ts
ang: number | PhysicsVec3;
```

Defined in: [src/plugins/physics/runtime/backend.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L101)

Angular velocity and torque: radians per second around z (2D), or around each axis (3D).

***

### jointKind

```ts
jointKind: string;
```

Defined in: [src/plugins/physics/runtime/backend.ts:104](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L104)

***

### queryShape

```ts
queryShape: 
  | QueryShape2D
  | QueryShape3D;
```

Defined in: [src/plugins/physics/runtime/backend.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L103)

***

### rot

```ts
rot: number | PhysicsQuat;
```

Defined in: [src/plugins/physics/runtime/backend.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L99)

***

### shape

```ts
shape: 
  | ShapeDesc2D
  | ShapeDesc3D;
```

Defined in: [src/plugins/physics/runtime/backend.ts:102](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L102)

***

### vec

```ts
vec: PhysicsVec2 | PhysicsVec3;
```

Defined in: [src/plugins/physics/runtime/backend.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L98)
