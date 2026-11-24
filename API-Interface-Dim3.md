# Interface: Dim3

Defined in: [src/plugins/physics/runtime/backend.ts:114](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L114)

The types that differ between 2D and 3D, so one interface describes both backends.

## Extends

- [`DimensionTypes`](API-Interface-DimensionTypes)

## Properties

### ang

```ts
ang: PhysicsVec3;
```

Defined in: [src/plugins/physics/runtime/backend.ts:117](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L117)

Angular velocity and torque: radians per second around z (2D), or around each axis (3D).

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`ang`](API-Interface-DimensionTypes#ang)

***

### jointKind

```ts
jointKind: JointKind3D;
```

Defined in: [src/plugins/physics/runtime/backend.ts:120](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L120)

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`jointKind`](API-Interface-DimensionTypes#jointkind)

***

### queryShape

```ts
queryShape: QueryShape3D;
```

Defined in: [src/plugins/physics/runtime/backend.ts:119](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L119)

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`queryShape`](API-Interface-DimensionTypes#queryshape)

***

### rot

```ts
rot: PhysicsQuat;
```

Defined in: [src/plugins/physics/runtime/backend.ts:116](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L116)

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`rot`](API-Interface-DimensionTypes#rot)

***

### shape

```ts
shape: ShapeDesc3D;
```

Defined in: [src/plugins/physics/runtime/backend.ts:118](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L118)

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`shape`](API-Interface-DimensionTypes#shape)

***

### vec

```ts
vec: PhysicsVec3;
```

Defined in: [src/plugins/physics/runtime/backend.ts:115](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L115)

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`vec`](API-Interface-DimensionTypes#vec)
