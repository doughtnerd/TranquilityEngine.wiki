# Class: LightProbeVolume

Defined in: [src/engine/render/probeVolume/LightProbeVolume.ts:33](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/probeVolume/LightProbeVolume.ts#L33)

Base class for everything attached to a node: built-in engine components and user
GameBehaviors (ADR 0007, 0009). Instances are created by the engine
(`node.addBehavior(Type)` or scene loading), never with `new` by game code.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new LightProbeVolume(): LightProbeVolume;
```

#### Returns

`LightProbeVolume`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### bakedData

```ts
bakedData: string = "";
```

Defined in: [src/engine/render/probeVolume/LightProbeVolume.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/probeVolume/LightProbeVolume.ts#L57)

The bake the editor saved (`<scene>.probes/<node-id>.lpv`), used when `refresh` is `baked`.

***

### blendDistance

```ts
blendDistance: number = 1;
```

Defined in: [src/engine/render/probeVolume/LightProbeVolume.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/probeVolume/LightProbeVolume.ts#L54)

Metres inside the box's faces over which the probes fade to the environment (0: a hard edge).

***

### bounces

```ts
bounces: number = 2;
```

Defined in: [src/engine/render/probeVolume/LightProbeVolume.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/probeVolume/LightProbeVolume.ts#L42)

How many times light bounces in a bake: each repeats the bake with the last result lighting the scene.

***

### normalBias

```ts
normalBias: number = 0.3;
```

Defined in: [src/engine/render/probeVolume/LightProbeVolume.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/probeVolume/LightProbeVolume.ts#L51)

How far along the surface normal a lookup moves before sampling, as a share of `spacing` (against light leaking through walls).

***

### refresh

```ts
refresh: LightProbeRefresh = "onLoad";
```

Defined in: [src/engine/render/probeVolume/LightProbeVolume.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/probeVolume/LightProbeVolume.ts#L48)

`baked`: the probes come from `bakedData`, baked in the editor (Bake light probes), and bake on load without one.
`onLoad`: they bake on the GPU when the scene loads, spread over frames.

***

### size

```ts
size: Vector3;
```

Defined in: [src/engine/render/probeVolume/LightProbeVolume.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/probeVolume/LightProbeVolume.ts#L36)

The box the probes fill, in metres, centred on the node.

***

### spacing

```ts
spacing: number = 2;
```

Defined in: [src/engine/render/probeVolume/LightProbeVolume.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/probeVolume/LightProbeVolume.ts#L39)

Metres between neighbouring probes (at most 64 per axis and 32,768 in all; a bigger box spaces them wider).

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

### bake()

```ts
bake(onProgress?): Promise<Uint8Array<ArrayBufferLike>>;
```

Defined in: [src/engine/render/probeVolume/LightProbeVolume.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/probeVolume/LightProbeVolume.ts#L67)

Bake the probes again now, from the scene as it is drawn, and use the result. Resolves with the bake as `.lpv`
bytes (what the editor saves as `bakedData`); rejects when the volume goes or can't bake. Needs a renderer: a
World without one never bakes.

#### Parameters

##### onProgress?

(`p`) => `void`

#### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

***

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
