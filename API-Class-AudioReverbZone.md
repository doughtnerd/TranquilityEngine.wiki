# Class: AudioReverbZone

Defined in: [src/plugins/audio/runtime/AudioReverbZone.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioReverbZone.ts#L19)

Base class for everything attached to a node: built-in engine components and user
GameBehaviors (ADR 0007, 0009). Instances are created by the engine
(`node.addBehavior(Type)` or scene loading), never with `new` by game code.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new AudioReverbZone(): AudioReverbZone;
```

#### Returns

`AudioReverbZone`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### blendDistance

```ts
blendDistance: number = 2;
```

Defined in: [src/plugins/audio/runtime/AudioReverbZone.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioReverbZone.ts#L27)

***

### center

```ts
center: Vector3;
```

Defined in: [src/plugins/audio/runtime/AudioReverbZone.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioReverbZone.ts#L21)

***

### ir

```ts
ir: string = "";
```

Defined in: [src/plugins/audio/runtime/AudioReverbZone.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioReverbZone.ts#L25)

***

### levelDefault

```ts
levelDefault: boolean = false;
```

Defined in: [src/plugins/audio/runtime/AudioReverbZone.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioReverbZone.ts#L30)

***

### output

```ts
output: string = "";
```

Defined in: [src/plugins/audio/runtime/AudioReverbZone.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioReverbZone.ts#L29)

***

### preset

```ts
preset: string = "hall";
```

Defined in: [src/plugins/audio/runtime/AudioReverbZone.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioReverbZone.ts#L24)

***

### priority

```ts
priority: number = 0;
```

Defined in: [src/plugins/audio/runtime/AudioReverbZone.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioReverbZone.ts#L28)

***

### radius

```ts
radius: number = 5;
```

Defined in: [src/plugins/audio/runtime/AudioReverbZone.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioReverbZone.ts#L23)

***

### shape

```ts
shape: string = "box";
```

Defined in: [src/plugins/audio/runtime/AudioReverbZone.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioReverbZone.ts#L20)

***

### size

```ts
size: Vector3;
```

Defined in: [src/plugins/audio/runtime/AudioReverbZone.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioReverbZone.ts#L22)

***

### wet

```ts
wet: number = 0.5;
```

Defined in: [src/plugins/audio/runtime/AudioReverbZone.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioReverbZone.ts#L26)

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
