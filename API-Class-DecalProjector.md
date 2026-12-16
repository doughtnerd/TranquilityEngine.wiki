# Class: DecalProjector

Defined in: [src/plugins/decals/runtime/components.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L22)

A box that projects a material along its node's +Z (forward) onto whatever opaque, depth-tested surface is inside it:
meshes and models, moving and skinned ones too. Layered 2D content, water, particles and other transparent meshes
never receive it.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new DecalProjector(): DecalProjector;
```

#### Returns

`DecalProjector`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### angleFade

```ts
angleFade: Vector2;
```

Defined in: [src/plugins/decals/runtime/components.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L48)

***

### blend

```ts
blend: DecalBlend = "alpha";
```

Defined in: [src/plugins/decals/runtime/components.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L40)

***

### color

```ts
color: Color = Color.white;
```

Defined in: [src/plugins/decals/runtime/components.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L28)

***

### drawDistance

```ts
drawDistance: number = 1000;
```

Defined in: [src/plugins/decals/runtime/components.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L44)

***

### edgeFade

```ts
edgeFade: Vector3;
```

Defined in: [src/plugins/decals/runtime/components.ts:53](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L53)

***

### fadeRange

```ts
fadeRange: number = 10;
```

Defined in: [src/plugins/decals/runtime/components.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L46)

***

### material

```ts
material: string = "";
```

Defined in: [src/plugins/decals/runtime/components.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L24)

***

### opacity

```ts
opacity: number = 1;
```

Defined in: [src/plugins/decals/runtime/components.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L30)

***

### order

```ts
order: number = 0;
```

Defined in: [src/plugins/decals/runtime/components.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L42)

***

### pivot

```ts
pivot: Vector3;
```

Defined in: [src/plugins/decals/runtime/components.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L34)

***

### size

```ts
size: Vector3;
```

Defined in: [src/plugins/decals/runtime/components.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L32)

***

### texture

```ts
texture: string = "";
```

Defined in: [src/plugins/decals/runtime/components.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L26)

***

### uvOffset

```ts
uvOffset: Vector2;
```

Defined in: [src/plugins/decals/runtime/components.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L38)

***

### uvScale

```ts
uvScale: Vector2;
```

Defined in: [src/plugins/decals/runtime/components.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L36)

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
