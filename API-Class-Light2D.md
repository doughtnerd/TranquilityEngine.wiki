# Class: Light2D

Defined in: [src/engine/render/components.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L63)

A 2D light (ADR 0399): lights the layered 2D draws (sprites, tiles, 2D decals, 2D lines, skinned sprites) whose
material is Sprite Lit, on its target sorting layers, through one of the project's light blend styles. Global lights
fill their layers with a flat colour; point lights (a spot when their angles are under 360°) fall off between two
radii; freeform lights fill a polygon with a falloff band outside it; sprite lights are shaped and coloured by a
sprite. A 2D light lights no mesh, and a 3D `Light` no 2D draw.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new Light2D(): Light2D;
```

#### Returns

`Light2D`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### blendStyle

```ts
blendStyle: string = "Multiply";
```

Defined in: [src/engine/render/components.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L67)

***

### color

```ts
color: Color = Color.white;
```

Defined in: [src/engine/render/components.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L65)

***

### falloff

```ts
falloff: number = 0.5;
```

Defined in: [src/engine/render/components.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L78)

Point: the falloff's shape, 0 (linear) to 1 (sharp, most light near the inner radius).

***

### falloffSize

```ts
falloffSize: number = 0.5;
```

Defined in: [src/engine/render/components.ts:82](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L82)

Freeform: how far the light fades out past the polygon, in world units.

***

### height

```ts
height: number = 1;
```

Defined in: [src/engine/render/components.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L92)

With `normalMaps`: the light's height above the sprites' plane, in world units (low: grazing light).

***

### innerAngle

```ts
innerAngle: number = 360;
```

Defined in: [src/engine/render/components.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L74)

Point: the full-brightness cone's full angle in degrees, along the node's +Y (360: all round).

***

### innerRadius

```ts
innerRadius: number = 0;
```

Defined in: [src/engine/render/components.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L70)

Point: full brightness inside this radius, in world units.

***

### intensity

```ts
intensity: number = 1;
```

Defined in: [src/engine/render/components.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L66)

***

### normalMaps

```ts
normalMaps: Light2DNormals = "off";
```

Defined in: [src/engine/render/components.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L90)

How it lights lit sprites' normal maps (their sidecar's `normalMap`, ADR 0414). Off: flat. Fast: by the direction of
its layer batch's lights, averaged. Accurate (ADR 0415): per light, for point lights on tiers that allow it (high);
elsewhere as fast.

***

### outerAngle

```ts
outerAngle: number = 360;
```

Defined in: [src/engine/render/components.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L76)

Point: the cone's full angle in degrees, past which there's no light (360: all round).

***

### outerRadius

```ts
outerRadius: number = 3;
```

Defined in: [src/engine/render/components.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L72)

Point: no light past this radius, in world units.

***

### overlap

```ts
overlap: Light2DOverlap = "additive";
```

Defined in: [src/engine/render/components.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L97)

How it meets the lights below it (ADR 0415): added to them, or blended over them by its own falloff (an alpha blend
light replaces what's under its core). Lights in a texture draw additive first, then alpha blend in scene order.

***

### shadowMask

```ts
shadowMask: string[] = [];
```

Defined in: [src/engine/render/components.ts:107](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L107)

***

### shadows

```ts
shadows: boolean = false;
```

Defined in: [src/engine/render/components.ts:104](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L104)

Shadows from ShadowCaster2Ds (ADR 0413).

***

### shadowSoftness

```ts
shadowSoftness: number = 0.3;
```

Defined in: [src/engine/render/components.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L109)

How soft its shadows' edges are, 0 (hard) to 1, on qualities with soft shadows (ADR 0400).

***

### shadowStrength

```ts
shadowStrength: number = 1;
```

Defined in: [src/engine/render/components.ts:106](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L106)

How dark its shadows are, 0 (none) to 1 (no light).

***

### shape

```ts
shape: Vector2[];
```

Defined in: [src/engine/render/components.ts:80](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L80)

Freeform: the lit polygon, in the node's local XY.

***

### sprite

```ts
sprite: string = "";
```

Defined in: [src/engine/render/components.ts:84](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L84)

Sprite: the sprite whose colour and alpha shape the light, at its size (like a SpriteRenderer's).

***

### targetSortingLayers

```ts
targetSortingLayers: string[] = [];
```

Defined in: [src/engine/render/components.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L68)

***

### type

```ts
type: Light2DType = "point";
```

Defined in: [src/engine/render/components.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L64)

***

### volumeIntensity

```ts
volumeIntensity: number = 0;
```

Defined in: [src/engine/render/components.ts:102](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L102)

A visible glow of the light itself (ADR 0415; 0: none): its shape drawn additively over its target layers' sprites,
at this share of its intensity. Not for global lights; unshadowed.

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

***

### sampleAt()

```ts
static sampleAt(
   point, 
   sortingLayer?, 
   blendStyle?
): Color;
```

Defined in: [src/engine/render/components.ts:117](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L117)

The light the current World's 2D lights give at `point` (world units) on sorting layer `sortingLayer`, through blend
style `blendStyle` (default the first), as linear RGB: every enabled light's colour × intensity × falloff, shadows
included, without normal maps (flat). For gameplay, such as how visible a character is; computed on the CPU from
the lights' fields, the same rule the light pass draws by. A sprite light counts as its rectangle.

#### Parameters

##### point

[`Vector3`](API-Class-Vector3) \| [`Vector2`](API-Class-Vector2)

##### sortingLayer?

`string` = `"Default"`

##### blendStyle?

`string`

#### Returns

[`Color`](API-Class-Color)
