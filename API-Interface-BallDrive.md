# Interface: BallDrive

Defined in: [src/engine/physics/types.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/physics/types.ts#L52)

Drives a ball joint's body towards `targetRotation` (ADR 0375): the body's rotation relative to the connected
body, as a turn away from the pose the joint was made in, in the joint's frame (x is the twist axis), a plain
`{ x, y, z, w }` quaternion. `stiffness` (torque per radian) and `damping` (torque per radian per second) shape
the spring; `maxForce` is the most torque it may apply (0 turns the drive off in effect).

## Properties

### damping

```ts
damping: number;
```

Defined in: [src/engine/physics/types.ts:55](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/physics/types.ts#L55)

***

### maxForce

```ts
maxForce: number;
```

Defined in: [src/engine/physics/types.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/physics/types.ts#L56)

***

### stiffness

```ts
stiffness: number;
```

Defined in: [src/engine/physics/types.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/physics/types.ts#L54)

***

### targetRotation

```ts
targetRotation: object;
```

Defined in: [src/engine/physics/types.ts:53](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/physics/types.ts#L53)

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
