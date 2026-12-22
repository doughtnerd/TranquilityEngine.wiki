# Class: Engine

Defined in: [src/engine/boot/Engine.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L99)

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

Defined in: [src/engine/boot/Engine.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L100)

#### Implementation of

[`BootstrapEngine`](API-Interface-BootstrapEngine).[`settings`](API-Interface-BootstrapEngine#settings)

## Accessors

### isRunning

#### Get Signature

```ts
get isRunning(): boolean;
```

Defined in: [src/engine/boot/Engine.ts:443](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L443)

True while the requestAnimationFrame loop is running.

##### Returns

`boolean`

***

### world

#### Get Signature

```ts
get world(): World;
```

Defined in: [src/engine/boot/Engine.ts:205](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L205)

The default World: the first one the bootstrap created (the next one, if that's destroyed).

##### Returns

`World`

## Methods

### createWorld()

```ts
createWorld(config): WorldHandle;
```

Defined in: [src/engine/boot/Engine.ts:233](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L233)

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

Defined in: [src/engine/boot/Engine.ts:580](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L580)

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

Defined in: [src/engine/boot/Engine.ts:310](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L310)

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

Defined in: [src/engine/boot/Engine.ts:451](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L451)

Start the requestAnimationFrame loop. A frame that throws is logged (once per message) and the loop goes on
(ADR 0635); stopping and starting again inside a frame leaves one loop, not two.

#### Returns

`void`

***

### step()

```ts
step(dt): void;
```

Defined in: [src/engine/boot/Engine.ts:483](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L483)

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

Defined in: [src/engine/boot/Engine.ts:472](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L472)

#### Returns

`void`

***

### worlds()

```ts
worlds(): readonly WorldHandle[];
```

Defined in: [src/engine/boot/Engine.ts:321](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L321)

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

Defined in: [src/engine/boot/Engine.ts:168](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L168)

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

Defined in: [src/engine/boot/Engine.ts:214](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L214)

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

Defined in: [src/engine/boot/Engine.ts:219](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L219)

A handle on a World of the current World's Engine, by name, or null.

#### Parameters

##### name

`string`

#### Returns

[`WorldHandle`](API-Interface-WorldHandle) \| `null`
