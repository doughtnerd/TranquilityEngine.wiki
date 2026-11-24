# Interface: GamepadInfo

Defined in: [src/engine/input/devices.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L35)

A gamepad an adapter reports. `id` is the adapter's (SDL's instance id, or the Gamepad API index).

## Properties

### family?

```ts
readonly family?: DeviceFamily;
```

Defined in: [src/engine/input/devices.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L40)

***

### id

```ts
readonly id: number;
```

Defined in: [src/engine/input/devices.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L36)

***

### led?

```ts
readonly led?: boolean;
```

Defined in: [src/engine/input/devices.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L45)

***

### name

```ts
readonly name: string;
```

Defined in: [src/engine/input/devices.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L37)

***

### product?

```ts
readonly product?: number;
```

Defined in: [src/engine/input/devices.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L39)

***

### rumble?

```ts
readonly rumble?: boolean;
```

Defined in: [src/engine/input/devices.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L43)

***

### sensors?

```ts
readonly sensors?: boolean;
```

Defined in: [src/engine/input/devices.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L42)

What it can do (the SDL adapter knows; the browser doesn't).

***

### triggerRumble?

```ts
readonly triggerRumble?: boolean;
```

Defined in: [src/engine/input/devices.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L44)

***

### vendor?

```ts
readonly vendor?: number;
```

Defined in: [src/engine/input/devices.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L38)
