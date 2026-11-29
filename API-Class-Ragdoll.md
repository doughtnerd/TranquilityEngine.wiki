# Class: Ragdoll

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L68)

Base class for everything attached to a node: built-in engine components and user
GameBehaviors (ADR 0007, 0009). Instances are created by the engine
(`node.addBehavior(Type)` or scene loading), never with `new` by game code.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new Ragdoll(): Ragdoll;
```

#### Returns

`Ragdoll`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### autoGetUp

```ts
autoGetUp: boolean = true;
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:107](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L107)

Get up when `mode` goes from "ragdoll" to "off".

***

### blend

```ts
blend: number = 1;
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L74)

The simulated pose's weight over the animation, 0–1 (the graph's `physicsBlend` weight).

***

### blendParameter

```ts
blendParameter: string = "ragdollBlend";
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:104](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L104)

The graph's float parameter that `physicsBlend` reads as its weight.

***

### bones

```ts
bones: RagdollBone[] = [];
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:83](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L83)

Per-bone bodies; empty uses the skeleton's default ragdoll.

***

### front

```ts
front: "+x" | "-x" | "+y" | "-y" | "+z" | "-z" = "+z";
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L89)

The pelvis's local axis out of the belly.

***

### getUpFromBack

```ts
getUpFromBack: string = "GetUpFromBack";
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L92)

The graph's Base-machine state to get up from lying on the back.

***

### getUpFromFront

```ts
getUpFromFront: string = "GetUpFromFront";
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L95)

The graph's Base-machine state to get up from lying on the front.

***

### mode

```ts
mode: RagdollMode = "off";
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L71)

Off, limp, or muscles driving toward the animation.

***

### pelvis

```ts
pelvis: string = "";
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:86](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L86)

The bone whose facing picks the get-up state; empty: the first root body.

***

### physicalPoseNode

```ts
physicalPoseNode: string = "physical";
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L98)

The graph's `physicalPose` node (the get-up snapshot's source).

***

### pinStrength

```ts
pinStrength: number = 1;
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:80](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L80)

How strongly root bodies follow the animation in powered mode, 0–1.

***

### snapshotNode

```ts
snapshotNode: string = "snapshot";
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L101)

The graph's `poseSnapshot` node the get-up blends from.

***

### strength

```ts
strength: number = 1;
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L77)

Global muscle strength in powered mode (scales every drive).

***

### teleportDistance

```ts
teleportDistance: number = 2;
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:110](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L110)

A Skeleton node moving farther than this (m) in one fixed step is a teleport: the bodies reset to the animation.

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

### body()

```ts
body(bone): GameObject | null;
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:122](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L122)

The node holding bone `bone`'s body while the ragdoll simulates (for forces and hit reactions), or null.

#### Parameters

##### bone

`string`

#### Returns

[`GameObject`](API-Class-GameObject) \| `null`

***

### getUp()

```ts
getUp(): Promise<AnimatorTravelResult>;
```

Defined in: [src/plugins/ragdoll/runtime/Ragdoll.ts:117](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ragdoll/runtime/Ragdoll.ts#L117)

Get up now: freeze the simulated pose into the graph's pose snapshot, travel to the get-up state the pelvis's
facing picks, and turn the ragdoll off. Resolves when the state is entered (`arrived`), or `unreachable` when the
ragdoll isn't simulating, its facing is unknown or the graph lacks the state.

#### Returns

`Promise`\<[`AnimatorTravelResult`](API-Interface-AnimatorTravelResult)\>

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

[`Component`](API-Class-Component).[`instantiate`](API-Class-Component#instantiate)
