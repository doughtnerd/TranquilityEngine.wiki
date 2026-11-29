# Class: Sky

Defined in: [src/plugins/sky/runtime/Sky.ts:33](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/sky/runtime/Sky.ts#L33)

Base class for everything attached to a node: built-in engine components and user
GameBehaviors (ADR 0007, 0009). Instances are created by the engine
(`node.addBehavior(Type)` or scene loading), never with `new` by game code.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new Sky(): Sky;
```

#### Returns

`Sky`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### daySpeed

```ts
daySpeed: number = 0;
```

Defined in: [src/plugins/sky/runtime/Sky.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/sky/runtime/Sky.ts#L40)

Hours the sky advances per second of game time (0 = stopped; 0.1 = a day in 4 minutes).

***

### timeOfDay

```ts
timeOfDay: number = -1;
```

Defined in: [src/plugins/sky/runtime/Sky.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/sky/runtime/Sky.ts#L38)

The time of day in hours, 0–24, from which the day cycle runs; -1 keeps the sky asset's. Setting
it in play jumps the sky there.

## Accessors

### currentTime

#### Get Signature

```ts
get currentTime(): number;
```

Defined in: [src/plugins/sky/runtime/Sky.ts:81](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/sky/runtime/Sky.ts#L81)

The time of day now, 0–24: `timeOfDay` (or the asset's) advanced by `daySpeed` since it was set.

##### Returns

`number`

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

### light

#### Get Signature

```ts
get light(): object;
```

Defined in: [src/plugins/sky/runtime/Sky.ts:112](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/sky/runtime/Sky.ts#L112)

The light the sky casts now: the sun, or the moon at night, with its colour (linear) and intensity.

##### Returns

`object`

###### body

```ts
body: "sun" | "moon";
```

###### color

```ts
color: [number, number, number];
```

###### direction

```ts
direction: Vector3;
```

###### intensity

```ts
intensity: number;
```

***

### moonDirection

#### Get Signature

```ts
get moonDirection(): Vector3;
```

Defined in: [src/plugins/sky/runtime/Sky.ts:106](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/sky/runtime/Sky.ts#L106)

A unit vector towards the moon now, in the World.

##### Returns

[`Vector3`](API-Class-Vector3)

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

### settings

#### Get Signature

```ts
get settings(): SkySettings;
```

Defined in: [src/plugins/sky/runtime/Sky.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/sky/runtime/Sky.ts#L57)

The sky's live settings: a copy of the World's sky asset that scripts change freely (the renderer
reads it each frame and rebakes lighting as needed). Assigning a new object replaces it. Reads the
asset again if the Environment's sky changes.

##### Returns

[`SkySettings`](API-Interface-SkySettings)

#### Set Signature

```ts
set settings(value): void;
```

Defined in: [src/plugins/sky/runtime/Sky.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/sky/runtime/Sky.ts#L69)

##### Parameters

###### value

[`SkySettings`](API-Interface-SkySettings)

##### Returns

`void`

***

### sunDirection

#### Get Signature

```ts
get sunDirection(): Vector3;
```

Defined in: [src/plugins/sky/runtime/Sky.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/sky/runtime/Sky.ts#L100)

A unit vector towards the sun now, in the World (its Environment's rotation turns the sky).

##### Returns

[`Vector3`](API-Class-Vector3)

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

***

### rebake()

```ts
rebake(): void;
```

Defined in: [src/plugins/sky/runtime/Sky.ts:118](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/sky/runtime/Sky.ts#L118)

Rebake the sky's lighting cubemap on the next frame, whatever the rebake thresholds say.

#### Returns

`void`

***

### resetSettings()

```ts
resetSettings(): void;
```

Defined in: [src/plugins/sky/runtime/Sky.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/sky/runtime/Sky.ts#L76)

Throw away script changes to `settings`: the next read takes the asset as saved.

#### Returns

`void`
