# Class: Physics2D

Defined in: [src/plugins/physics/runtime/Physics2D.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics2D.ts#L47)

2D physics queries and settings for the current World (ADR 0005, 0032). Each World has its own
physics world; queries never see another World's colliders.

## Constructors

### Constructor

```ts
new Physics2D(): Physics2D;
```

#### Returns

`Physics2D`

## Accessors

### gravity

#### Get Signature

```ts
get static gravity(): Vector2;
```

Defined in: [src/plugins/physics/runtime/Physics2D.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics2D.ts#L48)

##### Returns

[`Vector2`](API-Class-Vector2)

#### Set Signature

```ts
set static gravity(g): void;
```

Defined in: [src/plugins/physics/runtime/Physics2D.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics2D.ts#L52)

##### Parameters

###### g

[`Vec2Like`](API-Interface-Vec2Like)

##### Returns

`void`

## Methods

### boxCast()

```ts
static boxCast(
   origin, 
   size, 
   angle, 
   direction, 
   maxDistance?, 
   layers?
): ShapeCastHit2D | null;
```

Defined in: [src/plugins/physics/runtime/Physics2D.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics2D.ts#L69)

Sweep a box (full `size`, rotated by `angle` degrees) along `direction`.

#### Parameters

##### origin

[`Vec2Like`](API-Interface-Vec2Like)

##### size

[`Vec2Like`](API-Interface-Vec2Like)

##### angle

`number`

##### direction

[`Vec2Like`](API-Interface-Vec2Like)

##### maxDistance?

`number` = `Number.MAX_VALUE`

##### layers?

`string`[]

#### Returns

[`ShapeCastHit2D`](API-Interface-ShapeCastHit2D) \| `null`

***

### capsuleCast()

```ts
static capsuleCast(
   origin, 
   size, 
   angle, 
   direction, 
   maxDistance?, 
   layers?
): ShapeCastHit2D | null;
```

Defined in: [src/plugins/physics/runtime/Physics2D.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics2D.ts#L74)

Sweep a vertical capsule (full `size`, rotated by `angle` degrees) along `direction`.

#### Parameters

##### origin

[`Vec2Like`](API-Interface-Vec2Like)

##### size

[`Vec2Like`](API-Interface-Vec2Like)

##### angle

`number`

##### direction

[`Vec2Like`](API-Interface-Vec2Like)

##### maxDistance?

`number` = `Number.MAX_VALUE`

##### layers?

`string`[]

#### Returns

[`ShapeCastHit2D`](API-Interface-ShapeCastHit2D) \| `null`

***

### circleCast()

```ts
static circleCast(
   origin, 
   radius, 
   direction, 
   maxDistance?, 
   layers?
): ShapeCastHit2D | null;
```

Defined in: [src/plugins/physics/runtime/Physics2D.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics2D.ts#L64)

Sweep a circle along `direction`; returns the first collider hit.

#### Parameters

##### origin

[`Vec2Like`](API-Interface-Vec2Like)

##### radius

`number`

##### direction

[`Vec2Like`](API-Interface-Vec2Like)

##### maxDistance?

`number` = `Number.MAX_VALUE`

##### layers?

`string`[]

#### Returns

[`ShapeCastHit2D`](API-Interface-ShapeCastHit2D) \| `null`

***

### overlapBox()

```ts
static overlapBox(
   point, 
   size, 
   angle?, 
   layers?
): Collider2D[];
```

Defined in: [src/plugins/physics/runtime/Physics2D.ts:84](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics2D.ts#L84)

Every collider overlapping a box (full `size`, rotated by `angle` degrees).

#### Parameters

##### point

[`Vec2Like`](API-Interface-Vec2Like)

##### size

[`Vec2Like`](API-Interface-Vec2Like)

##### angle?

`number` = `0`

##### layers?

`string`[]

#### Returns

[`Collider2D`](API-Class-Collider2D)[]

***

### overlapCapsule()

```ts
static overlapCapsule(
   point, 
   size, 
   angle?, 
   layers?
): Collider2D[];
```

Defined in: [src/plugins/physics/runtime/Physics2D.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics2D.ts#L89)

Every collider overlapping a vertical capsule (full `size`, rotated by `angle` degrees).

#### Parameters

##### point

[`Vec2Like`](API-Interface-Vec2Like)

##### size

[`Vec2Like`](API-Interface-Vec2Like)

##### angle?

`number` = `0`

##### layers?

`string`[]

#### Returns

[`Collider2D`](API-Class-Collider2D)[]

***

### overlapCircle()

```ts
static overlapCircle(
   point, 
   radius, 
   layers?
): Collider2D[];
```

Defined in: [src/plugins/physics/runtime/Physics2D.ts:79](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics2D.ts#L79)

Every collider overlapping a circle.

#### Parameters

##### point

[`Vec2Like`](API-Interface-Vec2Like)

##### radius

`number`

##### layers?

`string`[]

#### Returns

[`Collider2D`](API-Class-Collider2D)[]

***

### overlapPoint()

```ts
static overlapPoint(point, layers?): Collider2D[];
```

Defined in: [src/plugins/physics/runtime/Physics2D.ts:94](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics2D.ts#L94)

Every collider containing the point.

#### Parameters

##### point

[`Vec2Like`](API-Interface-Vec2Like)

##### layers?

`string`[]

#### Returns

[`Collider2D`](API-Class-Collider2D)[]

***

### raycast()

```ts
static raycast(
   origin, 
   direction, 
   maxDistance?, 
   layers?
): RaycastHit2D | null;
```

Defined in: [src/plugins/physics/runtime/Physics2D.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Physics2D.ts#L57)

Cast a ray; optionally restrict hits to the named layers.

#### Parameters

##### origin

[`Vec2Like`](API-Interface-Vec2Like)

##### direction

[`Vec2Like`](API-Interface-Vec2Like)

##### maxDistance?

`number` = `Number.MAX_VALUE`

##### layers?

`string`[]

#### Returns

[`RaycastHit2D`](API-Interface-RaycastHit2D) \| `null`
