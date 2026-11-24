# Class: Physics

Defined in: [src/plugins/physics/runtime/Physics.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics.ts#L57)

3D physics queries and settings for the current World (ADR 0005, 0032, 0045), the counterpart of
Physics2D. Each World has its own physics world; queries never see another World's colliders.

## Constructors

### Constructor

```ts
new Physics(): Physics;
```

#### Returns

`Physics`

## Accessors

### gravity

#### Get Signature

```ts
get static gravity(): Vector3;
```

Defined in: [src/plugins/physics/runtime/Physics.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics.ts#L58)

##### Returns

[`Vector3`](API-Class-Vector3)

#### Set Signature

```ts
set static gravity(g): void;
```

Defined in: [src/plugins/physics/runtime/Physics.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics.ts#L62)

##### Parameters

###### g

[`Vec3Like`](API-Interface-Vec3Like)

##### Returns

`void`

## Methods

### boxCast()

```ts
static boxCast(
   center, 
   halfExtents, 
   direction, 
   orientation?, 
   maxDistance?, 
   layers?
): ShapeCastHit | null;
```

Defined in: [src/plugins/physics/runtime/Physics.ts:94](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics.ts#L94)

Sweep a box (centre, half extents, optional orientation) along `direction`.

#### Parameters

##### center

[`Vec3Like`](API-Interface-Vec3Like)

##### halfExtents

[`Vec3Like`](API-Interface-Vec3Like)

##### direction

[`Vec3Like`](API-Interface-Vec3Like)

##### orientation?

[`Quaternion`](API-Class-Quaternion) = `Quaternion.identity`

##### maxDistance?

`number` = `Number.MAX_VALUE`

##### layers?

`string`[]

#### Returns

[`ShapeCastHit`](API-Interface-ShapeCastHit) \| `null`

***

### capsuleCast()

```ts
static capsuleCast(
   point1, 
   point2, 
   radius, 
   direction, 
   maxDistance?, 
   layers?
): ShapeCastHit | null;
```

Defined in: [src/plugins/physics/runtime/Physics.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics.ts#L99)

Sweep a capsule, given its two cap centres, along `direction`.

#### Parameters

##### point1

[`Vec3Like`](API-Interface-Vec3Like)

##### point2

[`Vec3Like`](API-Interface-Vec3Like)

##### radius

`number`

##### direction

[`Vec3Like`](API-Interface-Vec3Like)

##### maxDistance?

`number` = `Number.MAX_VALUE`

##### layers?

`string`[]

#### Returns

[`ShapeCastHit`](API-Interface-ShapeCastHit) \| `null`

***

### checkSphere()

```ts
static checkSphere(
   center, 
   radius, 
   layers?
): boolean;
```

Defined in: [src/plugins/physics/runtime/Physics.ts:121](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics.ts#L121)

True if any collider overlaps the sphere.

#### Parameters

##### center

[`Vec3Like`](API-Interface-Vec3Like)

##### radius

`number`

##### layers?

`string`[]

#### Returns

`boolean`

***

### overlapBox()

```ts
static overlapBox(
   center, 
   halfExtents, 
   orientation?, 
   layers?
): Collider[];
```

Defined in: [src/plugins/physics/runtime/Physics.ts:110](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics.ts#L110)

Every collider overlapping a box (centre, half extents, optional orientation).

#### Parameters

##### center

[`Vec3Like`](API-Interface-Vec3Like)

##### halfExtents

[`Vec3Like`](API-Interface-Vec3Like)

##### orientation?

[`Quaternion`](API-Class-Quaternion) = `Quaternion.identity`

##### layers?

`string`[]

#### Returns

[`Collider`](API-Class-Collider)[]

***

### overlapCapsule()

```ts
static overlapCapsule(
   point1, 
   point2, 
   radius, 
   layers?
): Collider[];
```

Defined in: [src/plugins/physics/runtime/Physics.ts:115](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics.ts#L115)

Every collider overlapping a capsule, given its two cap centres.

#### Parameters

##### point1

[`Vec3Like`](API-Interface-Vec3Like)

##### point2

[`Vec3Like`](API-Interface-Vec3Like)

##### radius

`number`

##### layers?

`string`[]

#### Returns

[`Collider`](API-Class-Collider)[]

***

### overlapSphere()

```ts
static overlapSphere(
   center, 
   radius, 
   layers?
): Collider[];
```

Defined in: [src/plugins/physics/runtime/Physics.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics.ts#L105)

Every collider overlapping a sphere.

#### Parameters

##### center

[`Vec3Like`](API-Interface-Vec3Like)

##### radius

`number`

##### layers?

`string`[]

#### Returns

[`Collider`](API-Class-Collider)[]

***

### raycast()

#### Call Signature

```ts
static raycast(
   origin, 
   direction, 
   maxDistance?, 
   layers?
): RaycastHit | null;
```

Defined in: [src/plugins/physics/runtime/Physics.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics.ts#L67)

Cast a ray; optionally restrict hits to the named layers.

##### Parameters

###### origin

[`Vec3Like`](API-Interface-Vec3Like)

###### direction

[`Vec3Like`](API-Interface-Vec3Like)

###### maxDistance?

`number`

###### layers?

`string`[]

##### Returns

[`RaycastHit`](API-Interface-RaycastHit) \| `null`

#### Call Signature

```ts
static raycast(
   ray, 
   maxDistance?, 
   layers?
): RaycastHit | null;
```

Defined in: [src/plugins/physics/runtime/Physics.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics.ts#L69)

Cast a `Ray`, such as `camera.screenPointToRay(Input.mousePosition)` (ADR 0073).

##### Parameters

###### ray

[`Ray`](API-Class-Ray)

###### maxDistance?

`number`

###### layers?

`string`[]

##### Returns

[`RaycastHit`](API-Interface-RaycastHit) \| `null`

***

### sphereCast()

```ts
static sphereCast(
   origin, 
   radius, 
   direction, 
   maxDistance?, 
   layers?
): ShapeCastHit | null;
```

Defined in: [src/plugins/physics/runtime/Physics.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics.ts#L89)

Sweep a sphere along `direction`; returns the first collider hit.

#### Parameters

##### origin

[`Vec3Like`](API-Interface-Vec3Like)

##### radius

`number`

##### direction

[`Vec3Like`](API-Interface-Vec3Like)

##### maxDistance?

`number` = `Number.MAX_VALUE`

##### layers?

`string`[]

#### Returns

[`ShapeCastHit`](API-Interface-ShapeCastHit) \| `null`
