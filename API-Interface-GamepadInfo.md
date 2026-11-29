# Interface: GamepadInfo

Defined in: [src/engine/input/gamepadState.ts:10](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/gamepadState.ts#L10)

A gamepad an adapter reports. `id` is the adapter's (SDL's instance id, or the Gamepad API index).

## Properties

### family?

```ts
readonly family?: DeviceFamily;
```

Defined in: [src/engine/input/gamepadState.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/gamepadState.ts#L15)

***

### id

```ts
readonly id: number;
```

Defined in: [src/engine/input/gamepadState.ts:11](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/gamepadState.ts#L11)

***

### led?

```ts
readonly led?: boolean;
```

Defined in: [src/engine/input/gamepadState.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/gamepadState.ts#L20)

***

### name

```ts
readonly name: string;
```

Defined in: [src/engine/input/gamepadState.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/gamepadState.ts#L12)

***

### product?

```ts
readonly product?: number;
```

Defined in: [src/engine/input/gamepadState.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/gamepadState.ts#L14)

***

### rumble?

```ts
readonly rumble?: boolean;
```

Defined in: [src/engine/input/gamepadState.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/gamepadState.ts#L18)

***

### sensors?

```ts
readonly sensors?: boolean;
```

Defined in: [src/engine/input/gamepadState.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/gamepadState.ts#L17)

What it can do (the SDL adapter knows; the browser doesn't).

***

### triggerRumble?

```ts
readonly triggerRumble?: boolean;
```

Defined in: [src/engine/input/gamepadState.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/gamepadState.ts#L19)

***

### vendor?

```ts
readonly vendor?: number;
```

Defined in: [src/engine/input/gamepadState.ts:13](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/gamepadState.ts#L13)
