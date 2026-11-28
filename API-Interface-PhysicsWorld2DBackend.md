# Interface: PhysicsWorld2DBackend

Defined in: [src/plugins/physics/runtime/backend.ts:339](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L339)

One World's simulation in a backend.

## Extends

- [`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend)\<[`Dim2`](API-Interface-Dim2)\>

## Properties

### gravity

```ts
gravity: PhysicsVec2;
```

Defined in: [src/plugins/physics/runtime/backend.ts:288](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L288)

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
  body: BackendBody<Dim2> | null;
  collider: number;
}
  | null;
```

Defined in: [src/plugins/physics/runtime/backend.ts:310](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L310)

Sweep `collider` (ignoring sensors, itself and `exclude`); the hit collider's body, if any.

#### Parameters

##### collider

[`BackendCollider`](API-Interface-BackendCollider)\<[`Dim2`](API-Interface-Dim2)\>

##### direction

[`PhysicsVec2`](API-Interface-PhysicsVec2)

##### maxDistance

`number`

##### groups

`number`

##### exclude

[`BackendBody`](API-Interface-BackendBody)\<[`Dim2`](API-Interface-Dim2)\> \| `null`

#### Returns

  \| \{
  `body`: [`BackendBody`](API-Interface-BackendBody)\<[`Dim2`](API-Interface-Dim2)\> \| `null`;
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
): RayHit<Dim2> | null;
```

Defined in: [src/plugins/physics/runtime/backend.ts:308](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L308)

#### Parameters

##### shape

[`QueryShape2D`](API-Type-QueryShape2D)

##### position

[`PhysicsVec2`](API-Interface-PhysicsVec2)

##### rotation

`number`

##### direction

[`PhysicsVec2`](API-Interface-PhysicsVec2)

##### maxDistance

`number`

##### groups?

`number`

#### Returns

[`RayHit`](API-Interface-RayHit)\<[`Dim2`](API-Interface-Dim2)\> \| `null`

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`castShape`](API-Interface-PhysicsWorldBackend#castshape)

***

### contactImpulses()

```ts
contactImpulses(collider): object[];
```

Defined in: [src/plugins/physics/runtime/backend.ts:304](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L304)

The impulses the last step's contacts gave `collider`'s body, each where it acted when known.

#### Parameters

##### collider

[`BackendCollider`](API-Interface-BackendCollider)\<[`Dim2`](API-Interface-Dim2)\>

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
): BackendBody<Dim2>;
```

Defined in: [src/plugins/physics/runtime/backend.ts:292](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L292)

#### Parameters

##### type

[`BodyType`](API-Type-BodyType)

##### pose

[`Pose`](API-Interface-Pose)\<[`Dim2`](API-Interface-Dim2)\>

##### settings

[`BodySettings`](API-Interface-BodySettings) \| `null`

#### Returns

[`BackendBody`](API-Interface-BackendBody)\<[`Dim2`](API-Interface-Dim2)\>

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`createBody`](API-Interface-PhysicsWorldBackend#createbody)

***

### createCharacter()

```ts
createCharacter(): BackendCharacter<Dim2>;
```

Defined in: [src/plugins/physics/runtime/backend.ts:298](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L298)

#### Returns

[`BackendCharacter`](API-Interface-BackendCharacter)\<[`Dim2`](API-Interface-Dim2)\>

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`createCharacter`](API-Interface-PhysicsWorldBackend#createcharacter)

***

### createCollider()

```ts
createCollider(desc): BackendCollider<Dim2>;
```

Defined in: [src/plugins/physics/runtime/backend.ts:294](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L294)

#### Parameters

##### desc

[`ColliderDesc`](API-Interface-ColliderDesc)\<[`Dim2`](API-Interface-Dim2)\>

#### Returns

[`BackendCollider`](API-Interface-BackendCollider)\<[`Dim2`](API-Interface-Dim2)\>

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`createCollider`](API-Interface-PhysicsWorldBackend#createcollider)

***

### createJoint()

```ts
createJoint(desc): BackendJoint;
```

Defined in: [src/plugins/physics/runtime/backend.ts:296](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L296)

#### Parameters

##### desc

[`JointDesc`](API-Interface-JointDesc)\<[`Dim2`](API-Interface-Dim2)\>

#### Returns

[`BackendJoint`](API-Interface-BackendJoint)

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`createJoint`](API-Interface-PhysicsWorldBackend#createjoint)

***

### drainCollisionEvents()

```ts
drainCollisionEvents(fn): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:302](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L302)

Contact pairs that started or stopped since the last drain (triggers included).

#### Parameters

##### fn

(`collider1`, `collider2`, `started`) => `void`

#### Returns

`void`

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`drainCollisionEvents`](API-Interface-PhysicsWorldBackend#draincollisionevents)

***

### dropThrough()

```ts
dropThrough(body): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:358](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L358)

Capability `oneWayPlatforms` (ADR 0439): let `body` (a rigid body, or a character controller's own body) pass down
through every one-way collider it stands on or overlaps now. Each such pair stays dropping until the body's top is
below the collider's top, the two no longer touch, or 0.5 s have passed; one-way colliders it reaches later, and
solid ones, still hold it. A backend without the capability does nothing.

#### Parameters

##### body

[`BackendBody`](API-Interface-BackendBody)\<[`Dim2`](API-Interface-Dim2)\>

#### Returns

`void`

***

### free()

```ts
free(): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:290](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L290)

#### Returns

`void`

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`free`](API-Interface-PhysicsWorldBackend#free)

***

### linkVoxels()?

```ts
linkVoxels?(
   a, 
   b, 
   shift
): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:351](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L351)

Capability `voxelColliders` (ADR 0444): make two voxel colliders whose cells meet or overlap treat the faces between
their cells as inside. Called once per pair, when the later of the two is made; `setVoxels` keeps it so. `shift` is
where `b`'s cell (0, 0) is from `a`'s, in cells.

#### Parameters

##### a

[`BackendCollider`](API-Interface-BackendCollider)\<[`Dim2`](API-Interface-Dim2)\>

##### b

[`BackendCollider`](API-Interface-BackendCollider)\<[`Dim2`](API-Interface-Dim2)\>

##### shift

[`PhysicsVec2`](API-Interface-PhysicsVec2)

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

Defined in: [src/plugins/physics/runtime/backend.ts:311](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L311)

#### Parameters

##### shape

[`QueryShape2D`](API-Type-QueryShape2D)

##### position

[`PhysicsVec2`](API-Interface-PhysicsVec2)

##### rotation

`number`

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

Defined in: [src/plugins/physics/runtime/backend.ts:312](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L312)

#### Parameters

##### point

[`PhysicsVec2`](API-Interface-PhysicsVec2)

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
): RayHit<Dim2> | null;
```

Defined in: [src/plugins/physics/runtime/backend.ts:307](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L307)

`direction` is unit length; `groups` filters by layer (undefined: every collider).

#### Parameters

##### origin

[`PhysicsVec2`](API-Interface-PhysicsVec2)

##### direction

[`PhysicsVec2`](API-Interface-PhysicsVec2)

##### maxDistance

`number`

##### groups?

`number`

#### Returns

[`RayHit`](API-Interface-RayHit)\<[`Dim2`](API-Interface-Dim2)\> \| `null`

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`raycast`](API-Interface-PhysicsWorldBackend#raycast)

***

### removeBody()

```ts
removeBody(body): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:293](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L293)

#### Parameters

##### body

[`BackendBody`](API-Interface-BackendBody)\<[`Dim2`](API-Interface-Dim2)\>

#### Returns

`void`

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`removeBody`](API-Interface-PhysicsWorldBackend#removebody)

***

### removeCharacter()

```ts
removeCharacter(character): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:299](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L299)

#### Parameters

##### character

[`BackendCharacter`](API-Interface-BackendCharacter)\<[`Dim2`](API-Interface-Dim2)\>

#### Returns

`void`

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`removeCharacter`](API-Interface-PhysicsWorldBackend#removecharacter)

***

### removeCollider()

```ts
removeCollider(collider): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:295](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L295)

#### Parameters

##### collider

[`BackendCollider`](API-Interface-BackendCollider)\<[`Dim2`](API-Interface-Dim2)\>

#### Returns

`void`

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`removeCollider`](API-Interface-PhysicsWorldBackend#removecollider)

***

### removeJoint()

```ts
removeJoint(joint): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:297](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L297)

#### Parameters

##### joint

[`BackendJoint`](API-Interface-BackendJoint)

#### Returns

`void`

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`removeJoint`](API-Interface-PhysicsWorldBackend#removejoint)

***

### setVoxels()?

```ts
setVoxels?(
   collider, 
   changes, 
   neighbours
): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:345](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L345)

Capability `voxelColliders` (ADR 0444): fill or empty cells of a `voxels` collider in place, then pass each change
on to `neighbours` (voxel colliders whose cells meet or overlap its own), so bodies sliding from one onto another
don't catch on the faces between them.

#### Parameters

##### collider

[`BackendCollider`](API-Interface-BackendCollider)\<[`Dim2`](API-Interface-Dim2)\>

##### changes

readonly [`VoxelChange2D`](API-Interface-VoxelChange2D)[]

##### neighbours

readonly [`VoxelLink2D`](API-Interface-VoxelLink2D)[]

#### Returns

`void`

***

### step()

```ts
step(dt): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:289](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L289)

#### Parameters

##### dt

`number`

#### Returns

`void`

#### Inherited from

[`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend).[`step`](API-Interface-PhysicsWorldBackend#step)
