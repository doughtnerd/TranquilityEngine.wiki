# Class: Environment

Defined in: [src/engine/render/components.ts:548](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L548)

The scene environment (ADR 0053): image-based lighting and the skybox. One per World; the first
active one wins. Without one, lit materials reflect the built-in studio room.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new Environment(): Environment;
```

#### Returns

`Environment`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### indirectLighting

```ts
indirectLighting: IndirectLighting = "auto";
```

Defined in: [src/engine/render/components.ts:571](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L571)

Where the scene's bounced light comes from (ADR 0784 §8). `auto`: on quality tiers with dynamic global illumination
(WebGPU), it is traced each frame and the scene's lightmaps and baked light probes aren't read; elsewhere the bake
lights it. `baked`: the bake lights it on every tier, for a scene whose bake was tuned.

***

### intensity

```ts
intensity: number = 1;
```

Defined in: [src/engine/render/components.ts:552](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L552)

Strength of the environment lighting (1 = unchanged).

***

### map

```ts
map: string = "";
```

Defined in: [src/engine/render/components.ts:550](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L550)

An .hdr, .exr, .png or .jpg equirectangular image, an .env/.dds cube or a .cubemap.json (ADR 0113), or a .sky.json procedural sky (ADR 0112). Empty: the built-in studio room.

***

### rotation

```ts
rotation: number = 0;
```

Defined in: [src/engine/render/components.ts:560](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L560)

Rotation of the environment around the Y axis, in degrees.

***

### skybox

```ts
skybox: boolean = true;
```

Defined in: [src/engine/render/components.ts:554](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L554)

Draw the map as the background. Off keeps the camera's background colour.

***

### skyboxBlur

```ts
skyboxBlur: number = 0;
```

Defined in: [src/engine/render/components.ts:558](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L558)

Blur of the skybox, 0 to 1.

***

### skyboxIntensity

```ts
skyboxIntensity: number = 1;
```

Defined in: [src/engine/render/components.ts:556](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L556)

Brightness of the skybox (1 = unchanged).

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
