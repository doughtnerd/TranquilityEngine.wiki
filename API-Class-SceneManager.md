# Class: SceneManager

Defined in: [src/engine/scene/SceneManager.ts:119](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneManager.ts#L119)

Loads scene files as scene nodes under the World root (ADR 0016). Acts on the current World
(ADR 0032): the one whose frame is running, else the Engine's default World. A load captures
that World when called, so the swap lands there even though it happens later.

```ts
await SceneManager.load("scenes/level1.scene.json");
await SceneManager.load("scenes/hud.scene.json", { additive: true });
```

## Constructors

### Constructor

```ts
new SceneManager(): SceneManager;
```

#### Returns

`SceneManager`

## Accessors

### activeScene

#### Get Signature

```ts
get static activeScene(): GameObject | null;
```

Defined in: [src/engine/scene/SceneManager.ts:121](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneManager.ts#L121)

The most recently loaded scene node.

##### Returns

[`GameObject`](API-Class-GameObject) \| `null`

***

### scenes

#### Get Signature

```ts
get static scenes(): GameObject[];
```

Defined in: [src/engine/scene/SceneManager.ts:126](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneManager.ts#L126)

All loaded scene nodes, oldest first.

##### Returns

[`GameObject`](API-Class-GameObject)[]

## Methods

### load()

```ts
static load(path, options?): Promise<GameObject>;
```

Defined in: [src/engine/scene/SceneManager.ts:134](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneManager.ts#L134)

Load a scene file. Assets are preloaded first; the swap happens at the end of the current
frame (or immediately when the engine isn't mid-frame). Resolves with the new scene node.

#### Parameters

##### path

`string`

##### options?

[`LoadSceneOptions`](API-Interface-LoadSceneOptions) = `{}`

#### Returns

`Promise`\<[`GameObject`](API-Class-GameObject)\>

***

### preload()

```ts
static preload(paths): Promise<void>;
```

Defined in: [src/engine/scene/SceneManager.ts:247](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneManager.ts#L247)

Warm up prefabs and materials ahead of time (ADR 0080): their textures and models load, and the
renderer draws each once, hidden, so the shader pipelines they need exist before they're spawned.
For content chosen at runtime (a boss before its arena opens); scene loads already warm what their
scene, its `settings.preload` list and the project's scripts name.

```ts
await SceneManager.preload(["prefabs/boss.prefab.json"]);
```

#### Parameters

##### paths

`string`[]

#### Returns

`Promise`\<`void`\>

***

### unload()

```ts
static unload(scene): void;
```

Defined in: [src/engine/scene/SceneManager.ts:255](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneManager.ts#L255)

Unload a scene node and everything in it (at the end of the frame).

#### Parameters

##### scene

[`GameObject`](API-Class-GameObject)

#### Returns

`void`

***

### whenReady()

```ts
static whenReady(): Promise<void>;
```

Defined in: [src/engine/scene/SceneManager.ts:233](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneManager.ts#L233)

Resolves when the current World has no load in flight and the latest reached readiness (ADR 0616): at once if
nothing is loading; rejects if that load failed, if the newest replacing load failed (a later additive load doesn't
hide it, ADR 0619), or if the World is unloaded first.

#### Returns

`Promise`\<`void`\>
