# Interface: BootstrapEngine

Defined in: [src/engine/core/worlds.ts:113](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L113)

What a code bootstrap can do with the Engine.

## Properties

### settings

```ts
readonly settings: ProjectSettings;
```

Defined in: [src/engine/core/worlds.ts:116](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L116)

## Methods

### createWorld()

```ts
createWorld(config): WorldHandle;
```

Defined in: [src/engine/core/worlds.ts:114](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L114)

#### Parameters

##### config

`string` \| [`WorldConfig`](API-Interface-WorldConfig)

#### Returns

[`WorldHandle`](API-Interface-WorldHandle)

***

### findWorld()

```ts
findWorld(name): WorldHandle | null;
```

Defined in: [src/engine/core/worlds.ts:115](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L115)

#### Parameters

##### name

`string`

#### Returns

[`WorldHandle`](API-Interface-WorldHandle) \| `null`
