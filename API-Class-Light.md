# Class: Light

Defined in: [src/engine/render/components.ts:561](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L561)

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

Defined in: [src/engine/render/components.ts:582](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L582)

Directional, point and spot: cast shadows from meshes with `castShadows`. A directional
light's shadows cover `shadowArea` metres around its node.

***

### color

```ts
color: Color = Color.white;
```

Defined in: [src/engine/render/components.ts:563](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L563)

***

### intensity

```ts
intensity: number = 1;
```

Defined in: [src/engine/render/components.ts:564](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L564)

***

### range

```ts
range: number = 10;
```

Defined in: [src/engine/render/components.ts:566](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L566)

Point and spot: how far the light reaches, in metres (0 = no limit).

***

### shadowArea

```ts
shadowArea: number = 20;
```

Defined in: [src/engine/render/components.ts:583](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L583)

***

### spotAngle

```ts
spotAngle: number = 30;
```

Defined in: [src/engine/render/components.ts:568](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L568)

Spot: the cone's full angle in degrees.

***

### spotSoftness

```ts
spotSoftness: number = 0.2;
```

Defined in: [src/engine/render/components.ts:570](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L570)

Spot: how soft the cone's edge is, 0 (hard) to 1.

***

### sun

```ts
sun: boolean = false;
```

Defined in: [src/engine/render/components.ts:577](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L577)

Directional: this is the World's sun (ADR 0393), the light shader graphs' Main Light nodes read. Its rotation
places a procedural sky's sun, which colours it (ADR 0539), unless a `Sky` component runs the time of day. Without one flagged, the brightest directional light is the sun; with several, the
brightest of them.

***

### type

```ts
type: LightType = "directional";
```

Defined in: [src/engine/render/components.ts:562](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L562)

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
