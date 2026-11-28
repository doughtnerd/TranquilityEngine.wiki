# Interface: JointDesc\<D\>

Defined in: [src/plugins/physics/runtime/backend.ts:203](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L203)

## Type Parameters

### D

`D` *extends* [`DimensionTypes`](API-Interface-DimensionTypes)

## Properties

### anchor1

```ts
readonly anchor1: D["vec"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:208](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L208)

The joint's anchor in each body's frame.

***

### anchor2

```ts
readonly anchor2: D["vec"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:209](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L209)

***

### axis?

```ts
readonly axis?: D["vec"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:214](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L214)

2D prismatic joints: the axis in body1's frame.

***

### body1

```ts
readonly body1: BackendBody<D>;
```

Defined in: [src/plugins/physics/runtime/backend.ts:205](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L205)

***

### body2

```ts
readonly body2: BackendBody<D>;
```

Defined in: [src/plugins/physics/runtime/backend.ts:206](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L206)

***

### contacts

```ts
readonly contacts: boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:222](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L222)

Whether the two bodies' colliders collide.

***

### damping?

```ts
readonly damping?: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:218](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L218)

***

### frame1?

```ts
readonly frame1?: D["rot"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:211](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L211)

The joint's frame in each body's frame (3D: its x axis is the hinge or slider axis; 2D fixed joints: the angle between the bodies).

***

### frame2?

```ts
readonly frame2?: D["rot"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:212](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L212)

***

### kind

```ts
readonly kind: D["jointKind"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:204](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L204)

***

### length?

```ts
readonly length?: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:216](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L216)

Rope: its longest; spring: its rest length.

***

### limits?

```ts
readonly limits?: readonly [number, number] | null;
```

Defined in: [src/plugins/physics/runtime/backend.ts:220](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L220)

Revolute and prismatic limits when made.

***

### stiffness?

```ts
readonly stiffness?: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:217](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L217)
