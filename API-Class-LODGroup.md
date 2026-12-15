# Class: LODGroup

Defined in: [src/engine/render/meshRenderer.ts:272](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L272)

Draws its node's meshes in less detail as they get smaller on screen (ADR 0542 §2). It controls every `MeshRenderer`
(and the animation plugin's `SkinnedMeshRenderer`) on its node and below, stopping at a nested `LODGroup`: they switch
level together, each mesh drawing its own generated level (its last when it has fewer). Levels are chosen per camera
from the group's screen-relative height: its size as a share of the view's height, times the quality tier's
`lodBias`.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new LODGroup(): LODGroup;
```

#### Returns

`LODGroup`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### fade

```ts
fade: LodFade = "crossfade";
```

Defined in: [src/engine/render/meshRenderer.ts:282](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L282)

How a level change looks: at once, or a dithered crossfade over `fadeDuration` (when the quality tier allows it).

***

### fadeDuration

```ts
fadeDuration: number = 0.3;
```

Defined in: [src/engine/render/meshRenderer.ts:285](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L285)

How long a crossfade lasts, in seconds.

***

### forceLevel

```ts
forceLevel: number = -1;
```

Defined in: [src/engine/render/meshRenderer.ts:288](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L288)

-1 chooses the level automatically; n always draws level n (for debugging).

***

### levels

```ts
levels: number[] = [];
```

Defined in: [src/engine/render/meshRenderer.ts:279](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L279)

Transition heights, descending, one per level (at most 8): level i draws while the screen-relative height is at
least `levels[i]`; below the last value the group isn't drawn (a last value of 0 never culls). Empty: automatic,
derived from the meshes' measured simplification error and their import settings' `pixelError`.

***

### size

```ts
size: number = 0;
```

Defined in: [src/engine/render/meshRenderer.ts:294](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L294)

The group's size in world units, the measure the screen height is taken of. 0: automatic, the diagonal of its
meshes' combined bounds times the node's largest world scale.

## Accessors

### currentLevel

#### Get Signature

```ts
get currentLevel(): number;
```

Defined in: [src/engine/render/meshRenderer.ts:301](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L301)

The level drawn for the main camera (the enabled Camera with the lowest depth), -1 while the group is too small to
draw (`visibility` is then "lodCulled"); 0 with no camera. Read-only; the same in the editor, the player and a
headless World.

##### Returns

`number`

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

### visibility

#### Get Signature

```ts
get visibility(): LodVisibility;
```

Defined in: [src/engine/render/meshRenderer.ts:306](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L306)

Why the group is or isn't drawn for the main camera: "drawn", "lodCulled", "offScreen" or "occluded"; "drawn" with no camera.

##### Returns

[`LodVisibility`](API-Type-LodVisibility)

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
