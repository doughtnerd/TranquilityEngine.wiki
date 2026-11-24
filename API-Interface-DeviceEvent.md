# Interface: DeviceEvent

Defined in: [src/engine/input/deviceEntities.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/deviceEntities.ts#L75)

One raw device event this frame: a key, a pointer button, a gamepad button, or an axis crossing the press point.

## Properties

### control

```ts
readonly control: string;
```

Defined in: [src/engine/input/deviceEntities.ts:79](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/deviceEntities.ts#L79)

The control path, e.g. `<Keyboard>/space`, `<Gamepad>/buttonSouth`, `<Gamepad>/leftStickX`, `<Touch>/touch0`, `<Pen>/tip`.

***

### device

```ts
readonly device: GameObject;
```

Defined in: [src/engine/input/deviceEntities.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/deviceEntities.ts#L77)

The device's node.

***

### time

```ts
readonly time: number;
```

Defined in: [src/engine/input/deviceEntities.ts:82](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/deviceEntities.ts#L82)

`performance.now()` milliseconds.

***

### value

```ts
readonly value: number;
```

Defined in: [src/engine/input/deviceEntities.ts:80](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/deviceEntities.ts#L80)
