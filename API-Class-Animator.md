# Class: Animator

Defined in: [src/plugins/animation/runtime/components/Animator.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L43)

Base class for everything attached to a node: built-in engine components and user
GameBehaviors (ADR 0007, 0009). Instances are created by the engine
(`node.addBehavior(Type)` or scene loading), never with `new` by game code.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new Animator(): Animator;
```

#### Returns

`Animator`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### cullingMode

```ts
cullingMode: AnimatorCullingMode = "always";
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L75)

What it does while no camera sees it: keep animating, freeze the pose while playheads advance, or keep only root motion.

***

### defaultClip

```ts
defaultClip: string = "";
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L54)

A clip the implicit graph plays on start when there is no `graph` (Unity's legacy Animation, Godot's autoplay). Empty:
nothing plays until code calls `play`.

***

### graph

```ts
graph: string = "";
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L48)

The animation graph (`*.animgraph.json`). Empty: an implicit single-layer graph that `play` and `crossfade` drive.

***

### ikTargetNodes

```ts
ikTargetNodes: (GameObject | null)[] = [];
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L109)

The node each of `ikTargets` follows (its world transform, every frame).

***

### ikTargets

```ts
ikTargets: string[] = [];
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:106](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L106)

IK goals of the graph's rig stack bound to nodes, by goal name; `ikTargetNodes[i]` is goal `ikTargets[i]`'s target.

***

### linkedGraphNodes

```ts
linkedGraphNodes: string[] = [];
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L57)

Linked-graph nodes to run another graph in, by node name; `linkedGraphs[i]` replaces node `linkedGraphNodes[i]`'s default.

***

### linkedGraphs

```ts
linkedGraphs: string[] = [];
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L60)

The graph each of `linkedGraphNodes` runs (`*.animgraph.json`); an empty entry keeps the node's default.

***

### lodEvery2

```ts
lodEvery2: number = 20;
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L91)

Past this distance (metres), or below this screen-height share, the pose updates every 2nd frame, interpolated between.

***

### lodEvery4

```ts
lodEvery4: number = 40;
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:94](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L94)

Past this distance, or below this screen-height share, the pose updates every 4th frame.

***

### lodMetric

```ts
lodMetric: AnimatorLodMetric = "off";
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L88)

What update-rate LOD measures: nothing (every frame), distance to the camera, the share of the screen's height, or
the enclosing `LODGroup`'s level for the main camera (ADR 0542 §6: level 0 updates every frame, level 1 every 2nd,
level 2 and below every 4th; a group culled by LOD counts as not visible for `cullingMode`).

***

### lodSearchMultiplier

```ts
lodSearchMultiplier: number = 2;
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L100)

At each slower LOD rate, motion-matching searches run this many times less often.

***

### parameters

```ts
parameters: Record<string, number | boolean | number[]> = {};
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L66)

Starting values of graph parameters, by name, overriding the graph asset's defaults: numbers, booleans, and number
arrays for `vec2`, `vec3` and `quat` (`node` parameters start empty). Edited in the Animator's Inspector section.

***

### rigCullDistance

```ts
rigCullDistance: number = 0;
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L97)

Past this distance (metres) the rig stack and spring bones switch off; 0 keeps them on.

***

### rootMotion

```ts
rootMotion: AnimatorRootMotion = "none";
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L78)

Where root motion goes. `characterController` and `rigidBody` need the physics plugin; every mode fills the `RootMotion` buffer.

***

### updateMode

```ts
updateMode: AnimatorUpdateMode = "normal";
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L72)

How its time advances: the World's scaled time, unscaled time, or fixed steps before physics (physics-driven and predicted characters).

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

### onFinished

#### Get Signature

```ts
get onFinished(): Promise<AnimationPlayResult>;
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:216](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L216)

The latest play's promise: it resolves when that play ends, by finishing, interruption or `stop`.

##### Returns

`Promise`\<[`AnimationPlayResult`](API-Interface-AnimationPlayResult)\>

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

### bone()

```ts
bone(name): AnimatorBone;
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:211](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L211)

A bone of the skeleton, to read this frame's pose and override it from `lateUpdate()`: `anim.bone("Head").localRotation = q`.

#### Parameters

##### name

`string`

#### Returns

[`AnimatorBone`](API-Interface-AnimatorBone)

***

### compute()

```ts
compute(name, fn): void;
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:196](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L196)

Fill a parameter from `fn` once per frame, before evaluation (computed parameters, ADR 0372): transitions read it like
any other parameter, the debugger shows it and takes record it. Null stops it.

#### Parameters

##### name

`string`

##### fn

  \| (() => [`AnimatorParameterValue`](API-Type-AnimatorParameterValue))
  \| `null`

#### Returns

`void`

***

### crossfade()

```ts
crossfade(
   clip, 
   duration, 
   options?
): Promise<AnimationPlayResult>;
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:168](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L168)

Fade from what is playing to `clip` over `duration` seconds (`play` with a fade, plus an avatar mask).

#### Parameters

##### clip

`string`

##### duration

`number`

##### options?

[`AnimatorCrossfadeOptions`](API-Interface-AnimatorCrossfadeOptions) = `NO_OPTIONS`

#### Returns

`Promise`\<[`AnimationPlayResult`](API-Interface-AnimationPlayResult)\>

***

### ik()

```ts
ik(name): AnimatorIKTarget;
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:201](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L201)

An IK goal of the graph's rig stack, by name, to aim from code: `anim.ik("LeftHand").target(grip, { weight: 1 })`.

#### Parameters

##### name

`string`

#### Returns

[`AnimatorIKTarget`](API-Interface-AnimatorIKTarget)

***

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

### jump()

```ts
jump(state, options?): void;
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:153](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L153)

Cut straight to `state`, with no path and no blend (inertialized).

#### Parameters

##### state

`string`

##### options?

[`AnimatorJumpOptions`](API-Interface-AnimatorJumpOptions) = `NO_OPTIONS`

#### Returns

`void`

***

### layerWeight()

```ts
layerWeight(layer, weight): void;
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:183](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L183)

Set a layer's weight, 0–1.

#### Parameters

##### layer

[`AnimatorLayer`](API-Type-AnimatorLayer)

##### weight

`number`

#### Returns

`void`

***

### link()

```ts
link(node, linked): void;
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:178](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L178)

Run `linked` (`*.animgraph.json`) in the linked-graph node `node` (weapon layers); null puts back the node's default.

#### Parameters

##### node

`string`

##### linked

`string` \| `null`

#### Returns

`void`

***

### play()

```ts
play(clip, options?): Promise<AnimationPlayResult>;
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:163](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L163)

Play a clip: in a graph slot as a one-shot over the graph (`{ slot: "UpperBody" }`), or, on an Animator without a
graph, on a layer of the implicit graph. `clip` is a clip asset (`asset:anims/slash.anim.json`, `asset:hero.glb#Anim/Run`)
or a clip named in the graph. The promise resolves when the play ends, with `finished`, `interrupted` (another play
took over) or `stopped`.

#### Parameters

##### clip

`string`

##### options?

[`AnimatorPlayOptions`](API-Interface-AnimatorPlayOptions) = `NO_OPTIONS`

#### Returns

`Promise`\<[`AnimationPlayResult`](API-Interface-AnimationPlayResult)\>

***

### request()

```ts
request(name, options?): void;
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:139](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L139)

Ask for a transition that reads `name` (no triggers, ADR 0372): the request stays open for `within` seconds (default
0.25), is consumed by the first transition that reads it, and otherwise expires, so it never fires late.

#### Parameters

##### name

`string`

##### options?

[`AnimatorRequestOptions`](API-Interface-AnimatorRequestOptions) = `NO_OPTIONS`

#### Returns

`void`

***

### set()

```ts
set(name, value): void;
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:131](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L131)

Set a graph parameter. The value must match the parameter's kind (float, int, bool, vec2, vec3, quat or node).

#### Parameters

##### name

`string`

##### value

[`AnimatorParameterValue`](API-Type-AnimatorParameterValue)

#### Returns

`void`

***

### state()

```ts
state(layer?): AnimatorStateInfo;
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:188](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L188)

The active state of a layer (default 0), as of the last evaluation.

#### Parameters

##### layer?

[`AnimatorLayer`](API-Type-AnimatorLayer) = `0`

#### Returns

[`AnimatorStateInfo`](API-Interface-AnimatorStateInfo)

***

### stop()

```ts
stop(options?): void;
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:173](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L173)

Stop plays: on one layer, in one slot, or (with neither) all of them; their promises resolve with `stopped`.

#### Parameters

##### options?

[`AnimatorStopOptions`](API-Interface-AnimatorStopOptions) = `NO_OPTIONS`

#### Returns

`void`

***

### travel()

```ts
travel(state, options?): Promise<AnimatorTravelResult>;
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:148](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L148)

Go to `state` by the shortest path through the layer's state machine (Godot's `travel`), using each hop's timing and
blend. The promise resolves when the machine gets there (`arrived`), when no path leads there (`unreachable`, with a
warning), or when another travel or jump comes first (`interrupted`).

#### Parameters

##### state

`string`

##### options?

[`AnimatorTravelOptions`](API-Interface-AnimatorTravelOptions) = `NO_OPTIONS`

#### Returns

`Promise`\<[`AnimatorTravelResult`](API-Interface-AnimatorTravelResult)\>

***

### warp()

```ts
warp(window, target): void;
```

Defined in: [src/plugins/animation/runtime/components/Animator.ts:206](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Animator.ts#L206)

Where the motion-warp window `window` (a cue marker range of the playing clip) should land; null clears it.

#### Parameters

##### window

`string`

##### target

[`AnimatorWarpTarget`](API-Type-AnimatorWarpTarget) \| `null`

#### Returns

`void`
