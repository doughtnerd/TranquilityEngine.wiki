# Interface: UnbindOptions

Defined in: [src/engine/input/rebind.ts:170](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L170)

Options for `PlayerInput.unbind`.

## Properties

### context?

```ts
readonly context?: string;
```

Defined in: [src/engine/input/rebind.ts:174](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L174)

Only this context's mapping (default: the first, by priority, that has the action for those devices).

***

### device

```ts
readonly device: DeviceGroup;
```

Defined in: [src/engine/input/rebind.ts:172](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L172)

Which devices' mapping to remove: `keyboard` (with the pointer), `gamepad`, `touch` or `pen`.
