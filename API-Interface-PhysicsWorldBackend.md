# Interface: PhysicsWorldBackend\<D\>

Defined in: [src/plugins/physics/runtime/backend.ts:293](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L293)

One World's simulation in a backend.

## Extended by

- [`PhysicsWorld2DBackend`](API-Interface-PhysicsWorld2DBackend)
- [`PhysicsWorld3DBackend`](API-Interface-PhysicsWorld3DBackend)

## Type Parameters

### D

`D` *extends* [`DimensionTypes`](API-Interface-DimensionTypes)

## Properties

### gravity

```ts
gravity: D["vec"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:294](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L294)

## Methods

### castCollider()

```ts
castCollider(
   collider, 
   direction, 
   maxDistance, 
   groups, 
   exclude
): 
  | {
  body: BackendBody<D> | null;
  collider: number;
}
  | null;
```

Defined in: [src/plugins/physics/runtime/backend.ts:316](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L316)

Sweep `collider` (ignoring sensors, itself and `exclude`); the hit collider's body, if any.

#### Parameters

##### collider

[`BackendCollider`](API-Interface-BackendCollider)\<`D`\>

##### direction

`D`\[`"vec"`\]

##### maxDistance

`number`

##### groups

`number`

##### exclude

[`BackendBody`](API-Interface-BackendBody)\<`D`\> \| `null`

#### Returns

  \| \{
  `body`: [`BackendBody`](API-Interface-BackendBody)\<`D`\> \| `null`;
  `collider`: `number`;
\}
  \| `null`

***

### castShape()

```ts
castShape(
   shape, 
   position, 
   rotation, 
   direction, 
   maxDistance, 
   groups?
): RayHit<D> | null;
```

Defined in: [src/plugins/physics/runtime/backend.ts:314](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L314)

#### Parameters

##### shape

`D`\[`"queryShape"`\]

##### position

`D`\[`"vec"`\]

##### rotation

`D`\[`"rot"`\]

##### direction

`D`\[`"vec"`\]

##### maxDistance

`number`

##### groups?

`number`

#### Returns

[`RayHit`](API-Interface-RayHit)\<`D`\> \| `null`

***

### contactImpulses()

```ts
contactImpulses(collider): object[];
```

Defined in: [src/plugins/physics/runtime/backend.ts:310](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L310)

The impulses the last step's contacts gave `collider`'s body, each where it acted when known.

#### Parameters

##### collider

[`BackendCollider`](API-Interface-BackendCollider)\<`D`\>

#### Returns

`object`[]

***

### createBody()

```ts
createBody(
   type, 
   pose, 
   settings
): BackendBody<D>;
```

Defined in: [src/plugins/physics/runtime/backend.ts:298](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L298)

#### Parameters

##### type

[`BodyType`](API-Type-BodyType)

##### pose

[`Pose`](API-Interface-Pose)\<`D`\>

##### settings

[`BodySettings`](API-Interface-BodySettings) \| `null`

#### Returns

[`BackendBody`](API-Interface-BackendBody)\<`D`\>

***

### createCharacter()

```ts
createCharacter(): BackendCharacter<D>;
```

Defined in: [src/plugins/physics/runtime/backend.ts:304](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L304)

#### Returns

[`BackendCharacter`](API-Interface-BackendCharacter)\<`D`\>

***

### createCollider()

```ts
createCollider(desc): BackendCollider<D>;
```

Defined in: [src/plugins/physics/runtime/backend.ts:300](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L300)

#### Parameters

##### desc

[`ColliderDesc`](API-Interface-ColliderDesc)\<`D`\>

#### Returns

[`BackendCollider`](API-Interface-BackendCollider)\<`D`\>

***

### createJoint()

```ts
createJoint(desc): BackendJoint;
```

Defined in: [src/plugins/physics/runtime/backend.ts:302](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L302)

#### Parameters

##### desc

[`JointDesc`](API-Interface-JointDesc)\<`D`\>

#### Returns

[`BackendJoint`](API-Interface-BackendJoint)

***

### drainCollisionEvents()

```ts
drainCollisionEvents(fn): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:308](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L308)

Contact pairs that started or stopped since the last drain (triggers included).

#### Parameters

##### fn

(`collider1`, `collider2`, `started`) => `void`

#### Returns

`void`

***

### free()

```ts
free(): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:296](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L296)

#### Returns

`void`

***

### overlap()

```ts
overlap(
   shape, 
   position, 
   rotation, 
   groups?
): number[];
```

Defined in: [src/plugins/physics/runtime/backend.ts:317](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L317)

#### Parameters

##### shape

`D`\[`"queryShape"`\]

##### position

`D`\[`"vec"`\]

##### rotation

`D`\[`"rot"`\]

##### groups?

`number`

#### Returns

`number`[]

***

### overlapPoint()

```ts
overlapPoint(point, groups?): number[];
```

Defined in: [src/plugins/physics/runtime/backend.ts:318](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L318)

#### Parameters

##### point

`D`\[`"vec"`\]

##### groups?

`number`

#### Returns

`number`[]

***

### raycast()

```ts
raycast(
   origin, 
   direction, 
   maxDistance, 
   groups?
): RayHit<D> | null;
```

Defined in: [src/plugins/physics/runtime/backend.ts:313](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L313)

`direction` is unit length; `groups` filters by layer (undefined: every collider).

#### Parameters

##### origin

`D`\[`"vec"`\]

##### direction

`D`\[`"vec"`\]

##### maxDistance

`number`

##### groups?

`number`

#### Returns

[`RayHit`](API-Interface-RayHit)\<`D`\> \| `null`

***

### removeBody()

```ts
removeBody(body): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:299](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L299)

#### Parameters

##### body

[`BackendBody`](API-Interface-BackendBody)\<`D`\>

#### Returns

`void`

***

### removeCharacter()

```ts
removeCharacter(character): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:305](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L305)

#### Parameters

##### character

[`BackendCharacter`](API-Interface-BackendCharacter)\<`D`\>

#### Returns

`void`

***

### removeCollider()

```ts
removeCollider(collider): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:301](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L301)

#### Parameters

##### collider

[`BackendCollider`](API-Interface-BackendCollider)\<`D`\>

#### Returns

`void`

***

### removeJoint()

```ts
removeJoint(joint): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:303](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L303)

#### Parameters

##### joint

[`BackendJoint`](API-Interface-BackendJoint)

#### Returns

`void`

***

### step()

```ts
step(dt): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:295](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L295)

#### Parameters

##### dt

`number`

#### Returns

`void`
