# Class: Camera

Defined in: [src/engine/render/camera.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/camera.ts#L36)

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

Defined in: [src/engine/render/camera.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/camera.ts#L47)

Clear color; null uses the project's display background color.

***

### cullingMask

```ts
cullingMask: number = EVERYTHING;
```

Defined in: [src/engine/render/camera.ts:83](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/camera.ts#L83)

The layers the camera draws (ADR 0696, Unity's `cullingMask`): bit `n` for layer `n` (`LayerMask.getMask`), -1 for
Everything (the default). Shadows aren't culled by it: a light's shadow map is the light's.

***

### depth

```ts
depth: number = 0;
```

Defined in: [src/engine/render/camera.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/camera.ts#L45)

Cameras render in ascending depth order.

***

### far

```ts
far: number = 1000;
```

Defined in: [src/engine/render/camera.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/camera.ts#L43)

***

### fieldOfView

```ts
fieldOfView: number = 60;
```

Defined in: [src/engine/render/camera.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/camera.ts#L41)

Vertical field of view in degrees (perspective).

***

### near

```ts
near: number = 0.1;
```

Defined in: [src/engine/render/camera.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/camera.ts#L42)

***

### occlusionCulling

```ts
occlusionCulling: boolean = true;
```

Defined in: [src/engine/render/camera.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/camera.ts#L77)

Skip drawing objects hidden behind others (ADR 0543 §4). Takes effect for perspective cameras drawing to the canvas
only: orthographic and render-texture cameras never occlusion-cull, and the quality tier can turn it off for every
camera (`occlusionBuffer`).

***

### orthographicSize

```ts
orthographicSize: number = 5;
```

Defined in: [src/engine/render/camera.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/camera.ts#L39)

Half the vertical view size in world units (orthographic).

***

### pixelPerfect

```ts
pixelPerfect: boolean = false;
```

Defined in: [src/engine/render/camera.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/camera.ts#L60)

Orthographic only. Zooms the view by a whole number so each sprite texel covers an integer
number of screen (device) pixels, and snaps the camera's position to that pixel grid (ADR 0014).
`orthographicSize` becomes the minimum half-height wanted.

***

### pixelSnapping

```ts
pixelSnapping: boolean = true;
```

Defined in: [src/engine/render/camera.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/camera.ts#L62)

With `pixelPerfect` on, sprites' world positions snap to the texel grid (1 / pixelsPerUnit units) when drawn.

***

### projection

```ts
projection: Projection = "orthographic";
```

Defined in: [src/engine/render/camera.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/camera.ts#L37)

***

### targetTexture

```ts
targetTexture: string = "";
```

Defined in: [src/engine/render/camera.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/camera.ts#L70)

A render texture asset (`*.rendertexture.json`, ADR 0109) to draw into instead of the canvas.
Materials, sprites and UI images that name the same asset show what the camera sees (a frame
later: cameras drawing into textures draw after the ones on the canvas). Empty: the canvas.
A camera drawing into a texture draws on the texture's pixels, ignoring its viewport rectangle: its
aspect, rays and screen points are the texture's (pixels from its top-left), as in Unity (ADR 0558).

***

### viewportPosition

```ts
viewportPosition: Vector2;
```

Defined in: [src/engine/render/camera.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/camera.ts#L52)

The camera's rectangle on the canvas: the bottom-left corner as fractions of the canvas, like
Unity's Viewport Rect (ADR 0056). The default 0,0 / 1,1 covers the whole canvas.

***

### viewportSize

```ts
viewportSize: Vector2;
```

Defined in: [src/engine/render/camera.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/camera.ts#L54)

The camera's rectangle on the canvas: its width and height as fractions of the canvas (ADR 0056).

## Accessors

### aspect

#### Get Signature

```ts
get aspect(): number;
```

Defined in: [src/engine/render/camera.ts:136](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/camera.ts#L136)

Width / height of what the camera draws: its viewport rectangle on the canvas, or its render texture (ADR 0073, 0558). The renderer draws at this aspect.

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

***

### main

#### Get Signature

```ts
get static main(): Camera | null;
```

Defined in: [src/engine/render/camera.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/camera.ts#L88)

The enabled camera with the lowest depth in the current World (ADR 0032).

##### Returns

`Camera` \| `null`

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

***

### markCut()

```ts
markCut(): void;
```

Defined in: [src/engine/render/camera.ts:277](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/camera.ts#L277)

Says the next frame this camera draws is a camera cut (ADR 0821; Unreal's `SetGameCameraCutThisFrame`): its image
has nothing to do with the frame before. Call it when a script jumps the camera within the scene: a teleport, a
whip turn to another subject, a new shot from the same camera. On that frame everything that reads the camera's
earlier frames starts again instead of smearing the old shot into the new one: temporal anti-aliasing and the
upscaler, screen-space and dynamic global illumination, the many-lights pass's denoiser; motion blur is skipped for
the frame, and automatic exposure jumps to the new image's exposure instead of adapting towards it.

The renderer finds two cuts by itself, which need no call: another camera taking over the view, and a camera that
moves more than 5 metres in one frame. A shorter jump, or a camera that only turns, it can't tell from fast motion.

The cut is kept until the camera draws a frame (a camera that is switched off takes it on the first frame it is
back on) and then cleared; calling it several times before that frame is one cut. A camera drawing into a render
texture takes it for that texture's view.

#### Returns

`void`

***

### screenPointToRay()

```ts
screenPointToRay(point): Ray;
```

Defined in: [src/engine/render/camera.ts:226](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/camera.ts#L226)

The world ray through a canvas point in pixels, origin top-left, as `Input.mousePosition`
(ADR 0073); for a camera drawing into a render texture, a point in the texture's pixels (ADR 0558). Perspective rays start at the camera; orthographic rays are parallel to its view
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

Defined in: [src/engine/render/camera.ts:232](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/camera.ts#L232)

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

Defined in: [src/engine/render/camera.ts:242](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/camera.ts#L242)

A world point's place on the canvas: x and y in pixels (origin top-left, like
`Input.mousePosition`), z the distance in front of the camera along its view direction (negative
means behind it, where x and y are mirrored and not meaningful) (ADR 0073). A camera drawing into a
render texture answers in the texture's pixels (ADR 0558).

#### Parameters

##### p

[`Vector3`](API-Class-Vector3)

#### Returns

[`Vector3`](API-Class-Vector3)
