# Interface: Dim2

Defined in: [src/plugins/physics/runtime/backend.ts:118](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L118)

The types that differ between 2D and 3D, so one interface describes both backends.

## Extends

- [`DimensionTypes`](API-Interface-DimensionTypes)

## Properties

### ang

```ts
ang: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:121](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L121)

Angular velocity and torque: radians per second around z (2D), or around each axis (3D).

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`ang`](API-Interface-DimensionTypes#ang)

***

### jointKind

```ts
jointKind: JointKind2D;
```

Defined in: [src/plugins/physics/runtime/backend.ts:124](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L124)

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`jointKind`](API-Interface-DimensionTypes#jointkind)

***

### queryShape

```ts
queryShape: QueryShape2D;
```

Defined in: [src/plugins/physics/runtime/backend.ts:123](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L123)

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`queryShape`](API-Interface-DimensionTypes#queryshape)

***

### rot

```ts
rot: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:120](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L120)

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`rot`](API-Interface-DimensionTypes#rot)

***

### shape

```ts
shape: ShapeDesc2D;
```

Defined in: [src/plugins/physics/runtime/backend.ts:122](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L122)

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`shape`](API-Interface-DimensionTypes#shape)

***

### vec

```ts
vec: PhysicsVec2;
```

Defined in: [src/plugins/physics/runtime/backend.ts:119](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L119)

#### Overrides

[`DimensionTypes`](API-Interface-DimensionTypes).[`vec`](API-Interface-DimensionTypes#vec)
