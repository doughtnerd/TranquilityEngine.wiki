# Class: Engine

Defined in: [src/engine/core/Engine.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Engine.ts#L93)

Owns the Worlds and drives them frame by frame (ADR 0011, 0032). A bootstrap creates the
start-up Worlds; game code creates more at runtime through handles. `engine.world` is the
default World: the first one the bootstrap made.

```ts
const engine = await Engine.create({ container, project, assets });
await SceneManager.load("scenes/main.scene.json");
engine.start();
```

## Implements

- [`BootstrapEngine`](API-Interface-BootstrapEngine)
- `WorldOwner`

## Properties

### settings

```ts
readonly settings: ProjectSettings;
```

Defined in: [src/engine/core/Engine.ts:94](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Engine.ts#L94)

#### Implementation of

[`BootstrapEngine`](API-Interface-BootstrapEngine).[`settings`](API-Interface-BootstrapEngine#settings)

## Accessors

### isRunning

#### Get Signature

```ts
get isRunning(): boolean;
```

Defined in: [src/engine/core/Engine.ts:410](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Engine.ts#L410)

True while the requestAnimationFrame loop is running.

##### Returns

`boolean`

***

### world

#### Get Signature

```ts
get world(): World;
```

Defined in: [src/engine/core/Engine.ts:191](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Engine.ts#L191)

The default World: the first one the bootstrap created (the next one, if that's destroyed).

##### Returns

`World`

## Methods

### createWorld()

```ts
createWorld(config): WorldHandle;
```

Defined in: [src/engine/core/Engine.ts:219](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Engine.ts#L219)

Create a World in this Engine. See `Engine.createWorld`. Its scenes load in the background
(`Engine.create` waits for the start-up Worlds'), and it steps from the next frame on.

#### Parameters

##### config

`string` \| [`WorldConfig`](API-Interface-WorldConfig)

#### Returns

[`WorldHandle`](API-Interface-WorldHandle)

#### Implementation of

[`BootstrapEngine`](API-Interface-BootstrapEngine).[`createWorld`](API-Interface-BootstrapEngine#createworld)

***

### dispose()

```ts
dispose(): void;
```

Defined in: [src/engine/core/Engine.ts:515](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Engine.ts#L515)

Stop the loop, destroy every World's nodes (scripts get onDestroy, audio stops), release GPU resources, then
release the project context (ADR 0319): the asset sources it was given go, and storage goes back to the backend
of the Engine created before it that's still alive (the editor's, after Play), or the one in use before.

#### Returns

`void`

***

### findWorld()

```ts
findWorld(name): WorldHandle | null;
```

Defined in: [src/engine/core/Engine.ts:291](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Engine.ts#L291)

A handle on one of this Engine's Worlds, by name, or null.

#### Parameters

##### name

`string`

#### Returns

[`WorldHandle`](API-Interface-WorldHandle) \| `null`

#### Implementation of

[`BootstrapEngine`](API-Interface-BootstrapEngine).[`findWorld`](API-Interface-BootstrapEngine#findworld)

***

### start()

```ts
start(): void;
```

Defined in: [src/engine/core/Engine.ts:415](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Engine.ts#L415)

Start the requestAnimationFrame loop.

#### Returns

`void`

***

### step()

```ts
step(dt): void;
```

Defined in: [src/engine/core/Engine.ts:440](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Engine.ts#L440)

Advance one frame by `dt` real seconds. Used by the loop; call it directly in tests.
As in Unity's player loop, every unpaused World steps once, in creation order, each on its
own clock (ADR 0032). Afterwards the default World is current again.

#### Parameters

##### dt

`number`

#### Returns

`void`

***

### stop()

```ts
stop(): void;
```

Defined in: [src/engine/core/Engine.ts:429](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Engine.ts#L429)

#### Returns

`void`

***

### worlds()

```ts
worlds(): readonly WorldHandle[];
```

Defined in: [src/engine/core/Engine.ts:302](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Engine.ts#L302)

Handles on every World, in creation (and step) order. For the editor and bootstraps, not game scripts.

#### Returns

readonly [`WorldHandle`](API-Interface-WorldHandle)[]

#### Implementation of

`WorldOwner.worlds`

***

### create()

```ts
static create(options?): Promise<Engine>;
```

Defined in: [src/engine/core/Engine.ts:154](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Engine.ts#L154)

#### Parameters

##### options?

[`EngineOptions`](API-Interface-EngineOptions) = `{}`

#### Returns

`Promise`\<`Engine`\>

***

### createWorld()

```ts
static createWorld(config): WorldHandle;
```

Defined in: [src/engine/core/Engine.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Engine.ts#L200)

Create a World in the Engine that's running the current World (ADR 0032), e.g. from a menu's
"Host" button. `config` is a WorldConfig or the name of a bootstrap template.

#### Parameters

##### config

`string` \| [`WorldConfig`](API-Interface-WorldConfig)

#### Returns

[`WorldHandle`](API-Interface-WorldHandle)

***

### findWorld()

```ts
static findWorld(name): WorldHandle | null;
```

Defined in: [src/engine/core/Engine.ts:205](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Engine.ts#L205)

A handle on a World of the current World's Engine, by name, or null.

#### Parameters

##### name

`string`

#### Returns

[`WorldHandle`](API-Interface-WorldHandle) \| `null`
