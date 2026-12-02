# Class: WaterWake

Defined in: [src/engine/render/water/WaterWake.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L22)

Makes water surfaces draw a wake behind this node while it moves. Its speed is measured from how
the node moves (no script needs to feed it); `strength` scales the wake (0 hides it at once, as
disabling the component does). The node's +Z is its bow.

ADR 0665: with a `footprint` image the hull presses that shape into the water instead of an ellipse (where the field
runs on the GPU): a top-down grayscale image in the node's frame, its top row the bow, white pressed `draft` m deep,
its edge softened by `feather`. The inspector's "Bake footprint" projects the node's meshes into one.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new WaterWake(): WaterWake;
```

#### Returns

`WaterWake`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### bow

```ts
bow: number = 2;
```

Defined in: [src/engine/render/water/WaterWake.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L32)

Where the stem meets the water, ahead of the node along its +Z (m).

***

### draft

```ts
draft: number = 0.6;
```

Defined in: [src/engine/render/water/WaterWake.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L45)

How deep (m) the footprint's white presses the water (scaled by the wake's strength, as the ellipse is).

***

### feather

```ts
feather: number = 0.3;
```

Defined in: [src/engine/render/water/WaterWake.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L47)

How far (m) the footprint's edge is softened, so a sharp-sided hull doesn't throw hard ripples.

***

### foam

```ts
foam: number = 0.6;
```

Defined in: [src/engine/render/water/WaterWake.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L36)

0–1: how white the wake is.

***

### footprint

```ts
footprint: string = "";
```

Defined in: [src/engine/render/water/WaterWake.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L43)

The hull's footprint (ADR 0665): a grayscale image, top-down, its top row the bow and its left column the node's
-X side; white is pressed `draft` m deep, black not at all. Empty: an ellipse from `bow`, `stern` and `width`.

***

### footprintOffset

```ts
footprintOffset: Vector2;
```

Defined in: [src/engine/render/water/WaterWake.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L51)

Where the footprint's centre lies from the node (m): across (x) and along its +Z (y).

***

### footprintSize

```ts
footprintSize: Vector2;
```

Defined in: [src/engine/render/water/WaterWake.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L49)

The footprint's size on the water (m): across (x) and along the node's +Z (y).

***

### fullSpeed

```ts
fullSpeed: number = 6;
```

Defined in: [src/engine/render/water/WaterWake.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L26)

The speed (m/s) at which the wake is at full size; slower, it is smaller, and none at rest.

***

### life

```ts
life: number = 2.6;
```

Defined in: [src/engine/render/water/WaterWake.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L30)

Seconds the trail (beyond the field) lasts behind the boat.

***

### ripples

```ts
ripples: number = 0.6;
```

Defined in: [src/engine/render/water/WaterWake.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L38)

0–1: how strongly the trail's Kelvin waves (beyond the field) bend the surface.

***

### stern

```ts
stern: number = -2;
```

Defined in: [src/engine/render/water/WaterWake.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L34)

Where the stern is, along its +Z (m; behind the node is negative).

***

### strength

```ts
strength: number = 1;
```

Defined in: [src/engine/render/water/WaterWake.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L24)

0–1: scales the whole wake. Set 0 (or disable the component) to hide it at once.

***

### width

```ts
width: number = 3;
```

Defined in: [src/engine/render/water/WaterWake.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L28)

The foam trail's width at the stern (m); it widens behind. The hull's beam in the field is a little over half of it.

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
