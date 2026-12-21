# Class: PlanarReflectionProbe

Defined in: [src/engine/render/components.ts:804](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L804)

A mirror for planar reflections (ADR 0785 §1, HDRP's Planar Reflection Probe): a rectangle in the node's XY plane,
its normal the node's +Z. Smooth, flat surfaces (floors, water, glass) near it reflect a mirrored render of the scene
instead of reflection probes. The quality tier caps how many probes render per camera (`planarReflections`) and at
what size (`planarResolution`); the largest on screen win.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new PlanarReflectionProbe(): PlanarReflectionProbe;
```

#### Returns

`PlanarReflectionProbe`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### clipOffset

```ts
clipOffset: number = 0.02;
```

Defined in: [src/engine/render/components.ts:822](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L822)

Metres the clip plane sits below the mirror, so contact seams don't show.

***

### cullingMask

```ts
cullingMask: number = EVERYTHING;
```

Defined in: [src/engine/render/components.ts:827](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L827)

The layers the mirrored view draws (HDRP's Culling Mask): leave out small props to save draws.

***

### far

```ts
far: number = 0;
```

Defined in: [src/engine/render/components.ts:824](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L824)

Far distance of the mirrored view in metres; 0 uses the viewing camera's.

***

### influenceDepth

```ts
influenceDepth: number = 0.5;
```

Defined in: [src/engine/render/components.ts:809](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L809)

How far off the plane, in metres, a surface may lie and still take the probe (HDRP's influence volume, as a slab).

***

### intensity

```ts
intensity: number = 1;
```

Defined in: [src/engine/render/components.ts:811](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L811)

Multiplier of the reflection (1 = default).

***

### maxRoughness

```ts
maxRoughness: number = 0.5;
```

Defined in: [src/engine/render/components.ts:831](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L831)

Receivers rougher than this ignore the probe and use reflection probes, 0 to 1.

***

### refresh

```ts
refresh: PlanarRefresh = "everyFrame";
```

Defined in: [src/engine/render/components.ts:817](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L817)

`everyFrame` renders the mirrored view each frame; `onEnable` once when the probe turns on; `onDemand` only when
`capture()` is called (HDRP's Realtime Mode).

***

### resolution

```ts
resolution: PlanarResolution = "tier";
```

Defined in: [src/engine/render/components.ts:820](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L820)

The mirrored view's size: `tier` takes the quality tier's share of the camera's internal size, or a fixed fraction of it.

***

### roughReflections

```ts
roughReflections: boolean = true;
```

Defined in: [src/engine/render/components.ts:829](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L829)

Builds the mip chain rough receivers read; off is a pure mirror, cheaper (HDRP's Rough Reflections).

***

### size

```ts
size: Vector2;
```

Defined in: [src/engine/render/components.ts:807](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L807)

The mirror's rectangle in the node's XY plane, in metres.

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

### capture()

```ts
capture(): void;
```

Defined in: [src/engine/render/components.ts:837](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L837)

Redraw the mirrored view on the next frame: how an `onDemand` probe refreshes.

#### Returns

`void`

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
