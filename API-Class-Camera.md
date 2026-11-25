# Class: Camera

Defined in: [src/engine/render/components.ts:159](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L159)

Renders the scene from its node's position, looking along +Z (left-handed, ADR 0164).

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new Camera(): Camera;
```

#### Returns

`Camera`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### backgroundColor

```ts
backgroundColor: Color | null = null;
```

Defined in: [src/engine/render/components.ts:170](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L170)

Clear color; null uses the project's display background color.

***

### depth

```ts
depth: number = 0;
```

Defined in: [src/engine/render/components.ts:168](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L168)

Cameras render in ascending depth order.

***

### far

```ts
far: number = 1000;
```

Defined in: [src/engine/render/components.ts:166](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L166)

***

### fieldOfView

```ts
fieldOfView: number = 60;
```

Defined in: [src/engine/render/components.ts:164](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L164)

Vertical field of view in degrees (perspective).

***

### near

```ts
near: number = 0.1;
```

Defined in: [src/engine/render/components.ts:165](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L165)

***

### orthographicSize

```ts
orthographicSize: number = 5;
```

Defined in: [src/engine/render/components.ts:162](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L162)

Half the vertical view size in world units (orthographic).

***

### pixelPerfect

```ts
pixelPerfect: boolean = false;
```

Defined in: [src/engine/render/components.ts:183](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L183)

Orthographic only. Zooms the view by a whole number so each sprite texel covers an integer
number of screen (device) pixels, and snaps the camera's position to that pixel grid (ADR 0014).
`orthographicSize` becomes the minimum half-height wanted.

***

### pixelSnapping

```ts
pixelSnapping: boolean = true;
```

Defined in: [src/engine/render/components.ts:185](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L185)

With `pixelPerfect` on, sprites' world positions snap to the texel grid (1 / pixelsPerUnit units) when drawn.

***

### projection

```ts
projection: Projection = "orthographic";
```

Defined in: [src/engine/render/components.ts:160](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L160)

***

### targetTexture

```ts
targetTexture: string = "";
```

Defined in: [src/engine/render/components.ts:191](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L191)

A render texture asset (`*.rendertexture.json`, ADR 0109) to draw into instead of the canvas.
Materials, sprites and UI images that name the same asset show what the camera sees (a frame
later: cameras drawing into textures draw after the ones on the canvas). Empty: the canvas.

***

### viewportPosition

```ts
viewportPosition: Vector2;
```

Defined in: [src/engine/render/components.ts:175](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L175)

The camera's rectangle on the canvas: the bottom-left corner as fractions of the canvas, like
Unity's Viewport Rect (ADR 0056). The default 0,0 / 1,1 covers the whole canvas.

***

### viewportSize

```ts
viewportSize: Vector2;
```

Defined in: [src/engine/render/components.ts:177](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L177)

The camera's rectangle on the canvas: its width and height as fractions of the canvas (ADR 0056).

## Accessors

### aspect

#### Get Signature

```ts
get aspect(): number;
```

Defined in: [src/engine/render/components.ts:225](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L225)

Width / height of the camera's viewport rectangle on the canvas (ADR 0073).

##### Returns

`number`

***

### enabled

#### Get Signature

```ts
get enabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L57)

##### Returns

`boolean`

#### Set Signature

```ts
set enabled(value): void;
```

Defined in: [src/engine/core/Component.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L61)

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

Defined in: [src/engine/core/Component.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L37)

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

Defined in: [src/engine/core/Component.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L68)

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

Defined in: [src/engine/core/Component.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L32)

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

Defined in: [src/engine/core/Component.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L45)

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

Defined in: [src/engine/core/Component.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L93)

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

Defined in: [src/engine/core/Component.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L51)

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

Defined in: [src/engine/core/Component.ts:82](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L82)

A handle on this component's World (ADR 0132): the same one `Engine.findWorld` returns. Load
a scene into it, pause, connect or destroy it: `this.world.loadScene("scenes/level2.scene.json")`.
Throws for a World no Engine owns.

##### Returns

[`WorldHandle`](API-Interface-WorldHandle)

#### Inherited from

[`Component`](API-Class-Component).[`world`](API-Class-Component#world)

***

### main

#### Get Signature

```ts
get static main(): Camera | null;
```

Defined in: [src/engine/render/components.ts:194](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L194)

The enabled camera with the lowest depth in the current World (ADR 0032).

##### Returns

`Camera` \| `null`

## Methods

### instantiate()

```ts
instantiate(prefabPath, options?): GameObject;
```

Defined in: [src/engine/core/Component.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L103)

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

### screenPointToRay()

```ts
screenPointToRay(point): Ray;
```

Defined in: [src/engine/render/components.ts:291](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L291)

The world ray through a canvas point in pixels, origin top-left, as `Input.mousePosition`
(ADR 0073). Perspective rays start at the camera; orthographic rays are parallel to its view
direction and start on the camera's plane.

#### Parameters

##### point

[`Vector2`](API-Class-Vector2)

#### Returns

[`Ray`](API-Class-Ray)

***

### viewportPointToRay()

```ts
viewportPointToRay(point): Ray;
```

Defined in: [src/engine/render/components.ts:297](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L297)

Like `screenPointToRay`, from viewport coordinates 0 to 1 with the origin bottom-left, as in Unity.

#### Parameters

##### point

[`Vector2`](API-Class-Vector2)

#### Returns

[`Ray`](API-Class-Ray)

***

### worldToScreenPoint()

```ts
worldToScreenPoint(p): Vector3;
```

Defined in: [src/engine/render/components.ts:306](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L306)

A world point's place on the canvas: x and y in pixels (origin top-left, like
`Input.mousePosition`), z the distance in front of the camera along its view direction (negative
means behind it, where x and y are mirrored and not meaningful) (ADR 0073).

#### Parameters

##### p

[`Vector3`](API-Class-Vector3)

#### Returns

[`Vector3`](API-Class-Vector3)
