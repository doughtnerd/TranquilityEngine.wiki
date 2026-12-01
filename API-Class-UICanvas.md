# Class: UICanvas

Defined in: [src/engine/ui/components.ts:115](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L115)

The root of a UI tree. In `screen` mode it covers the canvas and draws in the UI pass, after the
cameras and their post-processing, in `sortOrder` (higher on top). Its size in UI pixels is
`referenceResolution` scaled to the canvas like Unity's Canvas Scaler: `matchHeight` 0 matches
the canvas width, 1 its height, in between a blend. In `world` mode it's a panel in the scene at
its node's transform, `referenceResolution` UI pixels in size, `pixelSize` world units per pixel.

## Extends

- `UIComponent`

## Constructors

### Constructor

```ts
new UICanvas(): UICanvas;
```

#### Returns

`UICanvas`

#### Inherited from

`UIComponent.constructor`

## Properties

### autoFocus

```ts
autoFocus: boolean = false;
```

Defined in: [src/engine/ui/components.ts:131](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L131)

Focus `firstSelected` (else the first focusable element) when the canvas becomes active.

***

### firstSelected

```ts
firstSelected: GameObject | null = null;
```

Defined in: [src/engine/ui/components.ts:133](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L133)

Where `autoFocus`, a modal canvas, and `navigate` with nothing focused put focus (null: the first focusable element).

***

### matchHeight

```ts
matchHeight: number = 1;
```

Defined in: [src/engine/ui/components.ts:120](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L120)

0: scale with the canvas width; 1: with its height; between: a blend (log-space, as Unity does).

***

### modal

```ts
modal: boolean = false;
```

Defined in: [src/engine/ui/components.ts:129](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L129)

Keyboard and gamepad navigation (ADR 0340): while this canvas has a focusable element, focus can't
leave it (a pause menu over a HUD keeps it), and focus elsewhere moves into it.

***

### mode

```ts
mode: UICanvasMode = "screen";
```

Defined in: [src/engine/ui/components.ts:116](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L116)

***

### pixelSize

```ts
pixelSize: number = 0.01;
```

Defined in: [src/engine/ui/components.ts:124](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L124)

World mode: world units per UI pixel.

***

### player

```ts
player: number = -1;
```

Defined in: [src/engine/ui/components.ts:135](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L135)

The local player whose UI actions drive this canvas; -1: any local player.

***

### referenceResolution

```ts
referenceResolution: Vector2;
```

Defined in: [src/engine/ui/components.ts:118](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L118)

The UI's design size in UI pixels.

***

### sortOrder

```ts
sortOrder: number = 0;
```

Defined in: [src/engine/ui/components.ts:122](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L122)

Screen canvases draw (and take the pointer) in ascending order: higher is on top. A whole number, as Unity's (ADR 0662): a fraction sorts rounded.

## Accessors

### canceled

#### Get Signature

```ts
get canceled(): boolean;
```

Defined in: [src/engine/ui/components.ts:138](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L138)

True for the one frame the player pressed `cancel` (Escape, the east button) with focus on this canvas, in every phase of that frame.

##### Returns

`boolean`

***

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

`UIComponent.enabled`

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

`UIComponent.gameObject`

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

`UIComponent.isActiveAndEnabled`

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

`UIComponent.node`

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

`UIComponent.owner`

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

`UIComponent.time`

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

`UIComponent.transform`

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

`UIComponent.world`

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

`UIComponent.instantiate`
