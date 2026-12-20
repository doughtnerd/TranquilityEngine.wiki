# Class: Terrain

Defined in: [src/plugins/terrain/runtime/Terrain.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/terrain/runtime/Terrain.ts#L46)

Base class for everything attached to a node: built-in engine components and user
GameBehaviors (ADR 0007, 0009). Instances are created by the engine
(`node.addBehavior(Type)` or scene loading), never with `new` by game code.

## Extends

- [`Component`](API-Class-Component)

## Implements

- `HeightfieldSource3D`
- `BakedSurfaceSource`

## Constructors

### Constructor

```ts
new Terrain(): Terrain;
```

#### Returns

`Terrain`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### castShadows

```ts
castShadows: boolean = true;
```

Defined in: [src/plugins/terrain/runtime/Terrain.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/terrain/runtime/Terrain.ts#L50)

***

### contributeGI

```ts
contributeGI: boolean = true;
```

Defined in: [src/plugins/terrain/runtime/Terrain.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/terrain/runtime/Terrain.ts#L58)

Whether baked lighting traces it (ADR 0690 as amended, 2026-12-19): it shadows and bounces light into the scene's
lightmaps and baked probes. On by default, as Unreal's landscapes are static.

#### Implementation of

`BakedSurfaceSource.contributeGI`

***

### lightmapScale

```ts
lightmapScale: number = 1;
```

Defined in: [src/plugins/terrain/runtime/Terrain.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/terrain/runtime/Terrain.ts#L67)

ADR 0808: lightmap texels per heightmap cell (Unreal's landscape Static Lighting Resolution): 1 is one a cell.

***

### lodBias

```ts
lodBias: number = 1;
```

Defined in: [src/plugins/terrain/runtime/Terrain.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/terrain/runtime/Terrain.ts#L52)

***

### receiveGI

```ts
receiveGI: "lightmaps" | "lightProbes" = "lightmaps";
```

Defined in: [src/plugins/terrain/runtime/Terrain.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/terrain/runtime/Terrain.ts#L64)

ADR 0808 (Unity's "Receive Global Illumination", Unreal's landscape lightmaps): where it gets its own baked light.
`lightmaps`: a lightmap of its own. `lightProbes`: none; it still shadows and bounces light in the bake.

***

### terrain

```ts
terrain: string = "";
```

Defined in: [src/plugins/terrain/runtime/Terrain.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/terrain/runtime/Terrain.ts#L48)

***

### tile

```ts
tile: number[] = [];
```

Defined in: [src/plugins/terrain/runtime/Terrain.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/terrain/runtime/Terrain.ts#L74)

Its grid key `[ix, iz]` when it is one tile of a tiled world (ADR 0786 §1.9), placed at `key × size` beside tiles of
the same size and resolution: its patches' levels then match its neighbours' along their shared edges. Empty: a
terrain on its own.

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

### loaded

#### Get Signature

```ts
get loaded(): boolean;
```

Defined in: [src/plugins/terrain/runtime/Terrain.ts:82](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/terrain/runtime/Terrain.ts#L82)

Whether the asset has loaded, so `heightAt` and `normalAt` have heights to read.

##### Returns

`boolean`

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

### size

#### Get Signature

```ts
get size(): 
  | {
  x: number;
  z: number;
}
  | null;
```

Defined in: [src/plugins/terrain/runtime/Terrain.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/terrain/runtime/Terrain.ts#L87)

The terrain's extent in metres along its node's x and z (before the node's scale), or null until loaded.

##### Returns

  \| \{
  `x`: `number`;
  `z`: `number`;
\}
  \| `null`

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

### bakedSurface()

```ts
bakedSurface(spacing): BakedSurface | null;
```

Defined in: [src/plugins/terrain/runtime/Terrain.ts:180](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/terrain/runtime/Terrain.ts#L180)

Its surface now, with vertices no further apart than about `spacing` metres where its own detail allows, or null
while it can't be known yet (an asset still loading).

#### Parameters

##### spacing

`number`

#### Returns

`BakedSurface` \| `null`

#### Implementation of

`BakedSurfaceSource.bakedSurface`

***

### bakedSurfaceReady()

```ts
bakedSurfaceReady(): Promise<void>;
```

Defined in: [src/plugins/terrain/runtime/Terrain.ts:166](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/terrain/runtime/Terrain.ts#L166)

Settles once its surface can be known (its asset loaded): a bake, which may run where no frame does, waits for it.

#### Returns

`Promise`\<`void`\>

#### Implementation of

`BakedSurfaceSource.bakedSurfaceReady`

***

### bakedSurfaceSignature()

```ts
bakedSurfaceSignature(): string;
```

Defined in: [src/plugins/terrain/runtime/Terrain.ts:170](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/terrain/runtime/Terrain.ts#L170)

Changes whenever `bakedSurface()` would give a different surface, and is the same in every session for the same
surface (the bake's input hash, read again when a project opens). Empty while it can't be known (loading).

#### Returns

`string`

#### Implementation of

`BakedSurfaceSource.bakedSurfaceSignature`

***

### heightAt()

```ts
heightAt(x, z): number;
```

Defined in: [src/plugins/terrain/runtime/Terrain.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/terrain/runtime/Terrain.ts#L96)

The world height of the terrain's surface straight below (or above) world point (x, z): bilinear over its
heightmap at full detail. Outside the terrain, the height at the nearest edge. NaN until the asset has loaded.

#### Parameters

##### x

`number`

##### z

`number`

#### Returns

`number`

***

### heightfield()

```ts
heightfield(): Heightfield3D | null;
```

Defined in: [src/plugins/terrain/runtime/Terrain.ts:146](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/terrain/runtime/Terrain.ts#L146)

The heightfield now, or null while it can't be known yet (an asset still loading). The same object while unchanged.

#### Returns

`Heightfield3D` \| `null`

#### Implementation of

`HeightfieldSource3D.heightfield`

***

### heightfieldSignature()

```ts
heightfieldSignature(): string;
```

Defined in: [src/plugins/terrain/runtime/Terrain.ts:141](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/terrain/runtime/Terrain.ts#L141)

Changes whenever `heightfield()` would give a different one (its heights, size or the asset it comes from).

#### Returns

`string`

#### Implementation of

`HeightfieldSource3D.heightfieldSignature`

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

***

### normalAt()

```ts
normalAt(
   x, 
   z, 
   out?
): Vector3;
```

Defined in: [src/plugins/terrain/runtime/Terrain.ts:112](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/terrain/runtime/Terrain.ts#L112)

The terrain's unit surface normal in world space below world point (x, z), into `out` when given. Straight up
until the asset has loaded.

#### Parameters

##### x

`number`

##### z

`number`

##### out?

[`Vector3`](API-Class-Vector3) = `...`

#### Returns

[`Vector3`](API-Class-Vector3)
