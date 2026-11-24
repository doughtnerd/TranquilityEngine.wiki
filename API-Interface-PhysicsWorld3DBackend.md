# Interface: PhysicsWorld3DBackend

Defined in: [src/plugins/physics/runtime/backend.ts:314](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L314)

One World's simulation in a backend.

## Extends

- [`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend)\<[`Dim3`](API-Interface-Dim3)\>

## Properties

### gravity

```ts
gravity: PhysicsVec3;
```

Defined in: [src/plugins/physics/runtime/backend.ts:273](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L273)

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`gravity`](API-Interface-PhysicsWorldBackend#gravity)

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
  body: BackendBody<Dim3> | null;
  collider: number;
}
  | null;
```

Defined in: [src/plugins/physics/runtime/backend.ts:295](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L295)

Sweep `collider` (ignoring sensors, itself and `exclude`); the hit collider's body, if any.

#### Parameters

##### collider

[`BackendCollider`](API-Interface-BackendCollider)\<[`Dim3`](API-Interface-Dim3)\>

##### direction

[`PhysicsVec3`](API-Interface-PhysicsVec3)

##### maxDistance

`number`

##### groups

`number`

##### exclude

[`BackendBody`](API-Interface-BackendBody)\<[`Dim3`](API-Interface-Dim3)\> \| `null`

#### Returns

  \| \{
  `body`: [`BackendBody`](API-Interface-BackendBody)\<[`Dim3`](API-Interface-Dim3)\> \| `null`;
  `collider`: `number`;
\}
  \| `null`

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`castCollider`](API-Interface-PhysicsWorldBackend#castcollider)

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
): RayHit<Dim3> | null;
```

Defined in: [src/plugins/physics/runtime/backend.ts:293](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L293)

#### Parameters

##### shape

[`QueryShape3D`](API-Type-QueryShape3D)

##### position

[`PhysicsVec3`](API-Interface-PhysicsVec3)

##### rotation

[`PhysicsQuat`](API-Interface-PhysicsQuat)

##### direction

[`PhysicsVec3`](API-Interface-PhysicsVec3)

##### maxDistance

`number`

##### groups?

`number`

#### Returns

[`RayHit`](API-Interface-RayHit)\<[`Dim3`](API-Interface-Dim3)\> \| `null`

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`castShape`](API-Interface-PhysicsWorldBackend#castshape)

***

### contactImpulses()

```ts
contactImpulses(collider): object[];
```

Defined in: [src/plugins/physics/runtime/backend.ts:289](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L289)

The impulses the last step's contacts gave `collider`'s body, each where it acted when known.

#### Parameters

##### collider

[`BackendCollider`](API-Interface-BackendCollider)\<[`Dim3`](API-Interface-Dim3)\>

#### Returns

`object`[]

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`contactImpulses`](API-Interface-PhysicsWorldBackend#contactimpulses)

***

### createBody()

```ts
createBody(
   type, 
   pose, 
   settings
): BackendBody<Dim3>;
```

Defined in: [src/plugins/physics/runtime/backend.ts:277](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L277)

#### Parameters

##### type

[`BodyType`](API-Type-BodyType)

##### pose

[`Pose`](API-Interface-Pose)\<[`Dim3`](API-Interface-Dim3)\>

##### settings

[`BodySettings`](API-Interface-BodySettings) \| `null`

#### Returns

[`BackendBody`](API-Interface-BackendBody)\<[`Dim3`](API-Interface-Dim3)\>

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`createBody`](API-Interface-PhysicsWorldBackend#createbody)

***

### createCharacter()

```ts
createCharacter(): BackendCharacter<Dim3>;
```

Defined in: [src/plugins/physics/runtime/backend.ts:283](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L283)

#### Returns

[`BackendCharacter`](API-Interface-BackendCharacter)\<[`Dim3`](API-Interface-Dim3)\>

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`createCharacter`](API-Interface-PhysicsWorldBackend#createcharacter)

***

### createCollider()

```ts
createCollider(desc): BackendCollider<Dim3>;
```

Defined in: [src/plugins/physics/runtime/backend.ts:279](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L279)

#### Parameters

##### desc

[`ColliderDesc`](API-Interface-ColliderDesc)\<[`Dim3`](API-Interface-Dim3)\>

#### Returns

[`BackendCollider`](API-Interface-BackendCollider)\<[`Dim3`](API-Interface-Dim3)\>

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`createCollider`](API-Interface-PhysicsWorldBackend#createcollider)

***

### createJoint()

```ts
createJoint(desc): BackendJoint;
```

Defined in: [src/plugins/physics/runtime/backend.ts:281](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L281)

#### Parameters

##### desc

[`JointDesc`](API-Interface-JointDesc)\<[`Dim3`](API-Interface-Dim3)\>

#### Returns

[`BackendJoint`](API-Interface-BackendJoint)

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`createJoint`](API-Interface-PhysicsWorldBackend#createjoint)

***

### drainCollisionEvents()

```ts
drainCollisionEvents(fn): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:287](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L287)

Contact pairs that started or stopped since the last drain (triggers included).

#### Parameters

##### fn

(`collider1`, `collider2`, `started`) => `void`

#### Returns

`void`

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`drainCollisionEvents`](API-Interface-PhysicsWorldBackend#draincollisionevents)

***

### free()

```ts
free(): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:275](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L275)

#### Returns

`void`

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`free`](API-Interface-PhysicsWorldBackend#free)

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

Defined in: [src/plugins/physics/runtime/backend.ts:296](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L296)

#### Parameters

##### shape

[`QueryShape3D`](API-Type-QueryShape3D)

##### position

[`PhysicsVec3`](API-Interface-PhysicsVec3)

##### rotation

[`PhysicsQuat`](API-Interface-PhysicsQuat)

##### groups?

`number`

#### Returns

`number`[]

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`overlap`](API-Interface-PhysicsWorldBackend#overlap)

***

### overlapPoint()

```ts
overlapPoint(point, groups?): number[];
```

Defined in: [src/plugins/physics/runtime/backend.ts:297](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L297)

#### Parameters

##### point

[`PhysicsVec3`](API-Interface-PhysicsVec3)

##### groups?

`number`

#### Returns

`number`[]

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`overlapPoint`](API-Interface-PhysicsWorldBackend#overlappoint)

***

### raycast()

```ts
raycast(
   origin, 
   direction, 
   maxDistance, 
   groups?
): RayHit<Dim3> | null;
```

Defined in: [src/plugins/physics/runtime/backend.ts:292](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L292)

`direction` is unit length; `groups` filters by layer (undefined: every collider).

#### Parameters

##### origin

[`PhysicsVec3`](API-Interface-PhysicsVec3)

##### direction

[`PhysicsVec3`](API-Interface-PhysicsVec3)

##### maxDistance

`number`

##### groups?

`number`

#### Returns

[`RayHit`](API-Interface-RayHit)\<[`Dim3`](API-Interface-Dim3)\> \| `null`

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`raycast`](API-Interface-PhysicsWorldBackend#raycast)

***

### raycastInto()

```ts
raycastInto(
   origin, 
   direction, 
   maxDistance, 
   groups, 
   excludeSensors, 
   accept, 
   out
): boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:321](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L321)

The first collider a ray hits that `accept` allows and that isn't a sensor (when `excludeSensors`), written
into `out`; false on a miss. `direction` is unit length. `accept` is applied inside the query (Rapier: the
predicate filter), so a rejected collider never hides one behind it. The backend allocates nothing itself:
`accept` is made once by the caller and `out` is reused.

#### Parameters

##### origin

[`PhysicsVec3`](API-Interface-PhysicsVec3)

##### direction

[`PhysicsVec3`](API-Interface-PhysicsVec3)

##### maxDistance

`number`

##### groups

`number` \| `undefined`

##### excludeSensors

`boolean`

##### accept

(`collider`) => `boolean`

##### out

`BackendRayInto`

#### Returns

`boolean`

***

### removeBody()

```ts
removeBody(body): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:278](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L278)

#### Parameters

##### body

[`BackendBody`](API-Interface-BackendBody)\<[`Dim3`](API-Interface-Dim3)\>

#### Returns

`void`

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`removeBody`](API-Interface-PhysicsWorldBackend#removebody)

***

### removeCharacter()

```ts
removeCharacter(character): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:284](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L284)

#### Parameters

##### character

[`BackendCharacter`](API-Interface-BackendCharacter)\<[`Dim3`](API-Interface-Dim3)\>

#### Returns

`void`

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`removeCharacter`](API-Interface-PhysicsWorldBackend#removecharacter)

***

### removeCollider()

```ts
removeCollider(collider): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:280](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L280)

#### Parameters

##### collider

[`BackendCollider`](API-Interface-BackendCollider)\<[`Dim3`](API-Interface-Dim3)\>

#### Returns

`void`

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`removeCollider`](API-Interface-PhysicsWorldBackend#removecollider)

***

### removeJoint()

```ts
removeJoint(joint): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:282](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L282)

#### Parameters

##### joint

[`BackendJoint`](API-Interface-BackendJoint)

#### Returns

`void`

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`removeJoint`](API-Interface-PhysicsWorldBackend#removejoint)

***

### step()

```ts
step(dt): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:274](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L274)

#### Parameters

##### dt

`number`

#### Returns

`void`

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`step`](API-Interface-PhysicsWorldBackend#step)
