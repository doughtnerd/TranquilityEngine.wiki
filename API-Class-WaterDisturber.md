# Class: WaterDisturber

Defined in: [src/engine/render/water/WaterDisturber.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterDisturber.ts#L23)

How this node disturbs the water: its ripples, foam and entry splash. Put it on the node with the RigidBody (or the
collider, or the Buoyancy).

- On a node whose collider or Buoyancy disturbs the water already, it tunes that: `strength` and `foam` scale it,
  `radius`, when above 0, replaces the size worked out from the collider (a round footprint `radius` across), and
  `depth`, when above 0, caps how far below the water the footprint reaches (ADR 0758: never deeper than the body
  or sample point really is, so a bobbing hull presses the water smoothly in and out).
- On a node without a collider, it makes the node disturb the water: a round body `radius` m around its origin
  (0.5 m when `radius` is 0) and `depth` m above and below it (the radius when 0), pressing into the water while
  it crosses the water line.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new WaterDisturber(): WaterDisturber;
```

#### Returns

`WaterDisturber`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### depth

```ts
depth: number = 0;
```

Defined in: [src/engine/render/water/WaterDisturber.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterDisturber.ts#L29)

The most it reaches below the water (m): a cap on the depth from the collider or sample point. 0: no cap (on a node without a collider: its depth, the radius when 0).

***

### foam

```ts
foam: number = 0.5;
```

Defined in: [src/engine/render/water/WaterDisturber.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterDisturber.ts#L31)

0–1: how much foam it lays where it moves the water.

***

### impactSpray

```ts
impactSpray: number = 0;
```

Defined in: [src/engine/render/water/WaterDisturber.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterDisturber.ts#L35)

0–1: spray thrown up its sides when waves hit it, as on a hull in a storm. 0: none.

***

### radius

```ts
radius: number = 0;
```

Defined in: [src/engine/render/water/WaterDisturber.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterDisturber.ts#L27)

Its footprint's radius on the water (m). 0: from the collider (0.5 m on a node without one).

***

### splash

```ts
splash: number = 1;
```

Defined in: [src/engine/render/water/WaterDisturber.ts:33](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterDisturber.ts#L33)

0–1: scales its entry splash (a fast drop into the water). 0: no splash.

***

### strength

```ts
strength: number = 1;
```

Defined in: [src/engine/render/water/WaterDisturber.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterDisturber.ts#L25)

0–1: how hard it moves the water. 0 opts the node out: it neither ripples nor splashes.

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
