# Type Alias: Bootstrap

```ts
type Bootstrap = (engine) => void | Promise<void>;
```

Defined in: [src/engine/core/worlds.ts:121](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L121)

A code bootstrap (Unity's `ICustomBootstrap`): a project script's `bootstrap` export. It
creates the Engine's start-up Worlds with `engine.createWorld`.

## Parameters

### engine

[`BootstrapEngine`](API-Interface-BootstrapEngine)

## Returns

`void` \| `Promise`\<`void`\>
