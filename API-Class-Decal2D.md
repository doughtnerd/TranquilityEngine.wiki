# Class: Decal2D

Defined in: [src/plugins/decals/runtime/components.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L57)

A sprite stamped onto a sorting layer, sorted with sprites, tiles and 2D lines (ADR 0186); it can stop at its parent sprite's edge.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new Decal2D(): Decal2D;
```

#### Returns

`Decal2D`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### clip

```ts
clip: Decal2DClip = "parentSprite";
```

Defined in: [src/plugins/decals/runtime/components.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L73)

***

### color

```ts
color: Color = Color.white;
```

Defined in: [src/plugins/decals/runtime/components.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L61)

***

### material

```ts
material: string = "";
```

Defined in: [src/plugins/decals/runtime/components.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L71)

***

### opacity

```ts
opacity: number = 1;
```

Defined in: [src/plugins/decals/runtime/components.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L63)

***

### orderInLayer

```ts
orderInLayer: number = 0;
```

Defined in: [src/plugins/decals/runtime/components.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L69)

***

### size

```ts
size: Vector2 | null = null;
```

Defined in: [src/plugins/decals/runtime/components.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L65)

***

### sortingLayer

```ts
sortingLayer: string = "Default";
```

Defined in: [src/plugins/decals/runtime/components.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L67)

***

### sprite

```ts
sprite: string = "";
```

Defined in: [src/plugins/decals/runtime/components.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/components.ts#L59)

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
