# Interface: JointDesc\<D\>

Defined in: [src/plugins/physics/runtime/backend.ts:193](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L193)

## Type Parameters

### D

`D` *extends* [`DimensionTypes`](API-Interface-DimensionTypes)

## Properties

### anchor1

```ts
readonly anchor1: D["vec"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:198](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L198)

The joint's anchor in each body's frame.

***

### anchor2

```ts
readonly anchor2: D["vec"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:199](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L199)

***

### axis?

```ts
readonly axis?: D["vec"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:204](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L204)

2D prismatic joints: the axis in body1's frame.

***

### body1

```ts
readonly body1: BackendBody<D>;
```

Defined in: [src/plugins/physics/runtime/backend.ts:195](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L195)

***

### body2

```ts
readonly body2: BackendBody<D>;
```

Defined in: [src/plugins/physics/runtime/backend.ts:196](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L196)

***

### contacts

```ts
readonly contacts: boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:212](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L212)

Whether the two bodies' colliders collide.

***

### damping?

```ts
readonly damping?: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:208](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L208)

***

### frame1?

```ts
readonly frame1?: D["rot"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:201](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L201)

The joint's frame in each body's frame (3D: its x axis is the hinge or slider axis; 2D fixed joints: the angle between the bodies).

***

### frame2?

```ts
readonly frame2?: D["rot"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:202](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L202)

***

### kind

```ts
readonly kind: D["jointKind"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:194](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L194)

***

### length?

```ts
readonly length?: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:206](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L206)

Rope: its longest; spring: its rest length.

***

### limits?

```ts
readonly limits?: readonly [number, number] | null;
```

Defined in: [src/plugins/physics/runtime/backend.ts:210](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L210)

Revolute and prismatic limits when made.

***

### stiffness?

```ts
readonly stiffness?: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:207](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L207)
