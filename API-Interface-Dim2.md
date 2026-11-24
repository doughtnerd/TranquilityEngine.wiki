# Interface: Dim2

Defined in: [src/plugins/physics/runtime/backend.ts:106](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L106)

The types that differ between 2D and 3D, so one interface describes both backends.

## Extends

- [`DimensionTypes`](API-Interface-DimensionTypes)

## Properties

### ang

```ts
ang: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L109)

Angular velocity and torque: radians per second around z (2D), or around each axis (3D).

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`ang`](API-Interface-DimensionTypes#ang)

***

### jointKind

```ts
jointKind: JointKind2D;
```

Defined in: [src/plugins/physics/runtime/backend.ts:112](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L112)

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`jointKind`](API-Interface-DimensionTypes#jointkind)

***

### queryShape

```ts
queryShape: QueryShape2D;
```

Defined in: [src/plugins/physics/runtime/backend.ts:111](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L111)

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`queryShape`](API-Interface-DimensionTypes#queryshape)

***

### rot

```ts
rot: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L108)

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`rot`](API-Interface-DimensionTypes#rot)

***

### shape

```ts
shape: ShapeDesc2D;
```

Defined in: [src/plugins/physics/runtime/backend.ts:110](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L110)

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`shape`](API-Interface-DimensionTypes#shape)

***

### vec

```ts
vec: PhysicsVec2;
```

Defined in: [src/plugins/physics/runtime/backend.ts:107](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L107)

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`vec`](API-Interface-DimensionTypes#vec)
