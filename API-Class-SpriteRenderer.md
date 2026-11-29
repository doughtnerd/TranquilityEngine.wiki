# Class: SpriteRenderer

Defined in: [src/engine/render/components.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L17)

Draws a textured quad (ADR 0014).

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new SpriteRenderer(): SpriteRenderer;
```

#### Returns

`SpriteRenderer`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### color

```ts
color: Color = Color.white;
```

Defined in: [src/engine/render/components.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L20)

***

### flipX

```ts
flipX: boolean = false;
```

Defined in: [src/engine/render/components.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L25)

***

### flipY

```ts
flipY: boolean = false;
```

Defined in: [src/engine/render/components.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L26)

***

### material

```ts
material: string = "";
```

Defined in: [src/engine/render/components.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L34)

A sprite material asset (ADR 0399: shader `"sprite-lit"` or `"sprite-unlit"`). Empty: the default, Sprite Lit, which
draws unlit while the World has no 2D lights.

***

### orderInLayer

```ts
orderInLayer: number = 0;
```

Defined in: [src/engine/render/components.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L29)

***

### pixelsPerUnit

```ts
pixelsPerUnit: number = 0;
```

Defined in: [src/engine/render/components.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L24)

Overrides the project's pixels-per-unit when > 0.

***

### size

```ts
size: Vector2 | null = null;
```

Defined in: [src/engine/render/components.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L22)

Size in world units. When null, the texture's pixel size / pixelsPerUnit is used.

***

### sortingLayer

```ts
sortingLayer: string = "Default";
```

Defined in: [src/engine/render/components.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L28)

Sorting layer name from project settings (back to front).

***

### sprite

```ts
sprite: string = "";
```

Defined in: [src/engine/render/components.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L19)

Asset path of the texture. Empty draws a plain colored quad.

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
