# Interface: BootstrapEngine

Defined in: [src/engine/core/worlds.ts:124](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L124)

What a code bootstrap can do with the Engine.

## Properties

### settings

```ts
readonly settings: ProjectSettings;
```

Defined in: [src/engine/core/worlds.ts:127](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L127)

## Methods

### createWorld()

```ts
createWorld(config): WorldHandle;
```

Defined in: [src/engine/core/worlds.ts:125](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L125)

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

Defined in: [src/engine/core/worlds.ts:126](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L126)

#### Parameters

##### name

`string`

#### Returns

[`WorldHandle`](API-Interface-WorldHandle) \| `null`
