# Class: Light

Defined in: [src/engine/render/components.ts:165](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L165)

A light (ADR 0043). Directional and spot lights shine along their node's +Z axis (like a
Camera); point lights shine every way; ambient light lights everything evenly. Intensity is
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

### castShadows

```ts
castShadows: boolean = false;
```

Defined in: [src/engine/render/components.ts:186](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L186)

Directional, point and spot: cast shadows from meshes with `castShadows`. A directional
light's shadows cover `shadowArea` metres around its node.

***

### color

```ts
color: Color = Color.white;
```

Defined in: [src/engine/render/components.ts:167](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L167)

***

### intensity

```ts
intensity: number = 1;
```

Defined in: [src/engine/render/components.ts:168](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L168)

***

### range

```ts
range: number = 10;
```

Defined in: [src/engine/render/components.ts:170](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L170)

Point and spot: how far the light reaches, in metres (0 = no limit).

***

### shadowArea

```ts
shadowArea: number = 20;
```

Defined in: [src/engine/render/components.ts:187](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L187)

***

### spotAngle

```ts
spotAngle: number = 30;
```

Defined in: [src/engine/render/components.ts:172](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L172)

Spot: the cone's full angle in degrees.

***

### spotSoftness

```ts
spotSoftness: number = 0.2;
```

Defined in: [src/engine/render/components.ts:174](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L174)

Spot: how soft the cone's edge is, 0 (hard) to 1.

***

### sun

```ts
sun: boolean = false;
```

Defined in: [src/engine/render/components.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L181)

Directional: this is the World's sun (ADR 0393), the light shader graphs' Main Light nodes read. Its rotation
places a procedural sky's sun, which colours it (ADR 0539), unless a `Sky` component runs the time of day. Without one flagged, the brightest directional light is the sun; with several, the
brightest of them.

***

### type

```ts
type: LightType = "directional";
```

Defined in: [src/engine/render/components.ts:166](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L166)

***

### volumetricIntensity

```ts
volumetricIntensity: number = 1;
```

Defined in: [src/engine/render/components.ts:193](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L193)

Directional, point and spot: how strongly the light lights volumetric fog (ADR 0675), times its intensity; 0 keeps
it out of the fog. The sun's fog has its shadows; point and spot lights (the 8 nearest the camera) have none.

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
