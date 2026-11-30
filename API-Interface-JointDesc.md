# Interface: JointDesc\<D\>

Defined in: [src/plugins/physics/runtime/backend.ts:204](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L204)

## Type Parameters

### D

`D` *extends* [`DimensionTypes`](API-Interface-DimensionTypes)

## Properties

### anchor1

```ts
readonly anchor1: D["vec"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:209](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L209)

The joint's anchor in each body's frame.

***

### anchor2

```ts
readonly anchor2: D["vec"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:210](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L210)

***

### axis?

```ts
readonly axis?: D["vec"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:215](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L215)

2D prismatic joints: the axis in body1's frame.

***

### body1

```ts
readonly body1: BackendBody<D>;
```

Defined in: [src/plugins/physics/runtime/backend.ts:206](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L206)

***

### body2

```ts
readonly body2: BackendBody<D>;
```

Defined in: [src/plugins/physics/runtime/backend.ts:207](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L207)

***

### contacts

```ts
readonly contacts: boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:223](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L223)

Whether the two bodies' colliders collide.

***

### damping?

```ts
readonly damping?: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:219](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L219)

***

### frame1?

```ts
readonly frame1?: D["rot"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:212](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L212)

The joint's frame in each body's frame (3D: its x axis is the hinge or slider axis; 2D fixed joints: the angle between the bodies).

***

### frame2?

```ts
readonly frame2?: D["rot"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:213](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L213)

***

### kind

```ts
readonly kind: D["jointKind"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:205](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L205)

***

### length?

```ts
readonly length?: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:217](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L217)

Rope: its longest; spring: its rest length.

***

### limits?

```ts
readonly limits?: readonly [number, number] | null;
```

Defined in: [src/plugins/physics/runtime/backend.ts:221](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L221)

Revolute and prismatic limits when made.

***

### stiffness?

```ts
readonly stiffness?: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:218](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L218)
