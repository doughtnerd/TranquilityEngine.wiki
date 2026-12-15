# Class: ReflectionProbe

Defined in: [src/engine/render/components.ts:597](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L597)

Captures the scene around its node into a local environment map (ADR 0054). Lit and physical
meshes whose bounds centre lies inside the probe's box reflect it instead of the global
Environment; where boxes overlap, the smallest wins.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new ReflectionProbe(): ReflectionProbe;
```

#### Returns

`ReflectionProbe`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### bakedMap

```ts
bakedMap: string = "";
```

Defined in: [src/engine/render/components.ts:619](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L619)

A capture baked in the editor (a prefiltered `.env` cube map), used when `refresh` is `baked`.

***

### blendDistance

```ts
blendDistance: number = 1;
```

Defined in: [src/engine/render/components.ts:617](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L617)

Where meshes start blending towards this probe from a neighbour, in metres inside its box's
faces (ADR 0110). 0: no blending, the probe takes over at its box's edge.

***

### boxProjection

```ts
boxProjection: boolean = false;
```

Defined in: [src/engine/render/components.ts:612](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L612)

Box projection (ADR 0110): reflections are corrected as if the surroundings were the probe's box,
so they line up with a room's walls near them. For rooms and interiors; off suits open spaces.

***

### intensity

```ts
intensity: number = 1;
```

Defined in: [src/engine/render/components.ts:601](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L601)

Strength of the reflections.

***

### refresh

```ts
refresh: ProbeRefresh = "onLoad";
```

Defined in: [src/engine/render/components.ts:607](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L607)

`onLoad` captures once after the scene loads; `everyFrame` recaptures continuously; `baked` uses
`bakedMap`, captured ahead of time in the editor (ADR 0110), and captures on load without one. Bake probes in
static scenery (ADR 0697): a baked probe never captures, on load or when the quality tier changes.

***

### size

```ts
size: Vector3;
```

Defined in: [src/engine/render/components.ts:599](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L599)

The box of influence in metres, centred on the node.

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

Defined in: [src/engine/render/components.ts:625](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L625)

Recapture the surroundings on the next frame, e.g. after the scene around the probe changed.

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
