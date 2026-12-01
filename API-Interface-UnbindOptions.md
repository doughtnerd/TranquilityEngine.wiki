# Interface: UnbindOptions

Defined in: [src/engine/input/rebind.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L200)

Options for `PlayerInput.unbind`.

## Properties

### context?

```ts
readonly context?: string;
```

Defined in: [src/engine/input/rebind.ts:204](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L204)

Only this context's mapping (default: the first, by priority, that has the action for those devices).

***

### device

```ts
readonly device: DeviceGroup;
```

Defined in: [src/engine/input/rebind.ts:202](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L202)

Which devices' mapping to remove: `keyboard` (with the pointer), `gamepad`, `touch` or `pen`.
