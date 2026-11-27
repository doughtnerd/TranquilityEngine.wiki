# Class: Fog

Defined in: [src/engine/render/components.ts:683](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L683)

Distance fog for the World (ADR 0071): the first enabled one applies to every material that
takes fog. Every field can change each frame (a storm fading in) without recompiling materials.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new Fog(): Fog;
```

#### Returns

`Fog`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### affectsSkybox

```ts
affectsSkybox: boolean = false;
```

Defined in: [src/engine/render/components.ts:694](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L694)

Fade the sky to the fog colour too, by `skyboxFog`.

***

### color

```ts
color: Color;
```

Defined in: [src/engine/render/components.ts:686](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L686)

***

### density

```ts
density: number = 0.02;
```

Defined in: [src/engine/render/components.ts:692](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L692)

Thickness of exponential fog (about 1 / the distance it fades out over).

***

### far

```ts
far: number = 100;
```

Defined in: [src/engine/render/components.ts:690](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L690)

Distance where linear fog is total, in metres.

***

### heightFog

```ts
heightFog: boolean = false;
```

Defined in: [src/engine/render/components.ts:698](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L698)

Height fog (ADR 0110): thick near `heightFogBase` and thinning above it, on top of distance fog.

***

### heightFogBase

```ts
heightFogBase: number = 0;
```

Defined in: [src/engine/render/components.ts:702](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L702)

The height, in metres, where height fog has `heightFogDensity`; it's thicker below and thinner above.

***

### heightFogDensity

```ts
heightFogDensity: number = 0.05;
```

Defined in: [src/engine/render/components.ts:700](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L700)

Height fog's thickness at `heightFogBase` (about 1 / the distance it fades out over there).

***

### heightFogFalloff

```ts
heightFogFalloff: number = 0.2;
```

Defined in: [src/engine/render/components.ts:704](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L704)

How fast height fog thins with height: it falls to about a third every 1 / falloff metres up.

***

### mode

```ts
mode: FogMode = "linear";
```

Defined in: [src/engine/render/components.ts:685](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L685)

Distance fog's curve, or `none` for height fog alone (ADR 0110).

***

### near

```ts
near: number = 10;
```

Defined in: [src/engine/render/components.ts:688](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L688)

Distance where linear fog starts, in metres.

***

### skyboxFog

```ts
skyboxFog: number = 1;
```

Defined in: [src/engine/render/components.ts:696](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L696)

How far the sky fades to the fog colour when `affectsSkybox` is on, 0 to 1.

## Accessors

### enabled

#### Get Signature

```ts
get enabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L57)

##### Returns

`boolean`

#### Set Signature

```ts
set enabled(value): void;
```

Defined in: [src/engine/core/Component.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L61)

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

Defined in: [src/engine/core/Component.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L37)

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

Defined in: [src/engine/core/Component.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L68)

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

Defined in: [src/engine/core/Component.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L32)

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

Defined in: [src/engine/core/Component.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L45)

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

Defined in: [src/engine/core/Component.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L93)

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

Defined in: [src/engine/core/Component.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L51)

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

Defined in: [src/engine/core/Component.ts:82](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L82)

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

Defined in: [src/engine/core/Component.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L103)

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
