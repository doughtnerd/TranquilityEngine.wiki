# Function: registerPhysicsBackend()

```ts
function registerPhysicsBackend(registration): () => void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:388](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L388)

Add a backend; returns the undo. Plugins contribute through their runtime context instead
(`context.contribute(PHYSICS_BACKENDS, …)`), so deactivating the plugin removes it.

## Parameters

### registration

[`PhysicsBackendRegistration`](API-Type-PhysicsBackendRegistration)

## Returns

() => `void`
