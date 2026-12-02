# Class: AudioZone

Defined in: [src/plugins/audio/runtime/AudioZone.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioZone.ts#L48)

Base class for everything attached to a node: built-in engine components and user
GameBehaviors (ADR 0007, 0009). Instances are created by the engine
(`node.addBehavior(Type)` or scene loading), never with `new` by game code.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new AudioZone(): AudioZone;
```

#### Returns

`AudioZone`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### bottom

```ts
bottom: number = 0;
```

Defined in: [src/plugins/audio/runtime/AudioZone.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioZone.ts#L57)

***

### center

```ts
center: Vector3;
```

Defined in: [src/plugins/audio/runtime/AudioZone.ts:53](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioZone.ts#L53)

***

### depth

```ts
depth: number = 10;
```

Defined in: [src/plugins/audio/runtime/AudioZone.ts:55](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioZone.ts#L55)

***

### feather

```ts
feather: number = 5;
```

Defined in: [src/plugins/audio/runtime/AudioZone.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioZone.ts#L51)

***

### heard

```ts
heard: "edge" | "inside" = "edge";
```

Defined in: [src/plugins/audio/runtime/AudioZone.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioZone.ts#L50)

***

### sound

```ts
sound: string = "";
```

Defined in: [src/plugins/audio/runtime/AudioZone.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioZone.ts#L49)

***

### top

```ts
top: number = 10;
```

Defined in: [src/plugins/audio/runtime/AudioZone.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioZone.ts#L58)

***

### volume

```ts
volume: number = 0;
```

Defined in: [src/plugins/audio/runtime/AudioZone.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioZone.ts#L52)

***

### width

```ts
width: number = 10;
```

Defined in: [src/plugins/audio/runtime/AudioZone.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioZone.ts#L54)

***

### yaw

```ts
yaw: number = 0;
```

Defined in: [src/plugins/audio/runtime/AudioZone.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioZone.ts#L56)

## Accessors

### distance

#### Get Signature

```ts
get distance(): number;
```

Defined in: [src/plugins/audio/runtime/AudioZone.ts:107](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioZone.ts#L107)

Distance from the listener to the box, metres (0 inside), as of the last frame.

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

### isPlaying

#### Get Signature

```ts
get isPlaying(): boolean;
```

Defined in: [src/plugins/audio/runtime/AudioZone.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioZone.ts#L93)

Whether the zone's sound is playing.

##### Returns

`boolean`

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

### spread

#### Get Signature

```ts
get spread(): number;
```

Defined in: [src/plugins/audio/runtime/AudioZone.ts:104](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioZone.ts#L104)

The spread the zone's sound has now, degrees (ADR 0347): `min(180, 40 + 600/max(3, d))` for an edge zone heard
from outside, 360 around the listener (inside an edge zone, and for an inside zone). Its voices play with it.

##### Returns

`number`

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
