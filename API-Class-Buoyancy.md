# Class: Buoyancy

Defined in: [src/plugins/physics/runtime/Buoyancy.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Buoyancy.ts#L35)

Floats its node on the World's first enabled WaterSurface.

- `physics`: each submerged point pushes the node's RigidBody up with a force of
  depth × `strength` × mass × g / point count (at `strength` 1 the body floats with its points
  1 unit deep on average; 2 floats it at half that), at the point, so waves pitch and roll it;
  while submerged, `drag` and `angularDrag` slow it in proportion to `submerged`.
- `kinematic`: sets the node's height to the mean water height at its points, and its pitch and
  roll to the plane fitted through them, eased by `follow` (for scripted ships and props).

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new Buoyancy(): Buoyancy;
```

#### Returns

`Buoyancy`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### angularDrag

```ts
angularDrag: number = 1;
```

Defined in: [src/plugins/physics/runtime/Buoyancy.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Buoyancy.ts#L46)

Physics: angular drag per second while submerged.

***

### disturbWater

```ts
disturbWater: boolean = true;
```

Defined in: [src/plugins/physics/runtime/Buoyancy.ts:55](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Buoyancy.ts#L55)

Whether its sample points disturb the water where it's drawn (ADR 0663): each one under water presses a disc
(half the spacing between points across, as deep as the point is) into the wake field, and a fast drop splashes.
A `WaterDisturber` on the node tunes it: its radius replaces the disc's, its depth caps the point's (ADR 0758), so
a point bobbing through the surface presses the water smoothly in and out. Visual only: it never changes the forces.

***

### drag

```ts
drag: number = 1;
```

Defined in: [src/plugins/physics/runtime/Buoyancy.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Buoyancy.ts#L44)

Physics: linear drag per second while submerged.

***

### follow

```ts
follow: number = 8;
```

Defined in: [src/plugins/physics/runtime/Buoyancy.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Buoyancy.ts#L48)

Kinematic: how quickly the node follows the waves, per second (0 snaps to them).

***

### mode

```ts
mode: BuoyancyMode = "physics";
```

Defined in: [src/plugins/physics/runtime/Buoyancy.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Buoyancy.ts#L36)

***

### points

```ts
points: Vector3[] = [];
```

Defined in: [src/plugins/physics/runtime/Buoyancy.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Buoyancy.ts#L38)

Local sample points. Empty: the four corners of `size`.

***

### size

```ts
size: Vector2;
```

Defined in: [src/plugins/physics/runtime/Buoyancy.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Buoyancy.ts#L40)

Width (x) and length (z) whose corners are the sample points when `points` is empty.

***

### strength

```ts
strength: number = 1;
```

Defined in: [src/plugins/physics/runtime/Buoyancy.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Buoyancy.ts#L42)

Physics: lift per unit of depth, relative to the body's weight.

## Accessors

### enabled

#### Get Signature

```ts
get enabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L63)

##### Returns

`boolean`

#### Set Signature

```ts
set enabled(value): void;
```

Defined in: [src/engine/core/Component.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L67)

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

[`Component`](API-Class-Component).[`enabled`](API-Class-Component#enabled)

***

### gameObject

#### Get Signature

```ts
get gameObject(): GameObject;
```

Defined in: [src/engine/core/Component.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L43)

Unity-style alias for `node`.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`gameObject`](API-Class-Component#gameobject)

***

### isActiveAndEnabled

#### Get Signature

```ts
get isActiveAndEnabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L74)

True when enabled, the node is active in the hierarchy, and the node is in a loaded world.

##### Returns

`boolean`

#### Inherited from

[`Component`](API-Class-Component).[`isActiveAndEnabled`](API-Class-Component#isactiveandenabled)

***

### node

#### Get Signature

```ts
get node(): GameObject;
```

Defined in: [src/engine/core/Component.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L38)

The node this component is on.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`node`](API-Class-Component#node)

***

### owner

#### Get Signature

```ts
get owner(): GameObject;
```

Defined in: [src/engine/core/Component.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L51)

The node this component acts for: the node itself when attached directly, or the parent
node when this component lives on a component node (ADR 0009).

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`owner`](API-Class-Component#owner)

***

### submerged

#### Get Signature

```ts
get submerged(): number;
```

Defined in: [src/plugins/physics/runtime/Buoyancy.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Buoyancy.ts#L64)

The fraction of sample points under water at the last fixed step, 0–1. Read-only.

##### Returns

`number`

***

### time

#### Get Signature

```ts
get time(): Readonly<TimeState>;
```

Defined in: [src/engine/core/Component.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L99)

This component's World's clock (ADR 0032): the same values as `Time`, but safe to read
outside the World's frame too (after an `await`, say).

##### Returns

`Readonly`\<[`TimeState`](API-Interface-TimeState)\>

#### Inherited from

[`Component`](API-Class-Component).[`time`](API-Class-Component#time)

***

### transform

#### Get Signature

```ts
get transform(): Transform;
```

Defined in: [src/engine/core/Component.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L57)

The Transform of the node this component is on, if it has one.

##### Returns

[`Transform`](API-Class-Transform)

#### Inherited from

[`Component`](API-Class-Component).[`transform`](API-Class-Component#transform)

***

### world

#### Get Signature

```ts
get world(): WorldHandle;
```

Defined in: [src/engine/core/Component.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L88)

A handle on this component's World (ADR 0132): the same one `Engine.findWorld` returns. Load
a scene into it, pause, connect or destroy it: `this.world.loadScene("scenes/level2.scene.json")`.
Throws for a World no Engine owns.

##### Returns

[`WorldHandle`](API-Interface-WorldHandle)

#### Inherited from

[`Component`](API-Class-Component).[`world`](API-Class-Component#world)

## Methods

### instantiate()

```ts
instantiate(prefabPath, options?): GameObject;
```

Defined in: [src/engine/core/Component.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L109)

Instantiate a prefab in this component's World (ADR 0034), like `GameObject.instantiate`.
Use it in code that may run after an `await`: by then the frame is over and the current World
is the Engine's default one, which may not be this component's. A `parent` from another
World throws.

#### Parameters

##### prefabPath

`string`

##### options?

[`InstantiateOptions`](API-Interface-InstantiateOptions) = `{}`

#### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`instantiate`](API-Class-Component#instantiate)

***

### samplePoints()

```ts
samplePoints(): Vector3[];
```

Defined in: [src/plugins/physics/runtime/Buoyancy.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Buoyancy.ts#L69)

The local sample points in use: `points`, or the corners of `size`.

#### Returns

[`Vector3`](API-Class-Vector3)[]
