# Interface: JointSettings

Defined in: [src/plugins/physics/runtime/backend.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L75)

Limits, motor and spring on a live joint; radians for angles. Null parts are off.

## Properties

### cone?

```ts
readonly cone?: 
  | {
  swing: readonly [number, number];
  twist: readonly [number, number];
}
  | null;
```

Defined in: [src/plugins/physics/runtime/backend.ts:85](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L85)

A spherical joint's twist range (around its x axis) and swing half-angles around its y and z axes, in its
frame. The cone is elliptical; a backend without an exact elliptical limit approximates it (ADR 0375).

***

### drive?

```ts
readonly drive?: 
  | {
  damping: number;
  maxForce: number;
  rotation: PhysicsQuat;
  stiffness: number;
}
  | null;
```

Defined in: [src/plugins/physics/runtime/backend.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L91)

A spherical joint's drive: turn towards `rotation` (the joint body's rotation relative to the connected body,
away from its pose when the joint was made, in the joint frame) with `stiffness` torque per radian and
`damping` torque per radian per second, at most `maxForce` torque. Null is off.

***

### limits

```ts
readonly limits: readonly [number, number] | null;
```

Defined in: [src/plugins/physics/runtime/backend.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L76)

***

### motor

```ts
readonly motor: 
  | {
  maxForce: number;
  targetVelocity: number;
}
  | null;
```

Defined in: [src/plugins/physics/runtime/backend.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L78)

Drive towards `targetVelocity` with at most `maxForce`.

***

### spring

```ts
readonly spring: 
  | {
  damping: number;
  stiffness: number;
  target: number;
}
  | null;
```

Defined in: [src/plugins/physics/runtime/backend.ts:80](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L80)

Pull towards `target` with `stiffness` and `damping`. Ignored while a motor is on.
