# Class: TrailRenderer

Defined in: [src/plugins/lines/runtime/TrailRenderer.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/TrailRenderer.ts#L17)

## Extends

- `RibbonRenderer`

## Constructors

### Constructor

```ts
new TrailRenderer(): TrailRenderer;
```

#### Returns

`TrailRenderer`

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

### autodestruct

```ts
autodestruct: boolean = false;
```

Defined in: [src/plugins/lines/runtime/TrailRenderer.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/TrailRenderer.ts#L26)

***

### capVertices

```ts
capVertices: number = 0;
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L38)

#### Inherited from

`RibbonRenderer.capVertices`

***

### castShadows

```ts
castShadows: boolean = false;
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L50)

#### Inherited from

`RibbonRenderer.castShadows`

***

### color

```ts
color: Color = Color.white;
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L32)

#### Inherited from

`RibbonRenderer.color`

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

`RibbonRenderer.cornerVertices`

***

### emitting

```ts
emitting: boolean = true;
```

Defined in: [src/plugins/lines/runtime/TrailRenderer.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/TrailRenderer.ts#L24)

***

### lifetime

```ts
lifetime: number = 1;
```

Defined in: [src/plugins/lines/runtime/TrailRenderer.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/TrailRenderer.ts#L20)

Unity's `time` (Component's `time` is the World clock, so the name is taken).

***

### material

```ts
material: string = "";
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L46)

#### Inherited from

`RibbonRenderer.material`

***

### minVertexDistance

```ts
minVertexDistance: number = 0.1;
```

Defined in: [src/plugins/lines/runtime/TrailRenderer.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/TrailRenderer.ts#L22)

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

`RibbonRenderer.orderInLayer`

***

### receiveShadows

```ts
receiveShadows: boolean = true;
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L52)

#### Inherited from

`RibbonRenderer.receiveShadows`

***

### sortingLayer

```ts
sortingLayer: string = "Default";
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L54)

#### Inherited from

`RibbonRenderer.sortingLayer`

***

### texture

```ts
texture: string = "";
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L48)

#### Inherited from

`RibbonRenderer.texture`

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

`RibbonRenderer.textureScale`

***

### width

```ts
width: number = 0.1;
```

Defined in: [src/plugins/lines/runtime/RibbonRenderer.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/RibbonRenderer.ts#L28)

#### Inherited from

`RibbonRenderer.width`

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

Defined in: [src/plugins/lines/runtime/TrailRenderer.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/TrailRenderer.ts#L38)

How many points the trail has now, the live head included.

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

### addPosition()

```ts
addPosition(point): void;
```

Defined in: [src/plugins/lines/runtime/TrailRenderer.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/TrailRenderer.ts#L56)

Add a point (world space) now, as if the node had passed it: it ages like any other.

#### Parameters

##### point

[`Vec3Input`](API-Type-Vec3Input)

#### Returns

`void`

***

### clear()

```ts
clear(): void;
```

Defined in: [src/plugins/lines/runtime/TrailRenderer.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/TrailRenderer.ts#L68)

Remove every point: after a teleport, a respawn or a network snap, so the trail doesn't streak across the jump.
Not an ageing out: `autodestruct` doesn't destroy the node for it.

#### Returns

`void`

***

### getAge()

```ts
getAge(index): number;
```

Defined in: [src/plugins/lines/runtime/TrailRenderer.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/TrailRenderer.ts#L51)

The age in seconds of point `index` (0 the oldest; the live head is 0).

#### Parameters

##### index

`number`

#### Returns

`number`

***

### getPosition()

```ts
getPosition(index, out?): Vector3;
```

Defined in: [src/plugins/lines/runtime/TrailRenderer.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/lines/runtime/TrailRenderer.ts#L43)

Point `index` in world space, 0 the oldest (the last is the live head while emitting), written into `out` (or a new Vector3).

#### Parameters

##### index

`number`

##### out?

[`Vector3`](API-Class-Vector3) = `...`

#### Returns

[`Vector3`](API-Class-Vector3)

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
