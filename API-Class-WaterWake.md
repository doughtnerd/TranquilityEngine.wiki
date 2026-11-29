# Class: WaterWake

Defined in: [src/engine/render/water/WaterWake.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L16)

Makes water surfaces draw a wake behind this node while it moves. Its speed is measured from how
the node moves (no script needs to feed it); `strength` scales the wake (0 hides it at once, as
disabling the component does). The node's +Z is its bow.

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

Defined in: [src/engine/render/water/WaterWake.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L26)

Where the stem meets the water, ahead of the node along its +Z (m).

***

### foam

```ts
foam: number = 0.6;
```

Defined in: [src/engine/render/water/WaterWake.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L30)

0–1: how white the wake is.

***

### fullSpeed

```ts
fullSpeed: number = 6;
```

Defined in: [src/engine/render/water/WaterWake.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L20)

The speed (m/s) at which the wake is at full size; slower, it is smaller, and none at rest.

***

### life

```ts
life: number = 2.6;
```

Defined in: [src/engine/render/water/WaterWake.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L24)

Seconds churned water lasts behind the boat.

***

### ripples

```ts
ripples: number = 0.6;
```

Defined in: [src/engine/render/water/WaterWake.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L32)

0–1: how strongly the wake's waves bend the surface.

***

### stern

```ts
stern: number = -2;
```

Defined in: [src/engine/render/water/WaterWake.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L28)

Where the stern is, along its +Z (m; behind the node is negative).

***

### strength

```ts
strength: number = 1;
```

Defined in: [src/engine/render/water/WaterWake.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L18)

0–1: scales the whole wake. Set 0 (or disable the component) to hide it at once.

***

### width

```ts
width: number = 3;
```

Defined in: [src/engine/render/water/WaterWake.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterWake.ts#L22)

The foam trail's width at the stern (m); it widens behind. The hull's beam in "field" mode is a little over half of it.

## Accessors

### enabled

#### Get Signature

```ts
get enabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L62)

##### Returns

`boolean`

#### Set Signature

```ts
set enabled(value): void;
```

Defined in: [src/engine/core/Component.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L66)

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

Defined in: [src/engine/core/Component.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L42)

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

Defined in: [src/engine/core/Component.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L73)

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

Defined in: [src/engine/core/Component.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L37)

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

Defined in: [src/engine/core/Component.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L50)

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

Defined in: [src/engine/core/Component.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L98)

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

Defined in: [src/engine/core/Component.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L56)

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

Defined in: [src/engine/core/Component.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L87)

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

Defined in: [src/engine/core/Component.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L108)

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
