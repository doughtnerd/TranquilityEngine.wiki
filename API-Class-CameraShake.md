# Class: CameraShake

Defined in: [src/plugins/camera-shake/runtime/CameraShake.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/CameraShake.ts#L22)

Base class for everything attached to a node: built-in engine components and user
GameBehaviors (ADR 0007, 0009). Instances are created by the engine
(`node.addBehavior(Type)` or scene loading), never with `new` by game code.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new CameraShake(): CameraShake;
```

#### Returns

`CameraShake`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### amplitudeGain

```ts
amplitudeGain: number = 1;
```

Defined in: [src/plugins/camera-shake/runtime/CameraShake.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/CameraShake.ts#L26)

***

### channels

```ts
channels: string[] = [];
```

Defined in: [src/plugins/camera-shake/runtime/CameraShake.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/CameraShake.ts#L32)

***

### frequencyGain

```ts
frequencyGain: number = 1;
```

Defined in: [src/plugins/camera-shake/runtime/CameraShake.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/CameraShake.ts#L28)

***

### impulseGain

```ts
impulseGain: number = 1;
```

Defined in: [src/plugins/camera-shake/runtime/CameraShake.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/CameraShake.ts#L30)

***

### noise

```ts
noise: "none" | "handheldSubtle" | "handheld" | "handheldWild" | "shake6D" = "none";
```

Defined in: [src/plugins/camera-shake/runtime/CameraShake.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/CameraShake.ts#L24)

***

### positionScale

```ts
positionScale: Vector3;
```

Defined in: [src/plugins/camera-shake/runtime/CameraShake.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/CameraShake.ts#L34)

***

### rotationScale

```ts
rotationScale: Vector3;
```

Defined in: [src/plugins/camera-shake/runtime/CameraShake.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/CameraShake.ts#L36)

***

### seed

```ts
seed: number = 0;
```

Defined in: [src/plugins/camera-shake/runtime/CameraShake.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/CameraShake.ts#L44)

***

### timeMode

```ts
timeMode: "scaled" | "unscaled" = "scaled";
```

Defined in: [src/plugins/camera-shake/runtime/CameraShake.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/CameraShake.ts#L42)

***

### use2DDistance

```ts
use2DDistance: boolean = false;
```

Defined in: [src/plugins/camera-shake/runtime/CameraShake.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/CameraShake.ts#L40)

***

### useCameraSpace

```ts
useCameraSpace: boolean = true;
```

Defined in: [src/plugins/camera-shake/runtime/CameraShake.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/CameraShake.ts#L38)

## Accessors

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

### offsetPosition

#### Get Signature

```ts
get offsetPosition(): Vector3;
```

Defined in: [src/plugins/camera-shake/runtime/CameraShake.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/CameraShake.ts#L52)

This frame's shake movement, in the camera's space (world units).

##### Returns

[`Vector3`](API-Class-Vector3)

***

### offsetRotation

#### Get Signature

```ts
get offsetRotation(): Vector3;
```

Defined in: [src/plugins/camera-shake/runtime/CameraShake.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/CameraShake.ts#L57)

This frame's shake turn, in degrees (pitch X, yaw Y, roll Z).

##### Returns

[`Vector3`](API-Class-Vector3)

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

### shake()

```ts
shake(
   preset?, 
   strength?, 
   duration?
): void;
```

Defined in: [src/plugins/camera-shake/runtime/CameraShake.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/CameraShake.ts#L65)

Shake this camera only, now, with no position or falloff: screen shake for a hit taken, a UI moment. `strength`
1 moves the view about 0.25 world units; `duration` defaults to the preset's.

#### Parameters

##### preset?

`"recoil"` \| `"bump"` \| `"explosion"` \| `"rumble"` = `"bump"`

##### strength?

`number` = `1`

##### duration?

`number`

#### Returns

`void`
