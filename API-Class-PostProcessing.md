# Class: PostProcessing

Defined in: [src/engine/render/components.ts:202](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L202)

Post-processing for the camera on the same node (ADR 0051). Effects run when this component
asks for them and the graphics quality tier allows them. The main (lowest-depth) camera gets
them in this version; other cameras draw without effects.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new PostProcessing(): PostProcessing;
```

#### Returns

`PostProcessing`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### ambientOcclusion

```ts
ambientOcclusion: boolean = false;
```

Defined in: [src/engine/render/components.ts:218](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L218)

Ambient occlusion: darkens creases and contact points.

***

### aoIntensity

```ts
aoIntensity: number = 2;
```

Defined in: [src/engine/render/components.ts:220](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L220)

Strength of the ambient occlusion (2 = default).

***

### aoRadius

```ts
aoRadius: number = 1;
```

Defined in: [src/engine/render/components.ts:222](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L222)

Radius of the occlusion search, in metres.

***

### bloom

```ts
bloom: boolean = false;
```

Defined in: [src/engine/render/components.ts:209](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L209)

Bloom glow around bright areas.

***

### bloomIntensity

```ts
bloomIntensity: number = 1;
```

Defined in: [src/engine/render/components.ts:211](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L211)

Strength of the bloom glow (1 = default).

***

### bloomRadius

```ts
bloomRadius: number = 0.85;
```

Defined in: [src/engine/render/components.ts:215](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L215)

Spread of the bloom glow, 0 to 1.

***

### bloomThreshold

```ts
bloomThreshold: number = 0.9;
```

Defined in: [src/engine/render/components.ts:213](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L213)

Brightness above which pixels bloom, 0 to 1 (luminance).

***

### bokehScale

```ts
bokehScale: number = 2;
```

Defined in: [src/engine/render/components.ts:254](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L254)

Size of the out-of-focus blur (bokeh) shapes.

***

### brightness

```ts
brightness: number = 0;
```

Defined in: [src/engine/render/components.ts:225](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L225)

Brightness offset, -1 to 1 (0 = unchanged).

***

### chromaticAberration

```ts
chromaticAberration: boolean = false;
```

Defined in: [src/engine/render/components.ts:257](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L257)

Splits red, green and blue at the screen edges.

***

### chromaticAberrationAmount

```ts
chromaticAberrationAmount: number = 0.002;
```

Defined in: [src/engine/render/components.ts:259](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L259)

Offset of the colour split, as a fraction of the screen (0.002 = default).

***

### contrast

```ts
contrast: number = 0;
```

Defined in: [src/engine/render/components.ts:227](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L227)

Contrast, -1 to 1 (0 = unchanged).

***

### depthOfField

```ts
depthOfField: boolean = false;
```

Defined in: [src/engine/render/components.ts:248](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L248)

Blurs what is out of focus.

***

### exposure

```ts
exposure: number = 1;
```

Defined in: [src/engine/render/components.ts:206](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L206)

Exposure multiplier applied before tone mapping (1 = unchanged).

***

### focusDistance

```ts
focusDistance: number = 10;
```

Defined in: [src/engine/render/components.ts:250](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L250)

Distance to the focused plane, in metres.

***

### focusRange

```ts
focusRange: number = 5;
```

Defined in: [src/engine/render/components.ts:252](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L252)

Depth range around the focus distance that stays sharp, in metres.

***

### hue

```ts
hue: number = 0;
```

Defined in: [src/engine/render/components.ts:231](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L231)

Hue rotation in degrees (0 = unchanged).

***

### lut

```ts
lut: string = "";
```

Defined in: [src/engine/render/components.ts:236](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L236)

A colour lookup table (`.cube`, ADR 0111) applied to the final, tone-mapped image, as exported by
grading tools (DaVinci Resolve, Photoshop). Empty: none.

***

### lutIntensity

```ts
lutIntensity: number = 1;
```

Defined in: [src/engine/render/components.ts:238](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L238)

How much of the lookup table's look to apply, 0 to 1.

***

### saturation

```ts
saturation: number = 0;
```

Defined in: [src/engine/render/components.ts:229](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L229)

Saturation, -1 (greyscale) to 1 (0 = unchanged).

***

### toneMapping

```ts
toneMapping: ToneMapping = "agx";
```

Defined in: [src/engine/render/components.ts:204](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L204)

Tone mapping curve applied to the HDR scene.

***

### vignette

```ts
vignette: boolean = false;
```

Defined in: [src/engine/render/components.ts:241](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L241)

Darkens the edges of the screen.

***

### vignetteDarkness

```ts
vignetteDarkness: number = 0.5;
```

Defined in: [src/engine/render/components.ts:243](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L243)

How dark the vignette gets, 0 to 1.

***

### vignetteOffset

```ts
vignetteOffset: number = 0.5;
```

Defined in: [src/engine/render/components.ts:245](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L245)

How far in from the edges the vignette starts, 0 to 1.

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
