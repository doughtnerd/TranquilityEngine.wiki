# Class: FogVolume

Defined in: [src/engine/render/components.ts:651](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L651)

Local fog (ADR 0672): an ellipsoid of fog, evaluated analytically wherever height fog is (every lit and
unlit material, sprites, water, particles), so it costs the same however thick it is. A sphere of
`radius` metres around the node, shaped by the node's transform: scale the node to flatten or stretch
it. Any number may exist; the renderer applies the 8 nearest the camera that are in view (4 on the low
particle quality). Unlit: it neither catches light nor casts shadows.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new FogVolume(): FogVolume;
```

#### Returns

`FogVolume`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### color

```ts
color: Color = Color.white;
```

Defined in: [src/engine/render/components.ts:654](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L654)

***

### density

```ts
density: number = 0.3;
```

Defined in: [src/engine/render/components.ts:653](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L653)

How thick the fog is at the centre: about 1 / the distance it hides things over, per metre.

***

### falloff

```ts
falloff: number = 1;
```

Defined in: [src/engine/render/components.ts:656](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L656)

0: uniform fog with a hard edge; 1: thinning from the centre to nothing at the surface (quadratically).

***

### material

```ts
material: string = "";
```

Defined in: [src/engine/render/components.ts:664](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L664)

The fog graph (ADR 0676) that makes the volume's medium in volumetric fog: a material whose shader graph has the
Fog target, or empty for the built-in one (this shape broken up by drifting noise). The analytic fog ignores it.

***

### noise

```ts
noise: number = 0.5;
```

Defined in: [src/engine/render/components.ts:667](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L667)

How much drifting noise breaks the volume up in volumetric fog, 0 (smooth) to 1 (patchy).

***

### noiseScale

```ts
noiseScale: number = 4;
```

Defined in: [src/engine/render/components.ts:670](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L670)

The size of the noise's patches, in metres.

***

### radius

```ts
radius: number = 10;
```

Defined in: [src/engine/render/components.ts:658](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L658)

The radius of the sphere in metres, before the node's scale.

***

### volumetricOnly

```ts
volumetricOnly: boolean = false;
```

Defined in: [src/engine/render/components.ts:680](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L680)

Only in volumetric fog (ADR 0712), as HDRP's Local Volumetric Fog: left out where fog is analytic (tiers without
volumetric fog, a Fog without `volumetric`). For fog that only reads right lit and shadowed, such as light shafts
or a room's haze: analytic fog isn't shadowed, so indoors it filled the room with the sky's light.

***

### wind

```ts
wind: Vector3;
```

Defined in: [src/engine/render/components.ts:673](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L673)

How the noise drifts, in metres per second.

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
