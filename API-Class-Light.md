# Class: Light

Defined in: [src/engine/render/components.ts:194](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L194)

A light (ADR 0043). Directional and spot lights shine along their node's +Z axis (like a
Camera); point lights shine every way; ambient light lights everything evenly; area lights are a
rectangle facing their node's +Z (ADR 0688). Intensity is
physical: 1 is full brightness for a directional light, and point and spot lights fade with the
square of distance (1 = full brightness at 1 m), reaching nothing beyond `range`.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new Light(): Light;
```

#### Returns

`Light`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### areaShape

```ts
areaShape: LightAreaShape = "rectangle";
```

Defined in: [src/engine/render/components.ts:225](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L225)

Area (ADR 0785 §3): the light's shape. `rectangle` (the default) is a rectangle facing +Z; `disc` an ellipse with
axes `width` and `height` facing +Z; `tube` a capsule along the node's X, `width` long and `height` across, that
shines all around.

***

### bakeMode

```ts
bakeMode: LightBakeMode = "realtime";
```

Defined in: [src/engine/render/components.ts:327](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L327)

ADR 0690 §1: what the lightmap bake takes of it. `realtime`: nothing. `mixed`: its bounced light is baked, its direct
light and shadows stay real-time. `baked`: direct and bounced light are baked; once the scene's lightmaps are
loaded it lights nothing at runtime (lightmapped meshes have it baked, others get it through the light probes).

***

### castShadows

```ts
castShadows: boolean = false;
```

Defined in: [src/engine/render/components.ts:268](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L268)

Directional, point and spot: cast shadows from meshes with `castShadows`. A directional
light's shadows cover `shadowArea` metres around its node.

***

### color

```ts
color: Color = Color.white;
```

Defined in: [src/engine/render/components.ts:196](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L196)

***

### contactShadowLength

```ts
contactShadowLength: number = 0.3;
```

Defined in: [src/engine/render/components.ts:310](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L310)

How far contact shadows reach toward the light, in metres.

***

### contactShadows

```ts
contactShadows: boolean = false;
```

Defined in: [src/engine/render/components.ts:307](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L307)

ADR 0688: short screen-space shadows toward the light, for contact detail below the shadow map's texel size.
Saved and shown; not drawn yet (a later wave builds the pass).

***

### cookie

```ts
cookie: string = "";
```

Defined in: [src/engine/render/components.ts:250](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L250)

ADR 0785 §2: a texture the light's colour is multiplied by, by direction (a cookie): blinds, stained glass, a
window's frame. Spot and directional lights project a 2D texture; point lights take a cube, laid out in one image
(a cross, six faces in a row or a column, or an equirectangular panorama, told apart by its aspect ratio); a
rectangle area light emits a 2D texture; disc and tube area lights and ambient lights take none. Empty: none. It
never changes what casts the light's shadow.

***

### cookieOffset

```ts
cookieOffset: Vector2;
```

Defined in: [src/engine/render/components.ts:256](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L256)

Directional: where the cookie is shifted to on the light's plane, in metres.

***

### cookieSize

```ts
cookieSize: Vector2;
```

Defined in: [src/engine/render/components.ts:253](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L253)

Directional (ADR 0785 §2.1): how many metres one repeat of the cookie covers on the light's plane.

***

### cullingMask

```ts
cullingMask: number = EVERYTHING;
```

Defined in: [src/engine/render/components.ts:334](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L334)

The layers it lights (ADR 0696, Unity's `Light.cullingMask`): bit `n` for layer `n`, -1 for Everything (the default).
A point or spot light with any other mask is one of the scene's own lights rather than a clustered one (ADR 0079).
It doesn't choose which objects cast its shadows.

***

### height

```ts
height: number = 1;
```

Defined in: [src/engine/render/components.ts:231](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L231)

Area: the rectangle's height along the node's Y axis, in metres (a disc's Y axis; a tube's diameter).

***

### iesProfile

```ts
iesProfile: string = "";
```

Defined in: [src/engine/render/components.ts:237](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L237)

Spot (ADR 0688): a photometric profile (`.ies`, IESNA LM-63) that shapes the light by angle in place of the
cone's soft edge. Empty: none. Point lights don't take profiles yet.

***

### intensity

```ts
intensity: number = 1;
```

Defined in: [src/engine/render/components.ts:197](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L197)

***

### lightSize

```ts
lightSize: number = 0.53;
```

Defined in: [src/engine/render/components.ts:287](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L287)

Directional, PCSS: the light's angular diameter in degrees (the sun is about 0.53).

***

### range

```ts
range: number = 10;
```

Defined in: [src/engine/render/components.ts:210](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L210)

Point and spot: how far the light reaches, in metres (0 = no limit).

***

### shadowArea

```ts
shadowArea: number = 20;
```

Defined in: [src/engine/render/components.ts:269](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L269)

***

### shadowBias

```ts
shadowBias: number = 0.0005;
```

Defined in: [src/engine/render/components.ts:281](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L281)

The shadow map's depth bias, against shadow acne.

***

### shadowMethod

```ts
shadowMethod: LightShadowMethod = "auto";
```

Defined in: [src/engine/render/components.ts:301](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L301)

ADR 0783 §4 (Unreal's per-light Shadow Method): point, spot and area lights under many lights (WebGPU). `auto` follows
the virtual shadow maps' nearest-first rule, `shadowMap` puts it first in line for a map, `traced` never takes one
(its shadows are traced). No effect on WebGL2.

***

### shadowNormalBias

```ts
shadowNormalBias: number = 0.02;
```

Defined in: [src/engine/render/components.ts:284](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L284)

The shadow map's normal bias, along the surface's normal.

***

### shadowQuality

```ts
shadowQuality: LightShadowQuality = "pcf";
```

Defined in: [src/engine/render/components.ts:275](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L275)

ADR 0688: `pcss` softens shadows with distance from their caster (contact hardening), sized by `lightSize` or
`sourceRadius`, on tiers with soft shadows; other tiers, and point lights, use `pcf`.

***

### shadowSoftness

```ts
shadowSoftness: number = 0.3;
```

Defined in: [src/engine/render/components.ts:278](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L278)

How soft shadow edges are, 0 (hard) to 1: PCF's kernel, or PCSS's light size (0.3 is the light's own size).

***

### sourceRadius

```ts
sourceRadius: number = 0.05;
```

Defined in: [src/engine/render/components.ts:290](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L290)

Spot, PCSS: the emitter's radius in metres.

***

### spotAngle

```ts
spotAngle: number = 30;
```

Defined in: [src/engine/render/components.ts:212](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L212)

Spot: the cone's full angle in degrees.

***

### spotSoftness

```ts
spotSoftness: number = 0.2;
```

Defined in: [src/engine/render/components.ts:214](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L214)

Spot: how soft the cone's edge is, 0 (hard) to 1.

***

### sun

```ts
sun: boolean = false;
```

Defined in: [src/engine/render/components.ts:263](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L263)

Directional: this is the World's sun (ADR 0393), the light shader graphs' Main Light nodes read. Its rotation
places a procedural sky's sun, which colours it (ADR 0539), unless a `Sky` component runs the time of day. Without one flagged, the brightest directional light is the sun; with several, the
brightest of them.

***

### type

```ts
type: LightType = "directional";
```

Defined in: [src/engine/render/components.ts:195](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L195)

***

### unit

```ts
unit: LightUnit = "legacy";
```

Defined in: [src/engine/render/components.ts:208](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L208)

ADR 0686: what `intensity` is measured in. `legacy` (the default) keeps the unitless scale above. Directional
lights take `lux`; point and spot `lumen` or `candela`; area lights `lumen` or `nits`; any other pairing reads as
`legacy`. A spot light with an IES profile in `candela` shines at the profile's own candela times `intensity`.

***

### volumetricIntensity

```ts
volumetricIntensity: number = 1;
```

Defined in: [src/engine/render/components.ts:316](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L316)

Directional, point and spot: how strongly the light lights volumetric fog (ADR 0675), times its intensity; 0 keeps
it out of the fog. The sun's fog has its shadows; point and spot lights (the 8 nearest the camera) have none.

***

### width

```ts
width: number = 1;
```

Defined in: [src/engine/render/components.ts:228](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L228)

Area (ADR 0688): the rectangle's width along the node's X axis, in metres (a disc's X axis; a tube's length).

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
