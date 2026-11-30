# Interface: UnbindOptions

Defined in: [src/engine/input/rebind.ts:180](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L180)

Options for `PlayerInput.unbind`.

## Properties

### context?

```ts
readonly context?: string;
```

Defined in: [src/engine/input/rebind.ts:184](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L184)

Only this context's mapping (default: the first, by priority, that has the action for those devices).

***

### device

```ts
readonly device: DeviceGroup;
```

Defined in: [src/engine/input/rebind.ts:182](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L182)

Which devices' mapping to remove: `keyboard` (with the pointer), `gamepad`, `touch` or `pen`.
