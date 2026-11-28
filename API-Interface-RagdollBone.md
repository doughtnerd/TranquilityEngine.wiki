# Interface: RagdollBone

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L39)

One bone's body, joint and muscle (ADR 0375). Frames are the body's: the bone's frame turned by `frame`.

## Properties

### axis

```ts
axis: "y" | "z" | "x";
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L48)

A capsule's axis in the body's frame.

***

### bone

```ts
bone: string;
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L41)

The skeleton bone's name.

***

### center

```ts
center: object;
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L46)

The collider's centre in the body's frame.

#### x

```ts
x: number;
```

#### y

```ts
y: number;
```

#### z

```ts
z: number;
```

***

### damping

```ts
damping: number;
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L57)

***

### frame?

```ts
frame?: object;
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L64)

The body's frame relative to the bone's (a unit quaternion); identity by default.

#### w

```ts
w: number;
```

#### x

```ts
x: number;
```

#### y

```ts
y: number;
```

#### z

```ts
z: number;
```

***

### mass

```ts
mass: number;
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L50)

Kilograms.

***

### maxForce

```ts
maxForce: number;
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L58)

***

### pin

```ts
pin: number;
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L62)

How strongly this body is pinned to the animation in powered mode, 0–1 (root bodies default to 1).

***

### shape

```ts
shape: RagdollShape;
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L42)

***

### size

```ts
size: object;
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L44)

Box: its full size. Capsule: `x` the radius, `y` the full height along `axis`. Sphere: `x` the radius.

#### x

```ts
x: number;
```

#### y

```ts
y: number;
```

#### z

```ts
z: number;
```

***

### stiffness

```ts
stiffness: number;
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L56)

The joint drive (powered mode): stiffness (N·m/rad), damping (N·m·s/rad) and the torque limit (N·m).

***

### strength

```ts
strength: number;
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L60)

This muscle's strength multiplier.

***

### swing

```ts
swing: object;
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L52)

Swing half-angles (degrees) about the joint's y and z axes; the joint's x axis is the body's (twist).

#### y

```ts
y: number;
```

#### z

```ts
z: number;
```

***

### twist

```ts
twist: object;
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L54)

Twist range (degrees) about the body's x axis.

#### max

```ts
max: number;
```

#### min

```ts
min: number;
```
