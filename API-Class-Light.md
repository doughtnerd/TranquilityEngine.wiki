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

## Accessors

### areaShape

Defined in: [src/engine/render/components.ts:237](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L237)

Area (ADR 0785 §3): the light's shape. `rectangle` (the default) is a rectangle facing +Z; `disc` an ellipse with
axes `width` and `height` facing +Z; `tube` a capsule along the node's X, `width` long and `height` across, that
shines all around.

***

### bakeMode

Defined in: [src/engine/render/components.ts:339](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L339)

ADR 0690 §1: what the lightmap bake takes of it. `realtime`: nothing. `mixed`: its bounced light is baked, its direct
light and shadows stay real-time. `baked`: direct and bounced light are baked; once the scene's lightmaps are
loaded it lights nothing at runtime (lightmapped meshes have it baked, others get it through the light probes).

***

### castShadows

Defined in: [src/engine/render/components.ts:280](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L280)

Directional, point and spot: cast shadows from meshes with `castShadows`. A directional
light's shadows cover `shadowArea` metres around its node.

***

### color

Defined in: [src/engine/render/components.ts:208](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L208)

***

### contactShadowLength

Defined in: [src/engine/render/components.ts:322](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L322)

How far contact shadows reach toward the light, in metres.

***

### contactShadows

Defined in: [src/engine/render/components.ts:319](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L319)

ADR 0688: short screen-space shadows toward the light, for contact detail below the shadow map's texel size.
Saved and shown; not drawn yet (a later wave builds the pass).

***

### cookie

Defined in: [src/engine/render/components.ts:262](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L262)

ADR 0785 §2: a texture the light's colour is multiplied by, by direction (a cookie): blinds, stained glass, a
window's frame. Spot and directional lights project a 2D texture; point lights take a cube, laid out in one image
(a cross, six faces in a row or a column, or an equirectangular panorama, told apart by its aspect ratio); a
rectangle area light emits a 2D texture; disc and tube area lights and ambient lights take none. Empty: none. It
never changes what casts the light's shadow.

***

### cookieOffset

Defined in: [src/engine/render/components.ts:268](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L268)

Directional: where the cookie is shifted to on the light's plane, in metres.

***

### cookieSize

Defined in: [src/engine/render/components.ts:265](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L265)

Directional (ADR 0785 §2.1): how many metres one repeat of the cookie covers on the light's plane.

***

### cullingMask

Defined in: [src/engine/render/components.ts:346](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L346)

The layers it lights (ADR 0696, Unity's `Light.cullingMask`): bit `n` for layer `n`, -1 for Everything (the default).
A point or spot light with any other mask is one of the scene's own lights rather than a clustered one (ADR 0079).
It doesn't choose which objects cast its shadows.

***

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

### height

Defined in: [src/engine/render/components.ts:243](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L243)

Area: the rectangle's height along the node's Y axis, in metres (a disc's Y axis; a tube's diameter).

***

### iesProfile

Defined in: [src/engine/render/components.ts:249](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L249)

Spot (ADR 0688): a photometric profile (`.ies`, IESNA LM-63) that shapes the light by angle in place of the
cone's soft edge. Empty: none. Point lights don't take profiles yet.

***

### intensity

Defined in: [src/engine/render/components.ts:209](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L209)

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

### lightSize

Defined in: [src/engine/render/components.ts:299](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L299)

Directional, PCSS: the light's angular diameter in degrees (the sun is about 0.53).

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

### range

Defined in: [src/engine/render/components.ts:222](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L222)

Point and spot: how far the light reaches, in metres (0 = no limit).

***

### shadowArea

Defined in: [src/engine/render/components.ts:281](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L281)

***

### shadowBias

Defined in: [src/engine/render/components.ts:293](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L293)

The shadow map's depth bias, against shadow acne.

***

### shadowMethod

Defined in: [src/engine/render/components.ts:313](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L313)

ADR 0783 §4 (Unreal's per-light Shadow Method): point, spot and area lights under many lights (WebGPU). `auto` follows
the virtual shadow maps' nearest-first rule, `shadowMap` puts it first in line for a map, `traced` never takes one
(its shadows are traced). No effect on WebGL2.

***

### shadowNormalBias

Defined in: [src/engine/render/components.ts:296](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L296)

The shadow map's normal bias, along the surface's normal.

***

### shadowQuality

Defined in: [src/engine/render/components.ts:287](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L287)

ADR 0688: `pcss` softens shadows with distance from their caster (contact hardening), sized by `lightSize` or
`sourceRadius`, on tiers with soft shadows; other tiers, and point lights, use `pcf`.

***

### shadowSoftness

Defined in: [src/engine/render/components.ts:290](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L290)

How soft shadow edges are, 0 (hard) to 1: PCF's kernel, or PCSS's light size (0.3 is the light's own size).

***

### sourceRadius

Defined in: [src/engine/render/components.ts:302](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L302)

Spot, PCSS: the emitter's radius in metres.

***

### spotAngle

Defined in: [src/engine/render/components.ts:224](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L224)

Spot: the cone's full angle in degrees.

***

### spotSoftness

Defined in: [src/engine/render/components.ts:226](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L226)

Spot: how soft the cone's edge is, 0 (hard) to 1.

***

### sun

Defined in: [src/engine/render/components.ts:275](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L275)

Directional: this is the World's sun (ADR 0393), the light shader graphs' Main Light nodes read. Its rotation
places a procedural sky's sun, which colours it (ADR 0539), unless a `Sky` component runs the time of day. Without one flagged, the brightest directional light is the sun; with several, the
brightest of them.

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

### type

Defined in: [src/engine/render/components.ts:207](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L207)

***

### unit

Defined in: [src/engine/render/components.ts:220](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L220)

ADR 0686: what `intensity` is measured in. `legacy` (the default) keeps the unitless scale above. Directional
lights take `lux`; point and spot `lumen` or `candela`; area lights `lumen` or `nits`; any other pairing reads as
`legacy`. A spot light with an IES profile in `candela` shines at the profile's own candela times `intensity`.

***

### volumetricIntensity

Defined in: [src/engine/render/components.ts:328](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L328)

Directional, point and spot: how strongly the light lights volumetric fog (ADR 0675), times its intensity; 0 keeps
it out of the fog. The sun's fog has its shadows; point and spot lights (the 8 nearest the camera) have none.

***

### width

Defined in: [src/engine/render/components.ts:240](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L240)

Area (ADR 0688): the rectangle's width along the node's X axis, in metres (a disc's X axis; a tube's length).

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
