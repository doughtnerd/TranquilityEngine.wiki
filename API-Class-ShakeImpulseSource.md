# Class: ShakeImpulseSource

Defined in: [src/plugins/camera-shake/runtime/ShakeImpulseSource.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/ShakeImpulseSource.ts#L15)

Base class for everything attached to a node: built-in engine components and user
GameBehaviors (ADR 0007, 0009). Instances are created by the engine
(`node.addBehavior(Type)` or scene loading), never with `new` by game code.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new ShakeImpulseSource(): ShakeImpulseSource;
```

#### Returns

`ShakeImpulseSource`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### channel

```ts
channel: string = "";
```

Defined in: [src/plugins/camera-shake/runtime/ShakeImpulseSource.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/ShakeImpulseSource.ts#L37)

***

### direction

```ts
direction: Vector3;
```

Defined in: [src/plugins/camera-shake/runtime/ShakeImpulseSource.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/ShakeImpulseSource.ts#L21)

***

### dissipationDistance

```ts
dissipationDistance: number = 100;
```

Defined in: [src/plugins/camera-shake/runtime/ShakeImpulseSource.ts:33](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/ShakeImpulseSource.ts#L33)

***

### duration

```ts
duration: number = 0;
```

Defined in: [src/plugins/camera-shake/runtime/ShakeImpulseSource.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/ShakeImpulseSource.ts#L23)

***

### fire

```ts
fire: boolean = false;
```

Defined in: [src/plugins/camera-shake/runtime/ShakeImpulseSource.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/ShakeImpulseSource.ts#L39)

***

### force

```ts
force: number = 1;
```

Defined in: [src/plugins/camera-shake/runtime/ShakeImpulseSource.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/ShakeImpulseSource.ts#L19)

***

### interval

```ts
interval: number = 1;
```

Defined in: [src/plugins/camera-shake/runtime/ShakeImpulseSource.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/ShakeImpulseSource.ts#L27)

***

### minImpactSpeed

```ts
minImpactSpeed: number = 1;
```

Defined in: [src/plugins/camera-shake/runtime/ShakeImpulseSource.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/ShakeImpulseSource.ts#L29)

***

### preset

```ts
preset: "recoil" | "bump" | "explosion" | "rumble" = "bump";
```

Defined in: [src/plugins/camera-shake/runtime/ShakeImpulseSource.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/ShakeImpulseSource.ts#L17)

***

### propagationSpeed

```ts
propagationSpeed: number = 0;
```

Defined in: [src/plugins/camera-shake/runtime/ShakeImpulseSource.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/ShakeImpulseSource.ts#L35)

***

### radius

```ts
radius: number = 0;
```

Defined in: [src/plugins/camera-shake/runtime/ShakeImpulseSource.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/ShakeImpulseSource.ts#L31)

***

### trigger

```ts
trigger: ShakeImpulseTrigger = "script";
```

Defined in: [src/plugins/camera-shake/runtime/ShakeImpulseSource.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/ShakeImpulseSource.ts#L25)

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

### generateImpulse()

```ts
generateImpulse(force?): void;
```

Defined in: [src/plugins/camera-shake/runtime/ShakeImpulseSource.ts:53](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/camera-shake/runtime/ShakeImpulseSource.ts#L53)

Send an impulse now from the node's position. A number scales `force`; a vector replaces direction × force.

#### Parameters

##### force?

`number` \| [`Vec3Input`](API-Type-Vec3Input)

#### Returns

`void`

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
