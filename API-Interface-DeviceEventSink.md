# Interface: DeviceEventSink

Defined in: [src/engine/input/devices.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L74)

What an adapter reports. Positions and movement are in CSS pixels, the pointer relative to the canvas.

## Methods

### buttonDown()

```ts
buttonDown(button): void;
```

Defined in: [src/engine/input/devices.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L77)

#### Parameters

##### button

`number`

#### Returns

`void`

***

### buttonUp()

```ts
buttonUp(button): void;
```

Defined in: [src/engine/input/devices.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L78)

#### Parameters

##### button

`number`

#### Returns

`void`

***

### gamepadAxis()

```ts
gamepadAxis(
   id, 
   index, 
   value
): void;
```

Defined in: [src/engine/input/devices.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L91)

A gamepad axis's value, -1..1, +Y down (wire convention).

#### Parameters

##### id

`number`

##### index

`number`

##### value

`number`

#### Returns

`void`

***

### gamepadBattery()

```ts
gamepadBattery(
   id, 
   level, 
   charging
): void;
```

Defined in: [src/engine/input/devices.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L100)

The battery: `level` 0..1, or -1 when unknown or wired without a battery; `charging` while plugged in.

#### Parameters

##### id

`number`

##### level

`number`

##### charging

`boolean`

#### Returns

`void`

***

### gamepadButton()

```ts
gamepadButton(
   id, 
   index, 
   value
): void;
```

Defined in: [src/engine/input/devices.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L89)

A gamepad button's value, 0..1 (digital buttons send 0 or 1). `index` is the wire index.

#### Parameters

##### id

`number`

##### index

`number`

##### value

`number`

#### Returns

`void`

***

### gamepadConnected()

```ts
gamepadConnected(info): void;
```

Defined in: [src/engine/input/devices.ts:86](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L86)

A gamepad was plugged in (or was already there when the adapter started).

#### Parameters

##### info

[`GamepadInfo`](API-Interface-GamepadInfo)

#### Returns

`void`

***

### gamepadDisconnected()

```ts
gamepadDisconnected(id): void;
```

Defined in: [src/engine/input/devices.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L87)

#### Parameters

##### id

`number`

#### Returns

`void`

***

### gamepadSensor()

```ts
gamepadSensor(
   id, 
   kind, 
   x, 
   y, 
   z
): void;
```

Defined in: [src/engine/input/devices.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L93)

Motion sensors (the SDL adapter): gyro in rad/s, accelerometer in m/s².

#### Parameters

##### id

`number`

##### kind

`"gyro"` \| `"accel"`

##### x

`number`

##### y

`number`

##### z

`number`

#### Returns

`void`

***

### gamepadTouch()

```ts
gamepadTouch(
   id, 
   finger, 
   down, 
   x, 
   y
): void;
```

Defined in: [src/engine/input/devices.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L98)

A touchpad finger (0 or 1; DualSense, DualShock 4): `down` while it touches (each move reports
it again), false when it lifts. `x`, `y` are 0..1 of the touchpad, origin top-left, +Y down.

#### Parameters

##### id

`number`

##### finger

`number`

##### down

`boolean`

##### x

`number`

##### y

`number`

#### Returns

`void`

***

### keyDown()

```ts
keyDown(key): void;
```

Defined in: [src/engine/input/devices.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L75)

#### Parameters

##### key

`string`

#### Returns

`void`

***

### keyUp()

```ts
keyUp(key): void;
```

Defined in: [src/engine/input/devices.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L76)

#### Parameters

##### key

`string`

#### Returns

`void`

***

### move()

```ts
move(dx, dy): void;
```

Defined in: [src/engine/input/devices.ts:81](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L81)

#### Parameters

##### dx

`number`

##### dy

`number`

#### Returns

`void`

***

### penAt()

```ts
penAt(
   x, 
   y, 
   pressure, 
   tiltX, 
   tiltY, 
   twist
): void;
```

Defined in: [src/engine/input/devices.ts:114](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L114)

Where the pen is, hovering or touching: canvas pixels, pressure 0..1, tilt in degrees (-90..90,
+X right, +Y toward the user) and twist in degrees (0..359), as a `PointerEvent` reports them.
The DOM adapter also reports the pen as the pointer.

#### Parameters

##### x

`number`

##### y

`number`

##### pressure

`number`

##### tiltX

`number`

##### tiltY

`number`

##### twist

`number`

#### Returns

`void`

***

### penButtonDown()

```ts
penButtonDown(button): void;
```

Defined in: [src/engine/input/devices.ts:116](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L116)

A pen button: 0 the tip touching, 1 the barrel button, 2 the eraser touching (`PEN_BUTTONS`).

#### Parameters

##### button

`number`

#### Returns

`void`

***

### penButtonUp()

```ts
penButtonUp(button): void;
```

Defined in: [src/engine/input/devices.ts:117](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L117)

#### Parameters

##### button

`number`

#### Returns

`void`

***

### penLeave()

```ts
penLeave(): void;
```

Defined in: [src/engine/input/devices.ts:119](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L119)

The pen left the range where it's sensed: its buttons are released.

#### Returns

`void`

***

### pointerAt()

```ts
pointerAt(x, y): void;
```

Defined in: [src/engine/input/devices.ts:80](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L80)

The pointer is at canvas pixels now (not queued: a press reads where it happened).

#### Parameters

##### x

`number`

##### y

`number`

#### Returns

`void`

***

### releaseAll()

```ts
releaseAll(): void;
```

Defined in: [src/engine/input/devices.ts:84](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L84)

The devices lost focus: everything held is released.

#### Returns

`void`

***

### scroll()

```ts
scroll(dx, dy): void;
```

Defined in: [src/engine/input/devices.ts:82](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L82)

#### Parameters

##### dx

`number`

##### dy

`number`

#### Returns

`void`

***

### touchEnd()

```ts
touchEnd(
   id, 
   x, 
   y
): void;
```

Defined in: [src/engine/input/devices.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L108)

The finger lifted (or the browser cancelled it) at canvas pixels.

#### Parameters

##### id

`number`

##### x

`number`

##### y

`number`

#### Returns

`void`

***

### touchMove()

```ts
touchMove(
   id, 
   x, 
   y
): void;
```

Defined in: [src/engine/input/devices.ts:106](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L106)

#### Parameters

##### id

`number`

##### x

`number`

##### y

`number`

#### Returns

`void`

***

### touchStart()

```ts
touchStart(
   id, 
   x, 
   y
): void;
```

Defined in: [src/engine/input/devices.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/devices.ts#L105)

A finger touched the touchscreen at canvas pixels. `id` is the adapter's (the DOM's `pointerId`),
the same until it lifts. The DOM adapter also reports the primary touch as the pointer.

#### Parameters

##### id

`number`

##### x

`number`

##### y

`number`

#### Returns

`void`
