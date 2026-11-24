# Class: TimelineDirector

Defined in: [src/plugins/animation/runtime/components/TimelineDirector.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/TimelineDirector.ts#L12)

Base class for everything attached to a node: built-in engine components and user
GameBehaviors (ADR 0007, 0009). Instances are created by the engine
(`node.addBehavior(Type)` or scene loading), never with `new` by game code.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new TimelineDirector(): TimelineDirector;
```

#### Returns

`TimelineDirector`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### bindingNodes

```ts
bindingNodes: (GameObject | null)[] = [];
```

Defined in: [src/plugins/animation/runtime/components/TimelineDirector.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/TimelineDirector.ts#L21)

The node each of `bindingTracks` animates.

***

### bindingTracks

```ts
bindingTracks: string[] = [];
```

Defined in: [src/plugins/animation/runtime/components/TimelineDirector.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/TimelineDirector.ts#L18)

Tracks bound to nodes other than their path's, by track name; `bindingNodes[i]` is track `bindingTracks[i]`'s node. Edited in the Timeline window.

***

### playhead

```ts
playhead: number = 0;
```

Defined in: [src/plugins/animation/runtime/components/TimelineDirector.ts:33](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/TimelineDirector.ts#L33)

The playhead, in seconds (ADR 0372's "time"; `time` is the component's clock). It moves while playing; writing it
seeks, and no events fire for the skipped span.

***

### playOnStart

```ts
playOnStart: boolean = true;
```

Defined in: [src/plugins/animation/runtime/components/TimelineDirector.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/TimelineDirector.ts#L24)

Start playing when the director starts.

***

### timeline

```ts
timeline: string = "";
```

Defined in: [src/plugins/animation/runtime/components/TimelineDirector.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/TimelineDirector.ts#L15)

The timeline asset.

***

### wrapMode

```ts
wrapMode: TimelineWrapMode = "hold";
```

Defined in: [src/plugins/animation/runtime/components/TimelineDirector.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/TimelineDirector.ts#L27)

At the end: stay on the last frame, loop, or stop and go back to the start.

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

### pause()

```ts
pause(): void;
```

Defined in: [src/plugins/animation/runtime/components/TimelineDirector.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/TimelineDirector.ts#L41)

Hold the playhead where it is; `play` continues.

#### Returns

`void`

***

### play()

```ts
play(): Promise<AnimationPlayResult>;
```

Defined in: [src/plugins/animation/runtime/components/TimelineDirector.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/TimelineDirector.ts#L36)

Play from the playhead. The promise resolves when the timeline ends (`finished`), is stopped, or `play` is called again (`interrupted`).

#### Returns

`Promise`\<[`AnimationPlayResult`](API-Interface-AnimationPlayResult)\>

***

### stop()

```ts
stop(): void;
```

Defined in: [src/plugins/animation/runtime/components/TimelineDirector.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/TimelineDirector.ts#L46)

Stop and put the playhead back to 0; the play's promise resolves with `stopped`.

#### Returns

`void`
