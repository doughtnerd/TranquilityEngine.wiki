# Interface: BackendBody\<D\>

Defined in: [src/plugins/physics/runtime/backend.ts:150](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L150)

## Type Parameters

### D

`D` *extends* [`DimensionTypes`](API-Interface-DimensionTypes)

## Properties

### removed

```ts
readonly removed: boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:152](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L152)

True once the backend world no longer has it.

## Methods

### angularVelocity()

```ts
angularVelocity(): D["ang"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:167](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L167)

#### Returns

`D`\[`"ang"`\]

***

### applyImpulse()

```ts
applyImpulse(impulse): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:169](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L169)

#### Parameters

##### impulse

`D`\[`"vec"`\]

#### Returns

`void`

***

### applyTorqueImpulse()

```ts
applyTorqueImpulse(impulse): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:170](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L170)

#### Parameters

##### impulse

`D`\[`"ang"`\]

#### Returns

`void`

***

### configure()

```ts
configure(settings): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:160](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L160)

#### Parameters

##### settings

[`BodySettings`](API-Interface-BodySettings)

#### Returns

`void`

***

### isFixed()

```ts
isFixed(): boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:163](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L163)

#### Returns

`boolean`

***

### isSleeping()

```ts
isSleeping(): boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:162](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L162)

#### Returns

`boolean`

***

### linearVelocity()

```ts
linearVelocity(): D["vec"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:165](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L165)

#### Returns

`D`\[`"vec"`\]

***

### moveKinematic()

```ts
moveKinematic(pose): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:157](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L157)

A kinematic body's target for the next step.

#### Parameters

##### pose

[`Pose`](API-Interface-Pose)\<`D`\>

#### Returns

`void`

***

### place()

```ts
place(position): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:159](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L159)

Put a kinematic body at `position` now and as its target, with its colliders updated for queries at once.

#### Parameters

##### position

`D`\[`"vec"`\]

#### Returns

`void`

***

### pose()

```ts
pose(): Pose<D>;
```

Defined in: [src/plugins/physics/runtime/backend.ts:153](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L153)

#### Returns

[`Pose`](API-Interface-Pose)\<`D`\>

***

### setAngularVelocity()

```ts
setAngularVelocity(w): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:168](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L168)

#### Parameters

##### w

`D`\[`"ang"`\]

#### Returns

`void`

***

### setEnabled()

```ts
setEnabled(on): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:161](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L161)

#### Parameters

##### on

`boolean`

#### Returns

`void`

***

### setLinearVelocity()

```ts
setLinearVelocity(v): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:166](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L166)

#### Parameters

##### v

`D`\[`"vec"`\]

#### Returns

`void`

***

### setStepForce()

```ts
setStepForce(force, torque): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:172](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L172)

The force and torque for the coming step only (replacing the last ones).

#### Parameters

##### force

`D`\[`"vec"`\]

##### torque

`D`\[`"ang"`\]

#### Returns

`void`

***

### teleport()

```ts
teleport(pose): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:155](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L155)

Move it there at once (a dynamic or static body teleporting).

#### Parameters

##### pose

[`Pose`](API-Interface-Pose)\<`D`\>

#### Returns

`void`

***

### wakeUp()

```ts
wakeUp(): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:164](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L164)

#### Returns

`void`
