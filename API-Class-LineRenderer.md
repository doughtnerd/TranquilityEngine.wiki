# Class: LineRenderer

Defined in: [src/plugins/lines/runtime/LineRenderer.ts:10](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/LineRenderer.ts#L10)

## Extends

- `RibbonRenderer`

## Constructors

### Constructor

```ts
new LineRenderer(): LineRenderer;
```

#### Returns

`LineRenderer`

#### Inherited from

`RibbonRenderer.constructor`

## Properties

### alignment

```ts
alignment: RibbonAlignment = "view";
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L40)

#### Inherited from

`RibbonRenderer.alignment`

***

### capVertices

```ts
capVertices: number = 0;
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L38)

#### Inherited from

[`TrailRenderer`](API-Class-TrailRenderer).[`capVertices`](API-Class-TrailRenderer#capvertices)

***

### castShadows

```ts
castShadows: boolean = false;
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L50)

#### Inherited from

[`TrailRenderer`](API-Class-TrailRenderer).[`castShadows`](API-Class-TrailRenderer#castshadows)

***

### color

```ts
color: Color = Color.white;
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L32)

#### Inherited from

[`TrailRenderer`](API-Class-TrailRenderer).[`color`](API-Class-TrailRenderer#color)

***

### colorGradient

```ts
colorGradient: Gradient;
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L34)

#### Inherited from

`RibbonRenderer.colorGradient`

***

### cornerVertices

```ts
cornerVertices: number = 0;
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L36)

#### Inherited from

[`TrailRenderer`](API-Class-TrailRenderer).[`cornerVertices`](API-Class-TrailRenderer#cornervertices)

***

### loop

```ts
loop: boolean = false;
```

Defined in: [src/plugins/lines/runtime/LineRenderer.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/LineRenderer.ts#L16)

***

### material

```ts
material: string = "";
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L46)

#### Inherited from

[`TrailRenderer`](API-Class-TrailRenderer).[`material`](API-Class-TrailRenderer#material)

***

### mode

```ts
mode: RibbonMode = "3d";
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L26)

#### Inherited from

`RibbonRenderer.mode`

***

### orderInLayer

```ts
orderInLayer: number = 0;
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L56)

#### Inherited from

[`TrailRenderer`](API-Class-TrailRenderer).[`orderInLayer`](API-Class-TrailRenderer#orderinlayer)

***

### positions

```ts
positions: Vector3[];
```

Defined in: [src/plugins/lines/runtime/LineRenderer.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/LineRenderer.ts#L12)

***

### receiveShadows

```ts
receiveShadows: boolean = true;
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L52)

#### Inherited from

[`TrailRenderer`](API-Class-TrailRenderer).[`receiveShadows`](API-Class-TrailRenderer#receiveshadows)

***

### sortingLayer

```ts
sortingLayer: string = "Default";
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L54)

#### Inherited from

[`TrailRenderer`](API-Class-TrailRenderer).[`sortingLayer`](API-Class-TrailRenderer#sortinglayer)

***

### texture

```ts
texture: string = "";
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L48)

#### Inherited from

[`TrailRenderer`](API-Class-TrailRenderer).[`texture`](API-Class-TrailRenderer#texture)

***

### textureMode

```ts
textureMode: RibbonTextureMode = "stretch";
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L42)

#### Inherited from

`RibbonRenderer.textureMode`

***

### textureScale

```ts
textureScale: Vector2;
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L44)

#### Inherited from

[`TrailRenderer`](API-Class-TrailRenderer).[`textureScale`](API-Class-TrailRenderer#texturescale)

***

### useWorldSpace

```ts
useWorldSpace: boolean = true;
```

Defined in: [src/plugins/lines/runtime/LineRenderer.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/LineRenderer.ts#L14)

***

### width

```ts
width: number = 0.1;
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L28)

#### Inherited from

[`TrailRenderer`](API-Class-TrailRenderer).[`width`](API-Class-TrailRenderer#width)

***

### widthCurve

```ts
widthCurve: Curve;
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L30)

#### Inherited from

`RibbonRenderer.widthCurve`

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

`RibbonRenderer.enabled`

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

`RibbonRenderer.gameObject`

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

`RibbonRenderer.isActiveAndEnabled`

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

`RibbonRenderer.node`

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

`RibbonRenderer.owner`

***

### positionCount

#### Get Signature

```ts
get positionCount(): number;
```

Defined in: [src/plugins/lines/runtime/LineRenderer.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/LineRenderer.ts#L19)

How many points the line has.

##### Returns

`number`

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

`RibbonRenderer.time`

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

`RibbonRenderer.transform`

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

`RibbonRenderer.world`

## Methods

### getPosition()

```ts
getPosition(index): Vector3 | null;
```

Defined in: [src/plugins/lines/runtime/LineRenderer.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/LineRenderer.ts#L37)

Point `index` (a copy), or null past the end.

#### Parameters

##### index

`number`

#### Returns

[`Vector3`](API-Class-Vector3) \| `null`

***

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

`RibbonRenderer.instantiate`

***

### setPosition()

```ts
setPosition(index, point): void;
```

Defined in: [src/plugins/lines/runtime/LineRenderer.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/LineRenderer.ts#L29)

Move point `index` (copied); an index past the end is ignored.

#### Parameters

##### index

`number`

##### point

[`Vec3Input`](API-Type-Vec3Input)

#### Returns

`void`

***

### setPositions()

```ts
setPositions(points): void;
```

Defined in: [src/plugins/lines/runtime/LineRenderer.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/LineRenderer.ts#L24)

Replace the points (copied).

#### Parameters

##### points

readonly [`Vec3Input`](API-Type-Vec3Input)[]

#### Returns

`void`
