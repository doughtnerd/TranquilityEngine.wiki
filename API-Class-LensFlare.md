# Class: LensFlare

Defined in: [src/engine/render/components.ts:828](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L828)

A lens flare at its node, usually on a light (ADR 0785 §4.2, HDRP's Lens Flare (SRP)): the elements of a
`*.lensflare.json` asset drawn along the axis from the light through the screen's centre, hidden where the light is
behind geometry.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new LensFlare(): LensFlare;
```

#### Returns

`LensFlare`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### allowOffScreen

```ts
allowOffScreen: boolean = false;
```

Defined in: [src/engine/render/components.ts:854](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L854)

Whether a light just off the screen still flares: its off-screen test points count as visible.

***

### attenuationByLightShape

```ts
attenuationByLightShape: boolean = true;
```

Defined in: [src/engine/render/components.ts:836](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L836)

On a spot light: no flare when the camera sees the light from behind or the side, outside its cone.

***

### distanceFade

```ts
distanceFade: Vector2;
```

Defined in: [src/engine/render/components.ts:839](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L839)

Metres from the camera where the flare starts to fade and where it is gone; start at or past end: no fade.

***

### flare

```ts
flare: string = "";
```

Defined in: [src/engine/render/components.ts:830](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L830)

The lens flare asset (`asset:flares/sun.lensflare.json`). Empty: nothing is drawn.

***

### intensity

```ts
intensity: number = 1;
```

Defined in: [src/engine/render/components.ts:832](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L832)

Multiplier of every element's brightness (1 = default).

***

### occlusion

```ts
occlusion: boolean = true;
```

Defined in: [src/engine/render/components.ts:846](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L846)

Hides the flare where geometry covers the light (a depth test of `occlusionSamples` points; HDRP's Occlusion).

***

### occlusionOffset

```ts
occlusionOffset: number = 0.05;
```

Defined in: [src/engine/render/components.ts:852](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L852)

Metres the test points are moved toward the camera, so the light's own housing doesn't hide it.

***

### occlusionRadius

```ts
occlusionRadius: number = 0.1;
```

Defined in: [src/engine/render/components.ts:848](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L848)

Radius, in metres, of the disc of test points around the light.

***

### occlusionSamples

```ts
occlusionSamples: number = 16;
```

Defined in: [src/engine/render/components.ts:850](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L850)

How many points are tested (16 = default): more gives a smoother fade as the light passes behind an edge.

***

### scale

```ts
scale: number = 1;
```

Defined in: [src/engine/render/components.ts:834](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L834)

Multiplier of every element's size (1 = default).

***

### scaleByDistance

```ts
scaleByDistance: Vector2;
```

Defined in: [src/engine/render/components.ts:842](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L842)

The flare's scale at the start and at the end of `distanceFade`, as multipliers of `scale` (1, 1 = unchanged).

***

### screenEdgeFade

```ts
screenEdgeFade: number = 0.1;
```

Defined in: [src/engine/render/components.ts:844](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L844)

The share of the screen's half-size, at its edge, over which the flare fades out (0: none; 0.1 = default).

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
