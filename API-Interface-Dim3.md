# Interface: Dim3

Defined in: [src/plugins/physics/runtime/backend.ts:126](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L126)

The types that differ between 2D and 3D, so one interface describes both backends.

## Extends

- [`DimensionTypes`](API-Interface-DimensionTypes)

## Properties

### ang

```ts
ang: PhysicsVec3;
```

Defined in: [src/plugins/physics/runtime/backend.ts:129](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L129)

Angular velocity and torque: radians per second around z (2D), or around each axis (3D).

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`ang`](API-Interface-DimensionTypes#ang)

***

### jointKind

```ts
jointKind: JointKind3D;
```

Defined in: [src/plugins/physics/runtime/backend.ts:132](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L132)

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`jointKind`](API-Interface-DimensionTypes#jointkind)

***

### queryShape

```ts
queryShape: QueryShape3D;
```

Defined in: [src/plugins/physics/runtime/backend.ts:131](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L131)

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`queryShape`](API-Interface-DimensionTypes#queryshape)

***

### rot

```ts
rot: PhysicsQuat;
```

Defined in: [src/plugins/physics/runtime/backend.ts:128](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L128)

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`rot`](API-Interface-DimensionTypes#rot)

***

### shape

```ts
shape: ShapeDesc3D;
```

Defined in: [src/plugins/physics/runtime/backend.ts:130](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L130)

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`shape`](API-Interface-DimensionTypes#shape)

***

### vec

```ts
vec: PhysicsVec3;
```

Defined in: [src/plugins/physics/runtime/backend.ts:127](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L127)

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`vec`](API-Interface-DimensionTypes#vec)
